# Đặc Tả Full Flow E-Commerce Storefront: Đối Soát Mail Tự Động, Vòng Đời Đơn Hàng, Track Logs, Logistics & Giao Diện Xử Lý Nhân Viên

> **Mã tài liệu:** `SPEC-STOREFRONT-ECOM-FLOW-001`  
> **Trạng thái:** PROPOSED FULL FLOW — AUDITED AGAINST LIVE CODE (READY FOR REVIEW & PHASE E1–E5)  
> **Ngôn ngữ tài liệu:** Tiếng Việt (mã định danh, SQL, Go package, HTTP route, status giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`BANK-EMAIL-RECONCILIATION-SPEC.md`](./BANK-EMAIL-RECONCILIATION-SPEC.md) (`SPEC-STOREFRONT-BANK-RECON-001`)
> - [`PAYMENT-METHODS-ADAPTER-SPEC.md`](./PAYMENT-METHODS-ADAPTER-SPEC.md)
> - [`STOREFRONT-BC9-SPEC.md`](./STOREFRONT-BC9-SPEC.md)
> - [`NEXTGEN-GOLANG-DDD-SPEC.md`](../../../architecture/NEXTGEN-GOLANG-DDD-SPEC.md) · [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md) · [`FRONTEND-NAV-LAYOUT-SPEC.md`](../../../architecture/FRONTEND-NAV-LAYOUT-SPEC.md)

---

## 1. Hiện Trạng Code & 7 Lỗ Hổng Đã Kiểm Tra Trực Tiếp

Kết quả đối soát trực tiếp mã nguồn thực tế trên `omni-core-clean`, `omni-web-next`, `omni-web` và `omni-docs` cho thấy các phần sau **đã có một phần** hoặc **đang đứt gãy**:

| # | Hạng mục | Thực tế trong code & docs hiện tại | Lỗ hổng cần khắc phục |
|:-:|:---|:---|:---|
| **1** | **Trạng thái đơn Storefront (`storefront_orders`)** | `internal/storefront/domain/order/status.go` (L9–27) & `000105_storefront_orders.up.sql` chỉ có **5 status**: `pending_payment`, `partially_paid`, `paid`, `cancelled`, `expired`. | `StatusPaid` đang là **Terminal state (`StatusPaid: {}`)**. Sau khi trả tiền xong **không có stage tiếp theo** (`confirmed`, `processing`, `ready_to_ship`, `shipping`, `delivered`, `completed`, `delivery_failed`, `returning`, `returned`, `refunded`). |
| **2** | **Đọc Mail Ngân Hàng → Auto `paid` (Hệ A: IMAP)** | `cmd/server/wire_bankmail.go` (gọi từ `wire_deal.go:190`), `application/bankmail/{poller,parse,match}.go`, `application/payment/bank_transfer.go`, `infrastructure/order/bank_transfer.go` (`000131_storefront_bank_transfer_notice`). Hỗ trợ IMAP poll, DKIM check, 4 ngân hàng (`mbbank`, `vietcombank`, `techcombank`, `acb`) + `genericParser`, chuẩn hóa TV không dấu (`NormalizeMemo`), regex `DH[0-9]{6}[A-HJ-NP-Z2-9]{4}`, dedupe & atomic `ApplyPayment` → `SavePaid` (`outbox_events` `store.order.paid` + `logger.LogAudit`). | Chạy bằng biến môi trường **single-tenant** (`BANKMAIL_TENANT_ID`, `BANKMAIL_IMAP_*`, `BANKMAIL_ACCOUNT`), chưa có Admin UI cấu hình đa tenant; các ca `Unmatched`/`Partial`/`Over` rơi vào bảng `storefront_bank_transfer_notices` (`000131`) thay vì `bank_email_events` (`000146`). |
| **3** | **Webhook Mail & Hàng chờ Đối soát (Hệ B)** | `reconciliation_handler.go`, `application/reconciliation/service.go`, `infrastructure/reconciliation/postgres_repository.go` (`000146_create_bank_email_reconciliation`): có `POST /api/v1/internal/bank-email` (HMAC), `GET /api/v1/storefront/reconciliation`, `Match`, `Ignore`. | `Ingest()` **không** chạy parser/auto-match và **không** đọc `bank_email_templates`, cứ ghi thẳng `unmatched`. Manual `Match()` (`postgres_repository.go:198`) chạy `UPDATE storefront_orders SET status = 'paid'` trực tiếp nhưng **quên ghi `outbox_events` (`store.order.paid`)**, không kiểm tra số tiền hay terminal state. |
| **4** | **Doc drift Bank Mail** | `BANK-EMAIL-RECONCILIATION-SPEC.md` dòng 4 vẫn ghi `"Status: NOTED / PLANNED — chưa implement"`. | Đã tách làm 2 luồng không nối nhau (IMAP `000131` vs Webhook Queue `000146`), làm agent dễ hiểu nhầm hoặc code trùng. |
| **5** | **Admin Order API & FE Flags** | `admin_order_handler.go` chỉ mở đúng **2 route**: `GET /api/v1/storefront/admin/orders` và `POST /api/v1/storefront/orders/{code}/confirm`. Trong `omni-web-next/src/api/storefront-orders.ts`: khóa cứng `STOREFRONT_ORDER_DETAIL_SUPPORTED = false` và `STOREFRONT_ORDER_CANCEL_SUPPORTED = false`. | Thiếu GET chi tiết đơn admin, hủy đơn kèm lý do, chuyển stage xử lý, hoàn tiền/ghi chú; `omni-web` (Vue) chưa có màn `/orders/storefront` & `/orders/reconciliation`. |
| **6** | **Track Logs / Lịch sử xử lý đơn** | Mới có stdout JSON `logger.LogAudit` đẩy Grafana Loki (`STORE_ORDER_PAID_BY_BANK_TRANSFER`, `BANK_RECONCILIATION_*`). | **Chưa có bảng append-only `storefront_order_events`** và API Timeline để nhân viên / khách hàng tra cứu từng bước ai bấm gì, lúc nào, từ trạng thái nào sang trạng thái nào. |
| **7** | **Địa chỉ giao hàng chuẩn & Đối tác Logistics** | `storefront_orders` chỉ có `customer_name`, `customer_phone`, `customer_email`, `customer_note`. | **0% tích hợp vận chuyển:** chưa có cột địa chỉ phân cấp (`province_id`, `district_id`, `ward_code`, `address_line`, `weight_gram`), chưa có `CarrierAdapter` (`GHN`, `GHTK`, `Viettel Post`, `Self-Delivery`), chưa có vận đơn `storefront_shipments`, tem in AWB hay webhook tracking. |

