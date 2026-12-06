# Đặc Tả Kỹ Thuật — LINE Personal Gateway (`omni-gateway-line` với `@evex-dev/linejs`)

> **Mã tài liệu:** `SPEC-CHANNEL-LINE-001`
> **Trạng thái:** READY FOR IMPLEMENTATION (Phase 1)
> **ADR liên quan:** [`ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md`](../../../architecture/adrs/ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md)
> **Tài liệu Phase 2:** [`LINE-OA-OFFICIAL-API-SPEC.md`](./LINE-OA-OFFICIAL-API-SPEC.md)
> **Bounded Contexts:** `internal/channel` (BC 2), `internal/conversation` (BC 4), `internal/customer` (BC 3)
> **Tài liệu nền tảng:** [`CHANNEL-GATEWAYS-ARCHITECTURE.md`](../../../architecture/CHANNEL-GATEWAYS-ARCHITECTURE.md) · [`session-persistence-and-reconnect-spec.md`](../session-persistence-and-reconnect-spec.md) · [`egress-admin-and-entitlements-spec.md`](../egress-admin-and-entitlements-spec.md) · [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)

---

## 1. Tổng Quan & Phân Tách Service (`omni-gateway-line` vs `omni-core`)

Để đảm bảo an toàn tiến độ, dễ bảo trì khi LINE đổi protocol/E2EE và không làm nặng binary Go `omni-core`, kênh **LINE Cá nhân (`line_personal`)** được tách ngay từ đầu thành **2 thành phần độc lập** giao tiếp qua mạng Docker nội bộ:

```text
┌───────────────────────────┐        REST / Socket.IO        ┌───────────────────────────────────────────┐
│       omni-web-next       │ ◄────────────────────────────► │                 omni-core                 │
│     /channels/line        │                                │        internal/channel (Go 1.26)         │
│  Unified Inbox / Contacts │                                │  - Source of Truth (Postgres + Redis)     │
└───────────────────────────┘                                │  - AES-256-GCM Session & E2EE Vault       │
                                                             │  - egress_bindings Sticky Proxy Pool      │
                                                             │  - Outbound Queue + DLQ + Audit Log       │
                                                             └─────────────────────┬─────────────────────┘
                                                                                   │
                                                        Connect-RPC / gRPC nội bộ  │  X-Internal-Gateway-Secret
                                                        (StreamEvents + Vault RPC) │
                                                                                   ▼
                                                             ┌───────────────────────────────────────────┐
                                                             │             omni-gateway-line             │
                                                             │        Node 24 + TypeScript (ESM)         │
                                                             │  - @evex-dev/linejs v3.6.x                │
                                                             │  - Stateless Disk (In-Memory Clients)     │
                                                             │  - Per-Account Proxy Dispatcher (undici)  │
                                                             │  - Letter Sealing E2EE + OBS Media        │
                                                             └─────────────────────┬─────────────────────┘
                                                                                   │ LEGY H2/HTTPS + Push
                                                                                   ▼ (qua Sticky Proxy SOCKS5/HTTP)
                                                                       LINE Unofficial Servers
```

### 1.1 Quy chuẩn dịch vụ `omni-gateway-line` (Repo / Container độc lập)
- **Vị trí đề xuất:** Repo độc lập `hongta0506/omni-gateway-line` (hoặc service tách hẳn với `Dockerfile`, `package.json`, CI riêng).
- **Runtime:** `node:24-alpine` (`@evex-dev/linejs` hỗ trợ Node 22.18+ / 24.11+), TypeScript ESM (`@connectrpc/connect` + `@bufbuild/protobuf`), không dùng CGO/native binary nặng.
- **Định mức container & bảo mật mạng:**
  - Chỉ gắn vào mạng nội bộ Docker (không expose port công khai ra Nginx/Internet).
  - Mọi request Connect-RPC/gRPC giữa `omni-core` và `omni-gateway-line` bắt buộc xác thực qua header `X-Internal-Gateway-Secret` (hoặc mTLS) với so sánh `crypto.timingSafeEqual` / `subtle.ConstantTimeCompare`.
  - Định mức mặc định container: `memory: 1024m` (reservation `256m`), `cpus: 1`, `USER node` (non-root), **không lưu session plaintext ra disk**.
  - Cung cấp endpoint nội bộ `/healthz` (liveness) và `/readyz` (readiness + tổng số phiên `linejs` đang online + trạng thái kết nối về `omni-core` vault).

