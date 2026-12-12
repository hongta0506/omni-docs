# Facebook Social, Camoufox Crawler/Publisher & Message Sync Specification

> **Status:** Approved Blueprint (SSOT)
> **Scope:** `omni-core` (Go Clean DDD), `services/fb-gateway-daemon` (`fbchat-muqit==1.2.2`), `services/camoufox-worker` (Playwright/Camoufox MCP), `omni-web-next` (Next.js App Router)
> **Last Updated:** 2026-12-12

---

## 1. Mục tiêu & Kiến trúc Hybrid (3 lớp rõ ràng)

Hệ thống Facebook trên Omni Platform được chia thành **3 lớp trách nhiệm rạch ròi** để tối đa độ ổn định, tránh checkpoint và dễ bảo trì:

| Lớp | Công nghệ | Phạm vi phụ trách | Khi nào dùng |
|---|---|---|---|
| **Lớp 1: Messenger Cá nhân (Realtime + Sync)** | `fb-gateway-daemon` (`fbchat-muqit==1.2.2`) | Nhắn tin 1-1 / nhóm Messenger, media, reaction, unsend, typing, **đồng bộ lịch sử tin nhắn** (`fetch_thread_list` + `fetch_thread_messages`), **disconnect catch-up**, **đồng bộ bạn bè** (`fetch_all_users`) & **nhóm chat** | Luồng chat realtime & đồng bộ inbox nick cá nhân |
| **Lớp 2: Fanpage Chính chủ (Official)** | Meta Graph API + Webhook (`MetaGraphClient`) | OAuth Page, Webhook tin nhắn & comment, **đồng bộ lịch sử Messenger Page** (`/{page-id}/conversations`, `/{conv-id}/messages`), **đọc bài viết / comment & reply comment trên Page chính chủ** | Doanh nghiệp sở hữu Page — an toàn 100%, không checkpoint |
| **Lớp 3: Facebook Social Worker (Group / Crawl / Seeding)** | `services/camoufox-worker` (Camoufox + Sticky Proxy + Persistent `profile_dir` + `/api/graphql/` capture) | Lấy danh sách **Facebook Group** & **Page** của nick cá nhân, **crawl bài viết & bình luận** trong Group/Page/Profile, **đăng bài lên Group** (có lịch giãn cách an toàn), **reply bình luận** bằng nick cá nhân, phát hiện checkpoint & mở noVNC xử lý | Nghiệp vụ mà `fbchat-muqit` không hỗ trợ (Group/Page feed, crawl, post group, comment) |

```mermaid
flowchart LR
  UI["Next.js CRM (omni-web-next)"] --> Core["omni-core (Go Clean DDD)"]
  Core -->|"gRPC (Messenger)"| FBGW["fb-gateway-daemon (fbchat-muqit 1.2.2)"]
  Core -->|"HTTPS (Official)"| Graph["Meta Graph API (Fanpage)"]
  Core -->|"MCP HTTP (Social)"| CF["camoufox-worker (Sticky Proxy + profile_dir)"]
  FBGW -->|"MQTT + GraphQL"| FB["Facebook"]
  Graph --> FB
  CF -->|"Real Browser + /api/graphql/ capture"| FB
```

---

## 2. Đặc tả Kỹ thuật: Facebook Message Sync (Lớp 1 & Lớp 2)

### 2.1. Facebook Personal (`fb-gateway-daemon` + `omni-core`)
1. **Sửa lỗi tương thích `fbchat-muqit==1.2.2`** (`omni-core#2323`):
   - `send_message(text=..., thread_id=..., reply_to_message=...)` (bỏ `thread_type`, sửa `reply_to_id`).
   - `send_files_from_url(thread_id=..., file_urls=[media_url])` hoặc `send_message(text=caption, thread_id=..., file_url=[media_url])`.
   - `react(reaction=..., message_id=..., thread_id=...)` và `unsend(message_id=..., thread_id=...)` truyền đủ `thread_id`.
   - `on_message` đọc đúng `event_data.id`, `event_data.sender_id`, `event_data.replied_to_message_id`, trích xuất đầy đủ `event_data.attachments` (`type`, `url`, `filename`, `size_bytes`).
   - `send_typing` gọi thật `client.typing(...)`.