---

## 2. Kiến Trúc Full Flow E-Commerce & Máy Trạng Thái 3 Trục

Để tránh nhập nhằng giữa *"tiền đã vào chưa"*, *"kho/sale đã đóng gói chưa"* và *"shipper đang giao tới đâu"* (đặc biệt với **đơn COD** chưa trả tiền trước nhưng vẫn phải đóng gói và đẩy hãng vận chuyển), hệ thống tách **3 trục trạng thái độc lập** trên `storefront_orders` (đồng thời giữ tương thích ngược cột `status` cũ trong giai đoạn chuyển tiếp):

1. **`payment_status`:** `unpaid` | `partially_paid` | `paid` | `cod_pending` | `cod_collected` | `refund_pending` | `refunded`
2. **`order_status` (Stage xử lý đơn hàng trong CRM):**
   `new` → `confirmed` → `processing` → `ready_to_ship` → `shipping` → `delivered` → `completed`
   *(nhánh ngoại lệ: `delivery_failed` → `returning` → `returned`, hoặc `cancelled` / `expired`)*
3. **`fulfillment_status` (Trạng thái vận đơn hãng ship):**
   `unfulfilled` | `label_created` | `pickup_scheduled` | `picked_up` | `in_transit` | `out_for_delivery` | `delivered` | `delivery_failed` | `returning` | `returned` | `cancelled`

### 2.1 Sơ đồ End-to-End Full Flow (Checkout → Bank Mail Auto-Paid → Đóng gói → Hãng Ship → Hoàn tất)

```mermaid
flowchart LR
  C["Shopper Checkout (Storefront)"] -->|"Chuyen khoan / VietQR"| PP["payment_status=unpaid, order_status=new"]
  C -->|"COD (Thu ho khi giao)"| COD["payment_status=cod_pending, order_status=new"]
  C -->|"VNPay / Cong thanh toan"| VNP["payment_status=unpaid -> Callback VNPay"]

  BANK["Bank Alert Email (IMAP / Forward Webhook)"] -->|"Unified BankMailParser + Template DB"| REC{"Khop ma DH... va dung so tien?"}
  REC -->|"Khop chinh xac"| PAID["Atomic TX: payment_status=paid + outbox store.order.paid + Event ORDER_PAID_AUTO"]
  REC -->|"Thieu/Du/Khong ma/Nhieu ma"| Q["bank_email_events (unmatched/partially_paid)"]
  Q -->|"Nhan vien CRM bam Gan don + Reason"| PAID
  VNP --> PAID

  PP -->|"Nhan vien Xac nhan TT tay"| PAID
  PAID -->|"Auto-confirm hoac Staff bam Xac nhan don"| CONF["order_status=confirmed"]
  COD -->|"Staff bam Xac nhan don COD (giu ton kho)"| CONF

  CONF -->|"Bam Bat dau dong goi"| PACK["order_status=processing (soan hang / in phieu xuat)"]
  PACK -->|"Bam Tao van don va Day hang ship"| RTS["CarrierAdapter (GHN / GHTK / VTP / Tu giao) -> order_status=ready_to_ship"]
  RTS -->|"Webhook: picked_up / in_transit"| SHIP["order_status=shipping, fulfillment_status=in_transit + Event"]

  SHIP -->|"Webhook: delivered"| DEL["order_status=delivered (neu COD -> cod_collected) + Event"]
  DEL -->|"Qua han doi tra hoac Staff chot"| DONE["order_status=completed (Cong diem / Chot doanh thu)"]

  SHIP -->|"Webhook: delivery_failed / return"| RET["delivery_failed -> returning -> returned + Nhap lai kho + Hoan tien neu da paid"]
```