### 1.2 Cấu trúc thư mục chuẩn của `omni-gateway-line`
```text
omni-gateway-line/
├── src/
│   ├── server.ts                  # Connect-RPC server + /healthz, /readyz + graceful shutdown
│   ├── auth/internal-secret.ts    # X-Internal-Gateway-Secret guard (fail-closed nếu thiếu env)
│   ├── line/
│   │   ├── client-manager.ts      # Pool các Client instance theo account_id (1 client / 1 account)
│   │   ├── qr-pin-flow.ts         # Chạy loginWithQR (onReceiveQRUrl + onPincodeRequest)
│   │   ├── proxy-fetch.ts         # Custom fetch theo từng proxy_url (undici/socks, fail-closed)
│   │   ├── obs-media.ts           # Download + decrypt E2EE OBS / upload media E2EE
│   │   └── event-normalizer.ts    # Chuẩn hóa event từ linejs sang LinePersonalGatewayEvent
│   ├── storage/
│   │   └── omni-encrypted-storage.ts  # Extend BaseStorage của linejs, flush về omni-core vault
│   └── gen/                       # Codegen từ omni-core/api/proto/channel/v1/line_personal.proto
├── test/
├── Dockerfile
└── package.json
```

---

## 2. Hợp Đồng Giao Tiếp Nội Bộ (`api/proto/channel/v1/line_personal.proto`)

Tuân thủ [`PROTOBUF-CONNECT-RPC-SPEC.md`](../../../architecture/PROTOBUF-CONNECT-RPC-SPEC.md), mọi giao tiếp giữa `omni-core` và `omni-gateway-line` được định nghĩa trong `api/proto/channel/v1/line_personal.proto` và sinh mã nguồn tự động cho cả Go (`gen/go/channel/v1`) lẫn TypeScript (`gen/ts/channel/v1`).

### 2.1 RPC Surface trên `LinePersonalGatewayService` (Server tại `omni-gateway-line`)
| Nhóm | RPC Method | Input chính | Output / Ghi chú |
| :--- | :--- | :--- | :--- |
| **Login & Session** | `StartQRLogin` | `account_id`, `device_type` (`DESKTOPWIN`/`DESKTOPMAC`), `proxy_url` | Mở stream hoặc trả `session_ref`; emit `QR_READY` + `PIN_REQUIRED` + `AUTHENTICATED` qua `StreamEvents` |
| | `RestoreSession` | `account_id`, `proxy_url`, `storage_entries_json` | Nạp lại blob giải mã từ Postgres vào `OmniEncryptedStorage`, dựng lại H2 push/polling |
| | `DisconnectSession` | `account_id`, `logout` (`bool`) | Đóng connection sạch trong RAM; chỉ gọi revoke token LINE nếu `logout=true` |
| **Event Stream** | `StreamEvents` *(server stream)* | `gateway_instance_id`, `after_cursor` | Đẩy realtime: `QRStatusEvent`, `PinRequiredEvent`, `SessionStateEvent`, `StorageSyncEvent`, `MessageReceivedEvent`, `ReactionEvent`, `UnsendEvent`, `MemberChangeEvent` |
| **Messaging** | `SendTextMessage` | `account_id`, `external_chat_id`, `text`, `reply_to_msg_id`, `idempotency_key` | Trả `external_message_id`, `sent_at_ms`, `error_classification` |
| | `SendMediaMessage` | `account_id`, `external_chat_id`, `media_bytes` / `signed_url`, `mime_type`, `file_name`, `kind`, `idempotency_key` | Upload OBS (tự mã hóa E2EE nếu chat bật Letter Sealing) → trả `external_message_id` |
| | `SendReaction` | `account_id`, `external_chat_id`, `external_message_id`, `reaction_type` | Gửi reaction trên LINE |
| | `UnsendMessage` | `account_id`, `external_chat_id`, `external_message_id` | Thu hồi tin nhắn vừa gửi (idempotent) |
| **Sync CRM** | `SyncFriends` | `account_id` | Pull danh sách bạn bè (`mid`, `display_name`, `picture_url`, `status_message`) |
| | `SyncGroups` | `account_id` | Pull nhóm tham gia (`group_id`, `name`, `picture_url`, `member_count`) |
| | `GetGroupMembers` | `account_id`, `group_id` | Trả danh sách thành viên nhóm (tái sử dụng cho Lead Pool theo [`ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md`](../../../architecture/adrs/ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md)) |
| **Health** | `GetGatewayHealth` | `account_ids[]` | Trạng thái live từng client trong RAM, độ trễ H2/polling, proxy status |

