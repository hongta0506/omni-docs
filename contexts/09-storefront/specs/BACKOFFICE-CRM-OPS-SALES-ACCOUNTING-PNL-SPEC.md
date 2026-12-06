# Đặc Tả Backoffice CRM: Vận Hành, Doanh Số Đa Kênh & Kế Toán Lời Lãi (P&L)

> **Mã tài liệu:** `SPEC-BACKOFFICE-OPS-PNL-001`  
> **Trạng thái:** DESIGN APPROVED — READY FOR PHASES E5, E7 & E8  
> **Ngôn ngữ tài liệu:** Tiếng Việt (mã định danh, SQL, Go package, HTTP route, công thức giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](./ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md) (`SPEC-STOREFRONT-ECOM-FLOW-001`)
> - [`MULTI-ERP-INVENTORY-SYNC-SPEC.md`](../../05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md) (`SPEC-DEAL-ERP-INVENTORY-001`)
> - [`BANK-EMAIL-RECONCILIATION-SPEC.md`](./BANK-EMAIL-RECONCILIATION-SPEC.md) (`SPEC-STOREFRONT-BANK-RECON-001`)
> - [`GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md`](../../../architecture/GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md) · [`FRONTEND-NAV-LAYOUT-SPEC.md`](../../../architecture/FRONTEND-NAV-LAYOUT-SPEC.md)

---

## 1. Kiến Trúc Backoffice CRM 3 Trụ Cột (Pragmatic CQRS)

Hệ thống Backoffice CRM hợp nhất luồng dữ liệu từ **Website Storefront (`BC 9`)**, **Chat / AI Agent (`BC 2`, `BC 4`, `BC 7`)**, **Kho / Giá vốn ERP (`BC 5`)** và **Chi phí Marketing (`BC 6`)** thành 3 màn hình điều hành cốt lõi (đọc trực tiếp Read Projections SQL, tuyệt đối không hydrate aggregate hàng loạt để tránh N+1):

1. **Trung tâm Vận hành (`/backoffice/operations`):** Giám sát SLA từng chặng đơn, hàng chờ xử lý khẩn cấp, tồn kho thấp / lệch ERP, sức khỏe webhook & mail poller `1–3 phút`.
2. **Doanh số Đa kênh & Hoa hồng Sale (`/backoffice/sales`):** Phân tích GMV, Doanh thu thuần, Tỷ lệ hủy/hoàn theo kênh & theo hãng ship, Tỷ lệ chốt VietQR qua Chat, và Bảng tính hoa hồng Sale.
3. **Kế toán, Công nợ COD & Báo cáo Lời Lãi P&L (`/backoffice/accounting`):** Tổng hợp lãi gộp & lãi ròng từng đơn / từng kỳ (`BIGINT` minor units, zero float drift), Đối soát Bank Mail, Đối soát COD Batch với hãng ship, Sổ chi phí vận hành (`OPEX`), Bảng kê VAT, và Khóa kỳ kế toán.

```mermaid
flowchart LR
  subgraph SRC["Nguon Du Lieu Chuan Hoa"]
    O["storefront_orders & storefront_order_items (unit_cost_minor)"]
    S["storefront_shipments (carrier_fee, return_fee, COD)"]
    BM["bank_email_events (1-3m Cash Inflow)"]
    ERP["inventory_movements & products.cost_price (BC 5)"]
    EXP["operating_expenses & BC 6 Ad Spend"]
  end
  SRC -->|"Pragmatic CQRS SQL Projections"| OPS["1. Operations Control Center (/backoffice/operations)"]
  SRC -->|"Channel / Seller / Rate Aggregations"| SALES["2. Omnichannel Sales & Commission (/backoffice/sales)"]
  SRC -->|"P&L + COD Settlement + VAT + Period Lock"| ACC["3. Accounting & Profit/Loss P&L (/backoffice/accounting)"]
```

---

## 2. Trụ Cột 1 — Trung Tâm Vận Hành (`/backoffice/operations`)

Thiết kế cho Quản lý kho & Trưởng ca CSKH nắm toàn bộ **"điểm nghẽn" theo SLA thực tế** mà không phải mở từng đơn:

