# Đặc Tả Đồng Bộ Tồn Kho & Giá Vốn Đa ERP (Multi-ERP Inventory & COGS Sync)

> **Mã tài liệu:** `SPEC-DEAL-ERP-INVENTORY-001`  
> **Bounded Context sở hữu:** `internal/deal` (`BC 5` — `product`, `stock`, `erp`)  
> **Trạng thái:** DESIGN APPROVED — READY FOR PHASE E4  
> **Ngôn ngữ tài liệu:** Tiếng Việt (mã định danh, SQL, Go package, HTTP route, status giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](../../09-storefront/specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md) (`SPEC-STOREFRONT-ECOM-FLOW-001`)
> - [`VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md`](../../09-storefront/specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md) (`SPEC-ECOM-QR-SALES-INV-001` — Thư viện `pkg/vietqr`, chốt đơn Sales gửi QR & Saga giữ/trừ/hoàn tồn kho)
> - [`INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md`](../../../architecture/INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md) (`SPEC-ARCH-INTEGRATION-HUB-001` — Hybrid Integration Hub & Custom HTTP ERP Adapter + Visual Field Mapper)
> - [`BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md`](../../09-storefront/specs/BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md) (`SPEC-BACKOFFICE-OPS-PNL-001`)
> - [`NEXTGEN-GOLANG-DDD-SPEC.md`](../../../architecture/NEXTGEN-GOLANG-DDD-SPEC.md) · [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)

---

## 1. Tổng Quan & Kế Thừa Nền Tảng Hiện Hữu (`internal/deal`)

Trong `omni-core`, `BC 5 internal/deal` đã có sẵn các mảnh nền tảng quan trọng:
- **Sản phẩm & Giá vốn (`internal/deal/domain/product/product_entity.go`):** Thực thể `Product` đã mang `price int64`, **`costPrice int64` (COGS)**, `stockQuantity int32`, `externalID`, `source`.
- **Tồn kho khả dụng & Giữ chỗ (`internal/deal/domain/stock/available.go` & `000095_stock_reservations.up.sql`):** `AvailableStock` đã thực thi công thức **`Available = Quantity (warehouse_stocks) - Held (SUM live reservations)`**.
- **Đọc đơn đa nguồn (`internal/deal/infrastructure/order/source/{kiotviet,pancake,storefront}.go`):** Đã có client OAuth2/API mẫu cho KiotViet & Pancake POS.

Tài liệu này mở rộng trọn vẹn lớp **`ERPInventoryAdapter`**, **`inventory_movements` (Stock Ledger)** và cơ chế **đồng bộ 2 chiều chống bán quá tồn kho (Anti-Oversell)** giữa **Website Storefront**, **CRM Chat/AI Agent** và các hệ thống ERP bên thứ 3 (**KiotViet, Pancake POS, Sapo, Nhanh.vn, Haravan, MISA AMIS, Odoo**).

---

## 2. Kiến Trúc `ERPInventoryAdapter` & Luồng Đồng Bộ Đa Chiều

### 2.1 Giao diện Adapter (`internal/deal/domain/erpsync/adapter.go`)

```go
type ERPInventoryAdapter interface {
    ProviderCode() string // "kiotviet" | "pancake_pos" | "sapo" | "nhanh_vn" | "haravan" | "misa_amis" | "odoo" | "custom_webhook"
    TestConnection(ctx context.Context, creds EncryptedCreds) (ConnectionHealth, error)
    ListWarehouses(ctx context.Context, creds EncryptedCreds) ([]ExternalWarehouse, error)
    FetchCatalogAndStock(ctx context.Context, creds EncryptedCreds, cursor string) (StockSyncPage, error)
    PushStockDelta(ctx context.Context, creds EncryptedCreds, req StockDeltaRequest) error
    ParseWebhook(headers http.Header, body []byte, secret string) ([]ExternalStockEvent, error)
}
```

- **Phase 1 (MVP):** `kiotviet`, `pancake_pos`, `sapo`, `nhanh_vn`.
- **Phase 2:** `haravan`, `misa_amis`, `odoo`, `custom_webhook`.
- **Chính sách đồng bộ linh hoạt theo Tenant:**
  - `sync_direction`: `pull_only` *(ERP đẩy về Omni)* | `push_only` *(Omni là kho gốc, đẩy delta sang ERP)* | `bidirectional` *(2 chiều: ERP cập nhật nhập hàng/giá vốn → Omni; đơn Website/Chat bán ra hoặc hoàn kho → đẩy delta sang ERP)*.
  - `source_of_truth`: `erp_master` *(ERP thắng khi lệch kiểm kê)* | `omni_master` *(Omni thắng)*.
  - `poll_interval_sec`: mặc định `120–900s` (2–15 phút/lần) + hỗ trợ **Webhook real-time** + **Retry / `system_outbound_dlq`** khi ERP bên ngoài 429/5xx.