### 2.2 Nguyên tắc bất biến trong hợp đồng Proto
1. **`tenant_id` không nằm trong trust boundary bên ngoài:** `omni-gateway-line` chỉ làm việc với `account_id`; `omni-core` luôn tự resolve `tenant_id` từ bảng `line_personal_accounts` (thuộc `channel_accounts`).
2. **`idempotency_key` bắt buộc trên mọi lệnh gửi:** Nếu `omni-core` retry gửi do mạng nội bộ timeout, `omni-gateway-line` dedupe trong cache ngắn hạn (TTL 5 phút theo `(account_id, idempotency_key)`) để không gửi đúp tin nhắn ra LINE.
3. **Storage Sync callback / stream event:** Bất cứ khi nào `@evex-dev/linejs` ghi key vào `OmniEncryptedStorage` (`set(k, v)` / `delete(k)`), sidecar phát ngay `StorageSyncEvent` (hoặc gọi RPC `LineSessionVaultService.SaveEntries` trên `omni-core`) để lưu ngay vào PostgreSQL trước khi xác nhận trạng thái mới.

---

## 3. QR + 6-Digit PIN Login State Machine & Device Fingerprint

Khác với Zalo hoặc WhatsApp chỉ cần quét QR 1 bước, LINE Secondary Device (`DESKTOPWIN` / `DESKTOPMAC` hỗ trợ TokenV3 & E2EE) yêu cầu **2 bước xác nhận trên điện thoại**: quét mã QR và nhập **mã PIN 6 chữ số** để ủy quyền sao chép khóa E2EE (Letter Sealing) sang thiết bị phụ.

### 3.1 Biểu đồ State Machine

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> QR_GENERATING: "StartQRLogin(account_id, proxy_url)"
  QR_GENERATING --> PROXY_UNHEALTHY: "Proxy check failed / down"
  QR_GENERATING --> QR_READY: "onReceiveQRUrl(qr_url)"
  QR_READY --> EXPIRED: "Timeout (het han QR)"
  QR_READY --> PIN_REQUIRED: "User quet QR tren mobile, emit onPincodeRequest(pin)"
  PIN_REQUIRED --> EXPIRED: "User khong nhap PIN kip"
  PIN_REQUIRED --> AUTHENTICATED: "Mobile xac nhan PIN + doi E2EE keychain"
  AUTHENTICATED --> ONLINE: "Luu AES-GCM storage thanh cong + mo stream polling"
  ONLINE --> RECONNECTING: "Mat ket noi LEGY tam thoi"
  RECONNECTING --> ONLINE: "RestoreSession + backoff thanh cong"
  RECONNECTING --> NEEDS_RELOGIN: "AuthToken bi revoke / het han qua retry"
  ONLINE --> NEEDS_RELOGIN: "Session bi da tu mobile (logout primary)"
  ONLINE --> BANNED: "LINE tra ma khoa/han che tai khoan"
  NEEDS_RELOGIN --> QR_GENERATING: "User kich hoat QR Re-login"
