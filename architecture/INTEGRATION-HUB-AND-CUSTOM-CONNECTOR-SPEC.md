# Đặc Tả Kiến Trúc & Giao Diện Hybrid Integration Hub (ERP · Carrier · Custom Connector)

> **Mã tài liệu:** `SPEC-ARCH-INTEGRATION-HUB-001`  
> **Trạng thái:** APPROVED FOR IMPLEMENTATION (2026-12-07)  
> **Phạm vi:** Shared Kernel (`pkg/fieldmap/`, `pkg/httpclient/ssrf.go`) · `omni-core` (`BC 5 deal`, `BC 8 serviceapi`, `BC 9 storefront`) · `omni-web-next` (`/settings/integrations`) · `omni-web` Vue (`#251` parity).  
> **Tài liệu liên quan:**
> - [`../contexts/09-storefront/specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](../contexts/09-storefront/specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md) (`SPEC-STOREFRONT-ECOM-FLOW-001` — `CarrierAdapter`)
> - [`../contexts/05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md`](../contexts/05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md) (`SPEC-DEAL-ERP-INVENTORY-001` — `ERPInventoryAdapter`)
> - [`../contexts/09-storefront/specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md`](../contexts/09-storefront/specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md) (`SPEC-ECOM-QR-SALES-INV-001`)
> - [`./CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](./CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md) · [`./NEXTGEN-GOLANG-DDD-SPEC.md`](./NEXTGEN-GOLANG-DDD-SPEC.md) · [`./FRONTEND-NAV-LAYOUT-SPEC.md`](./FRONTEND-NAV-LAYOUT-SPEC.md)

---

## §1. Thiết Kế Layout Trực Quan Đã Duyệt

### §1.1 Trung Tâm Tích Hợp (`/settings/integrations`) — Catalog 3 Tầng

![Trung tâm Tích hợp (/settings/integrations): KPI Ribbon, Tab 4 nhóm, Connector Cards Native vs Custom API + SSRF Guard](./assets/integration-hub-catalog.jpg)

### §1.2 Custom Connector Studio — Visual 2-Way Field & Status Mapping + Live Dry-Run Sandbox

![Custom Connector Studio: Tab Endpoint/Auth, Bảng Visual Field & Status Mapping 2 chiều và Live Dry-Run Sandbox](./assets/integration-hub-mapper-sandbox.jpg)

> **Quy tắc giữ ngân sách UI (`FRONTEND-NAV-LAYOUT-SPEC.md`):** Nâng cấp trực tiếp trên route `/settings/integrations` bằng hệ thống Tab + Studio Drawer/Sub-route, **không thêm mục điều hướng top-level mới**, giữ nguyên `measured.items === 37` của `ci-local.sh` trên `omni-web-next` và giữ nguyên bố cục navigation hiện tại của Vue `omni-web` (`#251`). Toàn bộ chuỗi hiển thị trên UI đi qua `useI18n()`.

---

## §2. Kiến Trúc Hybrid 3 Tầng (Zero Rework Với `CarrierAdapter` & `ERPInventoryAdapter`)

Mô hình **Hybrid 3 Tầng** giải quyết trọn vẹn 2 nhóm khách hàng mà không phải viết lại code adapter sẵn có:

