# Deal & E-commerce Bounded Context (`internal/deal`)

> Bounded Context phụ trách quản lý Phễu bán hàng (Kanban Deal Stages), Báo giá (Quotes), Danh mục sản phẩm (Products), Bảng giá động (Pricebook), Kho đơn hàng đa kênh (Order Store), và Đồng bộ Pancakes POS.

---

## 1. Thông Tin Quy Chuẩn

| Mục | Giá trị |
|---|---|
| **Package Go** | `omni-core/internal/deal` |
| **Tổng số Endpoints** | **85** (Deals 28, Quotes 14, Products 18, Pricebook 10, Order-Store/Pancake 15) |
| **Aggregate Roots** | `Deal` (Sales Pipeline), `Quote` (Báo giá), `Product` (Sản phẩm), `Pricebook` (Bảng giá), `OrderStore` (Đơn hàng) |
| **Entities con** | `DealStageHistory`, `QuoteItem`, `ProductVariant`, `OrderLineItem` |
| **Value Objects** | `MoneyVO` (VND/USD + Amount int64), `DiscountVO`, `DealStatus`, `OrderStatus` |
| **Giao thức** | Connect-RPC (`deal.v1.DealService`, `deal.v1.OrderService`), REST (`/api/v1/deals/*`, `/api/v1/quotes/*`, `/api/v1/order-store/*`) |

---

## 2. Tài Liệu Thành Phần

| Tài liệu | Mô tả |
|---|---|
| [`api-mapping.md`](./api-mapping.md) | Bảng ánh xạ API thống nhất (85 routes): Deals, Quotes, Products, Pricebook & Order Store. |
| [`legacy-mapping/mapping-deals-and-orders.md`](./legacy-mapping/mapping-deals-and-orders.md) | *(Legacy)* Ánh xạ chi tiết thiết kế ban đầu từ Fastify + Pancake webhook integration. |
| [`order-store-and-link-spec.md`](./order-store-and-link-spec.md) | Đặc tả Order Store đa kênh & liên kết đơn hàng. |
| [`specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md`](./specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md) | **Multi-ERP Inventory & COGS Sync (`SPEC-DEAL-ERP-INVENTORY-001`)**: `ERPInventoryAdapter` (KiotViet, Pancake, Sapo, Nhanh.vn, MISA), `inventory_movements`, giữ kho đa kênh Website/Chat/POS chống bán âm & đồng bộ giá vốn `cost_price`. |
| [`../09-storefront/specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md`](../09-storefront/specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md) | **VietQR Library, Sales Closing & Inventory Flow (`SPEC-ECOM-QR-SALES-INV-001`)**: Thư viện `pkg/vietqr` (EMVCo + PNG/SVG/Card), sửa `quote.go`, luồng Sales chốt đơn → giữ kho → gửi QR theo mã `DH...` → Bank Mail 1–3p → trừ kho & đẩy ERP. |
| [`../../architecture/INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md`](../../architecture/INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md) | **Hybrid Integration Hub & Custom ERP Connector (`SPEC-ARCH-INTEGRATION-HUB-001`)**: `pkg/fieldmap/` Declarative Mapper + `CustomHTTPERPAdapter` + Dry-Run Sandbox + SSRF Guard cho ERP tự viết. |
| [`repository-port.md`](./repository-port.md) | Đặc tả Interface Repository tầng Domain & Bun ORM queries. |
| [`usecases.md`](./usecases.md) | Đặc tả Use Cases & BDD Scenarios (Given-When-Then): Kanban Deal Pipeline, Quote Snapshot, Chiết khấu phê duyệt, Đồng bộ Pancake. |
| [`workflows.md`](./workflows.md) | Sơ đồ luồng nghiệp vụ Mermaid: State Machine Deal Pipeline, Sequence Pancake POS Order Sync, State Machine Quote Lifecycle. |
| [`test-matrix.md`](./test-matrix.md) | Ma trận kiểm thử: Invariant Deal Won/Lost, Triệt tiêu sai số tiền tệ `MoneyVO (int64)` và Optimistic Lock trên Kanban. |

---

## 3. Invariants & Nghiệp Vụ Cốt Lõi

1. **State Machine của Deal**: `Lead` ➔ `Qualified` ➔ `Proposal` ➔ `Negotiation` ➔ `Won` / `Lost`.
   - Chuyển `Won`: Bắt buộc gắn `ContactID` hợp lệ và tổng giá trị deal > 0.
   - Chuyển `Lost`: Bắt buộc cung cấp `LostReason` (lý do thất bại).
2. **Quote Lifecycle**: `Draft` ➔ `Sent` ➔ `Accepted` / `Rejected` ➔ `Expired`.
   - Khi Quote `Accepted`, tự động cập nhật giá trị Deal và trigger event tạo đơn hàng nháp.
3. **Pancake POS Sync**:
   - Webhook từ Pancake tự động đối soát SĐT với Customer BC để liên kết đơn hàng với Golden Record.

---

## 4. Thành Phần Dùng Chung & Phụ Thuộc (Shared & Dependencies)

### 4.1 Thành phần dùng chung nội bộ (Internal BC Common)
- `internal/deal/domain/errors.go`: Sentinel errors (`ErrDealNotFound`, `ErrInvalidDealStageTransition`, `ErrQuoteExpired`, `ErrNegativeAmount`).
- `internal/deal/application/common/`:
  - `money_calculator.go`: Tiện ích tính toán chiết khấu, thuế VAT và tổng tiền cho các submodules (deal, quote, order).
  - `pagination.go`: DealFilter, QuoteFilter, ProductFilter, OrderFilter DTOs.
  - `stage_validator.go`: Validator kiểm tra điều kiện chuyển đổi trạng thái phễu bán hàng.

### 4.2 Thành phần phụ thuộc dùng chung toàn hệ thống (Cross-BC Shared Kernel)
- `pkg/context/`: TenantID, UserID context extraction.
- `pkg/events/`: Publish Domain Events (`DealWonEvent`, `DealLostEvent`, `QuoteAcceptedEvent`, `OrderCreatedEvent`). Lắng nghe `ContactCreatedEvent` từ Customer BC.
- `pkg/pagination/`: PageRequest, PageResponse chuẩn hóa.
- `pkg/errors/`: System error codes & HTTP/RPC status mapper.