```

### 3.2 Luồng tuần tự (Sequence Flow) QR + PIN giữa UI, Core & Sidecar

```mermaid
sequenceDiagram
  participant UI as "omni-web-next (/channels/line)"
  participant Core as "omni-core (Go BC2)"
  participant GW as "omni-gateway-line (linejs)"
  participant LINE as "LINE LEGY + Mobile App"

  UI->>Core: "POST /api/v1/line-personal/accounts/qr (label, proxy_id)"
  Core->>Core: "Kiem tra Proxy sticky (egress_bindings) & tao/tai su dung account"
  Core->>GW: "StartQRLogin(account_id, device_type, proxy_url)"
  GW->>LINE: "loginWithQR(opts, InitOptions với custom proxy fetch)"
  LINE-->>GW: "onReceiveQRUrl(qrUrl)"
  GW-->>Core: "StreamEvents -> QRStatusEvent(QR_READY, qr_url, qr_base64)"
  Core-->>UI: "Socket.IO / SSE -> Hien thi QR cho Sale quet"
  Note over LINE: "Sale mo LINE Mobile App quet ma QR"
  LINE-->>GW: "onPincodeRequest(6-digit PIN)"
  GW-->>Core: "StreamEvents -> PinRequiredEvent(PIN_REQUIRED, pin_code)"
  Core-->>UI: "Socket.IO / SSE -> Hien thi ma PIN 6 so de Sale nhap tren dien thoai"
  Note over LINE: "Sale nhap 6 so PIN -> LINE cap TokenV3 + E2EE Keychain"
  GW->>GW: "OmniEncryptedStorage.set(...) luu authToken & E2EE keys"
  GW-->>Core: "StorageSyncEvent(entries_json) + SessionStateEvent(ONLINE, mid, profile)"
  Core->>Core: "Ma hoa AES-256-GCM vao line_personal_sessions + audit log"
  Core-->>UI: "Socket.IO -> Trang thai ONLINE + bat dau AutoSync friends/groups"