```mermaid
flowchart TB
    HUB["Integration Hub UI (/settings/integrations)"] -->|"Catalog, Auth Schema, Field Mapping, Dry-Run"| API["Integration Hub API (omni-core HTTP Handlers)"]
    API --> CFG["Custom Connector Store & AES-256-GCM Credentials"]
    API --> SANDBOX["Dry-Run Sandbox Executor (SSRF Guard + Sanitize)"]

    SHIP_PORT["BC 9 CarrierAdapter Port (#2058)"] --> NAT_CAR["Native Carriers (GHN, GHTK, Viettel Post, Self)"]
    SHIP_PORT --> CUS_CAR["CustomHTTPCarrierAdapter (Phase H2)"]

    ERP_PORT["BC 5 ERPInventoryAdapter Port (#2059)"] --> NAT_ERP["Native ERPs (KiotViet, Pancake, Sapo, Nhanh.vn)"]
    ERP_PORT --> CUS_ERP["CustomHTTPERPAdapter (Phase H2)"]

    CUS_CAR --> MAP["Shared Kernel pkg/fieldmap (Declarative JSONPath + Transform)"]
    CUS_ERP --> MAP
    SANDBOX --> MAP

    MAP --> SSRF["pkg/httpclient.Guard (HTTPS + Block Private/Loopback/Metadata IP)"]
    SSRF --> EXT["External ERP / Custom Carrier / Enterprise API"]
    EXT -->|"Inbound Webhook (HMAC)"| WH["POST /api/v1/webhooks/custom/{connector_id}/{tenant_id}"]
    WH --> MAP
```

| Tầng | Đối tượng phục vụ | Cơ chế hoạt động | Giá trị cốt lõi |
|---|---|---|---|
| **Tầng 1 — Native Connectors** | 85% shop SME dùng GHN, GHTK, Viettel Post, KiotViet, Pancake POS, Sapo, Nhanh.vn | Adapter Go viết sẵn xử lý OAuth2/JWT, **chuẩn hóa địa chỉ 3 cấp** & **state machine**. Backend trả `credential_schema` để UI sinh form động + nút `[Test kết nối]` + Business Mapping (Kho ↔ Kho, SKU ↔ Barcode) | Cấu hình xong trong **2 phút**, không cần biết JSON |
| **Tầng 2 — Universal Custom Connector** | 15% khách Enterprise (SAP, Fast, Bravo, ERP tự viết) hoặc chành xe / ship địa phương | Cắm 2 adapter đặc biệt (`CustomHTTPCarrierAdapter`, `CustomHTTPERPAdapter`) vào đúng interface Go hiện có. Admin cấu hình `Base URL` + `Auth` + `Endpoints` + **Bảng Visual Field & Status Mapping** + **Dry-Run Sandbox** | Tự tích hợp hãng mới **không cần đợi dev sửa code** |
| **Tầng 3 — Hub Observability & DLQ** | Vận hành / Ops / IT | KPI card trạng thái (`Healthy`, `Token Expired`, `DLQ Count`), lịch sử gọi API gần nhất (`connector_test_runs`), nút Retry DLQ | Phát hiện lỗi sớm, không rớt đơn/lệch kho âm thầm |

---

## §3. Shared Kernel `pkg/fieldmap/` (Declarative Mapping Engine — Zero `eval`)

Đặt tại `omni-core/pkg/fieldmap/` (thuần Go stdlib, **tuyệt đối không nhúng JS/Lua `eval`** gây rủi ro RCE hoặc OOM):

### §3.1 Cấu Trúc Luật Mapping (`MappingRule`)

```go
package fieldmap

type Direction string

const (
    DirOutboundRequest Direction = "outbound_request" // Omni Canonical DTO -> External API JSON Request
    DirInboundResponse Direction = "inbound_response" // External API JSON Response -> Omni Canonical DTO
    DirWebhookInbound  Direction = "webhook_inbound"  // External Webhook Payload -> Omni Event
)

type MappingRule struct {
    OmniField     string            `json:"omni_field"`
    ExternalPath  string            `json:"external_path"`            // JSONPath an toàn, vd: "$.data.bill_no"
    Direction     Direction         `json:"direction"`
    Transform     string            `json:"transform"`                // Whitelist thuần Go
    TransformArgs map[string]string `json:"transform_args,omitempty"` // format ngày, delimiter, constant
    DefaultValue  any               `json:"default_value,omitempty"`
    Required      bool              `json:"required"`
}
```

### §3.2 Whitelist Transform An Toàn & Schema Chuẩn Cột Trái

