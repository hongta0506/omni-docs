# Kiến Trúc Refactor: Social Lead Pool, Định Danh Khách Hàng (B2C / B2B), Lịch Sử Mua Hàng Tại Khung Chat & Kênh Email

> [!NOTE]
> Tài liệu này tổng hợp phân tích thực trạng trên `omni-core` & `omni-web-next` và đề xuất kiến trúc mục tiêu để thống nhất trước khi tách issue & refactor.

---

## 1. Bức Tranh Hiện Tại & Vấn Đề Cốt Lõi

Hiện tại hệ thống đã có sẵn các mảnh ghép nền tảng (`contacts`, `accounts` cho B2B, `lead_pool_entries`, `orders`, `crm-context-drawer.tsx`, và `go-imap` cho email ngân hàng), nhưng **đang bị đứt gãy ở lớp định danh (Identity Resolution)**:

1. **Tin nhắn Social chưa map về Khách hàng:** Các hội thoại từ Facebook Personal, Instagram, LINE, Zalo, Telegram... tạo `conversations` với `contact_id = NULL` hoặc tạo contact rời rạc theo từng kênh → cùng 1 người nhắn Zalo và Facebook bị coi là 2 người khác nhau, không thấy lịch sử mua hàng.
2. **Đánh đồng Chat Inbox với Khách hàng:** Trong thực tế vận hành, **khung Chat là Bể Lead (Raw Conversations / Lead Pool)** — có tin rác, hỏi dạo, nhóm chat, khách cũ, người mua hộ của doanh nghiệp. Không nên auto-tạo bản ghi Khách hàng (Customer) bừa bãi cho mọi người nhắn tin.
3. **Chưa tách bạch mô hình Cá nhân (B2C) vs Doanh nghiệp (B2B):**
   - **Cá nhân (B2C):** 1 người = 1 khách hàng, sở hữu nhiều kênh chat + SĐT + Email.
   - **Doanh nghiệp (B2B):** 1 Công ty (`Account`) có nhiều người liên hệ (`Contact`: Giám đốc, Mua hàng, Kế toán...), mỗi người có SĐT + Email + nhiều kênh chat riêng; ngoài ra còn có **nhóm chat dự án / kênh chung của công ty** (nhóm Zalo/Telegram/FB có nhiều nhân sự 2 bên).
4. **Khung Chat chưa cho Sales thấy ngay "Đây là ai & đã mua gì":** Drawer phải (`crm-context-drawer.tsx`) đã có tab đơn hàng (`getContactPurchases`), nhưng chỉ hiện khi `conversation.contact_id` đã gắn sẵn — thiếu luồng định danh nhanh (link/promote) và thiếu ngữ cảnh B2B (đơn của toàn công ty).
5. **Thiếu kênh Email (`email`) trong Omnichannel:** Hiện mới có IMAP poller riêng cho email biến động số dư ngân hàng (`internal/storefront/application/reconciliation`), chưa có kênh Email 2 chiều (IMAP/SMTP/OAuth) vào chung `conversations` + `AI Auto-Reply` + `Contact Identity`.

---

## 2. Kiến Trúc Mục Tiêu (4 Trụ Cột)

```mermaid
flowchart LR
    subgraph Channels["Kênh giao tiếp (Omnichannel)"]
        Zalo["Zalo / Zalo OA"]
        Meta["FB / IG / Page"]
        Line["LINE / LINE OA"]
        TeleWA["Telegram / WhatsApp"]
        Email["Email (IMAP/SMTP)"]
        Web["Webchat"]
    end

    subgraph LeadPool["Lớp 1: Bể Lead & Hội thoại"]
        Conv["conversations\n(inbox_stage: lead | qualified | customer | spam)"]
        Msg["messages\n(text, media, email RFC5322)"]
    end

    subgraph Identity["Lớp 2: Identity Resolution Graph"]
        IDMap["contact_identities\n(tenant, channel_type, external_id)\n+ phone_e164 / email_normalized"]
    end

    subgraph CRM["Lớp 3: Khách hàng (B2C & B2B)"]
        Contact["contacts\n(customer_type: individual | b2b_contact\nlifecycle: lead | customer)"]
        Account["accounts (Doanh nghiệp B2B)\n(MST, công nợ, ngành nghề, tổng LTV)"]
        Rel["account_contacts\n(account_id, contact_id, role, is_primary)"]
    end

    subgraph Commerce["Lớp 4: Thương mại & Lịch sử"]
        Orders["orders / quotes / contracts"]
    end

    Channels --> Conv
    Conv --> Msg
    Conv -. "Auto-resolve / 1-click Link" .-> IDMap
    IDMap --> Contact
    Contact --> Rel --> Account
    Contact --> Orders
    Account --> Orders
```

---

