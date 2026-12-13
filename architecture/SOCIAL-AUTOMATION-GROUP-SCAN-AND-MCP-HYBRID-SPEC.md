# Social Automation, Multi-Channel Group Scan & Camoufox MCP Hybrid Specification

> **Status:** Approved Blueprint (SSOT)
> **Scope:** `omni-core` (Go Clean DDD + `services/camoufox-worker`), `omni-web-next` (Next.js App Router)
> **Related Specs:** [`FACEBOOK-SOCIAL-CAMOUFOX-AND-SYNC-SPEC.md`](./FACEBOOK-SOCIAL-CAMOUFOX-AND-SYNC-SPEC.md), [`SOCIAL-SEEDING-CRAWLER-AND-SYNC-QUEUE-SPEC.md`](./SOCIAL-SEEDING-CRAWLER-AND-SYNC-QUEUE-SPEC.md), [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](../contexts/06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md)
> **Last Updated:** 2026-12-13

---

## 1. Phạm vi nghiệp vụ theo từng kênh (Channel Responsibility Matrix)

Hệ thống phân tách rõ nghiệp vụ **Social Feed / Post / Seeding** (Facebook) và **Quét nhóm chat / Thu thập thành viên** (Zalo, Telegram, WhatsApp, LINE) dựa trên khả năng thực tế của từng thư viện nền tảng:

| Kênh | Thư viện / Engine hiện có | Nghiệp vụ chính | Trạng thái hiện tại (2026-12-13) | Khoảng trống cần hoàn thiện |
|---|---|---|---|---|
| **Facebook — Post, Seeding, Scan Group & Lấy Posts** | `services/camoufox-worker` (`camoufox` + Playwright + `mcp_server.py` + `fb_social_actions.py`) | Quét danh sách Group/Page, lấy bài viết & bình luận trong Group, đăng bài lên Group, seeding/trả lời bình luận, tham gia Group | Đã có 6 MCP tool trong `fb_social_actions.py` (`fb_list_groups`, `fb_list_pages`, `fb_crawl_posts`, `fb_crawl_comments`, `fb_publish_group_post`, `fb_reply_comment`), DB & HTTP routes `/api/v1/facebook-social/*`, UI `/marketing/facebook-social`. | **1.** `cmd/server/wire_channel.go` đang truyền `executor = nil` cho `fbSocialHandler` & chưa gọi `WithExecutor`/`WithPublishExecutor` trên `fbSocialWorker`.<br>**2.** Chưa có `fb_join_group` (tham gia group tự động).<br>**3.** Seeding (`internal/marketing/application/seeding`) chưa nối trực tiếp sang `fb_reply_comment`.<br>**4.** Thao tác ghi (`fb_publish_group_post`, `fb_reply_comment`) đang dùng CSS selector cứng, dễ gãy khi Facebook đổi DOM/ngôn ngữ. |
| **Facebook — Messenger Personal** | `services/fb-gateway-daemon` (`fbchat-muqit==1.2.2`) + `CamoufoxFacebookE2EEAdapter` | Chat 1-1/nhóm Messenger, sync lịch sử, bạn bè, nhóm chat | Đã hoạt động. | Không hỗ trợ Group Feed/Post/Seeding (bắt buộc qua Camoufox). |
| **Zalo Personal** | `zcago` (Native Go) | Tham gia nhóm qua link (`join-link`), quét thành viên nhóm (`group-scans`) & lưu Lead/Customer List | Đã hoàn thiện BE + UI `/marketing/group-scan`. | Giữ ổn định làm chuẩn tham chiếu cho đa kênh. |
| **Telegram Personal** | `gotd/td` (MTProto Native Go) | Quét thành viên nhóm (`POST /api/v1/telegram-accounts/{id}/groups/{dialogId}/scan`) & thu thập Lead | Đã hoàn thiện BE + UI `/marketing/group-scan`. | Bổ sung `join-link` (nếu cần) ở pha sau. |
| **WhatsApp Personal** | `whatsmeow` (Native Go) | Quét thành viên nhóm chat (`GET .../groups/{jid}/members`) & thu thập Lead vào CRM | Mới có API đọc danh sách `members`, chưa có API scan-to-lead & chưa lên UI `/marketing/group-scan`. | Bổ sung endpoint `POST /api/v1/whatsapp-personal/accounts/{id}/groups/{jid}/scan` (harvest lead + lưu danh sách) và tab WhatsApp trên `/marketing/group-scan`. |
| **LINE Personal** | `omni-gateway-line` | Đồng bộ nhóm & thành viên nhóm (`POST .../groups/{groupId}/members/sync`) | Đã có API sync members ở BE, chưa tích hợp vào UI `/marketing/group-scan`. | Nối vào UI `/marketing/group-scan` để quét & lưu Lead thống nhất. |