```

### 3.3 Quy chuẩn Device Profile (`Anti-Fingerprint Drift`)
- `device_type` mặc định là `DESKTOPWIN` hoặc `DESKTOPMAC` (đều thuộc `isV3Support === true` trong `@evex-dev/linejs`).
- `device_type`, `device_version`, và `system_name` được lưu cố định theo từng `account_id` trong `line_personal_accounts` ngay lúc khởi tạo QR, **tuyệt đối không thay đổi giữa các lần reconnect** (ngăn LINE phát hiện đổi chữ ký thiết bị gây văng phiên hoặc khóa nick).

---

## 4. Lưu Trữ Phiên, Bảo Mật Khóa E2EE (Letter Sealing) & Recovery

Theo [`session-persistence-and-reconnect-spec.md`](../session-persistence-and-reconnect-spec.md):

1. **Tầm quan trọng của khóa E2EE (Letter Sealing):**
   - Khác với cookie web thông thường, LINE dùng cặp khóa **Curve25519** để giải mã tin nhắn 1-1 và group key để giải mã nhóm chat E2EE.
   - Nếu container `omni-gateway-line` restart mà mất dữ liệu `BaseStorage`, tài khoản không chỉ mất phiên mà còn **không thể giải mã lại các tin nhắn E2EE mới đến** trên những cuộc hội thoại cũ.
2. **Cơ chế `OmniEncryptedStorage` (Stateless Sidecar + DB Vault):**
   - Trong `omni-gateway-line`, class `OmniEncryptedStorage extends BaseStorage` giữ cache map trong RAM để đọc sync cực nhanh, đồng thời mọi thao tác ghi (`set`, `delete`, `clear`) kích hoạt flush theo micro-batch (debounce <= 200ms hoặc immediate flush với key auth/E2EE) qua Connect-RPC về `omni-core`.
   - `omni-core` serialize toàn bộ key-value storage của `@evex-dev/linejs`, mã hóa bằng **`CHANNEL_TOKEN_ENCRYPTION_KEY`** (AES-256-GCM + nonce ngẫu nhiên) trước khi lưu vào cột `encrypted_storage_blob BYTEA` (kèm `encryption_key_version`) của bảng `line_personal_sessions`.
   - **Tuyệt đối không log** `authToken`, `refreshToken`, `pin_code`, hay private key E2EE ra stdout/Loki (`Verify Gate Check 8`).
3. **Auto-Restore khi khởi động:**
   - Khi `omni-gateway-line` restart hoặc `omni-core` boot xong, `omni-core` truy vấn các `line_personal_accounts` có trạng thái `ONLINE` / `RECONNECTING` kèm `proxy_url` từ `egress_bindings`, giải mã blob và gọi `RestoreSession` theo hàng đợi bounded worker pool (tránh thundering herd / burst login hàng loạt cùng lúc tới LINE).

---

## 5. Sticky Proxy (`egress_bindings`), Chống Khóa Nick & Resilience

### 5.1 Tái sử dụng Egress Proxy Binding 1-1
- Tái dùng nguyên entity `EgressBinding` tại `internal/channel/domain/proxy/egress_binding.go` (chấp nhận `socks5://`, `socks5h://`, `http://`).
- Mỗi tài khoản `line_personal` chạy production **khuyến nghị bắt buộc** gắn 1 proxy dân cư cố định (`sticky proxy`).
- Trên `omni-gateway-line`, file `src/line/proxy-fetch.ts` tạo `fetch` riêng cho từng `Client` truyền vào `InitOptions.fetch` (dùng `undici` `ProxyAgent` cho HTTP/HTTPS hoặc SOCKS5 agent cho `socks5://` / `socks5h://` để hỗ trợ cả LEGY HTTPS lẫn HTTP/2/OBS).
- **Quy tắc Fail-Closed:** Nếu `proxy_url` không rỗng mà proxy đang `down` hoặc lỗi bắt tay proxy, `omni-gateway-line` phải chặn kết nối và báo `PROXY_UNHEALTHY`, **không bao giờ** hạ cấp xuống kết nối trực tiếp bằng IP máy chủ.

### 5.2 Rate Limit, Outbound Queue & Error Taxonomy
Tuân thủ [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md) và [`channel-error-handling-and-exceptions.md`](../channel-error-handling-and-exceptions.md):

1. **Per-account Outbound FIFO Queue:** Mỗi tài khoản LINE Cá nhân chỉ gửi tuần tự từng lệnh một (`concurrency = 1 / account`), kèm jitter ngẫu nhiên (tối thiểu `1.5s–3s` khi chat hội thoại đang mở; `5s–12s` + giới hạn ngưỡng ngày cho tin nhắn chủ động tới người lạ/nhóm mới).
2. **Phân loại lỗi chuẩn:**
   - **`Transient`** (mất kết nối H2 push, timeout mạng, proxy chập chờn, HTTP 5xx tạm thời): Retry theo Exponential Backoff + Jitter qua `pkg/resilience`; nếu vượt ngưỡng retry ở tác vụ outbound thì đẩy sang `system_outbound_dlq`.
   - **`Terminal`** (người nhận chặn, chat không tồn tại, thiếu quyền nhóm, file vượt dung lượng): Không retry, trả mã lỗi rõ ràng về UI (`400`/`404`/`422`) qua `pkg/errors`.
   - **`SecurityPolicy`** (session revoked, checkpoint/verification required, tài khoản bị khóa/hạn chế): Dừng polling ngay lập tức, chuyển `status` sang `NEEDS_RELOGIN` hoặc `BANNED`, ghi `logger.LogAudit` và bắn cảnh báo realtime cho nhân viên qua Socket.IO.