2. **History Sync & Disconnect Catch-up** (`omni-core#2324`):
   - Gateway RPC `SyncHistory(account_id, thread_id?, max_threads=20, messages_per_thread=30, before_timestamp?)` dùng `fetch_thread_list` + `fetch_thread_messages`.
   - Lưu `last_synced_at_ms` theo tài khoản; khi `connect_account` / MQTT reconnect sau downtime, tự động kéo tin nhắn mới hơn cursor và phát qua `StreamEvents` để `omni-core` ingest idempotent theo `(channel_account_id, external_message_id)` (zero duplicate).
   - Backend API: `POST /api/v1/channels/facebook-personal/accounts/{id}/sync-history`.
3. **Friends & Chat Groups Sync** (`omni-core#2325`):
   - Sửa `sync_recent_users` dùng `client.fetch_all_users()` (bỏ fallback trả về chính `session.uid`) và thêm `sync_groups` lọc `ThreadType.GROUP` từ `fetch_thread_list`.
   - Backend APIs:
     - `POST /api/v1/channels/facebook-personal/accounts/{id}/friends/sync` & `GET .../friends`
     - `POST /api/v1/channels/facebook-personal/accounts/{id}/groups/sync` & `GET .../groups`

### 2.2. Facebook Page Official (Meta Graph API)
- Mở rộng `MetaGraphClient` (`internal/channel/infrastructure/facebook/graph_client.go`):
  - `FetchPageConversations(pageID, pageToken, limit, after)` & `FetchConversationMessages(convID, pageToken, limit, after)`.
  - `FetchPagePosts(pageID, pageToken, limit, after)`, `FetchPostComments(postID, pageToken, limit, after)`, `ReplyToComment(commentID, pageToken, message)`.
- Backend APIs:
  - `POST /api/v1/integrations/facebook/pages/{pageId}/sync-history` (đồng bộ lịch sử Messenger Fanpage vào Inbox CRM, idempotent theo `external_message_id`).
  - `POST /api/v1/integrations/facebook/pages/{pageId}/posts/sync`, `GET .../posts`, `GET .../posts/{postId}/comments`, `POST .../comments/{commentId}/reply`.

---

## 3. Đặc tả Kỹ thuật: Camoufox Facebook Social Worker (Lớp 3)

### 3.1. Nguyên tắc vận hành an toàn (Anti-Checkpoint Guardrails)
1. **Dùng chung `profile_dir` và Sticky Egress Proxy** với phiên đăng nhập của từng tài khoản Facebook Personal — tuyệt đối không đổi IP hoặc fingerprint giữa lúc login và lúc crawl/post.
2. **1 Browser Lock / Account**: mỗi tài khoản chỉ chạy tuần tự 1 tác vụ Camoufox tại một thời điểm (queue theo `account_id`).
3. **Đọc bằng GraphQL Capture, Ghi bằng Human-like Action**:
   - **Read/Crawl**: dùng `capture_api_responses(["/api/graphql/"])` sẵn có trong `services/camoufox-worker/mcp_server.py` khi điều hướng tới:
     - Nhóm đã tham gia: `https://www.facebook.com/groups/joins/`
     - Trang quản lý: `https://www.facebook.com/pages/?category=your_pages`
     - Feed nhóm: `https://www.facebook.com/groups/{group_id}?sorting_setting=CHRONOLOGICAL`
     - Bài viết & comment: `https://www.facebook.com/groups/{group_id}/posts/{post_id}`
   - **Write (Đăng bài / Reply comment)**: dùng `scroll_human`, `fill`, `set_input_files`, `click` kèm **jitter ngẫu nhiên** (mặc định 45–180s giữa các bài đăng nhóm, 15–45s giữa các reply comment).
4. **Rate-Limit mặc định theo tài khoản (có thể cấu hình nhưng có trần cứng)**:
   - Crawl feed/comment: tối đa 30 trang/giờ/nick.
   - Đăng bài lên Group: tối đa 3 bài/giờ, 15 bài/ngày/nick.
   - Reply comment: tối đa 15 comment/giờ, 80 comment/ngày/nick.