---

## 2. Đánh giá Kiến trúc: Crawler (GraphQL Interception) vs. MCP (Browser Automation)

### 2.1. Hiểu đúng về MCP vs. Crawler trên Facebook
- **MCP (Model Context Protocol)** tự thân chỉ là **giao thức JSON-RPC** (`POST /mcp` → `tools/call`) để `omni-core` điều khiển trình duyệt Camoufox. MCP **không tự động miễn nhiễm** với việc Facebook đổi DOM nếu bên dưới tool vẫn dùng CSS selector cứng.
- **Crawler HTTP thuần** (không chạy trình duyệt thật, dùng `requests`/`net/http` gọi thẳng endpoint Facebook) rất dễ dính checkpoint, lỗi token `fb_dtsg`/`lsd` và sai TLS/JA3 fingerprint.
- **Kiến trúc tối ưu cho Facebook là Hybrid 2 tầng chạy chung trên `camoufox-worker` (Sticky Proxy + Persistent `profile_dir`)**:

| Loại tác vụ | Cơ chế khuyến nghị | Lý do kỹ thuật & Độ bền khi Facebook đổi UI |
|---|---|---|
| **Đọc / Quét (Read)**<br>*(Scan danh sách Group, Lấy Posts của Group, Lấy Comments, Spy)* | **Camoufox + Network `/api/graphql/` Interception** (`capture_api_responses`) | **Bền nhất & nhanh nhất (0 token AI):** Facebook thay đổi class CSS và cấu trúc `div` liên tục, nhưng schema JSON trả về từ `/api/graphql/` (`__typename: "Group" / "Story" / "Comment"`, `legacy_fbid`, `body.text`, `author`) ổn định hơn rất nhiều. Không bị gãy khi FB đổi layout. |
| **Ghi / Tương tác (Write)**<br>*(Đăng bài Group, Seeding/Reply Comment, Join Group)* | **Camoufox MCP với 2 lớp bảo vệ:**<br>1. **Fast path:** Semantic/ARIA locators đa ngôn ngữ (`role="dialog"`, `role="textbox"`, `role="button"` + danh sách nhãn VI/EN + thứ tự fallback).<br>2. **Self-healing fallback:** Khi selector trượt → MCP gọi `browser_snapshot` (trích cây **Accessibility / ARIA Tree** gọn nhẹ) để định vị lại phần tử mục tiêu thay vì fail ngay. | **Chính xác hơn khi FB đổi element:** Lớp 1 chạy nhanh, miễn phí token LLM cho 95%+ trường hợp; Lớp 2 dùng MCP Accessibility Snapshot giúp tự phục hồi khi Facebook đổi DOM/attribute đột xuất và ghi audit log để kỹ sư cập nhật selector. |

### 2.2. Luồng vận hành chuẩn (End-to-End)

```mermaid
flowchart LR
  UI["Next.js CRM\n(/marketing/facebook-social\n& /marketing/group-scan)"] --> Core["omni-core (Go DDD)"]
  Core -->|"NSQ: social.crawler.tasks\n& social.publish.jobs"| Worker["fbsocial.QueueWorker\n+ CamoufoxFacebookSocialExecutor"]
  Worker -->|"DockerOrchestrator\n(Sticky Proxy + profile_dir)"| CF["camoufox-worker (/mcp)"]
  CF -->|"Read: /api/graphql/ capture"| FBRead["Facebook Groups / Posts / Comments"]
  CF -->|"Write: ARIA Locators\n+ MCP Snapshot Fallback"| FBWrite["Publish Group Post / Seeding Reply / Join Group"]
  Core -->|"Native Gateways\n(zcago / gotd / whatsmeow / line)"| ChatScan["Zalo / Telegram / WhatsApp / LINE\nGroup Chat Member Scan"]
```