- **Whitelist Transforms được phép:**
  - Kiểu số & tiền: `direct`, `to_string`, `to_int`, `to_int64`, `multiply_100`, `multiply_1000`, `divide_100`, `default_value`
  - Chuỗi & địa chỉ: `trim`, `trim_phone`, `upper`, `lower`, `strip_diacritics`, `concat`
  - Thời gian & trạng thái: `date_parse`, `enum_map` *(tra bảng `connector_status_mappings`)*
- **Canonical Omni Schemas cố định (hiển thị dạng dropdown ở cột trái UI):**
  - **Custom Carrier (`quote`, `create_shipment`, `cancel`, `webhook_in`):** `order.code`, `order.cod_amount_minor`, `order.weight_gram`, `receiver.name`, `receiver.phone`, `receiver.province`, `receiver.district`, `receiver.ward`, `receiver.address_line`, `items[].sku`, `items[].name`, `items[].qty`, `tracking_number`, `shipping_fee_minor`, `label_url`, `fulfillment_status`, `occurred_at`.
  - **Custom ERP (`fetch_stock`, `push_stock_delta`, `webhook_stock`):** `warehouse.external_id`, `product.external_id`, `product.sku`, `product.name`, `stock.quantity`, `stock.qty_delta`, `product.cost_price_minor`, `product.retail_price_minor`, `updated_at`.

---

## §4. Thiết Kế Schema PostgreSQL & Guardrails Bảo Mật (`pkg/migrate/migrations/`)

Mọi bảng cô lập theo `tenant_id` (Zero Cross-BC Foreign Keys):

1. **`custom_connector_profiles`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `category TEXT NOT NULL CHECK (category IN ('carrier','erp'))`, `connector_key TEXT NOT NULL`, `display_name TEXT NOT NULL`, `base_url TEXT NOT NULL`, `auth_type TEXT NOT NULL CHECK (auth_type IN ('none','api_key_header','bearer','basic','oauth2_client_credentials'))`, `encrypted_credentials_json BYTEA NOT NULL` *(AES-256-GCM)*, `endpoints_json JSONB NOT NULL` *(map `action_name` → `{ method, path, static_headers, token_endpoint? }`)*, `webhook_secret TEXT NOT NULL DEFAULT ''`, `timeout_ms INT NOT NULL DEFAULT 10000 CHECK (timeout_ms BETWEEN 1000 AND 15000)`, `active_revision INT NOT NULL DEFAULT 1`, `is_active BOOLEAN NOT NULL DEFAULT FALSE`, `last_health_status TEXT NOT NULL DEFAULT 'unknown'`, `last_health_at TIMESTAMPTZ NULL`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
   - `UNIQUE (tenant_id, connector_key)`.
2. **`connector_field_mappings`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `connector_id UUID NOT NULL REFERENCES custom_connector_profiles(id) ON DELETE CASCADE`, `revision INT NOT NULL`, `action_name TEXT NOT NULL`, `rules_json JSONB NOT NULL`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
   - Index `(tenant_id, connector_id, action_name, revision DESC)`.
3. **`connector_status_mappings`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `connector_id UUID NOT NULL REFERENCES custom_connector_profiles(id) ON DELETE CASCADE`, `external_status TEXT NOT NULL`, `omni_status TEXT NOT NULL`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
   - `UNIQUE (connector_id, external_status)`.
4. **`connector_test_runs`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `connector_id UUID NOT NULL REFERENCES custom_connector_profiles(id) ON DELETE CASCADE`, `action_name TEXT NOT NULL`, `status TEXT NOT NULL CHECK (status IN ('passed','failed','ssrf_blocked'))`, `http_status INT NOT NULL DEFAULT 0`, `latency_ms INT NOT NULL DEFAULT 0`, `masked_request_json JSONB`, `raw_response_excerpt TEXT NOT NULL DEFAULT ''`, `mapped_output_json JSONB`, `error_message TEXT NOT NULL DEFAULT ''`, `actor_id UUID NOT NULL`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.