5. **Auto-Pause khi phát hiện Checkpoint / Challenge**:
   - Nếu URL chuyển hướng sang `/checkpoint`, `/two_step_verification`, `/login`, hoặc GraphQL trả lỗi `1349040` / session expired -> dừng toàn bộ queue của nick đó ngay lập tức, chuyển trạng thái `NEEDS_RELOGIN` / `CHECKPOINT`, ghi `logger.LogAudit` (`ErrorClassification: SecurityPolicy`) và hiển thị nút **Mở trình duyệt từ xa (noVNC)** trên Next.js để người vận hành xử lý thủ công.

### 3.2. Các Tool mới trên `services/camoufox-worker`
Bổ sung vào `MCPDispatcher` (`services/camoufox-worker/mcp_server.py` + `fb_social_actions.py`):
- `fb_list_groups(limit)` -> trả về `[{ groupId, name, url, memberCount, privacy, canPost, coverUrl }]`.
- `fb_list_pages(limit)` -> trả về `[{ pageId, name, url, category, followersCount, role, avatarUrl }]`.
- `fb_crawl_posts(targetType, targetId, limit, scrollRounds)` -> trả về `[{ postId, targetId, authorId, authorName, content, mediaUrls, postUrl, reactionsCount, commentsCount, createdAt }]`.
- `fb_crawl_comments(postUrl, postId, limit)` -> trả về `[{ commentId, parentCommentId, authorId, authorName, authorAvatar, content, createdAt, canReply }]`.
- `fb_publish_group_post(groupId, text, imagePaths)` -> trả về `{ ok, postUrl, postId, checkpointDetected }`.
- `fb_reply_comment(postUrl, commentId, text)` -> trả về `{ ok, replyCommentId, checkpointDetected }`.

### 3.3. Schema Database (`omni-core` PostgreSQL — Clean DDD)
Tất cả bảng bắt buộc có `tenant_id`, index theo `(tenant_id, ...)` và ràng buộc unique chống trùng lặp:
1. `fb_social_targets` — Lưu danh sách Group & Page đã sync theo từng nick (`tenant_id`, `account_id`, `target_type` `group|page`, `external_id`, `name`, `url`, `member_count`, `privacy`, `can_post`, `last_crawled_at`, `UNIQUE(tenant_id, account_id, target_type, external_id)`).
2. `fb_social_posts` — Bài viết đã crawl (`tenant_id`, `account_id`, `target_id`, `external_post_id`, `author_external_id`, `author_name`, `content`, `media_urls JSONB`, `post_url`, `reactions_count`, `comments_count`, `posted_at`, `UNIQUE(tenant_id, external_post_id)`).
3. `fb_social_comments` — Bình luận đã crawl + trạng thái xử lý (`tenant_id`, `post_id`, `external_comment_id`, `parent_comment_id`, `author_external_id`, `author_name`, `content`, `replied_at`, `replied_by_user_id`, `lead_contact_id`, `commented_at`, `UNIQUE(tenant_id, external_comment_id)`).
4. `fb_social_publish_jobs` — Hàng đợi đăng bài nhóm & reply comment (`tenant_id`, `account_id`, `job_type` `group_post|comment_reply`, `target_id`, `payload JSONB`, `scheduled_at`, `status` `queued|running|done|failed|paused_checkpoint`, `result_url`, `error_message`, `attempts`, `created_by`).

