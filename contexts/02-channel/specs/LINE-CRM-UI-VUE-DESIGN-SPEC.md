# Đặc Tả Giao Diện LINE Cá Nhân & LINE OA — CRM Vue 3 + Vuetify 4 (`omni-web`)

> **Mã tài liệu:** `SPEC-FE-VUE-LINE-001`  
> **Trạng thái:** Phase 1D (`line_personal`) READY — Phase 2A-FE (`line_oa`) PLANNED  
> **Ngôn ngữ giao diện:** Tiếng Việt (mã định danh, route, endpoint, tên component Vuetify giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md`](./LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md) (Phase 1 — `omni-core` + `omni-gateway-line` `@evex-dev/linejs`)
> - [`LINE-OA-OFFICIAL-API-SPEC.md`](./LINE-OA-OFFICIAL-API-SPEC.md) (Phase 2 — Official Messaging API v2 `line_oa`)
> - [`ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md`](../../../architecture/adrs/ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md)
> - [`STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](../../../architecture/STANDARD-GITHUB-ISSUE-SPECIFICATION.md) (§5 Frontend Template)
> - **Quyết định điều hướng Vue (`hongta0506/omni-web#251`):** Giữ nguyên `DefaultLayout.vue` (`smax-sidenav` `240px` + `smax-topnav` `48px`) và `SettingsLayout.vue` (`use-settings-nav.ts`), **không port Rail `72px` sang Vue**.

---

## 1. Kiến Trúc Kết Nối & Dùng Chung Backend Go `omni-core`

`omni-web` (Vue 3.5 + Vuetify 4 + Pinia 3 + Axios `/api/v1`) kết nối trực tiếp vào cùng bộ REST API & Socket.IO của `omni-core` (không tạo side-backend riêng cho Vue):
- **Phase 1 (`line_personal`, `hongta0506/omni-core#2040`–`#2043`):** `/api/v1/line-personal/*` + Socket.IO events (`chat:message`, `line:qr_status`, `line:pin_code`, `line:account_status`) điều phối qua `omni-gateway-line` (`@evex-dev/linejs`).
- **Phase 2 (`line_oa`, `hongta0506/omni-core#2044`–`#2045`):** `/api/v1/integrations/line-oa/*`, webhook `POST /api/v1/webhooks/line-oa/{account_id}`, đọc quota tháng từ LINE Messaging API v2 (`quota` & `quota/consumption`).

```mermaid
flowchart LR
  subgraph VUE["Vue 3.5 + Vuetify 4 (omni-web)"]
    NAV["DefaultLayout.vue + use-settings-nav.ts"] --> LP["LinePersonalAccountsView (/settings/channels/line)"]
    NAV --> OA["LineOaAccountsView (/settings/channels/line-oa)"]
    LP --> WIZ["LineQrPinWizardDialog (QR -> 6-digit PIN -> Proxy)"]
    LP --> CHAT["ChatView + channel-access.ts + MessageThread.vue"]
    OA --> QBAR["LineOaQuotaBar.vue (Monthly Push Quota)"]
    OA --> CHAT
  end
  WIZ -->|"REST + Socket.IO (line:qr_status, line:pin_code)"| CORE["omni-core Go (internal/channel)"]
  CHAT -->|"GET/POST /api/v1/line-personal & R2/S3 Media"| CORE
  OA -->|"REST /api/v1/integrations/line-oa/*"| CORE
  CORE -->|"Connect-RPC"| GW["omni-gateway-line (@evex-dev/linejs)"]
  CORE -->|"HTTPS Messaging API v2"| LINEOA["LINE Official Account API"]
```

---

## 2. Bản Đồ Điều Hướng, Route & `ChannelNavTabs` (`omni-web`)

| Kênh | Route (`src/router/index.ts`) | Vị trí Menu | View Chính | Màu / Icon chuẩn | Phase |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`line_personal`** | `/settings/channels/line` | `DefaultLayout.vue` (`Kênh liên lạc`) + `use-settings-nav.ts` (`channels` ID `line`, `resource: 'settings'`) + nút tắt `smax-topnav` | `src/views/settings/LinePersonalAccountsView.vue` | `#06C755` / `mdi-chat-processing-outline` | Phase 1D |
| **`line_oa`** | `/settings/channels/line-oa` | `DefaultLayout.vue` (`Kênh liên lạc` cạnh OA) + `use-settings-nav.ts` (`channels` ID `line-oa`, `resource: 'settings'`) | `src/views/settings/LineOaAccountsView.vue` | `#00B900` / `mdi-store-check-outline` | Phase 2A-FE *(PLANNED)* |
| **Danh bạ & Nhóm** | `/friends?channel=line`, `/groups?channel=line` | `ChannelNavTabs.vue` mở rộng union `'line'` (kèm tabs `Tài khoản`, `Danh bạ`, `Nhóm`) | Tái dùng `FriendsView.vue` & `GroupsView.vue` | `#06C755` | Phase 1D |

---