### 2.2 Sơ đồ Chuyển Trạng Thái `order_status` (`stateDiagram-v2`)

```mermaid
stateDiagram-v2
  [*] --> new : "ORDER_CREATED"
  new --> confirmed : "PAYMENT_CONFIRMED (auto-confirm) hoac ORDER_CONFIRMED (COD / Pre-paid)"
  new --> cancelled : "ORDER_CANCELLED (nhap ly do)"
  new --> expired : "ORDER_EXPIRED (48h het han chua TT)"
  confirmed --> processing : "PACKING_STARTED"
  confirmed --> cancelled : "ORDER_CANCELLED + Nha ton kho"
  processing --> ready_to_ship : "SHIPMENT_CREATED (co ma van don)"
  processing --> cancelled : "ORDER_CANCELLED (huy truoc khi giao ship)"
  ready_to_ship --> shipping : "CARRIER_PICKED_UP (Webhook)"
  ready_to_ship --> processing : "SHIPMENT_CANCELLED (huy van don, chon hang khac)"
  shipping --> delivered : "SHIPMENT_DELIVERED (Webhook / Self-delivery)"
  shipping --> delivery_failed : "SHIPMENT_DELIVERY_FAILED (Webhook)"
  delivery_failed --> shipping : "CARRIER_REATTEMPT_DELIVERY"
  delivery_failed --> returning : "SHIPMENT_RETURNING (hoan hang ve shop)"
  returning --> returned : "SHIPMENT_RETURNED (shop nhan lai hang & nhap kho)"
  delivered --> completed : "ORDER_COMPLETED (het han doi tra / chot don)"
  delivered --> returning : "RETURN_REQUESTED (khach hoan tra)"
```

---

## 3. Hợp Nhất Luồng Đọc Mail Ngân Hàng → Tự Động `Paid` (Đa Tenant)

Khắc phục triệt để tình trạng "2 hệ riêng" (`000131` vs `000146`) bằng một pipeline duy nhất:

1. **Cấu hình Mailbox theo Tenant (`tenant_bank_mailboxes`):**
   - Thay biến môi trường single-tenant (`BANKMAIL_TENANT_ID`, `BANKMAIL_IMAP_*`) bằng bảng DB:
     `id`, `tenant_id`, `provider` (`imap | forward_webhook`), `imap_host`, `imap_port`, `imap_user`, `encrypted_imap_secret` *(mã hóa AES-256-GCM)*, `mailbox` (mặc định `INBOX`), `receiving_account`, `bank_code`, `allowed_senders JSONB`, `require_dkim BOOLEAN DEFAULT TRUE`, `auto_confirm_order BOOLEAN DEFAULT TRUE`, `poll_interval_sec INT DEFAULT 30`, `is_active`, `last_polled_at`, `last_cursor`, `last_error`, `created_at`, `updated_at`.
   - Worker đọc danh sách mailbox active, poll tuần tự từng mailbox theo `last_cursor` (với mutex/lease để scale nhiều instance `omni-core` không poll trùng).
2. **Hợp nhất Parser + Matching Engine (`BankMailReconcileService`):**
   - Cả **IMAP Poller** lẫn **Forward Webhook (`POST /api/v1/internal/bank-email`)** đều đi qua cùng `Parse()` (đọc `bank_email_templates` DB kết hợp các parser chuẩn hóa `mbbank`, `vietcombank`, `techcombank`, `acb`, `generic`).
   - Trích `amount_minor`, `currency`, `transfer_content (memo)`, `bank_txn_ref`, chuẩn hóa tiếng Việt (`NormalizeMemo`) tìm mã đơn `(PREFIX)?DH[0-9]{6}[A-HJ-NP-Z2-9]{4}`.
   - **Rule đối soát nghiêm ngặt:**
     - Không có mã đơn / nhiều hơn 1 mã đơn → lưu `bank_email_events` (`status = 'unmatched'` / `'ambiguous'`).
     - Đơn thuộc tenant khác → `unmatched` + Audit Log `SECURITY_ORDER_TENANT_MISMATCH`.
     - Đơn đã `paid` hoặc `expired`/`cancelled` → `status = 'ignored'` (hoặc `'paid_late'` đưa vào review queue để admin hoàn tiền/mở lại đơn — **không** tự đánh dấu `paid`).
     - `amount_minor < total_minor` → `status = 'partially_paid'`, cập nhật `storefront_orders.payment_status = 'partially_paid'`, đưa vào review queue chờ phần còn thiếu hoặc nhân viên xử lý.
     - `amount_minor > total_minor` → `status = 'overpaid'`, giữ nguyên ở review queue cho nhân viên quyết định hoàn tiền dư (tránh nuốt tiền thừa thầm lặng).
     - **Khớp chính xác 100% (`amount_minor == total_minor` và `payment_status IN ('unpaid', 'partially_paid')`):**