### 3.4. HTTP APIs (`omni-core` — Typed DTOs, JWT Tenant Isolation, `LogAudit`)
- `POST /api/v1/facebook-social/accounts/{id}/targets/sync` — Quét & đồng bộ Group/Page của nick.
- `GET  /api/v1/facebook-social/targets` — Liệt kê Group/Page (filter `account_id`, `type=group|page`, `search`, `PageResult`).
- `POST /api/v1/facebook-social/targets/{targetId}/crawl` — Quét bài viết mới + comment cho 1 Group/Page.
- `GET  /api/v1/facebook-social/posts` — Danh sách bài viết đã crawl (filter `target_id`, `has_unreplied_comments`, `search`, `PageResult`).
- `GET  /api/v1/facebook-social/posts/{postId}/comments` — Danh sách bình luận của bài viết (`PageResult`).
- `POST /api/v1/facebook-social/comments/{commentId}/reply` — Trả lời bình luận công khai (hỗ trợ cả Page Official qua Graph API và Group/Profile qua Camoufox queue; tùy chọn `also_send_dm: true` nhắn tin riêng qua Messenger).
- `POST /api/v1/facebook-social/comments/{commentId}/convert-lead` — Lưu người bình luận vào CRM Contact / Lead Pool 1-click.
- `POST /api/v1/facebook-social/publish-jobs` — Tạo job đăng bài lên 1 hoặc nhiều Group (tự động tính `scheduled_at` giãn cách an toàn).
- `GET  /api/v1/facebook-social/publish-jobs` — Theo dõi hàng đợi đăng bài & tiến trình (`PageResult`).
- `GET  /api/v1/facebook-social/accounts/{id}/safety` — Xem hạn mức đã dùng/giờ/ngày, trạng thái Sticky Proxy và cảnh báo checkpoint.

---

## 4. Thiết kế Giao diện Next.js (`omni-web-next`) — Ưu tiên Dễ Xài, Trực Quan

### 4.1. Nguyên tắc UX bắt buộc
- **Không phơi thuật ngữ kỹ thuật** (không hiện "GraphQL", "Camoufox", "MCP", "jitter" với người dùng cuối — thay bằng *"Đồng bộ tự động"*, *"Giãn cách an toàn 1–3 phút"*, *"Trình duyệt bảo vệ tài khoản"*).
- **1-Click Action + Phản hồi rõ ràng**: mọi nút đồng bộ / đăng bài / trả lời đều có trạng thái loading, đếm số lượng thực tế từ backend (không bịa số) và thông báo lỗi dễ hiểu kèm nút thử lại.
- **Tách luồng rõ ràng, tái sử dụng layout quen thuộc** (giống `/chat` và `/friends` hiện tại để nhân viên sale không phải học lại).

### 4.2. Màn hình 1: Kênh Facebook Cá nhân & Fanpage (`/channels` + `/chat`)
- Trên mỗi thẻ tài khoản **Facebook Cá nhân**, bổ sung thanh hành động nhanh gọn:
  - **Đồng bộ tin nhắn** (chọn nhanh: *20 hội thoại gần nhất* hoặc *Tùy chọn*) -> gọi `POST .../sync-history`, hiển thị toast thực tế: *"Đã đồng bộ 18 hội thoại, 245 tin nhắn"*.
  - **Đồng bộ bạn bè** -> gọi `POST .../friends/sync`.
  - **Đồng bộ nhóm chat** -> gọi `POST .../groups/sync`.
  - Badge trạng thái rõ ràng: `Đang kết nối` (xanh), `Cần xác minh` (vàng + nút **Mở trình duyệt xác minh** noVNC), `Mất kết nối` (đỏ + nút **Kết nối lại**).
- Trên mỗi thẻ **Fanpage**, bổ sung nút **Đồng bộ tin nhắn Page** & **Đồng bộ bài viết/bình luận**.

### 4.3. Màn hình 2: Facebook Social Hub (`/marketing/facebook-social`)
Bố cục **4 tab rõ ràng**, có bộ lọc chọn nhanh **Nick Facebook** ở thanh trên cùng:

1. **Tab 1 — Nhóm & Trang (Groups & Pages)**
   - Danh sách dạng bảng/card sạch: Tên nhóm/trang, loại (`Nhóm` / `Fanpage`), số thành viên, quyền đăng (`Được đăng ngay` / `Cần duyệt`), lần quét gần nhất.
   - Nút **Cập nhật danh sách nhóm & trang** ở góc phải; từng dòng có 2 nút rõ ràng: **Quét bài mới** và **Đăng bài**.