---

## 6. Media Pipeline (LINE OBS + E2EE Media ↔ Omni R2/S3)

URL media nội bộ trên LINE OBS (Object Storage) yêu cầu header xác thực `X-Line-Access`, phụ thuộc token phiên, và nhiều tệp từ chat E2EE được **mã hóa AES trên OBS** trước khi upload:

1. **Inbound Media (`LINE -> CRM`):**
   - `omni-gateway-line` nhận tin nhắn loại `image`, `video`, `audio`, `file` → dùng module OBS của `@evex-dev/linejs` tải binary về buffer và **giải mã E2EE ngay tại sidecar** (nếu là E2EE media).
   - Sidecar đẩy bytes qua internal media endpoint (hoặc đính kèm upload stream) về `omni-core` để lưu vào R2/S3 bucket của hệ thống (`pkg/storage`), sinh `media_asset_id` và URL nội bộ bền vững.
   - Bảng `messages` lưu `content_type` chuẩn (`image`, `video`, `audio`, `file`, `sticker`) và mảng `attachments` trỏ về asset của Omni, **không phụ thuộc URL sống tạm của LINE**.
2. **Outbound Media (`CRM -> LINE`):**
   - `omni-core` truyền URL tải nội bộ hoặc bytes + metadata (`mime_type`, `file_name`, `size`) qua `SendMediaMessage`.
   - `omni-gateway-line` kiểm tra loại chat có bật Letter Sealing hay không và gọi upload OBS tương ứng của `@evex-dev/linejs` rồi gửi message đi.

---

## 7. Thiết Kế Go DDD Trong `omni-core` (`internal/channel`)

Tuân thủ tuyệt đối chuẩn 4 tầng tại [`NEXTGEN-GOLANG-DDD-SPEC.md`](../../../architecture/NEXTGEN-GOLANG-DDD-SPEC.md) và [`AGENTS.md`](../../../AGENTS.md):

### 7.1 Đăng ký `channeltype.LinePersonal` & Migration
- Trong `internal/channel/domain/channeltype/channeltype.go`:
  - Thêm hằng `LinePersonal Type = "line_personal"` vào `registry`:
    `Capabilities{Inbound: true, RealtimeOutbound: true, OutboundBroadcast: false, Attachments: true, ManuallyCreatable: false}` (vì phải qua QR+PIN wizard, không cho tạo tay bằng form thiếu phiên).
- Tạo cặp migration đánh số kế tiếp (`<ver>_create_line_personal_tables.up.sql` / `.down.sql`) tại `pkg/migrate/migrations/`:
  - Cập nhật CHECK constraint của `channel_type` (nếu có) để hợp lệ với `'line_personal'`.
  - Tạo các bảng (không tạo FK vật lý sang BC khác, cột `tenant_id`, `contact_id`, `channel_account_id` là `UUID` chuẩn):
    1. `line_personal_accounts`: `id`, `tenant_id`, `channel_account_id`, `owner_user_id`, `line_mid`, `display_name`, `avatar_url`, `device_type`, `device_version`, `status` (`IDLE`, `QR_READY`, `PIN_REQUIRED`, `ONLINE`, `RECONNECTING`, `NEEDS_RELOGIN`, `PROXY_UNHEALTHY`, `BANNED`), `last_error_code`, `last_connected_at`, `created_at`, `updated_at`.
    2. `line_personal_sessions`: `account_id` (PK), `tenant_id`, `encrypted_storage_blob` (`BYTEA`), `encryption_key_version`, `revision` (`BIGINT`), `global_rev` (`BIGINT`), `individual_rev` (`BIGINT`), `updated_at`.
    3. `line_personal_friends`: `id`, `tenant_id`, `account_id`, `friend_mid`, `display_name`, `avatar_url`, `status_message`, `contact_id` (`UUID`, nullable — ánh xạ sang `internal/customer`), `synced_at`.
    4. `line_personal_groups`: `id`, `tenant_id`, `account_id`, `group_id`, `name`, `avatar_url`, `member_count`, `synced_at`.