## 3. Màn Hình 1 — LINE Cá Nhân (`/settings/channels/line`, Phase 1D)

Tham chiếu trực tiếp mẫu bố cục từ `src/views/settings/FacebookAccountsView.vue` và `src/components/channel/ChannelNavTabs.vue`:

### 3.1 `LinePersonalAccountsView.vue`
- **Header & CTA:** Gắn `<ChannelNavTabs channel="line" current-tab="accounts" />`; hiển thị tổng số tài khoản, số đang `ONLINE`, số lỗi (`NEEDS_RELOGIN` / `PROXY_UNHEALTHY` / `BANNED`), nút `[Làm mới]` và `[+ Kết nối LINE Cá nhân]`.
- **Card / Bảng tài khoản (`PageResult[LineAccountDTO]`, `?page=&page_size=`):**
  - Avatar + `display_name` + `line_mid` (mask một phần nếu cần, tuyệt đối không render `authToken` hay `pin_code`).
  - Status chip tương ứng đúng máy trạng thái backend:
    - `IDLE`, `QR_READY` (info), `PIN_REQUIRED` (amber pulsing), `ONLINE` (success `#06C755`), `RECONNECTING` (warning), `NEEDS_RELOGIN` (error + CTA `[Đăng nhập lại QR]`), `PROXY_UNHEALTHY` (error + CTA `[Đổi Proxy]`), `BANNED` (error locked).
  - Proxy badge (tên/endpoint đã che mật khẩu; click mở modal đổi Sticky Proxy qua `src/api/egress.ts`).
  - Hành động trên từng dòng: `[Đồng bộ Bạn bè]` (`POST .../friends/sync`), `[Đồng bộ Nhóm]` (`POST .../groups/sync`), `[Reconnect]` (`POST .../reconnect`), `[Ngắt kết nối]` / `[Xóa]` (bắt buộc `<v-dialog>` xác nhận trước).

### 3.2 `LineQrPinWizardDialog.vue` (`<v-dialog>` + `<v-stepper>` 4 bước)
1. **Bước 1 — Nhãn & Nhân viên phụ trách:** Nhập tên gợi nhớ tài khoản, chọn owner từ org users; nút tạo cấu hình.
2. **Bước 2 — Chọn Sticky Proxy (`egress_bindings`):** Lấy danh sách proxy từ pool (`src/api/egress.ts`) kèm badge sức khỏe (`healthy` | `degraded` | `down`); chặn chọn proxy `down` nếu bật rule fail-closed.
3. **Bước 3 — Quét mã QR (`QR_READY`):**
   - Gọi `POST /api/v1/line-personal/accounts/qr`; lắng nghe Socket.IO `line:qr_status` kết hợp fallback polling `GET /api/v1/line-personal/accounts/{id}/qr-status`.
   - Hiển thị QR code lớn kèm bộ đếm ngược hết hạn & nút `[Tạo lại mã QR]`.
4. **Bước 4 — Xác thực mã PIN 6 chữ số (`PIN_REQUIRED`):**
   - Ngay khi nhận Socket.IO `line:pin_code` (hoặc polling thấy `status === 'PIN_REQUIRED'`), hiển thị **6 chữ số lớn căn giữa**, nút copy và hướng dẫn ngắn thao tác trên app LINE điện thoại.
   - Khi chuyển `ONLINE`: đóng bước xác thực bằng thông báo thành công (`useToast`), tự kích hoạt hoặc cho phép bấm `[Đồng bộ Bạn bè & Nhóm ngay]`.
- **Dọn tài nguyên:** Toàn bộ `setInterval` TTL/polling và `socket.off('line:*')` **bắt buộc** dọn trong `onUnmounted()`.

### 3.3 Chuẩn API (`src/api/line-personal.ts`)
- `GET /api/v1/line-personal/accounts?page=&page_size=` (`PageResult[LineAccountDTO]`)
- `POST /api/v1/line-personal/accounts/qr`
- `GET /api/v1/line-personal/accounts/{id}/qr-status`
- `POST /api/v1/line-personal/accounts/{id}/reconnect` · `POST .../disconnect`
- `PUT /api/v1/line-personal/accounts/{id}/proxy`
- `POST /api/v1/line-personal/accounts/{id}/friends/sync` · `GET .../friends?page=&page_size=`
- `POST /api/v1/line-personal/accounts/{id}/groups/sync` · `GET .../groups?page=&page_size=`

---

## 4. Màn Hình 2 — LINE Official Account (`/settings/channels/line-oa`, Phase 2A-FE PLANNED)

Tham chiếu mẫu onboarding + list của `src/views/settings/ZaloOaAccountsView.vue`:

### 4.1 `LineOaAccountsView.vue` & `LineOaQuotaBar.vue`
- **Khối Onboarding khi chưa có OA:** Giới thiệu ngắn quy trình tạo Provider & Messaging API Channel trên LINE Developers Console, và **hộp cảnh báo phân biệt rõ `LINE OA` vs `LINE Cá nhân`**:
  - Trả lời bằng `replyToken` webhook (trong thời gian hiệu lực) không tốn Push quota.
  - Tin gửi chủ động (Broadcast/Push sau cửa sổ) trừ vào **Hạn mức tin Push hàng tháng** của OA.