### 2.2 Sơ đồ Đồng bộ Tồn kho & Giá vốn Đa Kênh (`flowchart LR`)

```mermaid
flowchart LR
  ERP["ERP / POS (KiotViet, Pancake, Sapo, Nhanh, MISA)"] -->|"Webhook + Poll (2-15p): ton kho & cost_price"| AD["ERPInventoryAdapter (BC 5 deal)"]
  AD -->|"Cap nhat warehouse_stocks, products.cost_price & inventory_movements"| INV["Omni Inventory & Stock Ledger"]
  INV -->|"Available = Quantity - Held"| WEB["Website Checkout (BC 9)"]
  INV -->|"Available + cost_price snapshot"| CHAT["CRM Chat OrderComposer / AI Agent"]
  WEB -->|"Dat don -> order_reserve (+Held)"| INV
  CHAT -->|"Dat don / Gui VietQR -> order_reserve (+Held)"| INV
  INV -->|"Confirm / Picked up -> order_ship_deduct (-Quantity)"| PUSH["Queue PushStockDelta -> ERP"]
  INV -->|"Cancel / Expire -> order_release (-Held)"| INV
  INV -->|"Returned restock -> return_restock (+Quantity)"| PUSH
  INV -->|"unit_cost_minor + qty"| PNL["Backoffice P&L (COGS & Stock Value)"]
```

---

## 3. Thiết Kế Schema PostgreSQL (`pkg/migrate/migrations/` — Zero Cross-BC FK)

Mọi bảng thuộc `BC 5`, lọc chặt theo `tenant_id`, tuyệt đối không tạo FK vật lý chéo BC:

1. **`tenant_erp_connections`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `provider_code TEXT NOT NULL`, `display_name TEXT`, `encrypted_credentials_json BYTEA NOT NULL` *(mã hóa AES-256-GCM)*, `webhook_secret TEXT`, `sync_direction TEXT CHECK IN ('pull_only','push_only','bidirectional')`, `source_of_truth TEXT CHECK IN ('erp_master','omni_master')`, `sync_retail_price BOOLEAN DEFAULT FALSE`, `sync_cost_price BOOLEAN DEFAULT TRUE`, `poll_interval_sec INT NOT NULL DEFAULT 300 CHECK (poll_interval_sec >= 120)`, `is_active BOOLEAN DEFAULT TRUE`, `last_cursor TEXT DEFAULT ''`, `last_synced_at TIMESTAMPTZ NULL`, `last_error TEXT DEFAULT ''`, `created_at`, `updated_at`.
2. **`erp_warehouse_mappings`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `connection_id UUID NOT NULL REFERENCES tenant_erp_connections(id) ON DELETE CASCADE`, `external_warehouse_id TEXT NOT NULL`, `external_warehouse_name TEXT`, `omni_warehouse_id UUID NOT NULL`, `is_active BOOLEAN DEFAULT TRUE`.
   - `UNIQUE (connection_id, external_warehouse_id)`.
3. **`erp_sku_mappings`:**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `connection_id UUID NOT NULL REFERENCES tenant_erp_connections(id) ON DELETE CASCADE`, `external_product_id TEXT NOT NULL`, `external_sku TEXT`, `omni_product_id UUID NOT NULL`, `omni_sku TEXT`, `last_erp_qty INT NOT NULL DEFAULT 0`, `last_erp_cost_minor BIGINT NOT NULL DEFAULT 0`, `sync_paused BOOLEAN DEFAULT FALSE`, `updated_at`.
   - `UNIQUE (connection_id, external_product_id)` & Index `(tenant_id, omni_product_id)`.
4. **`inventory_movements` (Sổ Cái Biến Động Kho — Append-Only):**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `warehouse_id UUID NOT NULL`, `product_id UUID NOT NULL`, `sku TEXT NOT NULL`, `movement_type TEXT NOT NULL CHECK IN ('purchase_in','erp_sync_adjust','order_reserve','order_release','order_ship_deduct','return_restock','manual_adjust')`, `qty_delta INT NOT NULL`, `held_delta INT NOT NULL DEFAULT 0`, `unit_cost_minor BIGINT NOT NULL DEFAULT 0`, `balance_on_hand INT NOT NULL`, `balance_available INT NOT NULL`, `ref_order_code VARCHAR(16) DEFAULT ''`, `ref_erp_provider TEXT DEFAULT ''`, `reason TEXT DEFAULT ''`, `actor_id TEXT DEFAULT ''`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
   - Index `(tenant_id, product_id, created_at DESC)` và `(tenant_id, ref_order_code)`.

