# ADR — LINE Dual-Channel: Sidecar `@evex-dev/linejs` cho LINE Cá Nhân & Go Native cho LINE OA

> **Mã tài liệu:** `ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY`
> **Trạng thái:** ACCEPTED
> **Ngày chốt:** 2026-12-06
> **Bounded Context liên quan:** `internal/channel` (BC 2), `internal/conversation` (BC 4), `internal/customer` (BC 3), `internal/identity` (BC 1)
> **Tài liệu đặc tả đi kèm:** [`LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md`](../../contexts/02-channel/specs/LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md) · [`LINE-OA-OFFICIAL-API-SPEC.md`](../../contexts/02-channel/specs/LINE-OA-OFFICIAL-API-SPEC.md)
> **Quy tắc ngôn ngữ:** Tiếng Việt. Tên package, bảng, endpoint, biến môi trường, Protobuf giữ nguyên tiếng Anh.

---

## 1. Bối Cảnh

Hệ thống Omni Core (`omni-core`) đang vận hành kiến trúc đa kênh theo cặp **Chính chủ (Official API) + Cá nhân (Unofficial Protocol)**:

- **Zalo:** `ZaloPersonal` (`zcago` / sidecar gateway) + `ZaloOA` (`internal/channel/interfaces/http/integrations/`).
- **Telegram:** `Telegram` Personal (`gotd/td` MTProto) + `TelegramBot` (Bot API webhook).
- **WhatsApp:** `WhatsApp` Personal (`go.mau.fi/whatsmeow`) + `WhatsAppCloud` (Meta Cloud API webhook).
- **Facebook:** `FacebookPersonal` + `Facebook` Pages (Graph API webhook).

Yêu cầu mới cần tích hợp thêm **LINE** theo hai giai đoạn rõ ràng nhưng phải tách bạch service và kiến trúc ngay từ đầu để tránh nợ kỹ thuật khi mở rộng:
1. **Phase 1 — LINE Cá nhân (`line_personal`):** Cho phép sale/CSKH kết nối tài khoản LINE cá nhân vào Omni CRM (quét QR + xác thực PIN E2EE, nhận/gửi tin nhắn realtime, media, đồng bộ bạn bè/nhóm).
2. **Phase 2 — LINE Official Account (`line_oa`):** Kết nối kênh doanh nghiệp chính thống qua LINE Messaging API v2 (làm sau Phase 1, nhưng cần chốt docs và điểm gắn kết trong kiến trúc ngay từ đầu).

Câu hỏi kiến trúc cần quyết định:
1. Dùng thư viện nào và đặt runtime của **LINE Cá nhân** ở đâu (Go native trong `omni-core` hay tách Sidecar Service riêng)?
2. Tổ chức ranh giới dịch vụ và luồng dữ liệu như thế nào để cả **LINE Cá nhân (Phase 1)** và **LINE OA (Phase 2)** đồng bộ sạch vào `internal/channel` mà không tạo phụ thuộc chéo?

---

## 2. Các Phương Án Đã Cân Nhắc Cho LINE Cá Nhân (Phase 1)

### Phương án 1 — Dùng `sakura-rip/LineApiGo` hoặc `mopeneko/line-selfbot` nhúng trực tiếp vào `omni-core` (BỊ LOẠI)

Đã kiểm tra trực tiếp mã nguồn, metadata GitHub và Go Module Proxy vào ngày `2026-12-06`:

- **`github.com/sakura-rip/LineApiGo` (`github.com/sakura-rip/lineapigo`):**
  - Ngừng bảo trì hơn 5 năm (commit cuối `2021-06-14`, 26★, 17 file; README tự ghi `"Version 1.1 beta"`, `"Studying golang..."`).
  - **Không có License** (`License: None`) — rủi ro pháp lý nếu đưa vào sản phẩm thương mại.
  - Phụ thuộc `go 1.15` và `github.com/apache/thrift v0.13.0`; hardcode app version từ năm 2020 (`LITE 2.16.0` đã bị LINE khai tử, `IOS 11.4.1`, `MAC 6.6.0`, `CHROME 2.4.3`), endpoint cũ (`ga2.line.naver.jp`) và `FetchOps` cũ.
  - **Không hỗ trợ E2EE / Letter Sealing:** Toàn bộ chat 1-1 trên LINE cá nhân hiện đại mặc định bật Letter Sealing (X25519 + AES-256-GCM; nội dung nằm trong `Message.chunks`, không nằm ở `Message.text`), khiến thư viện này không thể giải mã hoặc gửi tin nhắn hợp lệ với tài khoản thật.
  - Thiếu media OBS, thiếu sticky proxy per-client, và lưu `context.Background()` ngay trong struct `LineClient` (vi phạm quy chuẩn context lifecycle của `omni-core`).

- **`github.com/mopeneko/line-selfbot`:**
  - Repository GitHub trả **`HTTP 404`** (đã xóa hoặc chuyển private), `proxy.golang.org/@latest` và `@v/v0.0.0-20220209104904-5a8f41048526.mod` đều trả **`HTTP 404`** — không thể `go get` hay kiểm toán mã nguồn. `pkg.go.dev` chỉ còn lưu bản index từ `2022-02-09` (trước các thay đổi TokenV3 và E2EE v2).

