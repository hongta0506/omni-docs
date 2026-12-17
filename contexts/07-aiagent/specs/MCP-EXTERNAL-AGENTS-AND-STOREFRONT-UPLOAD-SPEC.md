# Đặc Tả Mở Chuẩn Kết Nối MCP Cho Mọi Agent, GoSO & Bộ Tool Upload Sản Phẩm Storefront

> **Mã tài liệu:** `SPEC-ARCH-MCP-EXT-002`  
> **Trạng thái:** APPROVED FOR IMPLEMENTATION (Wave 2: Phase M6 → M8)  
> **Kế thừa & Mở rộng:** [`./UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](./UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (`SPEC-ARCH-MCP-FULL-001`)  
> **Ma trận tổng thể:** [`../../../architecture/CRM-FUNCTION-AND-MCP-COVERAGE-MATRIX.md`](../../../architecture/CRM-FUNCTION-AND-MCP-COVERAGE-MATRIX.md)  
> **Ngày kiểm toán thực tế:** 2026-12-17 (đối soát trên `omni-core` `staging` `5c3beb53`, `omni-web-next` `main` `2a4b0d7e`, `goso` runtime, và Docker ProDesk/251)

---

## §1. Bối Cảnh & Kết Quả Kiểm Toán Thực Tế (2026-12-17)

Sau đợt triển khai Wave 1 (`M0–M5`), **Unified CRM MCP Server bằng Golang** trong `omni-core` (`pkg/mcp/`, `cmd/server/wire_mcp.go`, 10 Bounded Context providers) đã vận hành với **98 MCP tools**, **10 Resources** và **6 Prompts**. Tuy nhiên, kiểm toán mã nguồn thực tế cho thấy **3 nhóm khoảng trống lớn** khiến hệ thống chưa đạt mục tiêu *"bất kỳ agent nào (kể cả GoSO) cũng nối thẳng được"* và *"AI/Agent upload được sản phẩm hoàn chỉnh lên Storefront"*:

### §1.1 Khoảng Trống Kết Nối Agent & GoSO (Connectivity & Auth Gaps)
1. **External Agents không dùng được `X-API-Key` trên `/mcp/v1`:**
   - [`UnifiedMCPHTTPHandler.resolveAuth`](https://github.com/hongta0506/omni-core/blob/staging/internal/aiagent/interfaces/http/mcp_unified_handler.go) và `HTTPAuthMiddleware` (`pkg/httpserver/middleware.go`) hiện chỉ cho `ServiceSession` (`X-API-Key`) đi qua prefix `/api/service/`, còn `/mcp/v1` chỉ chấp nhận **User JWT** (15 phút) hoặc **`X-Omni-Delegation-Token`** (5 phút, nội bộ).
   - Mọi external MCP client (Claude Desktop, Cursor, Gemini CLI, n8n, LangChain, GoSO `mcp-http` dùng `Authorization: Bearer <token>`) không thể dùng Service API Key dài hạn (`omni_live_...`) để kết nối `/mcp/v1`.
2. **Thiếu chuẩn Streamable HTTP `2025-03-26` đầy đủ trên `/mcp/v1`:**
   - `UnifiedMCPHTTPHandler` mới đăng ký `POST /mcp/v1` và `GET /mcp/v1/tools`; chưa có `GET /mcp/v1` (SSE event stream), `DELETE /mcp/v1` (đóng session) và header `Mcp-Session-Id` — gây lỗi tương thích với nhiều MCP SDK chuẩn.
3. **Auto-Reply AI Agent trả lời khách hàng chưa nối MCP:**
   - `CopilotChatService` (AI Chat nhân viên CRM) chạy `runAgenticMCPLoop` nội bộ bằng ` ```mcp_call ` trong `omni-core`, nhưng [`GenerateReplyHandler`](https://github.com/hongta0506/omni-core/blob/staging/internal/aiagent/application/agent/commands/generate_reply.go) (AI Agent tự động trả lời khách trên Zalo, Facebook, Telegram, Email, Webchat) chưa có tool-calling loop, chưa được cấp `authorizedTools` và chưa hỗ trợ cấu hình allowlist tool theo từng AI Agent.
4. **GoSO Bridge & Connector chưa đồng bộ:**
   - `GOSOBridgeServer` (`goso/gateway/internal/serve/bridge_server.go`) bỏ qua `msg.GetMetadata()` (`mcp_endpoint`, `mcp_delegation_token`), còn phía runtime `omni-goso` trên ProDesk/`251` chưa bật `GOSOCRM_API_URL` / `mcp-http` connector.

### §1.2 Khoảng Trống Nghiệp Vụ Storefront Product Upload & Execution Parity
Trên tổng **~1,289+ HTTP route patterns** across 10 BCs, 98 tools hiện tại mới phủ tập tác vụ đọc/giao dịch cơ bản:
1. **Thiếu toàn bộ chuỗi MCP tools Upload & Quản lý Sản phẩm Storefront:**
   - Hiện `deal` mới có đúng 1 tool đọc sản phẩm: `crm_deal_search_products_stock`.
   - **Thiếu hoàn toàn:** Upload ảnh/media sản phẩm (`POST /api/v1/media/upload`), tạo/sửa/xóa sản phẩm (`POST/PUT/DELETE /api/v1/products`, `PUT /api/v1/catalog/products/{id}` gồm `images[]`, SEO, slug, salePrice), publish/unpublish sản phẩm lên storefront (`/api/v1/catalog/products/{id}/{publish,unpublish}`), CRUD danh mục (`/api/v1/catalog/categories*`), chỉnh tồn kho warehouse & pricebook (`/api/v1/products/stocks*`, `/api/v1/pricebook*`), và sync/bulk-import WordPress/Pancake.
   - Đáng chú ý, ở chính HTTP handler `internal/deal/interfaces/http/products_handler.go`, hai endpoint `POST /api/v1/products/bulk-import` và `POST /api/v1/products/categories` hiện vẫn trả `503 ... service unavailable`.
2. **Thiếu MCP tools Storefront nâng cao:** tạo đơn từ chat (`/api/v1/storefront/admin/orders/from-chat`), gửi QR thanh toán vào chat (`send-qr-chat`), vận chuyển/vận đơn COD (`shipping_handler.go`), CRUD trang tĩnh storefront (`/api/v1/storefront/admin/content/pages*`), cấu hình `order-sources` & `payment-methods`.
3. **Tool ghi hiện tại chưa nối thực thi kênh thật (DB-only caveats):**
   - `PostgresMCPConversationPorts.SendMessage` mới `INSERT INTO messages (..., status='queued')` vào DB, **chưa** đẩy sang outbound dispatcher gửi ra Zalo/FB/TG/Email thật.
   - `PostgresMCPConversationPorts.SyncHistory` mới đếm số dòng DB, **chưa** gọi channel history sync worker thật.

---

## §2. Thiết Kế Phase M6 — Mở Chuẩn MCP Cho Mọi Agent & GoSO

### §2.1 Streamable HTTP `2025-03-26` + Multi-Credential Auth (`M6-1`)
1. **Routes chuẩn hóa trên `UnifiedMCPHTTPHandler`:**
   - `POST /mcp/v1` (và alias `/mcp`): JSON-RPC 2.0 (`initialize`, `notifications/initialized`, `ping`, `tools/list`, `tools/call`, `resources/*`, `prompts/*`).
   - `GET /mcp/v1` (và `/mcp`): trả `text/event-stream` SSE stream gắn `Mcp-Session-Id` để tương thích tuyệt đối với Claude Desktop / Cursor / `goso-mcp-http` / OpenAI & LangChain MCP adapters (hoặc đóng stream sạch theo heartbeat).
   - `DELETE /mcp/v1` (và `/mcp`): hủy session theo `Mcp-Session-Id`.
   - Giữ `GET /mcp/v1/tools` cho discovery REST có phân trang.
2. **Thứ tự giải mã Credential (`resolveAuth` fail-closed):**
   - **Ưu tiên 1 (`X-Omni-Delegation-Token`):** Token nội bộ 5 phút do `CopilotChatService` / `GenerateReplyHandler` cấp (`auth_mode = "delegated_user"` hoặc `"agent_runtime"`).
   - **Ưu tiên 2 (`X-API-Key` hoặc `Authorization: Bearer omni_live_...`):** Tra cứu `ServiceCredential` qua `ServiceSession` (mở prefix `/mcp/` trong `pkg/httpserver/middleware.go` cho API Key hợp lệ!). Map sang `ExecutionContext{TenantID, UserID, Role: "service_agent", Scopes, AutonomyCap, AuthMode: "service_key"}`.
   - **Ưu tiên 3 (`Authorization: Bearer <User JWT>` / Cookie):** User session JWT chuẩn (`auth_mode = "delegated_user"`).
   - **Chống Tenant Spoofing:** Mọi tham số `tenant_id` / `org_id` trong body hoặc args khác với tenant của credential đều bị từ chối với `SECURITY_POLICY_VIOLATION` + `LogAudit`.

### §2.2 Auto-Reply AI Agent Tool Loop & GoSO Bridge (`M6-2`)
1. **Auto-Reply AI Agent (`GenerateReplyHandler`):**
   - Bổ sung cột `allowed_mcp_tools JSONB NOT NULL DEFAULT '[]'` và `mcp_autonomy_cap VARCHAR(16) NOT NULL DEFAULT 'T0'` trên bảng `ai_agents` (migration mới `000184+`).
   - Khi `agent` có cấu hình `allowed_mcp_tools` không rỗng, `GenerateReplyHandler` lọc subset tool (`<= maxAllowed`, chỉ cho phép tối đa `T1` nếu `mcp_autonomy_cap = 'T1'`, chặn tuyệt đối `T2`/`T3` tự chạy khi chat tự động với khách nếu không có duyệt), chạy tối đa `3` vòng `runAgenticMCPLoop` (tối đa `4` tool calls/lượt) trước khi trả câu trả lời cuối cho khách.
2. **Hợp đồng GoSO (`goso` gateway):**
   - Hỗ trợ 2 chế độ cho GoSO:
     - **Chế độ Bridge (`GOSOBridgeServer`):** khi `omni-core` gọi `GenerateReply`/`StreamReply`, `omni-core` điều phối `runAgenticMCPLoop` tập trung (đã hoạt động cho Copilot, mở rộng sang Auto-Reply).
     - **Chế độ Standalone Agent (`goso/gateway/internal/connector/mcp.go`):** GoSO cấu hình `GOSOCRM_API_URL=http://omni-core:8080/mcp/v1`, `GOSOCRM_TRANSPORT=mcp-http`, `BearerToken = omni_live_<api_key>` để GoSO cron/team/workflow gọi CRM MCP độc lập.

---

## §3. Thiết Kế Phase M7 — Bộ MCP Tools Storefront Product Upload, Shipping & Real Dispatch

### §3.1 8 Tools Mới Cho Storefront Product Upload & Catalog (`M7-1`)

| Tool Name | BC | RiskTier | Scope | Backing Service / Route | Mục Đích Chính |
|---|---|---|---|---|---|
| `crm_conversation_upload_media` | `conversation` | `T1` | `media:write` | `media_handler.go` storage + SSRF HTTP fetch | Upload ảnh/tệp từ `source_url` hoặc `base64_data` -> trả `/api/v1/media/files/...` URL |
| `crm_deal_get_product_detail` | `deal` | `T0` | `deal:read` | `GET /api/v1/catalog/products/{id}` | Xem chi tiết SKU, giá, salePrice, `images[]`, category, SEO, status |
| `crm_deal_create_product` | `deal` | `T1` | `deal:write` | `POST /api/v1/products` | Tạo mới sản phẩm CRM (SKU, name, price, costPrice, initialStock, category, description) |
| `crm_deal_update_product` | `deal` | `T1` | `deal:write` | `PUT /api/v1/products/{id}` + `catalog/products/{id}` | Cập nhật giá, giá khuyến mãi, `images[]`, `description`, `slug`, `seoTitle`, `seoDescription`, `isPublic` |
| `crm_deal_publish_product` | `deal` | `T2` | `deal:write` | `POST /api/v1/catalog/products/{id}/{publish,unpublish}` | Đẩy sản phẩm lên Storefront hoặc gỡ xuống (yêu cầu HITL duyệt) |
| `crm_deal_list_categories` | `deal` | `T0` | `deal:read` | `GET /api/v1/catalog/categories` | Liệt kê cây danh mục storefront (id, parentId, slug, name, depth) |
| `crm_deal_manage_category` | `deal` | `T1` | `deal:write` | `POST/PUT /api/v1/catalog/categories*` | Tạo/cập nhật/chuyển cấp danh mục sản phẩm storefront |
| `crm_deal_adjust_stock_or_pricebook` | `deal` | `T2` | `deal:write` | Warehouse stock + `pricebooks` domain | Cập nhật tồn kho theo kho hoặc điều chỉnh giá bảng giá (`T2` HITL) |
| `crm_deal_sync_or_import_products` | `deal` | `T2` | `deal:write` | `POST /api/v1/products/sync/run` + `bulk-import` | Đồng bộ từ WordPress/Pancake hoặc import lô nhiều sản phẩm lên storefront |

> **Ràng buộc HTTP Song Song:** Trong `internal/deal/interfaces/http/products_handler.go`, thay thế stub `503` của `POST /api/v1/products/bulk-import` và `POST /api/v1/products/categories` bằng command handler thật gọi cùng service với `catalog_admin_handler` & `CreateProductHandler`.

### §3.2 5 Tools Mới Storefront Shipping/Pages & Nâng Cấp Thực Thi Thật (`M7-2`)

| Tool Name | BC | RiskTier | Scope | Mục Đích |
|---|---|---|---|---|
| `crm_storefront_create_order_from_chat` | `storefront` | `T2` | `storefront:write` | Tạo đơn storefront trực tiếp từ cuộc hội thoại & danh sách SKU (`/api/v1/storefront/admin/orders/from-chat`) |
| `crm_storefront_send_payment_qr` | `storefront` | `T1` | `storefront:write` | Sinh & gửi mã VietQR thanh toán đơn hàng vào đoạn chat khách (`/send-qr-chat`) |
| `crm_storefront_manage_shipping` | `storefront` | `T0`/`T2` | `storefront:write` | Tính phí vận chuyển, tạo/hủy vận đơn ĐVVC, ghi nhận thu hộ COD (`shipping_handler.go`) |
| `crm_storefront_manage_admin_page` | `storefront` | `T1`/`T2` | `storefront:write` | Tạo/sửa/publish/unpublish trang tĩnh Storefront (`/api/v1/storefront/admin/content/pages*`) |
| `crm_storefront_update_order_payment_sources` | `storefront` | `T2` | `storefront:write` | Bật/tắt/cập nhật cấu hình nguồn đơn hoặc cổng thanh toán storefront (không trả secret) |

**Nâng cấp 2 port DB-only hiện tại sang thực thi thật:**
- `PostgresMCPConversationPorts.SendMessage`: nối với **Outbound Message Dispatcher** (NSQ / Channel HTTP Gateway adapter) để sau khi `INSERT messages`, tin nhắn được phát thật ra Zalo / Facebook / Telegram / Email / LINE / WhatsApp / Webchat (không dừng ở `status='queued'` nằm yên trong DB).
- `PostgresMCPConversationPorts.SyncHistory`: nối với **Conversation History Sync Command** để kích hoạt kéo lịch sử tin nhắn thực từ kênh ngoài.

---

## §4. Thiết Kế Phase M8-FE — UI Kết Nối Agent Ngoài, Allowlist & Preview Upload Sản Phẩm (`omni-web-next`)

1. **Trang `/settings/api` (hoặc tab MCP Connection trong `/ai/goso`):**
   - Hiển thị Endpoint chuẩn (`https://<crm-domain>/mcp/v1`), danh sách Service API Keys (`omni_live_...`), nút copy nhanh JSON config cho **Claude Desktop**, **Cursor**, **Gemini CLI** và **GoSO Connector** (`mcp-http` + Bearer token).
2. **Trang `/ai/agents/[id]/tools`:**
   - Cho phép admin bật/tắt `allowed_mcp_tools[]` theo từng nhóm BC (`deal`, `storefront`, `customer`, `conversation`...), chọn `mcp_autonomy_cap` (`T0 Read-Only` / `T1 Safe-Write`) cho từng Auto-Reply AI Agent.
3. **Copilot Chat HITL Card cho Storefront Product Upload:**
   - Mở rộng `CopilotProposalCard` hiển thị ảnh thumbnail preview, SKU, giá bán/giá khuyến mãi, danh mục và slug khi AI đề xuất `crm_deal_create_product` / `crm_deal_update_product` / `crm_deal_publish_product`.

---

## §5. Bảng Theo Dõi Issues Đồng Bộ GitHub & GitLab

Các issues cho Wave 2 (`M6–M8`) đã được hoàn tất và đóng đồng bộ trên cả GitHub (`hongta0506/omni-core`, Project #11 `Omni — Delivery Sprint Board` — `Done`) và GitLab (`hong.taxuan/omni-core`, `hong.taxuan/omni-web-next` — label `Done`):

| Phase | Phạm Vi | GitHub Issue (`hongta0506/omni-core`) | GitLab Issue (`hong.taxuan/*`) | Trạng Thái |
|---|---|---|---|---|
| **M6-1** | Streamable HTTP `GET/DELETE /mcp/v1` + `X-API-Key` Auth cho mọi agent | [#2513](https://github.com/hongta0506/omni-core/issues/2513) | [omni-core#66](https://gitlab.com/hong.taxuan/omni-core/-/work_items/66) | Done |
| **M6-2** | Auto-Reply AI Agent MCP Loop + `allowed_mcp_tools` + GoSO connector | [#2514](https://github.com/hongta0506/omni-core/issues/2514) | [omni-core#67](https://gitlab.com/hong.taxuan/omni-core/-/work_items/67) | Done |
| **M7-1** | Storefront Product Upload, Media Upload, Categories, Stock/Pricebook & Bulk Import | [#2515](https://github.com/hongta0506/omni-core/issues/2515) | [omni-core#68](https://gitlab.com/hong.taxuan/omni-core/-/work_items/68) | Done |
| **M7-2** | Storefront Shipping/Pages/From-Chat + Real Dispatch cho `SendMessage`/`SyncHistory` | [#2516](https://github.com/hongta0506/omni-core/issues/2516) | [omni-core#69](https://gitlab.com/hong.taxuan/omni-core/-/work_items/69) | Done |
| **M8-FE** | Next.js UI: MCP Setup Guide, Agent Tool Allowlist & Product Upload Preview | — *(mirror frozen Vue)* | [omni-web-next#864](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/864) | Done |