3. **1 Transaction Nguyên Tử Khi Tự Động Khớp hoặc Match Tay:**
   ```sql
   BEGIN;
     UPDATE storefront_orders
       SET payment_status = 'paid',
           status = 'paid', -- giu tuong thich nguoc
           order_status = CASE WHEN $auto_confirm AND order_status = 'new' THEN 'confirmed' ELSE order_status END,
           paid_at = COALESCE(paid_at, NOW()),
           updated_at = NOW()
     WHERE id = $order_id AND tenant_id = $tenant_id
       AND order_status NOT IN ('cancelled', 'expired');
     INSERT INTO storefront_order_events (...) VALUES ('ORDER_PAID_AUTO', ...);
     INSERT INTO outbox_events (..., event_type='store.order.paid', ...);
     UPDATE bank_email_events
       SET status = 'matched', matched_order_id = $order_id, order_code = $code, resolved_at = NOW()
       WHERE id = $event_id;
   COMMIT;
   ```
   - **Sửa lỗi của `Match()` tay hiện tại:** bắt buộc `Match()` phải kiểm tra đơn chưa `cancelled`/`expired`, chênh lệch tiền phải bắt buộc xác nhận `confirm_mismatch = true` + `reason`, đồng thời ghi đủ **`storefront_order_events` (`ORDER_PAID_MANUAL`)** và **`outbox_events` (`store.order.paid`)**.
   - Bổ sung `auto-migrate / view / deprecation` cho dữ liệu cũ ở `storefront_bank_transfer_notices` (`000131`) để màn hình `/orders/reconciliation` thấy trọn vẹn mọi giao dịch kể cả từ IMAP lẫn Webhook.

---

## 4. Hệ Thống Track Logs & Order Timeline (`storefront_order_events`)

Mọi thay đổi trạng thái thanh toán, xử lý nội bộ, đóng gói, đẩy vận chuyển, webhook hãng giao nhận và hoàn tiền đều **bắt buộc ghi 1 bản ghi append-only** vào `storefront_order_events` (cùng transaction với lệnh thay đổi):

```sql
CREATE TABLE storefront_order_events (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id      UUID NOT NULL,
  order_id       UUID NOT NULL REFERENCES storefront_orders(id) ON DELETE CASCADE,
  order_code     VARCHAR(16) NOT NULL,
  event_type     VARCHAR(64) NOT NULL,
  from_status    VARCHAR(64) NOT NULL DEFAULT '',
  to_status      VARCHAR(64) NOT NULL DEFAULT '',
  actor_type     VARCHAR(24) NOT NULL CHECK (actor_type IN ('system', 'staff', 'shopper', 'webhook_bank', 'webhook_carrier')),
  actor_id       VARCHAR(128) NOT NULL DEFAULT '',
  actor_name     VARCHAR(255) NOT NULL DEFAULT '',
  reason         TEXT NOT NULL DEFAULT '',
  metadata_json  JSONB NOT NULL DEFAULT '{}'::jsonb,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Index (tenant_id, order_id, created_at DESC)
```

### Danh mục `event_type` chuẩn (14 sự kiện cốt lõi)
- `ORDER_CREATED` *(shopper đặt từ Storefront / guest / logged-in)*
- `ORDER_PAID_AUTO` *(Bank Email Auto-Paid / VNPay webhook — kèm `bank`, `bank_txn_ref`, `amount_minor` đã mask STK)*
- `ORDER_PAID_MANUAL` *(nhân viên bấm `Xác nhận thanh toán` hoặc `Match` giao dịch từ Đối soát)*
- `ORDER_CONFIRMED` *(nhân viên bấm `Xác nhận đơn`, hoặc tự động sau khi `paid`)*
- `PACKING_STARTED` *(chuyển `processing`, trừ/chốt giữ tồn kho xuất)*
- `SHIPMENT_CREATED` *(tạo vận đơn thành công — kèm `carrier_code`, `tracking_number`, `fee_minor`, `cod_amount_minor`)*
- `SHIPMENT_STATUS_UPDATED` *(webhook từ hãng ship: `picked_up`, `in_transit`, `out_for_delivery`)*
- `SHIPMENT_DELIVERED` *(giao thành công — nếu đơn COD chuyển `payment_status='cod_collected'`)*
- `SHIPMENT_DELIVERY_FAILED` *(giao thất bại / hẹn giao lại — kèm `fail_reason` từ shipper)*
- `SHIPMENT_RETURNED` *(hoàn hàng về shop — kèm trạng thái nhập lại kho `restocked`)*
- `SHIPMENT_CANCELLED` *(hủy vận đơn trước khi lấy hàng để chọn hãng khác)*
- `ORDER_COMPLETED` *(đã giao & hoàn tất hậu kiểm / chốt doanh thu)*
- `ORDER_CANCELLED` *(hủy đơn — bắt buộc `reason`)*
- `REFUND_RECORDED` *(ghi nhận hoàn tiền cho đơn đã `paid` bị hủy/hoàn hàng — kèm số tiền, mã tham chiếu & `reason`)*
- `INTERNAL_NOTE_ADDED` *(ghi chú nội bộ của nhân viên kho/sale — không lộ ra trang khách hàng)*

---