### Phương án 2 — Tự viết LINE client Go native từ đầu (BỊ HOÃN / KHÔNG CHỌN LÚC NÀY)

Tham chiếu tài liệu reverse-engineering mới như `c-ue/line-protocol-go` (tạo ngày `2026-12-02`, 0★ — là tài liệu đặc tả giao thức + scaffold nghiên cứu, chưa phải thư viện production):

- **Nhược điểm:** Phải tự xây và bảo trì toàn bộ tầng Apache Thrift Compact (`0x82`), giao thức LEGY, TokenV3 session login + PIN E2EE keychain exchange, E2EE v2 (X25519 + AES-GCM), HTTP/2 push connection, và LINE OBS E2EE media. Chi phí kỹ thuật ban đầu lớn và rủi ro chậm tiến độ mỗi khi LY Corp đổi app version hoặc E2EE handshake.

### Phương án 3 — Tách Sidecar Service `omni-gateway-line` dùng `@evex-dev/linejs` kết nối `omni-core` qua Connect-RPC / gRPC (ĐÃ CHỌN cho Phase 1)

Chạy một service TypeScript / Node 24 độc lập mang tên **`omni-gateway-line`** (bên ngoài binary Go `omni-core`), sử dụng thư viện `@evex-dev/linejs` (`evex-dev/linejs` trên GitHub):

- **Bằng chứng kiểm chứng thực tế (`2026-12-06`):**
  - Repository `evex-dev/linejs` có **504★**, giấy phép **MIT**, phát hành tích cực tới **`v3.6.13` (`2026-11-30`)** và commit cập nhật tới **`2026-12-01`** (liên tục vá E2EE group keys `9b3f3ee`, LEGY, OBS, HTTP/2 push).
  - Hỗ trợ đầy đủ các phần cốt lõi của LINE hiện đại: `DESKTOPWIN` / `DESKTOPMAC` / `ANDROIDSECONDARY` với TokenV3, `loginWithQR` có cả `onReceiveQRUrl` và `onPincodeRequest` (xác thực PIN 6 số E2EE), Letter Sealing E2EE (chat 1-1 & nhóm), OBS E2EE media upload/download, `BaseStorage` có thể cắm adapter ngoài, và `InitOptions.fetch` tùy biến để đi qua sticky SOCKS5/HTTP proxy.
- **Lợi ích tách service từ đầu:**
  1. **Cô lập blast radius:** Rủi ro crash của thư viện unofficial hoặc memory spike bên Node.js không kéo sập process CRM Go `omni-core`.
  2. **Tốc độ bảo trì:** Khi LY Corp thay đổi protocol/app version, chỉ cần nâng phiên bản `@evex-dev/linejs` và deploy lại `omni-gateway-line`, không làm chậm `go test -race ./...` hay CI của `omni-core`.
  3. **Mở đường thay thế về sau (Swappable Port):** Tương tự mô hình `WhatsAppGatewayPort` tại `internal/channel/infrastructure/whatsapp/port.go`, `omni-core` chỉ làm việc qua interface `LinePersonalGatewayPort`, nên tương lai nếu có thư viện Go native chuẩn vẫn hoán đổi adapter được mà không sửa Domain/Application/UI.

---

## 3. Quyết Định Cho LINE Official Account (Phase 2 — Go Native Trong `omni-core`)

Khác với LINE Cá nhân, **LINE Official Account (`line_oa`)** sử dụng **Messaging API v2** chính thống từ LY Corporation (HTTPS REST + Webhook JSON chuẩn kèm chữ ký HMAC-SHA256 `X-Line-Signature`):

- **Không cần sidecar Node.js:** Tích hợp **Go Native trực tiếp trong `omni-core`** (`internal/channel/infrastructure/lineoa/`), tương tự mô hình `zalo_oa`, `telegram_bot`, `whatsapp_cloud`, và `facebook` trong `internal/channel/interfaces/http/integrations/`.
- Tái sử dụng trọn vẹn port `OfficialInboundForwarder` (`internal/channel/domain/inbound/official_event.go`), mã hóa AES-256-GCM cho `channel_secret` / `channel_access_token`, và cơ chế tối ưu chi phí `replyToken` (miễn phí trong cửa sổ phản hồi) trước khi fallback sang Push message (tính quota).
- Tài liệu thiết kế chi tiết cho Phase 2 được chốt tại [`LINE-OA-OFFICIAL-API-SPEC.md`](../../contexts/02-channel/specs/LINE-OA-OFFICIAL-API-SPEC.md).

---

## 4. Ranh Giới Dịch Vụ & Sở Hữu Dữ Liệu (Service Boundaries)