2. **Tab 2 — Hộp thư Bình luận (Comment Inbox — 2 cột giống `/chat`)**
   - **Cột trái**: Danh sách bài viết (lọc: *Chưa trả lời*, *Tất cả*, theo Nhóm/Page), hiện trích đoạn bài viết + badge số bình luận chưa trả lời.
   - **Cột phải**: Nội dung bài viết rút gọn + luồng bình luận bên dưới. Mỗi bình luận có 3 nút 1-click:
     - **Trả lời** (mở ô nhập ngay dưới comment + checkbox *"Gửi kèm tin nhắn riêng (Inbox)"* + nút **AI gợi ý câu trả lời** dùng GoSO Copilot).
     - **Lưu khách (Lead)** (lưu vào CRM Contact kèm nguồn là bài viết/nhóm).
     - **Mở trên Facebook** (xem ngữ cảnh gốc).
3. **Tab 3 — Đăng bài Nhóm (Group Publisher)**
   - Khung soạn đơn giản bên trái: nội dung bài viết + kéo thả ảnh + nút **AI viết nội dung**.
   - Chọn nhiều nhóm bên phải (có ô tìm kiếm & chọn theo bộ lọc).
   - Khối **Lịch & An toàn mặc định bật sẵn**: tự động chia giãn cách 2–5 phút giữa các nhóm, hiện thời gian dự kiến hoàn tất và cảnh báo nếu vượt hạn mức ngày của nick.
   - Bảng **Lịch sử & Hàng đợi đăng bài** bên dưới: trạng thái (`Đang chờ` / `Đang đăng` / `Đã đăng` + link bài thật / `Tạm dừng do xác minh`), có nút *Hủy* hoặc *Thử lại*.
4. **Tab 4 — An toàn tài khoản (Account Safety)**
   - Hiển thị mỗi nick 1 card trực quan: thanh tiến độ hạn mức giờ/ngày (*Đăng nhóm: 2/15 hôm nay*, *Trả lời comment: 12/80 hôm nay*), trạng thái **Proxy cố định**, và nút **Mở trình duyệt xác minh (noVNC)** ngay khi có checkpoint.

---

## 5. Ma trận Issue liên kết

| Repo | Issue | Nội dung |
|---|---|---|
| `hongta0506/omni-core` | `#2323` | Sửa lỗi signature `fbchat-muqit==1.2.2` (`send_message`, `send_files_from_url`, `react`, `unsend`, `on_message` id/attachments/reply) |
| `hongta0506/omni-core` | `#2324` | Facebook Personal History Sync (`fetch_thread_list` + `fetch_thread_messages`) & Disconnect Catch-up |
| `hongta0506/omni-core` | `#2325` | Facebook Personal Friends (`fetch_all_users`) & Chat Groups Sync APIs |
| `hongta0506/omni-core` | `#2327` | Facebook Page Official: History Sync (`/{page-id}/conversations`) + Page Posts & Comments Reply qua Meta Graph API |
| `hongta0506/omni-core` | `#2328` | Camoufox Facebook Social Worker (`fb_list_groups`, `fb_list_pages`, `fb_crawl_posts`, `fb_crawl_comments`, `fb_publish_group_post`, `fb_reply_comment` với GraphQL capture & checkpoint guard) |
| `hongta0506/omni-core` | `#2329` | `omni-core` Facebook Social Domain/App/Infra/HTTP (targets, posts, comments, publish queue, rate-limit safety, lead conversion) |
| `hong.taxuan/omni-web-next` | `#841` | Sửa lỗi filter `/friends` (`useMountLoad` -> `useReloadOnChange`) & guard `/groups` cho Facebook Personal |
| `hong.taxuan/omni-web-next` | `#842` | UI Next.js: Nút 1-click đồng bộ lịch sử tin nhắn / bạn bè / nhóm chat cho Facebook Personal & Fanpage |
| `hong.taxuan/omni-web-next` | `#843` | UI Next.js: Facebook Social Hub (Nhóm & Trang, Hộp thư Bình luận 2 cột + AI gợi ý + Lưu Lead, Đăng bài nhóm an toàn, An toàn tài khoản) |