### 2.1 Hàng Chờ SLA & Cảnh Báo Đỏ Tự Động
| Hạng mục theo dõi | Điều kiện kích hoạt cảnh báo | Hành động 1-click trên UI |
| :--- | :--- | :--- |
| **Đơn CK sắp hết hạn** | `payment_status='unpaid'` còn `< 6h` trước hạn `48h` | `[Kiểm tra mail ngay]` / `[Nhắc thanh toán qua Chat]` |
| **Đã trả tiền / COD mới chưa xác nhận** | `order_status='new'` & `paid`/`cod_pending` quá **`15 phút`** | `[Xác nhận đơn]` |
| **Đã xác nhận chưa đóng gói** | `order_status='confirmed'` quá **`2 giờ`** | `[Bắt đầu đóng gói]` / `[In phiếu nhặt hàng]` |
| **Đã tạo vận đơn chưa bàn giao bưu tá** | `order_status='ready_to_ship'` quá **`24 giờ`** | `[In tem AWB hàng loạt]` / `[Đổi hãng ship]` |
| **Giao thất bại cần gọi xác nhận** | `order_status='delivery_failed'` | `[Mở Chat / Gọi SĐT]` / `[Đẩy giao lại]` |
| **Hàng hoàn đang chờ kho nhận** | `order_status='returning'` hoặc đã giao về kho chưa `restock` | `[Xác nhận nhập lại kho]` |
| **Chờ hoàn tiền khách** | `payment_status='refund_pending'` | `[Ghi nhận hoàn tiền]` |
| **Tồn kho thấp / Lệch ERP** | `available <= reorder_point` hoặc `\|erp_qty - omni_qty\| > 0` | Mở `/settings/integrations/erp` |

### 2.2 Integration Health Strip & Thao Tác Hàng Loạt (Batch Ops)
- **Dải trạng thái hạ tầng thời gian thực:** Hiện `last_polled_at` & lỗi (nếu có) của **Bank Mail Poller (`1–3 phút`)**, **ERP Sync**, và **Carrier Webhooks (GHN/GHTK/VTP)**.
- **Thao tác hàng loạt (`POST /api/v1/backoffice/operations/bulk-*`):** Chọn nhiều đơn → **`[In phiếu soạn hàng tổng]`**, **`[Tạo vận đơn hàng loạt theo hãng mặc định]`**, **`[In gộp tem AWB PDF]`**.

---

## 3. Trụ Cột 2 — Báo Cáo Doanh Số Đa Kênh & Hoa Hồng Sale (`/backoffice/sales`)

1. **Phân tích đa chiều (`GET /api/v1/backoffice/sales/summary` & `breakdown`):**
   - **Theo kênh nguồn (`source_channel` & `channel_type`):** Tách rõ **Website Storefront**, **Chat CRM** (từng kênh Zalo Cá nhân, Zalo OA, LINE, WhatsApp, Facebook, Telegram, Webchat), **AI Agent Copilot**, và **POS/ERP đồng bộ**.
   - **Theo nhân viên (`seller_user_id`), nhóm/phòng ban, danh mục/SKU và mã khuyến mãi (`coupon_code`).**
2. **Bộ chỉ số bắt buộc (KPIs):**
   - **`GMV` (Tổng giá trị đơn đặt)** · **`Doanh thu thuần` (Net Revenue sau chiết khấu, hủy & hoàn)** · **`AOV` (Giá trị TB/đơn)**.
   - **`Chat QR -> Paid Conversion Rate`:** Tỷ lệ đơn chốt qua Chat gửi VietQR thực sự chuyển thành `paid` (đo hiệu quả sale & AI).
   - **`Tỷ lệ Hủy / Bom hàng / Hoàn trả`:** Xếp hạng theo nhân viên, theo nguồn kênh và **theo từng hãng vận chuyển** (giúp phát hiện hãng nào giao trễ/tỷ lệ fail cao tại tỉnh nào).
3. **Engine Hoa Hồng Sale (`sales_commission_rules`, `sales_commission_ledgers`):**
   - Quy tắc tính `%` theo doanh thu thuần hoặc bậc thang doanh số (hoặc thưởng cứng theo SKU).
   - **Invariant chống gian lận hoa hồng:** Hoa hồng chỉ ghi nhận tạm tính khi `confirmed/paid`, chỉ **chốt thanh toán (`eligible`)** khi đơn đạt **`completed`** (hoặc `delivered` qua hạn hoàn trả), và **tự động trừ/thu hồi (`clawback`)** nếu đơn bị hủy hoặc hoàn trả về sau.

---

## 4. Trụ Cột 3 — Kế Toán, Công Nợ & Báo Cáo Lời Lãi P&L (`/backoffice/accounting`)

Mọi tính toán tiền tệ bắt buộc thực hiện bằng số nguyên **`BIGINT` (đơn vị minor/VND)** để triệt tiêu sai số dấu phẩy động (`MoneyVO` trong `BC 5`).