## 5. Tích Hợp Đối Tác Giao Hàng & Logistics (`CarrierAdapter` & Tracking)

### 5.1 Mở rộng Địa chỉ Giao Hàng & Thông số Kiện hàng trên `storefront_orders`
Checkout Storefront & Drawer CRM bổ sung bộ trường chuẩn để đẩy trực tiếp API các hãng ship VN:
- `shipping_recipient_name`, `shipping_recipient_phone`
- `shipping_province_id`, `shipping_province_name`
- `shipping_district_id`, `shipping_district_name`
- `shipping_ward_code`, `shipping_ward_name`
- `shipping_address_line` *(số nhà, tên đường)*
- `package_weight_gram` *(mặc định tính từ tổng khối lượng SKU hoặc mặc định tối thiểu `200g`)*
- `package_length_cm`, `package_width_cm`, `package_height_cm`

### 5.2 Thiết kế Bảng `tenant_shipping_carriers`, `storefront_shipments`, `shipment_tracking_events`
1. **`tenant_shipping_carriers`:** Lưu cấu hình đối tác vận chuyển theo tenant:
   `id`, `tenant_id`, `carrier_code` (`self_delivery | ghn | ghtk | viettel_post | jt | spx | ahamove`), `display_name`, `encrypted_credentials_json` *(API Token / Shop ID / Client Secret mã hóa AES-256-GCM)*, `webhook_secret`, `pickup_warehouse_json` *(địa chỉ & SĐT kho lấy hàng mặc định)*, `is_default`, `is_active`, `created_at`, `updated_at`.
2. **`storefront_shipments`:** Mỗi lần tạo vận đơn (hỗ trợ tạo lại nếu vận đơn trước bị hủy trước khi bưu tá lấy hàng):
   `id`, `tenant_id`, `order_id`, `order_code`, `carrier_code`, `tracking_number`, `carrier_order_id`, `service_code` *(gói Nhanh / Chuẩn / Hỏa tốc)*, `status` (`label_created | pickup_scheduled | picked_up | in_transit | out_for_delivery | delivered | delivery_failed | returning | returned | cancelled`), `shipping_fee_minor`, `cod_amount_minor`, `weight_gram`, `label_url`, `estimated_delivery_at`, `shipped_at`, `delivered_at`, `cancelled_at`, `last_error`, `created_at`, `updated_at`.
3. **`shipment_tracking_events`:** Lịch sử từng chặng bưu cục (append-only, idempotent):
   `id`, `tenant_id`, `shipment_id`, `dedupe_key` (`UNIQUE (tenant_id, dedupe_key)`), `carrier_status`, `normalized_status`, `location_text`, `description`, `occurred_at`, `raw_payload_json`, `created_at`.

### 5.3 Cổng `CarrierAdapter` & Webhook Tracking Thời Gian Thực
Trong `internal/storefront/domain/shipping/`:
```go
type CarrierAdapter interface {
    Code() string
    CalculateFee(ctx context.Context, req FeeQuoteRequest) ([]ServiceQuote, error)
    CreateShipment(ctx context.Context, req CreateShipmentRequest) (ShipmentResult, error)
    CancelShipment(ctx context.Context, trackingNumber string, reason string) error
    GetLabelURL(ctx context.Context, trackingNumber string) (string, error)
    ParseWebhook(headers http.Header, body []byte, secret string) (WebhookTrackingEvent, error)
}
```
- **Phase 1 (MVP ưu tiên):** `self_delivery` *(Shop tự giao / Grab / Ship ngoài — nhập tay tên tài xế, SĐT & phí)*, **`ghn`** *(Giao Hàng Nhanh)*, **`ghtk`** *(Giao Hàng Tiết Kiệm)*, **`viettel_post`**.
- **Phase 2:** `jt` *(J&T Express)*, `spx`, `ahamove` *(nội thành)*.
- **Webhook (`POST /api/v1/webhooks/shipping/{carrier_code}/{tenant_id}`):**
  1. Verify chữ ký / token từ `tenant_shipping_carriers.webhook_secret` (fail-closed `401` nếu sai).
  2. Chống trùng theo `(tenant_id, dedupe_key)` trên `shipment_tracking_events`.
  3. Cập nhật `storefront_shipments.status`, đồng bộ `storefront_orders.fulfillment_status` & `order_status` (ví dụ `picked_up -> shipping`, `delivered -> delivered`, nếu `payment_method='cod'` tự set `cod_collected`), ghi `storefront_order_events`, phát Socket.IO realtime về CRM và gửi thông báo cho khách (Zalo/LINE/Email/Storefront order detail).

---

## 6. Hợp Đồng REST API Đầy Đủ (Chuẩn `pkg/pagination` & Typed DTOs)

Mọi list endpoint đều dùng `?page=&page_size=` trả `PageResult[T]` (`{ items, total, page, limit, totalPages, hasNext }`) và `Zero map[string]any`:

| Nhóm | Method & Route | Chức năng & Quyền |
| :--- | :--- | :--- |
| **Admin Orders & Stages** | `GET /api/v1/storefront/admin/orders?page=&page_size=&order_status=&payment_status=&fulfillment_status=&carrier=&search=` | List đơn hàng phân trang & lọc theo 3 trục trạng thái |
| | `GET /api/v1/storefront/admin/orders/{code}` | Chi tiết đơn đầy đủ (items, địa chỉ ship, payment intents, active shipment, summary KPI) |
| | `POST /api/v1/storefront/orders/{code}/confirm` | Nhân viên xác nhận đã nhận tiền tay (`orders:confirm_payment`) |
| | `POST /api/v1/storefront/admin/orders/{code}/confirm-order` | Xác nhận đơn (COD hoặc đã paid → `confirmed`, `orders:fulfill`) |
| | `POST /api/v1/storefront/admin/orders/{code}/pack` | Bắt đầu đóng gói (`confirmed → processing`, `orders:fulfill`) |
| | `POST /api/v1/storefront/admin/orders/{code}/cancel` | Hủy đơn kèm `reason` bắt buộc (`orders:cancel`, nhả tồn kho / cảnh báo hoàn tiền nếu đã `paid`) |
| | `POST /api/v1/storefront/admin/orders/{code}/complete` | Chốt hoàn tất đơn sau khi giao thành công (`delivered → completed`) |
| | `POST /api/v1/storefront/admin/orders/{code}/restock` | Xác nhận đã nhận & nhập lại kho khi đơn `returning → returned` |
| | `POST /api/v1/storefront/admin/orders/{code}/refund` | Ghi nhận đã hoàn tiền (`refund_pending → refunded`, kèm `amount_minor`, `reference`, `reason`, quyền `orders:refund`) |
| **Track Logs & Notes** | `GET /api/v1/storefront/admin/orders/{code}/events?page=&page_size=` | Timeline lịch sử xử lý đơn hàng đầy đủ (`storefront_order_events`) |
| | `POST /api/v1/storefront/admin/orders/{code}/notes` | Thêm ghi chú nội bộ (`INTERNAL_NOTE_ADDED`) |
| **Bank Mailbox Config** | `GET/POST /api/v1/storefront/admin/bank-mailboxes` · `PATCH/DELETE .../{id}` | Quản trị kết nối hòm thư nhận biến động số dư đa tenant (mask secret) |
| | `POST /api/v1/storefront/admin/bank-mailboxes/{id}/test` | Kiểm tra kết nối IMAP & thử parse 5 email gần nhất không ghi đơn |
| **Logistics & Shipments** | `GET/POST /api/v1/storefront/admin/shipping/carriers` · `PATCH/DELETE .../{id}` | Cấu hình GHN/GHTK/Viettel Post/Self-Delivery + kho lấy hàng (`settings:edit`) |
| | `POST /api/v1/storefront/admin/shipping/quote` | Lấy báo giá phí ship realtime từ các hãng đang bật cho địa chỉ + trọng lượng đơn |
| | `POST /api/v1/storefront/admin/orders/{code}/shipments` | Tạo vận đơn sang hãng ship (hoặc tự giao), lưu `tracking_number` & `label_url` (`orders:ship`) |
| | `POST /api/v1/storefront/admin/shipments/{id}/cancel` | Hủy vận đơn khi còn `label_created`/`pickup_scheduled` để đẩy hãng khác |
| | `GET /api/v1/storefront/admin/shipments/{id}/label` | Lấy PDF/URL tem in vận đơn AAWB |
| | `POST /api/v1/storefront/admin/shipments/{id}/mark-delivered` · `.../mark-failed` | Nhân viên cập nhật tay đối với đơn `self_delivery` (bắt buộc nhập ghi chú/lý do nếu fail) |
| | `GET /api/v1/storefront/admin/shipments/{id}/tracking?page=&page_size=` | Lịch sử từng chặng giao vận của vận đơn |
| | `POST /api/v1/webhooks/shipping/{carrier_code}/{tenant_id}` | Webhook công khai nhận callback tracking từ hãng vận chuyển (HMAC/Token verified) |

---

## 7. Thiết Kế Nút Bấm & Giao Diện Xử Lý Đơn cho Nhân Viên (`omni-web-next` & `omni-web`)

### 7.1 Ma Trận Nút Bấm Nhân Viên theo Từng Stage (`StorefrontOrderDrawer` & `OrderDetailView`)

Mọi nút mutation quan trọng **bắt buộc** dùng khóa chống double-click (`inFlight Set` ở cấp module hoặc ref lock đồng bộ ngay frame đầu tiên) và mở dialog xác nhận (kèm ô nhập `reason` bắt buộc cho thao tác rủi ro):