### §4.1 Bảo Mật Chống SSRF & Rò Rỉ Secret (`pkg/httpclient.Guard`)

1. **SSRF Guard kép:** Mọi `base_url` / `token_endpoint` nhập từ UI đều bị kiểm tra qua `pkg/httpclient.Guard{AllowLoopback: false}` (`omni-core-clean/pkg/httpclient/ssrf.go`) tại **lúc lưu cấu hình** VÀ ngay **bên trong custom `DialContext`** lúc chạy HTTP request (chống DNS rebinding vào `127.0.0.1`, RFC1918 `10.x`/`172.16.x`/`192.168.x`, link-local, Docker container nội bộ như `goso:8088`, hay Cloud metadata `169.254.169.254`). Lỗi trả HTTP `400` với code `SECURITY_SSRF_BLOCKED`. Production chỉ cho phép `https://`.
2. **Redact Secret:** Các endpoint đọc config, Dry-Run response và `connector_test_runs` tự động thay thế (`***`) mọi giá trị trong `Authorization`, `X-Api-Key`, `client_secret`, `password`.
3. **Timeout, Size Cap & DLQ:** Ép `timeout <= 15s`, `io.LimitReader(body, 2<<20)` (tối đa `2MB`), bọc retry/circuit breaker qua `pkg/resilience.ExecuteWithRetry`; job đồng bộ thật quá hạn đẩy vào `system_outbound_dlq`.

---

## §5. Hợp Đồng REST API & Luồng UI (Next.js & Vue Parity)

### §5.1 REST API (`PageResult[T]`, Zero `map[string]any`)

| Method & Route | Chức năng |
|---|---|
| `GET /api/v1/integrations/catalog` | Danh mục gộp Native Connectors (kèm `credential_schema`, health) + Custom Connectors + KPI summary |
| `GET/POST /api/v1/integrations/custom-connectors?page=&page_size=&category=` | Danh sách phân trang (`PaginationParam` → `PageResult[T]`) & tạo mới profile (validate SSRF trước khi lưu) |
| `PATCH/DELETE /api/v1/integrations/custom-connectors/{id}` | Sửa endpoint/auth, bật/tắt `is_active` hoặc xóa profile |
| `GET/PUT /api/v1/integrations/custom-connectors/{id}/mappings` | Đọc/lưu bảng `MappingRule` theo `action_name` và tăng `revision` |
| `GET/PUT /api/v1/integrations/custom-connectors/{id}/status-mappings` | Đọc/lưu ánh xạ `external_status -> omni_status` |
| `POST /api/v1/integrations/custom-connectors/{id}/dry-run` | Thực thi thử với payload 1 đơn/SKU mẫu (không ghi đơn/tồn kho), trả `{ request, rawResponse, mappedOutput, validationErrors, latencyMs }` |
| `GET /api/v1/integrations/custom-connectors/{id}/runs?page=&page_size=` | Lịch sử các lần test Sandbox & runs gần nhất (`PageResult[T]`) |
| `POST /api/v1/webhooks/custom/{connector_id}/{tenant_id}` | Webhook công khai nhận cập nhật từ ERP/Ship ngoài (verify HMAC trước khi chạy `pkg/fieldmap`) |

### §5.2 Quy Tắc UI 5 Trạng Thái (`omni-web-next` & `omni-web` Vue)
- **Loading State:** Skeleton trên Catalog grid, Mapping table & Sandbox console.
- **Empty State:** Icon + hướng dẫn + nút `[+ Thêm Custom Connector]` rõ ràng khi chưa có kết nối tùy chỉnh.
- **Error State:** Hiển thị chính xác mã lỗi (`SECURITY_SSRF_BLOCKED`, `401 Unauthorized`, `422 Thiếu mapping trường bắt buộc`), giữ nguyên draft người dùng đang nhập để sửa lại ngay.
- **Active State:** Cards hiển thị trạng thái kết nối, latency, số lượng field đã map, pill `HTTPS · SSRF Guard ✓`.
- **In-Action State:** Spinner + khóa bấm đúp (`inFlight` Set) khi chạy `Dry-Run`, `Test`, `Lưu & Kích hoạt`; `ConfirmDialog` (`useConfirm` / `v-dialog`) trước khi xóa connector hoặc tắt connector đang gắn làm mặc định.

