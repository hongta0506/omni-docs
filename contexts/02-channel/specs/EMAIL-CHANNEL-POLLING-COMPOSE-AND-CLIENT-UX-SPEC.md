# Email Channel IMAP Poller, NSQ Queue Pipeline, Compose & Email Client UX Specification

> **Document Code:** `SPEC-CH-EMAIL-002`
> **Status:** Approved Blueprint (SSOT)
> **Scope:** `omni-core` (BC 2 `channel/email`, NSQ `email.inbound.events` & `email.outbound.messages`), `omni-web-next` (`/channels/email` & `/chat?channel=email`)
> **Related Specs:** [`STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](../../../architecture/STANDARD-GITHUB-ISSUE-SPECIFICATION.md), [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)
> **Last Updated:** 2026-12-13

---

## 1. Bối cảnh & Chẩn đoán lỗ hổng hiện tại (2026-12-13)

Hiện tại hạ tầng Email Channel của `omni-core` và `omni-web-next` đã hoàn thiện lớp cấu hình tài khoản & outbound reply, nhưng còn **4 khoảng trống cốt lõi** khiến người dùng cấu hình IMAP/SMTP xong vẫn không thấy mail về và chưa có trải nghiệm Email Client:

1. **Chưa có IMAP Poller Scheduler & nút Sync Now:**
   - `internal/channel/infrastructure/email/imap_poller.go` đã có hàm `FetchNewMessages`, và `cmd/server/wire_channel.go` đã bật `emailInboundConsumer` nghe topic NSQ `email.inbound.events`.
   - Tuy nhiên **chưa có bất kỳ Poller/Scheduler nào gọi `FetchNewMessages` hay publish vào `email.inbound.events`**, và `accounts_handler.go` chưa có endpoint `POST /api/v1/channel/email/accounts/{id}/sync`.
2. **Đính kèm inbound chưa được lưu:**
   - `wire_channel.go` đang truyền `uploadAttachFn = nil` vào `emailapp.NewInboundConsumer(...)`, nên tệp đính kèm trong email gửi đến bị bỏ qua.
3. **Outbound mới hỗ trợ Reply, chưa có Compose Email mới & đính kèm file:**
   - Gửi reply từ `/chat` đã đi qua NSQ `email.outbound.messages` → `OutboundDispatcher` (`SendSMTP` + 5x retry + `email.outbound.dlq`), nhưng chưa có endpoint soạn email mới (`POST /api/v1/channel/email/messages/compose`) gửi tới `To/CC/BCC` bất kỳ kèm file đính kèm (lưu cục bộ trên server media, không cần S3/R2).
4. **Chưa có giao diện kiểu Email Application (Gmail / Outlook):**
   - `/channels/email` hiện chỉ là trang CRUD cấu hình tài khoản IMAP/SMTP; `/chat` mới chỉ có thẻ bubble `EmailMessageCard` và 3 ô nhập Subject/CC/BCC. Chưa có bố cục 3 cột Email Client (Folder/Account sidebar · Mail List có Subject/Preview/Attachment · Email Thread Viewer đọc HTML rộng rãi + Reply/Reply All/Forward · Compose Modal).

---

## 2. Kiến trúc Luồng Dữ Liệu End-to-End (100% NSQ Queue)

```mermaid
flowchart LR
  IMAP["IMAP Mailboxes\n(Gmail / Outlook / Custom)"] -->|"Poll 60s + Redis Lock\nhoặc POST .../sync"| Poller["IMAPPollerScheduler\n(omni-core BC 2)"]
  Poller -->|"Publish QueueEnvelope\n(last_uid cursor)"| NSQIn["NSQ: email.inbound.events\n(DLQ: email.inbound.dlq)"]
  NSQIn --> Consumer["InboundConsumer\n+ Local Media Uploader\n+ RFC 5322 Threading"]
  Consumer -->|"ForwardInboundMessage\n(channel='email')"| ChatCore["Conversations & Messages DB\n+ Socket.IO Realtime"]
  ChatCore --> UI["Next.js CRM\n(/channels/email Email App\n& /chat?channel=email)"]
  UI -->|"Reply hoặc Compose\n(Multipart local upload)"| CoreOut["EmailOutboundReplySender\n& ComposeHandler"]
  CoreOut -->|"Publish QueueEnvelope"| NSQOut["NSQ: email.outbound.messages\n(DLQ: email.outbound.dlq)"]
  NSQOut --> Dispatcher["OutboundDispatcher\n(SendSMTP + Attachments\n5x Retry / Permanent DLQ)"]
  Dispatcher --> SMTP["SMTP Server"]
```

---

## 3. Đặc tả Kỹ thuật Backend (`omni-core` — BC 2 `channel/email`)

### 3.1. IMAP Poller Scheduler, Manual Sync & Inbound Attachment Upload
1. **`IMAPPollerScheduler` (`internal/channel/application/email/poller_scheduler.go`)**:
   - Chạy nền trong `cmd/server/wire_channel.go` với chu kỳ mặc định `60s` (`EMAIL_IMAP_POLL_INTERVAL_SECONDS`, tối thiểu `15s`).
   - Quét tất cả `channel_accounts` có `channel_type = 'email'` và `status = 'active'` (phân trang batch, không load toàn bộ không giới hạn).
   - **Per-Account Redis Lock** (`email:imap:poll:{accountId}`, TTL `55s`): chống 2 replica poll trùng cùng 1 hộp thư.
   - Đọc `last_uid` từ `config/metadata` của tài khoản, gọi `emailinfra.FetchNewMessages(ctx, tenantID, accountID, cfg, lastUID, maxFetch=50)`.
   - Với mỗi `InboundEmailEvent` mới: publish `pkgnsq.QueueEnvelope` lên topic `email.inbound.events` (`TaskType: "email_inbound"`).
   - Sau khi publish thành công: cập nhật bền vững `last_uid`, `last_synced_at`, `last_sync_error = ""` vào `channel_accounts`. Nếu lỗi đăng nhập/auth IMAP (`SecurityPolicy`) → ghi `last_sync_error`, log `pkg/logger.LogAudit`, áp exponential backoff cho account đó thay vì spam đăng nhập.
2. **Manual Sync Endpoint**:
   - `POST /api/v1/channel/email/accounts/{id}/sync` (JWT tenant isolation + account ownership check).
   - Trigger poll ngay lập tức (hoặc đẩy job vào NSQ) cho 1 tài khoản email, trả về `{ accountId, fetchedCount, lastUid, syncedAt }`.
3. **Wire Inbound Attachment Uploader (Local Server Media, không cần S3/R2)**:
   - Trong `cmd/server/wire_channel.go`, truyền `AttachmentUploaderFn` thật vào `emailapp.NewInboundConsumer(...)` lưu tệp đính kèm (giới hạn `<= 25MB`/file) vào thư mục media cục bộ của server và trả URL `/api/v1/media/files/...`.

### 3.2. Compose New Email (Outbound NSQ + Attachments) & Paginated Email Threads API
1. **`POST /api/v1/channel/email/messages/compose`**:
   - Request DTO: `{ accountId, to: string[], cc?: string[], bcc?: string[], subject: string, htmlBody?: string, textBody?: string, attachments?: [{ filename, mimeType, pathOrUrl }] }`.
   - Validate JWT tenant, xác nhận `accountId` thuộc tenant, validate định dạng địa chỉ email (`net/mail.ParseAddress`) và MIME/size file đính kèm (`<= 25MB` tổng).
   - Tạo bản ghi `conversation` (`channel = 'email'`, `external_thread_id` theo `Message-ID` sinh mới, `metadata` chứa `subject`, `to`, `cc`, `email_folder = 'sent'`) và `message` (`direction = 'outbound'`, `status = 'queued'`) trong DB để hiển thị ngay trong hộp thư Đã gửi & `/chat`.
   - Publish `OutboundEmailPayload` (bổ sung trường `Attachments`) lên NSQ `email.outbound.messages` để `OutboundDispatcher` gửi qua `SendSMTP` (nâng cấp `smtp_sender.go` hỗ trợ MIME `multipart/mixed` cho file đính kèm từ đĩa local server).
2. **`GET /api/v1/channel/email/threads?account_id=&folder=inbox|sent|all&unread_only=&search=&page=&page_size=`**:
   - Embed `pkg/pagination.PaginationParam`, normalize qua `Normalize()`, trả chuẩn `pkg/pagination.PageResult[EmailThreadProjection]`:
     `{ items, total, page, limit, totalPages, hasNext }`.
   - Mỗi `EmailThreadProjection` chứa: `conversationId`, `accountId`, `subject`, `fromName`, `fromEmail`, `toEmails`, `snippet`, `hasAttachments`, `unreadCount`, `messageCount`, `folder`, `lastMessageAt`, `contactId`.
   - Đảm bảo **cả `/chat?channel=email` và Email Client UI dùng chung 1 nguồn dữ liệu** (`conversations` + `messages` với `channel = 'email'`).

---

## 4. Đặc tả Giao diện Email Client (`omni-web-next`)

### 4.1. Nguyên tắc UX (Không phá ngân sách sidebar, dễ xài như Gmail/Outlook)
- **Giữ nguyên route `/channels/email`** (nâng cấp thành **Email Workspace** có 2 tab rõ ràng: **Hộp thư (Inbox App)** mặc định khi đã có tài khoản, và **Cài đặt tài khoản (Accounts)** để quản lý IMAP/SMTP + nút **Đồng bộ ngay**).
- Đồng thời khi người dùng mở `/chat` và bấm filter chip **`Email`**, hội thoại email vẫn đồng bộ 100% và hiển thị bằng `EmailMessageCard` + có nút mở rộng sang khung đọc Email rộng rãi.

### 4.2. Bố cục 3 cột chuẩn Email Application (Stonekitlabs Light Tokens)
1. **Cột 1 — Thanh điều hướng Hộp thư (`220px`):**
   - Nút chính nổi bật **Soạn thư mới (Compose)**.
   - Bộ chọn **Tài khoản Email** (Tất cả hoặc từng hộp thư IMAP đã kết nối) + nút **Đồng bộ ngay (Sync Now)** kèm thời gian đồng bộ gần nhất.
   - Danh mục thư mục: **Hộp thư đến (Inbox)**, **Đã gửi (Sent)**, **Chưa đọc (Unread)**, **Tất cả (All)** kèm badge đếm số thực từ API.
2. **Cột 2 — Danh sách Email (`Mail List`, `360px`):**
   - Thanh tìm kiếm theo tiêu đề / người gửi / nội dung.
   - Mỗi dòng hiển thị gọn gàng: Tên/Email người gửi, **Tiêu đề (Subject)** đậm nếu chưa đọc, trích đoạn nội dung 1 dòng, icon kẹp giấy nếu có đính kèm, thời gian, phân trang server-side (`page` / `page_size`).
3. **Cột 3 — Khung đọc & trả lời Email (`Email Thread Reader`):**
   - Tiêu đề thư lớn + nút mở nhanh **Hồ sơ khách hàng CRM** (nếu đã gắn `contactId`) hoặc **Lưu thành khách hàng**.
   - Chuỗi email dạng accordion Gmail: các email cũ thu gọn, email mới nhất mở sẵn; hiển thị đầy đủ `From / To / CC / Date`, nội dung HTML an toàn (sanitize chống XSS), chip tải file đính kèm.
   - Thanh hành động nhanh: **Trả lời (Reply)**, **Trả lời tất cả (Reply All)**, **Chuyển tiếp (Forward)** — mở khung soạn inline có To/CC/BCC + đính kèm file.
4. **Modal / Drawer Soạn thư mới (`Compose Email`):**
   - Chọn tài khoản gửi (`From`), nhập `To`, `CC`, `BCC`, `Subject`, trình soạn nội dung, upload file đính kèm trực tiếp lên server, trạng thái gửi qua hàng đợi NSQ (`Đang gửi` → `Đã gửi` / `Lỗi gửi kèm nút Thử lại`).

---

## 5. Ma trận Issue chuẩn SDLC (`SPEC-ARCH-ISSUE-001`)

| Repo | Issue | Phạm vi | Trạng thái |
|---|---|---|---|
| `hongta0506/omni-core` | [`#2459`](https://github.com/hongta0506/omni-core/issues/2459) | `IMAPPollerScheduler` (NSQ `email.inbound.events`), `POST /api/v1/channel/email/accounts/{id}/sync`, & wire `AttachmentUploaderFn` (local server media) | Todo (Project #11) |
| `hongta0506/omni-core` | [`#2460`](https://github.com/hongta0506/omni-core/issues/2460) | `POST /api/v1/channel/email/messages/compose` (NSQ `email.outbound.messages` + MIME attachments) & `GET /api/v1/channel/email/threads?page=&page_size=` (`PageResult[T]`) | Todo (Project #11) |
| `hong.taxuan/omni-web-next` | [`#863`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/863) | Xây dựng giao diện **Email Client 3 cột** (Hộp thư, Mail List, Thread Reader, Compose có đính kèm, Sync Now) trên `/channels/email` & đồng bộ filter `Email` trên `/chat` | Todo (GitLab Board) |