### 4.1 Công Thức P&L Chuẩn (Per-Order Unit Economics & Per-Period P&L)

Mỗi đơn hàng đều tính được **Lãi gộp & Lãi ròng thực tế của từng đơn (`GET /api/v1/backoffice/accounting/pnl/orders?page=&page_size=`)**:
- `Gross Sales = SUM(unit_price_minor * qty)`
- `Net Product Revenue = Gross Sales - line_discounts - order_coupon_discount - refund_or_return_amount`
- `Shipping Net = shipping_fee_customer_minor - shipping_fee_carrier_minor - return_shipping_fee_minor` *(âm nếu shop trợ giá ship hoặc chịu phí hoàn 2 chiều khi bom hàng; dương nếu thu hộ ship cao hơn giá hãng)*
- `COGS (Giá vốn) = SUM(unit_cost_minor * qty)` *(từ snapshot giá vốn lúc chốt đơn; cộng hoàn lại nếu hàng trả về kho nguyên vẹn còn bán được)*
- `Gross Profit (Lãi gộp) = Net Product Revenue - COGS + Shipping Net`
- `Variable Selling Expenses = payment_gateway_fee + carrier_cod_insurance_fee + packaging_cost + sales_commission + attributed_marketing_spend`
- `OPEX (Chi phí vận hành kỳ) = SUM(operating_expenses)` *(lương, mặt bằng, phần mềm, proxy/hạ tầng, điện nước)*
- **`Net Profit (Lãi ròng)`** `= Gross Profit - Variable Selling Expenses - OPEX - vat_payable`
- Kèm **`Gross Margin %`** và **`Net Margin %`** theo kỳ (Ngày / Tuần / Tháng / Quý, so sánh với kỳ trước).

### 4.2 4 Sổ Kế Toán & Đối Soát Bắt Buộc (`pkg/migrate/migrations/`)

1. **Sổ Đối Soát Chuyển Khoản (Bank Transfer Cash Ledger):** Liên kết trực tiếp `bank_email_events` (`matched`, `unmatched`, `overpaid`, `paid_late`) với dòng tiền thực thu vào từng tài khoản ngân hàng.
2. **Sổ Đối Soát COD Hãng Vận Chuyển (`cod_settlement_batches` & `cod_settlement_items`):**
   - Tạo đợt đối soát (import file CSV/Excel hoặc kéo API đối soát định kỳ từ GHN / GHTK / Viettel Post).
   - Hệ thống tự so sánh từng `tracking_number`: `expected_cod - shipping_fee_carrier - return_fee == carrier_payout_amount`.
   - Khớp → bấm `[Duyệt đối soát COD]` (chuyển toàn bộ đơn trong batch từ `cod_reconciling` → **`cod_collected`**, ghi Audit + `storefront_order_events`). Lệch tiền → gắn cờ **`disputed`** để kế toán khiếu nại hãng ship.
3. **Sổ Chi Phí Vận Hành (`operating_expenses`):**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `expense_date DATE NOT NULL`, `category TEXT CHECK IN ('ads','payroll','packaging','shipping_adjustment','rent','infra_proxy','tax_fee','other')`, `title TEXT`, `amount_minor BIGINT NOT NULL CHECK (amount_minor > 0)`, `payment_account TEXT`, `receipt_url TEXT`, `status TEXT CHECK IN ('draft','approved','void')`, `created_by UUID`, `approved_by UUID`, `note TEXT`, `created_at`, `updated_at`.
4. **Sổ VAT Đầu Ra, Export MISA/Excel & Khóa Kỳ Kế Toán (`accounting_period_locks`):**
   - Xuất bảng kê hóa đơn / VAT đầu ra từ snapshot đơn đã `paid`/`completed` theo chuẩn CSV/XLSX tương thích MISA / Fast / Excel.
   - **`accounting_period_locks` (`UNIQUE (tenant_id, period_ym)`):** Khi Kế toán trưởng bấm **`Khóa sổ tháng YYYY-MM`**, hệ thống chặn mọi thao tác sửa/thêm chi phí, sửa giá vốn đơn, hoặc hủy/hoàn trực tiếp trong kỳ đã khóa (mọi điều chỉnh phát sinh sau khóa sổ phải hạch toán vào kỳ hiện tại).

---

## 5. Ma Trận Phân Quyền RBAC Nghiêm Ngặt (Bảo Mật Giá Vốn & Lãi Ròng)

