# Đặc Tả Thiết Kế — LINE Official Account (LINE Messaging API v2 — Go Native)

> **Mã tài liệu:** `SPEC-CHANNEL-LINE-OA-001`
> **Trạng thái:** PLANNED (Phase 2 — Triển khai sau LINE Personal)
> **ADR liên quan:** [`ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md`](../../../architecture/adrs/ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md)
> **Tài liệu Phase 1:** [`LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md`](./LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md)
> **Tài liệu tham chiếu cùng nhóm Official:** [`zalo-oa-domain-and-api-spec.md`](../zalo-oa-domain-and-api-spec.md) · [`CHANNEL-GATEWAYS-ARCHITECTURE.md`](../../../architecture/CHANNEL-GATEWAYS-ARCHITECTURE.md)

---

## 1. Tổng Quan & So Sánh Với LINE Personal

Trong hệ sinh thái Omni, **LINE Official Account (`line_oa`)** là kênh doanh nghiệp chính thống sử dụng **LINE Messaging API v2** từ LY Corporation. Khác hoàn toàn với LINE Cá nhân (`line_personal`), kênh này **chạy 100% Go native bên trong `omni-core`**, **không dùng sidecar Node.js**, **không cần proxy dân cư**, và tuân thủ kiến trúc chung của nhóm official webhooks (`zalo_oa`, `telegram_bot`, `whatsapp_cloud`, `facebook`).

| Tiêu chí | LINE Personal (`line_personal` — Phase 1) | LINE Official Account (`line_oa` — Phase 2) |
| :--- | :--- | :--- |
| **Runtime & Kiến trúc** | Sidecar Node 24 (`omni-gateway-line` + `@evex-dev/linejs`) giao tiếp `omni-core` qua Connect-RPC | **Go Native trong `omni-core`** (`internal/channel/infrastructure/lineoa/`) + HTTPS REST & Webhook |
| **Thư viện** | `@evex-dev/linejs` v3.6.x (TypeScript) | Go HTTP client thuần + `crypto/hmac` (giống `whatsappcloud` / `telegrambot`) hoặc `github.com/line/line-bot-sdk-go/v8` |
| **Xác thực** | Quét QR + nhập PIN 6 số → TokenV3 + khóa E2EE Curve25519 | Channel ID, `channel_secret` (HMAC-SHA256), `channel_access_token` (long-lived hoặc v2.1 stateless/short-lived `/oauth2/v3/token`) |
| **Proxy & Anti-Ban** | Bắt buộc Sticky Proxy (`egress_bindings`) + rate limit chống ban | Không cần proxy, không có rủi ro ban nick khi gửi đúng chính sách OA |
| **Chi phí gửi tin** | Miễn phí (tốn hạ tầng proxy/server) | **Miễn phí khi dùng `replyToken`**, tính quota tin nhắn khi gửi **Push / Multicast / Broadcast** |
| **Khả năng đặc thù** | Kết bạn, chat nhóm E2EE, chăm sóc 1-1 như sale cá nhân | Rich Menu, Flex Message, Quick Replies, Follow/Unfollow event, Broadcast, LIFF kết nối Storefront |

---

## 2. Đăng Ký Vào Domain Hiện Hữu (`channeltype` & `inbound`)

Thiết kế Phase 2 tái dùng trực tiếp hai điểm neo kiến trúc đã chuẩn hóa sẵn trong `omni-core`:

### 2.1 `internal/channel/domain/channeltype/channeltype.go`
- Thêm hằng `LineOA Type = "line_oa"` vào `registry`:
  ```go
  LineOA: {
      Inbound:           true,
      RealtimeOutbound:  true,
      OutboundBroadcast: true,
      Attachments:       true,
      ManuallyCreatable: true, // Nhân viên nhập Channel ID + Secret + Access Token hoặc OAuth setup
  }
  ```
- Cập nhật migration schema constraint (nếu có) chấp nhận `'line_oa'` trong cột `channel_type` của `channel_accounts`, `conversations`, `channel_profiles`.

### 2.2 `internal/channel/domain/inbound/official_event.go`
- Thêm provider mới vào enum `Provider`:
  - `ProviderLineOA Provider = "line_oa"`
  - `LogName()` trả `"LINE_OA"` (sinh audit action `LINE_OA_INBOUND_ACCEPTED` / `LINE_OA_INBOUND_FAILED`).
- Mọi webhook inbound từ LINE OA đi qua chung interface `OfficialInboundForwarder.Forward(ctx, evt)` tại `internal/channel/interfaces/http/integrations/official_inbound_forwarding.go`, không tự viết lại luồng ghi conversation/message.

---

## 3. Mô Hình Credential & Xác Thực