```mermaid
flowchart LR
  UI["omni-web-next (CRM UI)"] -->|"REST API + Socket.IO"| CORE["omni-core (Go DDD Monolith)"]
  CORE -->|"PostgreSQL (Sessions AES-GCM, Egress, Messages)"| DB["Postgres 16"]
  CORE -->|"ReplyToken Cache / PubSub"| REDIS["Redis 7"]
  CORE -->|"Connect-RPC / gRPC (X-Internal-Gateway-Secret)"| GW["omni-gateway-line (Node 24 Sidecar, Stateless Disk)"]
  GW -->|"StreamEvents & SessionBlob Save/Load"| CORE
  GW -->|"LEGY HTTPS/H2 via Sticky Proxy (undici/socks)"| LINEP["LINE Unofficial Servers"]
  LINEOA["LINE Official Platform (Messaging API v2)"] -->|"Webhook HTTPS + X-Line-Signature"| CORE
  CORE -->|"Reply / Push / Media Content API"| LINEOA
```

### Bảng phân quyền sở hữu giữa các thành phần

| Thành phần | Công nghệ / Repo đề xuất | Sở hữu & Trách nhiệm | Không được phép làm |
| :--- | :--- | :--- | :--- |
| **`omni-core`** (`internal/channel`) | Go 1.26 + Connect-RPC + PostgreSQL + Redis | Source of Truth duy nhất cho `channel_accounts`, mã hóa/giải mã AES-256-GCM token & khóa E2EE, `egress_bindings` proxy, Conversation/Message/Media/DLQ, RBAC & tenant isolation, REST/WS cho Frontend, và toàn bộ tích hợp `line_oa` (Phase 2). | Không nhúng runtime Node.js hoặc phụ thuộc trực tiếp kiểu dữ liệu nội bộ của `@evex-dev/linejs` ở tầng Domain/Application. |
| **`omni-gateway-line`** | TypeScript + Node 24 (`@evex-dev/linejs` v3.6.x) — repo/container riêng | Giữ live client `@evex-dev/linejs` trong RAM, chạy QR/PIN handshake, giải mã/mã hóa Letter Sealing & OBS media qua sticky proxy, emit event chuẩn hóa về `omni-core`, implement `OmniEncryptedStorage` gọi vault trên `omni-core`. | **Stateless trên ổ đĩa** (không tự lưu file JSON phiên local ngoài Docker, không kết nối thẳng PostgreSQL, không nhận traffic công khai từ Internet hoặc từ `omni-web-next`). |
| **`omni-web-next`** | Next.js 16 / React 19 | Wizard kết nối `/channels/line` (QR + hiển thị PIN 6 số + chọn Sticky Proxy), cấu hình `/channels/line/oa` (Phase 2), Unified Inbox hiển thị badge kênh & tin nhắn. | Không gọi trực tiếp sang `omni-gateway-line`. |

---

## 5. Ràng Buộc Chống Xói Mòn & Điều Kiện Chuyển Đổi Về Sau

### 5.1 Ràng buộc bắt buộc khi triển khai
1. **Không mất khóa E2EE:** Mọi cập nhật từ `BaseStorage` của `@evex-dev/linejs` (`authToken`, `cert`, khóa Curve25519 1-1 và group shared keys) phải được đẩy về `omni-core` lưu vào PostgreSQL (mã hóa AES-256-GCM), đảm bảo container sidecar restart không làm mất khả năng giải mã chat cũ.
2. **Chống rò IP thật (Fail-closed Sticky Proxy):** Nếu tài khoản `line_personal` đã gắn `egress_bindings` mà proxy ở trạng thái `down` hoặc kết nối thất bại, `omni-gateway-line` **bắt buộc từ chối kết nối** (`PROXY_UNHEALTHY`), tuyệt đối không fallback sang IP gốc của server.
3. **Cố định Device Fingerprint:** Mỗi `channel_account` chốt một cặp `(device_type, app_version)` lúc tạo phiên QR (mặc định `DESKTOPWIN` hoặc `DESKTOPMAC`, thuộc nhóm `isV3Support = true`) và giữ nguyên qua mọi lần reconnect.
4. **Cổng giao tiếp trừu tượng trong `omni-core`:** Mọi use-case của `application/line` chỉ gọi qua `LinePersonalGatewayPort` để giữ ranh giới Clean Architecture.

### 5.2 Điều kiện cân nhắc viết lại driver Go native trong tương lai
Quyết định dùng sidecar Node 24 (`omni-gateway-line`) được rà soát lại chỉ khi **một trong hai** điều kiện sau xảy ra ổn định:
1. Quy mô tài khoản LINE Cá nhân đồng thời vượt **> 500 tài khoản online** khiến chi phí RAM của cụm Node sidecar trở thành nút thắt hạ tầng đo được.
2. Cộng đồng Go xuất hiện thư viện LINE unofficial có License thương mại rõ ràng (MIT/Apache/BSD), được bảo trì tích cực tối thiểu 6 tháng liên tục và hỗ trợ đầy đủ TokenV3 + Letter Sealing E2EE v2 + OBS media.

Khi đáp ứng điều kiện trên, chỉ cần thay adapter `grpc_client.go` trong `internal/channel/infrastructure/line/` bằng adapter Go native implements cùng `LinePersonalGatewayPort` mà không đổi REST API, schema DB hội thoại hay UI frontend.
