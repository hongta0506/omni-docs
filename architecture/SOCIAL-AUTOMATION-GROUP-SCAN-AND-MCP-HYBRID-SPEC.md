# Social Automation, Multi-Channel Group Scan & Camoufox MCP Hybrid Specification

> **Status:** Approved Blueprint (SSOT)
> **Scope:** `omni-core` (Go Clean DDD + `services/camoufox-worker`), `omni-web-next` (Next.js App Router)
> **Related Specs:** [`FACEBOOK-SOCIAL-CAMOUFOX-AND-SYNC-SPEC.md`](./FACEBOOK-SOCIAL-CAMOUFOX-AND-SYNC-SPEC.md), [`SOCIAL-SEEDING-CRAWLER-AND-SYNC-QUEUE-SPEC.md`](./SOCIAL-SEEDING-CRAWLER-AND-SYNC-QUEUE-SPEC.md), [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](../contexts/06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md), [`STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](./STANDARD-GITHUB-ISSUE-SPECIFICATION.md)
> **Last Updated:** 2026-12-13

---

## 1. Phạm vi nghiệp vụ theo từng kênh (Channel Responsibility Matrix)

Hệ thống phân tách rõ nghiệp vụ **Social Feed / Post / Seeding / Like / Comment có Hình ảnh & Video** (Facebook) và **Quét nhóm chat / Thu thập thành viên** (Zalo, Telegram, WhatsApp, LINE) dựa trên khả năng thực tế của từng thư viện nền tảng:

| Kênh | Thư viện / Engine hiện có | Nghiệp vụ chính | Trạng thái hiện tại (2026-12-13) | Khoảng trống cần hoàn thiện |
|---|---|---|---|---|
| **Facebook — Post Group, Seeding, Like/React, Comment (Ảnh/Video), Scan Group & Lấy Posts** | `services/camoufox-worker` (`camoufox` + Playwright + `mcp_server.py` + `fb_social_actions.py`) + **Server-Direct Local Media Staging** (`/data/uploads/...`, không tốn S3/R2) | Quét danh sách Group/Page, lấy bài viết & bình luận trong Group, **đăng bài Group kèm ảnh & video**, **comment / reply seeding kèm ảnh/video**, **like / react bài viết & comment**, **tham gia Group** | Đã có 6 MCP tool cơ bản trong `fb_social_actions.py` (`fb_list_groups`, `fb_list_pages`, `fb_crawl_posts`, `fb_crawl_comments`, `fb_publish_group_post`, `fb_reply_comment`), DB & HTTP routes `/api/v1/facebook-social/*`, UI `/marketing/facebook-social`. | **1.** `cmd/server/wire_channel.go` đang truyền `executor = nil` cho `fbSocialHandler` & chưa wire `WithExecutor`/`WithPublishExecutor` trên `fbSocialWorker`.<br>**2.** Chưa có **Like/React** (`fb_react_post`, `fb_react_comment`) và **Join Group** (`fb_join_group`).<br>**3.** `fb_reply_comment` mới nhận `text`, chưa hỗ trợ đính kèm **hình ảnh / video**; `fb_publish_group_post` chưa nối luồng local server media staging và chưa chờ tiến trình upload/encode video (`timeout >= 180s`) trước khi bấm Đăng.<br>**4.** Thao tác ghi dùng CSS selector cứng, chưa có ARIA đa ngôn ngữ + MCP Accessibility Snapshot self-healing. |
| **Facebook — Messenger Personal** | `services/fb-gateway-daemon` (`fbchat-muqit==1.2.2`) + `CamoufoxFacebookE2EEAdapter` | Chat 1-1/nhóm Messenger, sync lịch sử, bạn bè, nhóm chat | Đã hoạt động. | Không hỗ trợ Group Feed/Post/Seeding/Like (bắt buộc qua Camoufox). |
| **Zalo Personal** | `zcago` (Native Go) | Tham gia nhóm qua link (`join-link`), quét thành viên nhóm (`group-scans`) & lưu Lead/Customer List | Đã hoàn thiện BE + UI `/marketing/group-scan`. | Giữ ổn định làm chuẩn tham chiếu cho đa kênh. |
| **Telegram Personal** | `gotd/td` (MTProto Native Go) | Quét thành viên nhóm (`POST /api/v1/telegram-accounts/{id}/groups/{dialogId}/scan`) & thu thập Lead | Đã hoàn thiện BE + UI `/marketing/group-scan`. | Bổ sung `join-link` ở pha sau nếu cần. |
| **WhatsApp Personal** | `whatsmeow` (Native Go) | Quét thành viên nhóm chat (`GET .../groups/{jid}/members`) & thu thập Lead vào CRM | Mới có API đọc danh sách `members`, chưa có API `scan` + harvest lead & chưa lên UI `/marketing/group-scan`. | Bổ sung `POST /api/v1/whatsapp-personal/accounts/{id}/groups/{jid}/scan` và tab WhatsApp trên `/marketing/group-scan`. |
| **LINE Personal** | `omni-gateway-line` | Đồng bộ nhóm & thành viên nhóm (`POST .../groups/{groupId}/members/sync`) | Đã có API sync members ở BE, chưa tích hợp vào UI `/marketing/group-scan`. | Nối vào UI `/marketing/group-scan` để quét & lưu Lead thống nhất. |

---

## 2. Đặc tả Media (Hình ảnh & Video) & Tương tác Seeding trên Facebook

### 2.1. Luồng Media Upload & Staging trực tiếp trên Server (Không cần S3/R2)
Để tránh tốn chi phí storage S3/R2 cho các tệp ảnh/video tạm dùng cho auto-post và seeding:
1. **Frontend (`omni-web-next`)** upload trực tiếp ảnh (`image/jpeg`, `image/png`, `image/webp`, `<= 15 MB`/file, tối đa 10 ảnh/bài post hoặc 1 ảnh/comment) hoặc video (`video/mp4`, `video/quicktime`, `<= 100 MB`/file, tối đa 1 video/bài post hoặc 1 video ngắn/comment) lên **server `omni-core`** (multipart upload vào `/data/uploads/{tenant_id}/{user_id}/{job_id}/`), trả về `mediaPaths` / internal server URL.
2. **Backend (`omni-core`)** trong `CamoufoxFacebookSocialExecutor`:
   - **Cùng node (local `.251`):** Mount thẳng `/data/uploads/{tenant_id}/{user_id}/{job_id}/` vào container Camoufox với `ReadOnly: true`.
   - **Khác node (remote `.105`):** Truyền ephemeral internal download token/URL từ `omni-core` (hoặc SSH stream) để `camoufox-worker` kéo trực tiếp về `/tmp/job_media/` trên node đó và xóa ngay sau khi chạy xong.
   - **Dọn rác tự động (Zero Disk Bloat):** Luôn `defer CleanupJobDir(...)` ngay sau khi job `published`/`failed` + chạy `disk_gc.go` quét xóa mọi thư mục tạm quá `24h`.
3. **Worker (`services/camoufox-worker/fb_social_actions.py`) & Timeout:**
   - **Đăng bài Group có Ảnh / Video (`fb_publish_group_post`)**:
     - Dùng làm **engine đăng bài Facebook thống nhất** cho cả `/marketing/facebook-social` (BC 2) và `/social/posts` (BC 6) để tránh duy trì 2 bộ selector song song.
     - Gọi `set_input_files` với danh sách `mediaPaths` (cả ảnh lẫn video).
     - Nếu có file video (`.mp4`, `.mov`, `.webm`): chờ Facebook upload & xử lý preview xong (nút `Post`/`Đăng` hết `aria-disabled="true"` và biến mất progress bar, timeout tối đa `120s`; HTTP client timeout của `CamoufoxMCPClient` nâng lên `>= 180s` cho job có video) trước khi click đăng và chụp `proof.png`.
   - **Bình luận / Seeding có Ảnh / Video (`fb_reply_comment` & `fb_comment_post`)**:
     - Cho phép truyền `mediaPaths` (ảnh/video từ server staging) ngoài `text`.
     - Click nút đính kèm ảnh/video trong ô bình luận (ARIA locator `Attach a photo or video` / `Đính kèm ảnh hoặc video`), gọi `set_input_files`, chờ preview hiển thị rồi mới gửi bình luận.
   - **Like / Thả cảm xúc (`fb_react_post` & `fb_react_comment`)**:
     - Hỗ trợ `reactionType`: `like` (mặc định), `love`, `care`, `haha`, `wow`, `sad`, `angry`.
     - Nếu `reactionType == "like"`: click trực tiếp nút Like/Thích. Nếu cảm xúc khác: hover nút Like/Thích (`600–900ms`) chờ thanh cảm xúc mở rồi click đúng `aria-label` tương ứng.
   - **Tham gia nhóm (`fb_join_group`)**:
     - Điều hướng `https://www.facebook.com/groups/{groupId}/`, phát hiện trạng thái đã tham gia / đang chờ duyệt / nút `Join group` / `Tham gia nhóm`, hỗ trợ điền danh sách câu trả lời duyệt nhóm (`answers[]`) nếu hộp thoại câu hỏi xuất hiện.

### 2.2. Hạn mức an toàn mặc định & Kiến trúc biên giới BC (Anti-Checkpoint & Clean DDD)
- **Redis-backed Rate-Limit Counters:** Counter hạn mức ngày/giờ của `AccountSafetyGuard` lưu trên **Redis** (`fbsocial:limit:{tenant}:{account}:{action}:{YYYYMMDD}`, TTL 24h) để không bị reset khi `omni-core` restart:
  - **Đăng bài Group (ảnh/video):** tối đa `3 bài/giờ`, `15 bài/ngày/nick`, jitter `45–180s`.
  - **Comment / Seeding (text + ảnh/video):** tối đa `15 comment/giờ`, `80 comment/ngày/nick`, jitter `15–45s`.
  - **Like / React (bài viết & comment):** tối đa `30 reactions/giờ`, `150 reactions/ngày/nick`, jitter `8–25s`.
  - **Tham gia nhóm (Join Group):** tối đa `2 nhóm/giờ`, `5 nhóm/ngày/nick`, jitter `60–180s`.
  - **Quét bài & bình luận (Crawl):** tối đa `30 trang/giờ/nick`.
- **Biên giới BC 6 (`marketing/seeding`) ↔ BC 2 (`channel/fbsocial`):** `internal/marketing/application/seeding` không bao giờ import trực tiếp `internal/channel/...`; giao tiếp qua Domain Port + Adapter wire tại `cmd/server/wire_marketing.go`.

---

## 3. Đánh giá Kiến trúc: Crawler (GraphQL Interception) vs. MCP (Browser Automation)

| Loại tác vụ | Cơ chế khuyến nghị | Lý do kỹ thuật & Độ bền khi Facebook đổi UI |
|---|---|---|
| **Đọc / Quét (Read)**<br>*(Scan danh sách Group, Lấy Posts của Group, Lấy Comments, Spy)* | **Camoufox + Network `/api/graphql/` Interception** (`capture_api_responses`) | **Bền nhất & nhanh nhất (0 token AI):** Facebook đổi class CSS liên tục nhưng schema JSON `/api/graphql/` (`__typename: "Group" / "Story" / "Comment"`, `legacy_fbid`, `body.text`, `author`) ổn định hơn nhiều. |
| **Ghi / Tương tác (Write)**<br>*(Post Group ảnh/video, Comment/Seeding ảnh/video, Like/React, Join Group)* | **Camoufox MCP với 2 lớp bảo vệ:**<br>1. **Fast path:** Semantic/ARIA locators đa ngôn ngữ (VI/EN) + thứ tự fallback.<br>2. **Self-healing fallback:** Khi selector trượt → MCP gọi `browser_snapshot` (cây **Accessibility / ARIA Tree** gọn nhẹ) để định vị lại phần tử mục tiêu và ghi audit log cảnh báo selector drift. | **Chính xác hơn khi FB đổi element:** Lớp 1 chạy nhanh, miễn phí token cho 95%+ trường hợp; Lớp 2 dùng MCP Accessibility Snapshot giúp tự phục hồi khi Facebook đổi DOM đột xuất. |

```mermaid
flowchart LR
  UI["Next.js CRM\n(/marketing/facebook-social\n& /marketing/group-scan)"] -->|"Multipart Upload ảnh/video\n(không tốn S3/R2)"| Core["omni-core (Go DDD)\n+ Local /data/uploads/"]
  Core -->|"NSQ: social.crawler.tasks\n& social.publish.jobs"| Worker["fbsocial.QueueWorker\n+ CamoufoxFacebookSocialExecutor\n(Redis Rate-Limit + Video Timeout >=180s)"]
  Worker -->|"Local ReadOnly mount (.251)\nhoặc Internal stream (.105) + Auto-GC"| CF["camoufox-worker (/mcp)"]
  CF -->|"Read: /api/graphql/ capture"| FBRead["Facebook Groups / Posts / Comments"]
  CF -->|"Write: ARIA Locators\n+ MCP Snapshot Fallback"| FBWrite["Post (Ảnh/Video) · Comment/Seeding (Ảnh/Video)\nLike/React · Join Group"]
  Core -->|"Native Gateways\n(zcago / gotd / whatsmeow / line)"| ChatScan["Zalo / Telegram / WhatsApp / LINE\nGroup Chat Member Scan"]
```

---

## 4. Ma trận Issue chuẩn SDLC (`SPEC-ARCH-ISSUE-001`)

| Repo | Issue | Phạm vi | Trạng thái |
|---|---|---|---|
| `hongta0506/omni-core` | [`#2441`](https://github.com/hongta0506/omni-core/issues/2441) | Wire `CamoufoxFacebookSocialExecutor` (`WorkerExecutor` + `PublishExecutor`), `MediaStager` (ảnh & video), nối Seeding (`fb_reply_comment` / `fb_react_post`) & API Like/React | Todo (Project #11) |
| `hongta0506/omni-core` | [`#2442`](https://github.com/hongta0506/omni-core/issues/2442) | Nâng cấp `camoufox-worker`: `fb_join_group`, `fb_react_post`/`fb_react_comment`, hỗ trợ **ảnh & video** cho Post Group & Comment/Seeding, ARIA locators + MCP `browser_snapshot` self-healing + API Join Group | Todo (Project #11) |
| `hongta0506/omni-core` | [`#2443`](https://github.com/hongta0506/omni-core/issues/2443) | Bổ sung API quét thành viên nhóm WhatsApp (`POST /api/v1/whatsapp-personal/accounts/{id}/groups/{jid}/scan`) + harvest lead CRM | Todo (Project #11) |
| `hong.taxuan/omni-web-next` | [`#861`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/861) | Mở rộng `/marketing/group-scan` (WhatsApp & LINE) + nâng cấp `/marketing/facebook-social` (upload ảnh & video cho Post Group & Comment/Seeding, nút Like/React, modal Join Group) | Todo (GitLab Board) |