---

## §6. Phân Rã Issue & Ma Trận Kiểm Thử Bắt Buộc

| Phase | Repo & Board | Phạm vi chính | Theo dõi |
|---|---|---|---|
| **Phase H1** | `omni-core` (Project #11 → `Todo`) | `pkg/fieldmap/`, DB Migrations, Catalog + Custom CRUD, SSRF Guard & Dry-Run Sandbox API | [`hongta0506/omni-core#2120`](https://github.com/hongta0506/omni-core/issues/2120) |
| **Phase H2** | `omni-core` (Project #11 → `Todo`) | `CustomHTTPCarrierAdapter` + `CustomHTTPERPAdapter` + HMAC Webhook + `ExecuteWithRetry`/DLQ | [`hongta0506/omni-core#2121`](https://github.com/hongta0506/omni-core/issues/2121) |
| **Phase H3** | `omni-web-next` (`Development` → `Todo`) | Hybrid Hub `/settings/integrations`, Schema-Driven Forms, Visual Mapper & Dry-Run Sandbox (`<= 350L/file`, giữ 37 mục nav) | [`omni-web-next#796`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/796) |
| **Phase H4** | `omni-web` (Project #11 → `Todo`) | Vue 3.5 + Vuetify 4 (`hsLight`) Integration Hub & Studio parity (`#251` layout, `< 500L/SFC`) | [`hongta0506/omni-web#282`](https://github.com/hongta0506/omni-web/issues/282) |

### Ma Trận Kiểm Thử Bắt Buộc (8 Kịch Bản Cốt Lõi)
1. **SSRF Block:** Nhập `http://127.0.0.1:8088`, `http://goso:8088`, `http://169.254.169.254`, `http://10.0.0.5` → từ chối `400 SECURITY_SSRF_BLOCKED` ở cả CRUD lẫn Dry-Run Dialer.
2. **JSONPath & Whitelist Transform (`pkg/fieldmap`):** Kiểm chứng `direct`, `to_int64`, `multiply_1000`, `trim_phone`, `strip_diacritics`, `enum_map`, và chặn mọi transform ngoài whitelist.
3. **Required Field Missing:** Response thiếu field `Required: true` → Sandbox báo lỗi schema chi tiết theo từng đường dẫn, `validationErrors` không rỗng.
4. **Secret Redaction:** `masked_request_json` và response API không bao giờ chứa plaintext API Key / Bearer Token / OAuth2 Secret.
5. **Custom Carrier Round-Trip (`Phase H2`):** Gọi `CalculateFee` & `CreateShipment` qua `CustomHTTPCarrierAdapter` trả đúng `ServiceQuote` / `ShipmentResult` cho `StorefrontOrders`.
6. **Custom ERP Round-Trip (`Phase H2`):** Gọi `FetchCatalogAndStock` & `PushStockDelta` qua `CustomHTTPERPAdapter` cập nhật đúng `inventory_movements`.
7. **Inbound Webhook HMAC Verification:** Sai chữ ký → `401`, không chạy `pkg/fieldmap`; đúng chữ ký + mapping `PICKED -> picked_up` → cập nhật đúng `storefront_shipments` / `storefront_orders`.
8. **Resilience & DLQ:** Endpoint ngoài timeout `> 15s` hoặc HTTP `503` → retry backoff tối đa -> đẩy `system_outbound_dlq` & ghi log lỗi trên `connector_test_runs`.