| Quyền RBAC (`pkg/auth`) | Đối tượng áp dụng | Quyền truy cập |
| :--- | :--- | :--- |
| `ops:orders:fulfill`, `ops:orders:ship` | Kho vận, CSKH | Xem `/backoffice/operations`, đóng gói, tạo vận đơn, nhập hàng hoàn, ghi nhận lỗi ship (**ẩn** giá vốn & lãi ròng). |
| `sales:report:view_own` / `view_team` | Sale / Leader | Xem doanh số, tỷ lệ chốt QR, hoa hồng cá nhân/nhóm (**cấm API trả về `unit_cost_minor`, `cogs`, `net_profit`** — strip ở Backend DTO!). |
| `accounting:reconcile` | Kế toán công nợ | Đối soát Bank Email, Đối soát COD Batch (`cod_settlement_batches`), nhập chi phí OPEX nháp. |
| **`accounting:pnl:view`**, `accounting:period:lock` | Chủ shop / CFO / Kế toán trưởng | Xem toàn bộ **`unit_cost_minor`, `COGS`, `Gross/Net Profit`, Margin %, P&L từng đơn**, duyệt chi phí, xuất sổ VAT & khóa kỳ kế toán. |

---

## 6. Hợp Đồng REST API & Giao Diện CRM (`omni-web-next` & `omni-web`)

Mọi list endpoint đều dùng `?page=&page_size=` trả `PageResult[T]` (`{ items, total, page, limit, totalPages, hasNext }`) và Zero `map[string]any`:

| Nhóm | Method & Route | Ghi chú hợp đồng |
| :--- | :--- | :--- |
| **Operations** | `GET /api/v1/backoffice/operations/queues` | Trả số đếm & top SLA bottlenecks + Integration Health Strip (Bank Mail `1–3m`, ERP, Webhooks) |
| | `POST /api/v1/backoffice/operations/bulk-shipments` · `POST .../bulk-labels` | Tạo vận đơn hàng loạt & xuất file PDF gộp tem AWB (`orders:ship`) |
| **Sales & Commission** | `GET /api/v1/backoffice/sales/summary?from=&to=&channel=&seller_id=` | GMV, Net Revenue, Cancel/Return Rate, Chat QR Conversion Rate |
| | `GET /api/v1/backoffice/sales/breakdown?from=&to=&group_by=` | Nhóm theo `channel | seller | sku | carrier` |
| | `GET /api/v1/backoffice/sales/commissions?page=&page_size=&period_ym=&seller_id=` | Bảng hoa hồng chi tiết & trạng thái (`pending | eligible | paid | clawed_back`) |
| **Accounting & P&L** | `GET /api/v1/backoffice/accounting/pnl?from=&to=&group_by=day|month` | Báo cáo Lời Lãi tổng hợp kỳ + biểu đồ xu hướng (yêu cầu `accounting:pnl:view`) |
| | `GET /api/v1/backoffice/accounting/pnl/orders?page=&page_size=&from=&to=&only_negative_margin=` | Bảng **Lời/Lỗ từng đơn** (lọc nhanh đơn lỗ do phí ship hoàn 2 chiều!) |
| | `GET/POST /api/v1/backoffice/accounting/cod-settlements?page=&page_size=` · `POST .../{id}/approve` | Nhập bảng kê COD hãng ship, đối soát tự động & duyệt chuyển `cod_collected` |
| | `GET/POST /api/v1/backoffice/accounting/expenses?page=&page_size=` · `PATCH .../approve` | Quản trị chi phí vận hành OPEX & chứng từ |
| | `GET /api/v1/backoffice/accounting/vat-export?period_ym=&format=csv|xlsx` | Xuất sổ kế toán & bảng kê VAT |
| | `GET/POST /api/v1/backoffice/accounting/period-locks` | Xem & Khóa sổ kỳ kế toán (`accounting:period:lock`) |

- **Vị trí UI trên `omni-web-next`:** Đặt dưới Rail **`Báo cáo`** & **`Bán hàng`** trong `src/config/navigation.ts` kèm đủ key `src/messages/{vi,en,zh}.json` và bảo vệ bằng permission tương ứng (`accounting:pnl:view` ẩn với sale thường).
- **Vị trí UI trên `omni-web` (Vue 3 + Vuetify 4):** Đặt các route `/backoffice/operations`, `/backoffice/sales`, `/backoffice/accounting` (component `BackofficeOpsView.vue`, `BackofficeSalesView.vue`, `BackofficeAccountingView.vue`) trong `DefaultLayout.vue` dưới mục `Báo cáo` (theo `#251`), dùng `<v-data-table-server>`, 5 trạng thái UI chuẩn & Zero silent mock.