### 7.2 Bố cục Package Go DDD trong `internal/channel/`
```text
internal/channel/
├── domain/line/
│   ├── account.go                 # Aggregate Root LinePersonalAccount + invariants + ValidatedLinePersonalAccount
│   ├── session.go                 # SessionVault / EncryptedBlob value objects
│   ├── state_machine.go           # QR / PIN / Online / NeedsRelogin transitions
│   ├── events.go                  # Domain Events
│   ├── errors.go                  # pkg/errors classified errors
│   └── repository.go              # Port nhận *ValidatedLinePersonalAccount
├── application/line/
│   ├── commands/                  # StartQRLogin, HandleGatewayEvent, SendMessage, BindProxy, SyncFriends, SyncGroups
│   └── queries/                   # ListAccounts (pkg/pagination), GetQRStatus, ListFriends, ListGroups
├── infrastructure/line/
│   ├── port.go                    # LinePersonalGatewayPort interface (swappable driver!)
│   ├── grpc_client.go             # Connect-RPC client gọi omni-gateway-line kèm X-Internal-Gateway-Secret
│   ├── models.go                  # Bun ORM models
│   └── postgres_repository.go     # Implement Repository Port (nhận caller ctx, batch query bun.In)
└── interfaces/http/line/
    ├── handler.go                 # RegisterRoutes(mux) cho /api/v1/line-personal/*
    └── dto/                       # Typed request/response DTOs (không map[string]any theo Check 21)
```

### 7.3 REST API & Chuẩn hóa vào Conversation / Customer BC
- **Endpoints chính (`/api/v1/line-personal/*`):**
  - `GET /api/v1/line-personal/accounts` *(bắt buộc `pkg/pagination.PaginationParam` → `PageResult[T]`)*
  - `POST /api/v1/line-personal/accounts/qr` *(tạo hoặc re-login QR, trả `account_id`, kiểm tra proxy binding & role quota)*
  - `GET /api/v1/line-personal/accounts/{id}/qr-status` *(trạng thái hiện tại: `QR_READY` + QR, `PIN_REQUIRED` + 6-digit PIN, `ONLINE`...)*
  - `POST /api/v1/line-personal/accounts/{id}/reconnect` · `POST .../disconnect`
  - `PUT /api/v1/line-personal/accounts/{id}/proxy` *(gán sticky proxy trong `egress_bindings`)*
  - `POST /api/v1/line-personal/accounts/{id}/messages/send` · `POST .../messages/media` · `POST .../messages/unsend`
  - `POST /api/v1/line-personal/accounts/{id}/friends/sync` · `GET .../friends` · `POST .../groups/sync` · `GET .../groups`
- **Chuẩn hóa hội thoại & chống trùng:**
  - `sent_at` lấy từ timestamp gốc trên server LINE (`time.UnixMilli(ts)`), **cấm dùng `time.Now()`** khi nạp tin nhắn đồng bộ.
  - Dedupe qua cặp `(conversation_id, channel_message_id)` (`external_message_id` từ LINE `Message.id`) dùng `ON CONFLICT DO NOTHING`.
  - Push realtime xuống trình duyệt qua `SocketIOHub` hiện có (`chat:message`, `line:qr_status`, `line:pin_code`, `line:account_status`).
  - Liên hệ mới nhắn tin vào LINE cá nhân hoặc quét từ nhóm tuân thủ mô hình "2 cuốn sổ" (`Contact` + `ChannelProfile`) và phân biệt `lead` vs `customer` theo [`ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md`](../../../architecture/adrs/ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md).

---