## 3. Thiết Kế Chi Tiết Từng Phần

### 3.1. Mô Hình Khách Hàng 2 Loại (B2C Cá Nhân & B2B Doanh Nghiệp) + Identity Graph

#### A. Bảng mới `contact_identities` (Trái tim của Omnichannel Mapping)
Thay vì lưu rời rạc `zalo_uid`, `fb_uid` trên bảng `contacts`, mọi định danh kênh nằm tập trung ở `contact_identities`:

| Cột | Kiểu | Mô tả |
|---|---|---|
| `id` | `UUID PK` | |
| `tenant_id` | `UUID NOT NULL` | Cô lập tenant |
| `contact_id` | `UUID NOT NULL FK → contacts` | Người sở hữu định danh này |
| `identity_type` | `TEXT NOT NULL` | `phone`, `email`, `zalo_personal`, `zalo_oa`, `facebook_personal`, `facebook_page`, `instagram_personal`, `line_personal`, `line_oa`, `telegram`, `whatsapp`, `webchat` |
| `identity_value` | `TEXT NOT NULL` | Giá trị chuẩn hóa (SĐT dạng E.164 `+84...`, email lowercase, hoặc external user/thread ID) |
| `display_name` | `TEXT` | Tên hiển thị trên kênh đó (nick FB, tên Zalo...) |
| `avatar_url` | `TEXT` | Avatar trên kênh |
| `verified` | `BOOLEAN` | `true` nếu xác thực qua đơn hàng / nhân viên xác nhận / OTP |
| `source` | `TEXT` | `manual_link`, `order_checkout`, `auto_phone_match`, `auto_email_match`, `ai_extracted` |

> **Unique index:** `(tenant_id, identity_type, identity_value)` → bảo đảm 1 nick Facebook / 1 SĐT / 1 Email chỉ trỏ về đúng 1 `contact_id` trong cùng tenant (có luồng Merge nếu phát hiện trùng).

#### B. Phân biệt Cá nhân (B2C) và Doanh nghiệp (B2B)
- **`contacts`** (Người thật):
  - `customer_type`: `individual` (khách lẻ B2C) | `b2b_contact` (người liên hệ thuộc doanh nghiệp)
  - `lifecycle_stage`: `lead` (đang ở bể lead, chưa mua / chưa chốt) → `customer` (đã phát sinh đơn / được promote)
  - Giữ `primary_phone`, `primary_email` làm shortcut hiển thị, đồng bộ 2 chiều với `contact_identities`.
- **`accounts`** (Doanh nghiệp B2B — tái sử dụng aggregate `internal/customer/domain/account` đã có):
  - Thông tin pháp nhân: Tên công ty, MST (`tax_code`), ngành nghề, quy mô, địa chỉ xuất hóa đơn, SĐT hotline, Email công ty (`billing_email`), Website.
- **`account_contacts`** (Quan hệ N-N giữa Doanh nghiệp & Người liên hệ):
  - `account_id`, `contact_id`, `role` (`decision_maker` | `purchasing` | `accounting` | `operations` | `general`), `department`, `is_primary`, `is_active`.
  - Hỗ trợ trường hợp 1 người làm mua hàng cho nhiều công ty hoặc 1 công ty có 5 người liên hệ ở 5 kênh chat khác nhau.
- **Nhóm chat B2B (Group Conversations):**
  - Thêm `account_id UUID NULL` trên bảng `conversations`!
  - Khi công ty tạo nhóm Zalo / Telegram / Messenger "Dự án ABC - Công ty XYZ", nhân viên gắn nhóm đó trực tiếp vào `account_id` (Công ty XYZ) → mọi tin nhắn trong nhóm đều hiện trong timeline của Doanh nghiệp và mở khung chat nhóm sẽ thấy ngay hồ sơ & đơn hàng của Công ty XYZ.

---

### 3.2. Chat Inbox = Bể Lead (Luồng Định Danh 3 Tầng)

Không tự động đẻ rác bảng `contacts` cho mọi tin nhắn social. Thay vào đó, hội thoại đi qua 3 trạng thái rõ ràng:

1. **Tầng 1 — Bể Lead (Mặc định khi có tin nhắn mới từ người lạ):**
   - `conversation.contact_id = NULL`, `conversation.lead_status = 'unidentified'`.
   - Hệ thống chạy **Auto-Resolution ngầm**:
     - Khớp chính xác `(tenant_id, channel_type, sender_id)` trong `contact_identities` → tự gắn `contact_id` (và `account_id` nếu là B2B) ngay lập tức!
     - Nếu là kênh **Email**: khớp `from_email` (và domain email công ty như `@vinamilk.com.vn` để gợi ý B2B `Account`).
     - Nếu khách gửi SĐT / Email trong nội dung chat (AI/Regex bắt được): tạo **gợi ý liên kết** (*"Phát hiện SĐT 0909xxx trùng với khách Nguyễn Văn A — Gắn ngay?"*), không tự ghi đè nếu chưa chắc chắn (tránh gộp nhầm).