---

## 4. Cơ Chế Chống Bán Quá Tồn Kho Đa Kênh & Cảnh Báo Lệch ERP

1. **Giữ kho tức thì khi tạo đơn (`order_reserve`):**
   - Cả **Website Checkout** lẫn **Chat `OrderComposer`** khi tạo đơn `DH...` đều gọi giữ chỗ trong `stock_reservations` (TTL `48h` cho chờ chuyển khoản, hoặc giữ đến khi xác nhận đối với COD) bằng giao dịch `SELECT ... FOR UPDATE` trên `warehouse_stocks`, đảm bảo `AvailableStock.EnsureCanReserve(qty)`. Hết hàng → trả `409 Conflict` (`ERR_INSUFFICIENT_STOCK`), **tuyệt đối không bán âm thầm lặng**.
2. **Trừ kho thực & Đẩy delta sang ERP (`order_ship_deduct`):**
   - Khi đơn chuyển **`confirmed`** (hoặc ngay khi `picked_up` theo cấu hình tenant), chuyển phần giữ `held` sang trừ thực `on_hand` (`warehouse_stocks.quantity -= qty`), ghi 1 dòng `inventory_movements`, và nếu `sync_direction` là `push_only` hoặc `bidirectional`, đưa task `PushStockDelta(-qty)` vào hàng đợi worker (retry backoff + DLQ).
3. **Nhả giữ & Hoàn hàng về kho (`order_release` & `return_restock`):**
   - Đơn `cancelled` hoặc `expired` trước khi xuất → nhả `stock_reservations` (`held_delta = -qty`).
   - Hàng `returning` về kho được thủ kho bấm **`Xác nhận đã nhận hàng & Nhập kho`** → ghi `return_restock (+qty)`, tăng `warehouse_stocks.quantity` và đẩy `PushStockDelta(+qty)` ngược về ERP (nếu hàng hỏng không bán lại được, chọn `reason='damaged'` không cộng vào `available`).
4. **Cảnh báo lệch kho (`Stock Reconciliation Alert`):**
   - Khi `|erp_qty - omni_on_hand| > 0` mà không có giao dịch pending đang khớp, đánh dấu cờ cảnh báo lệch trên màn Backoffice Vận hành để thủ kho kiểm đếm hoặc bấm `[Áp theo ERP]` / `[Đẩy từ Omni sang ERP]`.

---

## 5. Hợp Đồng REST API & Giao Diện Quản Trị (`omni-web-next` & `omni-web` Vue)

Mọi endpoint danh sách dùng `?page=&page_size=` trả `PageResult[T]` (Zero `map[string]any`):

| Method & Route (`BC 5`) | Chức năng |
| :--- | :--- |
| `GET/POST /api/v1/deal/erp/connections?page=&page_size=` · `PATCH/DELETE .../{id}` | Quản trị kết nối ERP (ẩn toàn bộ credential khi trả JSON) |
| `POST /api/v1/deal/erp/connections/{id}/test` | Kiểm tra kết nối API ERP & lấy danh sách kho bên ERP |
| `POST /api/v1/deal/erp/connections/{id}/sync-now` | Kích hoạt đồng bộ tồn kho & `cost_price` ngay lập tức (`202 Accepted`) |
| `GET/PUT /api/v1/deal/erp/connections/{id}/warehouses` | Map kho ERP ↔ kho Omni |
| `GET /api/v1/deal/erp/connections/{id}/sku-mappings?page=&page_size=&mismatched_only=` · `POST .../auto-map` | Xem/map SKU theo mã `SKU`/`Barcode` và phát hiện lệch số lượng |
| `GET /api/v1/deal/inventory/movements?page=&page_size=&product_id=&warehouse_id=&ref_order_code=` | Sổ cái biến động tồn kho phục vụ Vận hành & Kế toán kiểm kê |
| `POST /api/v1/webhooks/erp/{provider}/{tenant_id}` | Webhook công khai nhận biến động tồn kho / giá vốn real-time từ ERP |

- **UI Backoffice (`omni-web-next` `/settings/integrations/erp` & `omni-web` `ErpSyncSettingsView.vue`):**
  - Wizard kết nối ERP (nhập API key/Shop ID + copy Webhook URL) → Tab **Map Kho & SKU** (bộ lọc *"Chỉ hiện SKU đang lệch"*, nút `[Đồng bộ ngay]`, nút `[Tự động khớp theo SKU]`) → **Drawer Sổ cái tồn kho (`inventory_movements`)** ngay tại danh sách Sản phẩm & chi tiết đơn hàng.