1. **Lưu trữ trong `channel_accounts` (`channel_type = 'line_oa'`):**
   - `channel_id`: ID kênh trong LINE Developers Console.
   - `destination`: **Bot User ID** của OA (`U...` — lấy ở root field `destination` của webhook payload hoặc từ `GET https://api.line.me/v2/bot/info`). Dùng làm `AccountExternalID` để đối chiếu đúng OA và tenant.
   - `channel_secret`: Mã hóa AES-256-GCM trước khi lưu DB; dùng để xác thực chữ ký `X-Line-Signature` của webhook.
   - `channel_access_token`: Hỗ trợ cả Long-lived token và Short-lived / Stateless token (v2.1 cấp qua `POST https://api.line.me/oauth2/v3/token`, tự refresh trước khi hết hạn); mã hóa AES-256-GCM trong DB.
2. **Bảo mật dữ liệu nhạy cảm:**
   - API GET danh sách/chi tiết tài khoản chỉ trả bản che (`****1234`) và `has_secret: true`; tuyệt đối không trả plaintext secret/token ra API hoặc log (`logger.LogAudit` không ghi token).
   - `tenant_id` **luôn suy ra từ tài khoản đã xác thực** (JWT claims khi cấu hình, hoặc bản ghi `channel_accounts` khớp `{account_id}`/`destination` khi nhận webhook), không bao giờ tin giá trị do client/payload gửi lên.

---

## 4. Webhook Ingestion & Bảo Mật (`POST /api/v1/webhooks/line-oa/{account_id}`)

### 4.1 Luồng xác thực chữ ký HMAC-SHA256 (Fail-Closed)
1. Đọc raw HTTP request body (giới hạn kích thước hợp lý qua `http.MaxBytesReader`).
2. Lấy header `X-Line-Signature`.
3. Nạp `channel_accounts` theo `{account_id}`, giải mã `channel_secret` của đúng tài khoản đó.
4. Tính `mac := hmac.New(sha256.New, []byte(channelSecret))` trên raw bytes body, encode Base64, so sánh constant-time bằng `hmac.Equal` (giải mã base64 chữ ký header về byte trước khi so sánh).
5. **Nếu sai chữ ký hoặc thiếu header:** Trả `HTTP 401` / `403`, ghi structured audit log với `ErrorClassification = "SecurityPolicy"`, **tuyệt đối không parse JSON payload**.
6. Kiểm tra thêm field root `destination` khớp với Bot User ID đã lưu (nếu đã bind `destination`) để chống nhầm lẫn cấu hình đa OA.

### 4.2 Chuẩn hóa sự kiện Webhook & Idempotency
- Parse danh sách `events[]` (lưu ý `events` rỗng `[]` khi bấm Verify Webhook trên LINE Developers Console vẫn trả `HTTP 200 OK` sau khi pass `X-Line-Signature`).
- Với mỗi event, ưu tiên dedupe theo `webhookEventId` (của LINE Webhook v2) và `message.id` (`ExternalMessageID`), chống LINE gửi lại khi `deliveryContext.isRedelivery == true`.
- **Phân tuyến theo `event.type`:**
  - `message`: hỗ trợ `text`, `image`, `video`, `audio`, `file`, `sticker`, `location` → map về `domaininbound.OfficialInboundEvent` và gọi `h.officialInbound.Forward(ctx, evt)` với `SentAt = time.UnixMilli(event.Timestamp)`.
  - `follow`: lấy profile qua `GET https://api.line.me/v2/bot/profile/{userId}` → tạo hoặc khôi phục bản ghi **Lead** + `ChannelProfile` trong Customer BC (tuân thủ [`ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md`](../../../architecture/adrs/ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md)).
  - `unfollow`: đánh dấu `ChannelProfile` là blocked/unfollowed để Marketing/Automation không cố push gây lãng phí quota và lỗi 4xx lặp.
  - `postback`: chuyển `postback.data` + `postback.params` tới kịch bản Automation / AI Agent BC.
- **Hợp đồng trả lỗi HTTP cho LINE (khớp `official_inbound_forwarding.go`):**
  - Chỉ trả `HTTP 200 OK` sau khi mọi event hợp lệ đã lưu bền vững (hoặc bị từ chối ở mức `Terminal` có log).
  - Nếu lỗi DB/hệ thống tạm thời khi persist (`err != nil`), **bắt buộc trả `HTTP 500` / `503`** để LINE server kích hoạt retry delivery, cấm nuốt lỗi rồi trả `200`.

---

## 5. Tối Ưu Chi Phí: `replyToken` (Miễn Phí) vs Push Message (Tính Quota)

LINE Messaging API cho phép trả lời **miễn phí không giới hạn** khi dùng `replyToken` hợp lệ đi kèm sự kiện inbound từ người dùng, trong khi `Push` / `Multicast` / `Broadcast` bị trừ vào gói quota hàng tháng.

### 5.1 Cơ chế `replyToken` Cache trên Redis
- Khi nhận webhook event có `replyToken` hợp lệ (`message`, `follow`, `postback`):
  - Lưu vào Redis key: `lineoa:reply_token:{account_id}:{external_conv_id}` với payload JSON `{ "token": "...", "received_at_ms": ... }`.
  - **TTL:** `50s` *(LINE `replyToken` sống ngắn và chỉ dùng được **đúng 1 lần**; đặt TTL an toàn ~50s để giảm tỷ lệ gửi sát ngưỡng hết hạn)*.