| Trạng thái hiện tại (`order_status` / `payment_status`) | Nút Chính (`Primary CTA`) | Nút Phụ (`Secondary Actions`) | Nút Rủi Ro (`Danger` + Bắt buộc lý do) | Quyền RBAC & Hệ quả |
| :--- | :--- | :--- | :--- | :--- |
| **`new` + `unpaid` / `partially_paid`** *(CK / VietQR chưa đủ)* | **`Xác nhận thanh toán`** *(nếu khách gửi bill ngoài bank mail)* | `Copy hướng dẫn CK`, `Mở chat khách`, `Thêm ghi chú` | **`Hủy đơn`** *(Dialog nhập lý do)* | `orders:confirm_payment` / `orders:cancel` → Gửi `store.order.paid` & ghi `ORDER_PAID_MANUAL` |
| **`new` + `cod_pending`** *(Đơn COD mới)* | **`Xác nhận đơn COD`** | `Mở chat khách`, `Thêm ghi chú` | **`Hủy đơn`** *(Dialog nhập lý do)* | `orders:fulfill` → Chuyển `confirmed`, giữ tồn kho, ghi `ORDER_CONFIRMED` |
| **`new` + `paid`** *(Bank Mail đã tự động paid nhưng tắt auto-confirm)* | **`Xác nhận đơn`** | `Xem giao dịch Bank Mail`, `Mở chat khách` | **`Hủy đơn & Chuyển hoàn tiền`** | `orders:fulfill` → `confirmed` |
| **`confirmed`** *(Sẵn sàng soạn hàng)* | **`Bắt đầu đóng gói`** | `In phiếu soạn hàng`, `Mở chat khách` | **`Hủy đơn`** *(nếu `paid` cảnh báo bước Hoàn tiền)* | `orders:fulfill` → `processing` |
| **`processing`** *(Đang đóng gói)* | **`Tạo vận đơn & Đẩy hãng ship`** *(mở `CreateShipmentDialog`)* | `In phiếu đóng gói`, `Thêm ghi chú` | **`Hủy đơn`** *(chưa đẩy ship)* | `orders:ship` → Gọi `CarrierAdapter`, nhận `tracking_number`, chuyển `ready_to_ship` |
| **`ready_to_ship`** *(Đã có mã vận đơn, chờ bưu tá)* | **`In tem vận đơn (AWB)`** | `Copy mã vận đơn`, `Cập nhật đã giao` *(chỉ hiện với `self_delivery`)* | **`Hủy vận đơn`** *(nếu bưu tá chưa lấy)* | `orders:ship` → Mở PDF label hoặc hủy vận đơn quay về `processing` |
| **`shipping`** *(Đang giao bởi bưu tá)* | *(Theo dõi tự động qua Webhook)* / `Cập nhật đã giao` *(chỉ `self_delivery`)* | `Xem hành trình chi tiết`, `Copy link tracking`, `Mở chat khách` | `Báo giao thất bại` *(chỉ `self_delivery`)* | Cập nhật `delivered` / `delivery_failed` |
| **`delivery_failed`** *(Giao không thành công)* | **`Đẩy giao lại / Gọi khách`** | `Mở chat / Gọi SĐT khách`, `Xem lý do từ shipper` | **`Xác nhận hoàn hàng`** *(nếu `self_delivery`)* | Phối hợp bưu cục hoặc ghi chú xử lý |
| **`returning`** *(Hàng đang hoàn về kho)* | **`Xác nhận đã nhận hàng & Nhập kho`** | `Xem hành trình hoàn` | — | `orders:fulfill` → Chuyển `returned`, cộng lại tồn kho (`restock`), nếu `paid` tự mở `refund_pending` |
| **`returned` hoặc `cancelled` lúc đã `paid`** | **`Ghi nhận hoàn tiền`** *(chỉ hiện khi `payment_status = refund_pending`)* | `Xem timeline & bằng chứng` | — | `orders:refund` → Nhập số tiền + mã GD hoàn → `refunded` + `REFUND_RECORDED` |
| **`delivered`** *(Đã giao tới khách)* | **`Hoàn tất đơn`** | `In hóa đơn VAT`, `Mở chat CSKH` | `Mở yêu cầu hoàn trả` *(Return)* | `orders:fulfill` → `completed` |

### 7.2 Bố Cục Chi Tiết Màn Hình Trên CRM (`omni-web-next` & `omni-web` Vue)

1. **Màn hình Danh sách Đơn Storefront (`/orders/storefront`):**
   - **Thanh Tab Quick-Filter (kèm số đếm badge theo trạng thái):** `Tất cả` | `Chờ TT` (`unpaid`) | `Chờ xác nhận` (`new`) | `Đang đóng gói` (`processing`) | `Chờ lấy / Đang giao` (`ready_to_ship` + `shipping`) | `Giao lỗi / Hoàn` (`delivery_failed` + `returning`) | `Hoàn tất` (`delivered` + `completed`) | `Chờ hoàn tiền`.
   - **Cột bảng chuẩn:** Mã đơn (`DH...`) | Khách hàng & SĐT | Tổng tiền + Tag PTTT (`VietQR/CK`, `VNPay`, `COD`) | **Badge Thanh toán** | **Badge Giao nhận + Mã vận đơn (click copy)** | Ngày tạo | Thao tác nhanh.