## 8. Yêu Cầu Giao Diện Frontend (`omni-web-next` & `omni-web` Vue)

> **Bản thiết kế chi tiết Vue 3 + Vuetify 4 (`omni-web`):** Xem [`LINE-CRM-UI-VUE-DESIGN-SPEC.md`](./LINE-CRM-UI-VUE-DESIGN-SPEC.md) (`SPEC-FE-VUE-LINE-001` — route `/settings/channels/line`, cập nhật `ChannelNavTabs.vue` & `src/api/channel-access.ts`).

1. **Màn hình quản lý kênh `/channels/line`** (và link điều hướng từ `/channels` hub):
   - Wizard kết nối 4 bước:
     1. Nhập nhãn tài khoản / chọn nhân viên phụ trách.
     2. Chọn **Sticky Proxy** từ pool `admin/egress` (hiển thị trạng thái `healthy`/`degraded`/`down`).
     3. Hiển thị mã QR (`QR_READY`) kèm đồng hồ đếm ngược hết hạn & nút tạo lại QR.
     4. Khi backend đẩy trạng thái **`PIN_REQUIRED`**, hiển thị nổi bật **mã PIN 6 chữ số** kèm hướng dẫn nhập trên app LINE điện thoại → tự chuyển sang `ONLINE` và báo đồng bộ danh bạ/nhóm.
   - Đủ **5 trạng thái UI chuẩn** (Loading skeleton, Empty state + CTA, Error banner kèm status + nút thử lại, Active table/cards với status chip + badge proxy + nút Ngắt/Kết nối lại/Xoá có `Dialog` xác nhận, In-Action spinner/disabled button).
2. **Hộp thư hợp nhất (`/chat`)**:
   - Hiển thị icon/badge phân biệt `LINE Cá nhân` (`line_personal`) tách biệt rõ với `LINE OA` (`line_oa`), render đầy đủ text, ảnh, video, file, audio, sticker và reply/quote + unsend.

---

## 9. Lộ Trình Chia Task Phase 1 (Để Coding Agent Tự Pick)

| Giai đoạn | Phạm vi chính | Repo / Khu vực tác động | Tiêu chí xong |
| :--- | :--- | :--- | :--- |
| **Phase 1A** | Contract `line_personal.proto` + dựng service `omni-gateway-line` (Node 24 + `@evex-dev/linejs`, QR + PIN flow, `OmniEncryptedStorage`, sticky proxy `fetch`, inbound/outbound text + E2EE) | `omni-core/api/proto/channel/v1/` + repo `omni-gateway-line` | Test mock/unit + test thật QR/PIN và E2EE text 2 chiều qua proxy; stateless trên disk; pass healthcheck. |
| **Phase 1B** | Tích hợp Go DDD `omni-core` (`channeltype.LinePersonal`, SQL migrations, `LinePersonalGatewayPort` + `grpc_client`, REST API, AES-256-GCM session vault, Conversation/Socket.IO/DLQ wiring) | `omni-core` (`internal/channel`, `pkg/migrate`) | Pass `verify_agents_rules.sh`, `go test -race ./...` (Postgres + Redis thật), zero `map[string]any` DTO violation. |
| **Phase 1C** | Media OBS E2EE (`SendMediaMessage` + inbound R2/S3), Reactions, Unsend, Sync Friends / Sync Groups / Group Members → Lead Pool | `omni-gateway-line` + `omni-core` | Ảnh/file E2EE giải mã được & lưu R2/S3 bền vững; unsend/sync idempotent. |
| **Phase 1D** | Giao diện `/channels/line` (`omni-web-next`) & `/settings/channels/line` (`omni-web` Vue theo `SPEC-FE-VUE-LINE-001`): Wizard QR + 6-digit PIN + Sticky Proxy & badge/message rendering trong `/chat` | `omni-web-next` + `omni-web` | Pass build/lint/test (Vitest & Playwright) + runtime smoke & E2E. |