- Khi Outbound Router gửi tin nhắn trả lời cho một hội thoại `line_oa`:
  1. Thực hiện atomic read-and-delete từ Redis (`GETDEL` hoặc Lua script lấy và xóa token để 2 worker/tin nhắn liên tiếp không dùng trùng một `replyToken`).
  2. Nếu còn `replyToken`: gọi `POST https://api.line.me/v2/bot/message/reply` → **tốn 0 quota Push**.
  3. Nếu `reply` trả `400 Invalid reply token` (đã hết hạn hoặc đã dùng) hoặc Redis không còn `replyToken`: fallback sang `POST https://api.line.me/v2/bot/message/push` (kèm header `X-Line-Retry-Key` là UUID idempotency để LINE chống gửi trùng khi retry mạng).
- **Theo dõi quota OA:** Worker/query định kỳ hoặc on-demand đọc `GET https://api.line.me/v2/bot/message/quota` và `GET https://api.line.me/v2/bot/message/quota/consumption` để hiển thị mức tiêu thụ trên UI quản trị OA.

---

## 6. Media Content, Rich Menu & Lộ Trình Phase 2

### 6.1 Xử lý Media Inbound & Outbound
- **Inbound:** LINE webhook chỉ trả `message.id` (với `contentProvider.type == "line"`). Backend dùng `Channel Access Token` gọi `GET https://api-data.line.me/v2/bot/message/{messageId}/content`, stream nội dung lên `pkg/storage` (R2/S3), rồi mới phát sự kiện chứa URL nội bộ của Omni tới Conversation BC & Socket.IO.
- **Outbound:** File/ảnh từ CRM cần URL HTTPS công khai hợp lệ (signed URL hoặc public asset R2/S3 của Omni) khi gửi qua LINE Messaging API `image` (`originalContentUrl` + `previewImageUrl`), `video`, `audio`, kèm validate kích thước/định dạng trước khi gọi API.

### 6.2 Chia nhỏ triển khai Phase 2
- **Phase 2A (MVP Chính Chủ):**
  - `channeltype.LineOA` + `ProviderLineOA` + `infrastructure/lineoa/` client & `replyToken` Redis store.
  - Webhook `POST /api/v1/webhooks/line-oa/{account_id}` (`X-Line-Signature`, `message`, `follow`, `unfollow`, `postback`).
  - Media content fetch -> R2/S3 + gửi text/image/file/sticker + fallback Push (`X-Line-Retry-Key`).
  - UI `/channels/line/oa`: thêm/sửa OA, copy Webhook URL + verify connection + xem quota consumption.
- **Phase 2B (Tăng trưởng & Tương tác sâu):**
  - Gửi Flex Message / Quick Replies từ Marketing Automation & AI Agent.
  - Quản lý Rich Menu theo phân khúc khách hàng (`GET/POST /v2/bot/richmenu/*`).
  - Liên kết **LIFF** (`LINE Front-end Framework`) mở trang sản phẩm / đặt hàng trên `omni-storefront` đồng bộ `line_user_id` ↔ Customer/Shopper CRM.

---

## 7. Bố Cục File Đề Xuất Khi Triển Khai

- **`omni-core`:**
  - `internal/channel/domain/channeltype/channeltype.go` (thêm `LineOA`)
  - `internal/channel/domain/inbound/official_event.go` (thêm `ProviderLineOA`)
  - `internal/channel/infrastructure/lineoa/` (`api_client.go`, `inbound_parser.go`, `reply_token_store.go`)
  - `internal/channel/interfaces/http/integrations/line_oa_handler.go` (gắn vào `IntegrationsHTTPHandler`, tái sử dụng `forwardOfficialEvents`)
  - `pkg/migrate/migrations/` (cặp `.up.sql` / `.down.sql` cập nhật constraint `channel_type` nếu chưa gộp từ Phase 1)
- **`omni-web-next`:**
  - `src/app/(dashboard)/channels/line/oa/page.tsx` (cấu hình Webhook URL, Channel ID, Secret/Token masked, Test Ping & Quota bar)
  - Tái dùng component Unified Inbox `/chat` hiển thị badge `LINE OA` khác biệt với `LINE Cá nhân`.
- **`omni-web` (Vue 3 + Vuetify 4 — xem chi tiết [`LINE-CRM-UI-VUE-DESIGN-SPEC.md`](./LINE-CRM-UI-VUE-DESIGN-SPEC.md)):**
  - `/settings/channels/line-oa` (`LineOaAccountsView.vue` + `LineOaQuotaBar.vue`), `use-settings-nav.ts` & cập nhật `src/api/channel-access.ts` (`line_oa`).