- **Form cấu hình / Tạo OA (`<v-dialog>`):**
  - Nhập `OA Display Name`, `Channel ID`, `Channel Secret` (mask `••••`, giữ nguyên khi edit nếu không đổi), `Channel Access Token` (long-lived token, mask).
  - Hiển thị **Webhook URL copy 1 chạm**: `https://<domain>/api/v1/webhooks/line-oa/{account_id}` để dán vào LINE Developers Console kèm nút **`[Test Ping / Verify Connection]`**.
- **Danh sách OA & `LineOaQuotaBar.vue`:**
  - Card mỗi OA hiển thị trạng thái kết nối, Webhook verified badge, thanh **`<v-progress-linear>`** tiêu thụ tin Push hàng tháng (`used / limit` lấy từ `GET https://api.line.me/v2/bot/message/quota` & `quota/consumption` qua backend): xanh `< 80%`, amber `>= 80%`, đỏ `>= 95%`.
- **Trạng thái Blocked (`Phase 2A-FE`):** Cho phép dựng hoàn chỉnh UI/API client với error banner rõ khi backend Phase 2A (`#2044`) chưa deploy (Zero mock fallback).

---

## 5. Tích Hợp Hộp Thư Hợp Nhất (`/chat` & `channel-access.ts`)

Phải cập nhật đồng bộ **nguồn sự thật duy nhất** tại `src/api/channel-access.ts` (tránh rơi fallback về `'zalo'` như ghi chú `normalizeChannel()` trong file này) và các component inbox liên quan:

| File (`omni-web`) | Thay đổi bắt buộc |
| :--- | :--- |
| `src/api/channel-access.ts` | Thêm `'line_personal'` & `'line_oa'` vào `Channel`, `CHANNELS`, `CHANNEL_META` (`line_personal`: `#06C755`, short `LINE`; `line_oa`: `#00B900`, short `LOA`) và `DEFAULTS` capabilities (`line_personal`: full text/image/file/reaction/recall; `line_oa`: text/image/file, `recall: false`, `friendRequest: false`). |
| `src/types/chat.ts` | Bảo đảm type kênh hội thoại & metadata `sticker`, `quote_token`, `is_e2ee_decrypted`, `channel_type` nhận `'line_personal' \| 'line_oa'`. |
| `src/components/chat/ChatContactPanel.vue` | Hiện badge phân biệt `LINE cá nhân` vs `LINE OA`, ẩn nút kết bạn khi là `line_oa`, gắn link mở đúng danh bạ/proxy. |
| `src/components/chat/MessageThread.vue` | Render sticker, media R2/S3 đã giải mã E2EE (`image`, `video`, `audio`, `file`), trích dẫn `reply/quote`, nút `Thu hồi (Unsend)` chỉ hiện khi `capabilitiesOf(channel).recall === true` (`line_personal`), và banner nhắc `replyToken` vs Push quota ở thanh soạn tin `line_oa`. |
| `src/components/ui/Avatar.vue` | Hỗ trợ badge màu `#06C755` (`line_personal`) và `#00B900` (`line_oa`). |
| `src/composables/use-contact-cockpit.ts` & `src/composables/use-groups.ts` | Hỗ trợ lọc/hiển thị thông tin bạn bè & nhóm nguồn `line_personal`. |
| `src/layouts/DefaultLayout.vue` | Thêm link vào `Kênh liên lạc` (`Zalo` / `Telegram` / `WhatsApp` / `Facebook` / **`LINE Cá nhân`** / **`LINE OA`**) và icon tắt `smax-topnav`. |

---

## 6. Kiểm Thử & Tiêu Chuẩn Chấp Nhận (`omni-web`)

- [ ] **Zero Silent Mock & 5 Trạng Thái UI:** Mọi danh sách dùng `<v-skeleton-loader />`, Empty CTA, `<v-alert type="error">` + Retry theo HTTP status thật (`400`/`403`/`422`/`502`/`503`), Populated chuẩn `Intl` & `?page=&page_size=`, In-Action spinner + confirm `<v-dialog>`.
- [ ] **Bảo vệ bí mật & Resource Cleanup:** Zero `console.log` token/PIN/proxy password; `clearInterval` + `socket.off` đầy đủ trong `onUnmounted()`.
- [ ] **Unit & DOM Spec (Vitest):** Test `channel-access.spec.ts` (`normalizeChannel('line_personal')` / `normalizeChannel('line_oa')` không fallback `'zalo'`), DOM spec cho `LinePersonalAccountsView` + `LineQrPinWizardDialog` (bước QR → 6-digit PIN), và `LineOaAccountsView` + `LineOaQuotaBar` (mốc `80%` / `95%`).
- [ ] **Build Gate:** `pnpm run build` (`vue-tsc -b && vite build`) và `pnpm test` (`vitest run`) pass 100%.