2. **Tầng 2 — Định danh / Gắn kết (1-Click ngay trong khung Chat):**
   - **Gắn vào Khách hàng có sẵn:** Tìm theo SĐT / Email / Tên / Tên Công ty → bấm Gắn → tự thêm dòng vào `contact_identities` + cập nhật `conversation.contact_id`. Từ đó trở đi mọi tin nhắn từ nick social này luôn nhận diện đúng khách.
   - **Tạo mới Khách hàng (Promote từ Lead):** Chọn nhanh tab **Cá nhân (B2C)** hoặc **Doanh nghiệp (B2B)** (nhập/chọn Công ty + Vai trò + SĐT + Email) → tự gắn `contact_identities` và chuyển trạng thái.
3. **Tầng 3 — Tự động nâng cấp thành Customer khi có Đơn hàng:**
   - Khi tạo đơn / đồng bộ đơn hàng (Storefront, POS, Sàn, Báo giá) có SĐT hoặc Email khớp `contact_identities` → tự nâng `lifecycle_stage = 'customer'` và đồng bộ ngược vào khung chat.

---

### 3.3. Nâng Cấp Khung Chat: Nhận Diện Khách Hàng & Lịch Sử Mua Hàng Tại Chỗ

Ngay trên màn hình `/chat/[convId]` (không phải bấm nhảy trang):

1. **Header Badge (trên thanh tiêu đề hội thoại):**
   - `Lead mới` (xám/vàng) + nút nhanh **Định danh / Gắn khách**
   - `Khách cá nhân • 5 đơn • 12.5tr` (xanh lá)
   - `Doanh nghiệp: Công ty ABC (Mua hàng) • 18 đơn • 240tr` (xanh dương)
2. **Right Panel (`crm-context-drawer.tsx` — mở mặc định hoặc 1-click):**
   - **Khối 1 — Thẻ Khách hàng & Kênh liên kết:**
     - Hiển thị rõ loại (`Cá nhân` / `Doanh nghiệp` + tên công ty + vai trò), SĐT, Email, và **các icon kênh khác đã liên kết** (Zalo, FB, Email, LINE...) — bấm vào icon kênh có thể nhảy sang hội thoại kênh khác của cùng khách đó!
     - Nếu đang là `Lead mới`: hiện ngay hộp gợi ý trùng khớp (theo SĐT/Email/Tên gần giống) + 2 nút **Gắn khách có sẵn** / **Lưu thành Khách hàng**.
   - **Khối 2 — Lịch sử mua hàng (Purchase History Card):**
     - KPI nhanh: `Tổng đơn`, `Tổng chi tiêu (LTV)`, `Đơn gần nhất`, `Công nợ / COD chờ thu`.
     - Danh sách 5 đơn gần nhất (Mã đơn, ngày, giá trị, trạng thái giao/thanh toán, danh sách SP chính) + nút xem toàn bộ.
     - **Riêng B2B:** có nút chuyển nhanh `[Đơn của người này | Toàn bộ Công ty ABC]` để Sales nắm bối cảnh tổng thể của doanh nghiệp.

---

### 3.4. Kênh Email Omnichannel (`email` — IMAP + SMTP)

Tận dụng hạ tầng `go-imap` + mã hóa AES-GCM đã có sẵn trong `omni-core` và cắm thẳng vào **Unified Adapter Pattern + NSQ Queue** vừa hoàn thiện ở `#2408`:

1. **Kết nối Hộp thư (`/channels/email`):**
   - Hỗ trợ **IMAP + SMTP** (Gmail App Password, Google Workspace, Outlook/Microsoft 365, Zoho Mail, Mail Server riêng) — bước sau mở rộng thêm OAuth2 (Gmail/Graph API).
   - Mỗi hộp thư là 1 bản ghi `channel_accounts` với `channel_type = 'email'`, `external_id = 'support@company.com'`, credentials mã hóa AES-GCM.
2. **Inbound (IMAP IDLE / Poller → NSQ `email.inbound.events` → `InboundEventForwarder`):**
   - **Threading chuẩn RFC 5322:** gom thread theo `In-Reply-To` / `References` / normalized `Subject` thành 1 `conversation` (`channel_type = 'email'`, `external_conversation_id = rootMessageID`).
   - **Auto Identity Resolution:** tự động tra `From` email trong `contact_identities` (`identity_type = 'email'`) → nhận diện ngay khách hàng B2C/B2B; nếu chưa có nhưng domain email khớp `accounts.website` / domain công ty → gợi ý gắn vào Doanh nghiệp đó.
   - Lưu file đính kèm (PDF báo giá, hóa đơn, ảnh) lên MinIO/OBS giống các kênh chat khác.
   - Bật **AI Auto-Reply** được ngay qua hook `InboundEventForwarder` (có bộ lọc bỏ qua `Auto-Submitted`, `List-Unsubscribe`, `noreply@`, mailer-daemon để AI không tự reply email quảng cáo/hệ thống!).