---

## 3. Kế hoạch triển khai & Ma trận Issue

### Giai đoạn 1 — Nối mạch thật Facebook Social Executor (`omni-core`)
- Implement `CamoufoxFacebookSocialExecutor` (đạt cả `fbsocial.WorkerExecutor` và `fbsocial.PublishExecutor`) gọi `DockerOrchestrator` + `CamoufoxMCPClient.CallCustomTool` tới các tool sẵn có trên `camoufox-worker`: `fb_list_groups`, `fb_list_pages`, `fb_crawl_posts`, `fb_crawl_comments`, `fb_publish_group_post`, `fb_reply_comment`.
- Wire vào `fbSocialHandler` và `fbSocialWorker` trong `cmd/server/wire_channel.go` (xóa bỏ `nil` executor).
- Nối `seeding` (`internal/marketing/application/seeding`) sang `fb_reply_comment` để chạy seeding bài viết/comment Facebook thật có rate-limit & checkpoint guard.

### Giai đoạn 2 — Bổ sung `fb_join_group` & MCP Accessibility Self-Healing (`services/camoufox-worker` + `omni-core`)
- Bổ sung tool `fb_join_group(groupUrlOrId, answers?)` trên `fb_social_actions.py` + `mcp_server.py` và API `POST /api/v1/facebook-social/accounts/{id}/groups/join` (qua NSQ queue, có giới hạn an toàn mặc định `<= 5 group/ngày/nick`).
- Nâng cấp `fb_publish_group_post`, `fb_reply_comment`, `fb_join_group` dùng Semantic/ARIA locators đa ngôn ngữ + `browser_snapshot` (Accessibility Tree) fallback khi element Facebook thay đổi.

### Giai đoạn 3 — Mở rộng Unified Group Chat Scan cho WhatsApp & LINE (`omni-core` + `omni-web-next`)
- Backend (`omni-core`): Bổ sung `POST /api/v1/whatsapp-personal/accounts/{id}/groups/{jid}/scan` (quét thành viên nhóm WhatsApp + harvest lead CRM tương tự Telegram/Zalo).
- Frontend (`omni-web-next`):
  - Bổ sung tab **WhatsApp** & **LINE** trên `/marketing/group-scan` để nhân viên quét thành viên nhóm chat đa kênh trên 1 màn hình thống nhất.
  - Bổ sung thao tác **Tham gia nhóm (Join Group)** & hiển thị trạng thái **Seeding** trên `/marketing/facebook-social`.

---

## 4. Theo dõi Issue

| Repo | Issue | Phạm vi | Trạng thái |
|---|---|---|---|
| `hongta0506/omni-core` | [`#2441`](https://github.com/hongta0506/omni-core/issues/2441) | Wire `CamoufoxFacebookSocialExecutor` (`WorkerExecutor` + `PublishExecutor`) & nối Facebook Seeding vào `fb_reply_comment` | Todo (Project #11) |
| `hongta0506/omni-core` | [`#2442`](https://github.com/hongta0506/omni-core/issues/2442) | Bổ sung `fb_join_group`, Semantic/ARIA locators + MCP Accessibility Snapshot self-healing cho `camoufox-worker` | Todo (Project #11) |
| `hongta0506/omni-core` | [`#2443`](https://github.com/hongta0506/omni-core/issues/2443) | Bổ sung API quét thành viên nhóm WhatsApp (`POST .../whatsapp-personal/accounts/{id}/groups/{jid}/scan`) + harvest lead | Todo (Project #11) |
| `hong.taxuan/omni-web-next` | [`#861`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/861) | Mở rộng `/marketing/group-scan` hỗ trợ WhatsApp & LINE + bổ sung Join Group trên `/marketing/facebook-social` | Todo (GitLab Board) |