2. **Ngăn Kéo / Trang Chi Tiết Đơn Hàng (`StorefrontOrderDrawer` / `OrderDetailView`):**
   - **Đỉnh drawer — Stepper 6 bước trực quan:** `[1. Đặt đơn]` → `[2. Thanh toán]` → `[3. Đóng gói]` → `[4. Vận chuyển]` → `[5. Đã giao]` → `[6. Hoàn tất]` (hiển thị đỏ nếu `cancelled` / `delivery_failed` / `returning`).
   - **Thanh Action Bar cố định phía trên:** render đúng bộ nút Primary / Secondary / Danger theo Ma trận §7.1.
   - **Khối Thông tin Vận chuyển & Hành trình (`Logistics & Tracking Card`):** Hiện tên hãng ship (`GHN` / `GHTK` / `Viettel Post` / `Tự giao`), Mã vận đơn (`copy` + `[In tem AWB]`), Số tiền thu hộ **COD**, địa chỉ giao đầy đủ, và danh sách chặng giao vận từ mới nhất tới cũ nhất.
   - **Khối Track Logs & Ghi chú nội bộ (`Timeline Card`):** Render mọi sự kiện từ `storefront_order_events` (ai thực hiện, thời gian `Intl`, `from -> to`, lý do, mã tham chiếu bank/shipper) + ô nhập **Ghi chú nội bộ** lưu trực tiếp không làm bẩn trạng thái đơn.
3. **Modal Tạo Vận Đơn (`CreateShipmentDialog`):**
   - Khi bấm **`Tạo vận đơn & Đẩy hãng ship`**: tự động điền địa chỉ nhận & tổng khối lượng đơn, gọi `POST /shipping/quote` hiển thị danh sách bảng giá song song (GHN / GHTK / Viettel Post + thời gian dự kiến + nút chọn **Shop tự giao**), tự động gán `COD = 0đ` nếu `payment_status == 'paid'` hoặc `COD = total_minor` nếu `payment_method == 'cod'`.
4. **Cấu hình tại `/settings/payments` & `/settings/shipping`:**
   - Tab **`Email đối soát tự động`** trong `/settings/payments`: form nhập IMAP Host / Port / User / App Password (ẩn mật khẩu khi edit), số tài khoản nhận, checkbox Bật tự xác nhận đơn khi `paid`, nút **`[Test kết nối & Đọc thử 5 mail]`**, hiển thị `last_polled_at` & `last_error` realtime.
   - Trang mới **`/settings/shipping`** (`Cấu hình › Đối tác giao hàng`): kết nối API Token GHN / GHTK / Viettel Post + địa chỉ kho lấy hàng mặc định + copy Webhook URL.
5. **Tương thích cả 2 Frontend (`omni-web-next` & `omni-web` Vue):**
   - `omni-web-next`: hoàn thiện `/orders/storefront`, `/orders/reconciliation`, `/settings/payments` + `/settings/shipping` (xóa bỏ flags `STOREFRONT_ORDER_DETAIL_SUPPORTED = false` & `STOREFRONT_ORDER_CANCEL_SUPPORTED = false` trong `src/api/storefront-orders.ts`).
   - `omni-web` (Vue 3 + Vuetify 4): giữ sidebar `DefaultLayout.vue` (`#251`), bổ sung `StorefrontOrdersView.vue`, `BankReconciliationView.vue` (đã ghi tại `BANK-EMAIL-RECONCILIATION-SPEC.md` §6.1), `ShippingSettingsView.vue` và tái dùng trọn bộ API `omni-core` bên trên.

---

## 8. Lộ Trình Triển Khai Đề Xuất (Phases E1–E5 — Chờ Chốt Để Lên Issue)

| Phase | Phạm vi chính | Repo / BC |
| :--- | :--- | :--- |
| **Phase E1** | Mở rộng `storefront_orders` (`payment_status`, `order_status`, `fulfillment_status`, địa chỉ ship phân cấp) + bảng `storefront_order_events` append-only + Admin Order Stage APIs (`confirm-order`, `pack`, `cancel`, `complete`, `restock`, `refund`, `notes`, `events` phân trang) | `omni-core` (`internal/storefront`) |
| **Phase E2** | Hợp nhất Bank Mail Reader (đa tenant `tenant_bank_mailboxes` + dùng chung `BankMailParser` & `bank_email_templates` cho cả IMAP lẫn Webhook + sửa manual `Match()` phát `outbox_events` + `storefront_order_events`) | `omni-core` (`internal/storefront` `bankmail` & `reconciliation`) |
| **Phase E3** | Cổng `CarrierAdapter` + Adapter Phase 1 (`self_delivery`, `ghn`, `ghtk`, `viettel_post`) + `tenant_shipping_carriers`, `storefront_shipments`, `shipment_tracking_events` + Webhook Tracking công khai & COD settlement | `omni-core` (`internal/storefront` `shipping`) |
| **Phase E4** | Frontend CRM **Next.js (`omni-web-next`)**: Ma trận nút nhân viên, Stepper, `CreateShipmentDialog`, Timeline Track Logs, Tab Email Đối soát (`/settings/payments`) & Trang `/settings/shipping` | `omni-web-next` |
| **Phase E5** | Frontend CRM **Vue 3 + Vuetify 4 (`omni-web`)**: Parity cho `/orders/storefront`, `/orders/reconciliation` (`BankReconciliationView.vue`), Timeline, Vận đơn & `/settings/shipping` | `omni-web` |