3. **Outbound (SMTP Adapter qua NSQ Queue):**
   - Đăng ký `EmailOutboundReplySender` vào `CompositeOutboundReplySender` (chạy qua `autoreply.outbound.messages` cho AI và `email.outbound.messages` cho nhân viên gửi tay).
   - Tự set đúng header `In-Reply-To`, `References`, `Subject: Re: ...`, hỗ trợ `CC / BCC`, chữ ký email nhân viên, và đính kèm file.
4. **UI Khung Chat cho Email:**
   - Cùng danh sách hội thoại `/chat` (lọc theo kênh `Email`), hiển thị `Subject`, `From / To / CC`, nội dung HTML được sanitize an toàn (iframe sandbox hoặc DOMPurify), và ô trả lời có `CC/BCC` + đính kèm.

---

## 4. Lộ Trình Triển Khai Đề Xuất (4 Phase Nhỏ, An Toàn)

| Phase | Phạm vi | Giá trị bàn giao |
|---|---|---|
| **Phase 1: Identity Graph & B2C/B2B Schema** | Migration `contact_identities`, `account_contacts`, thêm `conversations.account_id` + `contacts.customer_type/lifecycle_stage`; API Link/Unlink/Promote/Merge + Auto-Resolve khi nhận tin inbound. | Tin nhắn mọi kênh tự nhận diện khách cũ; phân tách rõ Lead vs Khách B2C vs Khách B2B. |
| **Phase 2: In-Chat Customer & Purchase History UI** | Header Badge (`Lead` / `B2C` / `B2B`), 1-click Link/Promote modal trong khung Chat, nâng cấp `crm-context-drawer` hiển thị kênh liên kết + Lịch sử mua hàng (cá nhân & toàn công ty). | Sales mở chat là biết ngay khách nào, công ty nào, đã mua bao nhiêu đơn. |
| **Phase 3: Kênh Email (IMAP/SMTP) Backend + Queue** | `channel_type = 'email'`, IMAP Poller/IDLE + RFC 5322 threading + lọc `noreply`/newsletter, SMTP Outbound Queue + DLQ, cắm vào `CompositeOutboundReplySender` cho AI Auto-Reply. | Nhận & gửi email 2 chiều trong hệ thống, đồng bộ qua NSQ queue. |
| **Phase 4: Email UI & Settings (`/channels/email` + `/chat`)** | Trang cấu hình kết nối IMAP/SMTP + Test Connection, hiển thị email thread + composer (Subject/CC/BCC/Attachments) trong `/chat`. | Nhân viên xử lý Zalo, FB, IG, LINE, Email trên cùng 1 màn hình. |

---

## 5. Các Câu Hỏi Cần Chốt Trước Khi Tách Issue

> [!IMPORTANT]
> Anh xác nhận giúp em 4 điểm thiết kế dưới đây để chốt spec trước khi tách issue lên board:

1. **Chính sách tạo Contact tự động từ Chat (Lead Pool):**
   - **Đề xuất:** Tin nhắn từ người lạ **chỉ tạo `conversation` (Lead chưa định danh)**, chưa tạo `contact`. Chỉ tạo/gắn `contact` khi: (a) khớp `contact_identities` có sẵn, (b) nhân viên bấm Link/Promote, hoặc (c) phát sinh đơn hàng/báo giá. Anh đồng ý hướng này hay muốn vẫn tạo `contact` ở trạng thái `lead`?
2. **Dữ liệu cũ (Backfill):**
   - Với các `conversations` hiện tại đã có `contact_id` trên local & 251: có cần script migration tự động sinh `contact_identities` từ dữ liệu hiện có để không bị mất liên kết cũ không? (Đề xuất: **Có**, chạy idempotent migration).
3. **Kênh Email — Phạm vi Phase đầu:**
   - Bắt đầu bằng **IMAP + SMTP (App Password / Mail Server)** trước rồi mới thêm OAuth2 (Google/Microsoft) ở Phase sau, hay anh cần OAuth2 Gmail ngay từ đầu?
4. **AI Auto-Reply trên Email:**
   - Có cho phép AI Auto-Reply trả lời email khách hàng (nhưng mặc định **chặn** `noreply@`, `newsletter`, `Auto-Submitted`, hoặc chế độ **Draft duyệt trước khi gửi**) không?
