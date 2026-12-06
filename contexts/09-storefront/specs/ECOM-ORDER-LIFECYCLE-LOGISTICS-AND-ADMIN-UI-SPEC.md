# Đặc Tả Full Flow E-Commerce Storefront: Đối Soát Mail Tự Động, Vòng Đời Đơn Hàng, Track Logs, Logistics & Giao Diện Xử Lý Nhân Viên

> **Mã tài liệu:** `SPEC-STOREFRONT-ECOM-FLOW-001`  
> **Trạng thái:** DESIGN APPROVED — OMNICHANNEL E-COM, LOGISTICS & CHAT QR FLOW (SYNCED WITH ERP & BACKOFFICE P&L SPECS)  
> **Ngôn ngữ tài liệu:** Tiếng Việt (mã định danh, SQL, Go package, HTTP route, status giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`BANK-EMAIL-RECONCILIATION-SPEC.md`](./BANK-EMAIL-RECONCILIATION-SPEC.md) (`SPEC-STOREFRONT-BANK-RECON-001`)
> - [`VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md`](./VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md) (`SPEC-ECOM-QR-SALES-INV-001` — Thư viện `pkg/vietqr` PNG/SVG/Card, chốt đơn Sales & biến động tồn kho theo từng trạng thái)
> - [`INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md`](../../../architecture/INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md) (`SPEC-ARCH-INTEGRATION-HUB-001` — Hybrid Integration Hub & Custom Carrier Adapter)
> - [`PAYMENT-METHODS-ADAPTER-SPEC.md`](./PAYMENT-METHODS-ADAPTER-SPEC.md)
> - [`STOREFRONT-BC9-SPEC.md`](./STOREFRONT-BC9-SPEC.md)
> - [`MULTI-ERP-INVENTORY-SYNC-SPEC.md`](../../05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md) (`SPEC-DEAL-ERP-INVENTORY-001` — Đồng bộ tồn kho & giá vốn đa ERP)
> - [`BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md`](./BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md) (`SPEC-BACKOFFICE-OPS-PNL-001` — Vận hành, Doanh số & Kế toán Lời Lãi P&L)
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

1. **`payment_status`:** `unpaid` | `partially_paid` | `paid` | `cod_pending` | `cod_reconciling` *(hãng ship đã giao xong, chờ đối soát tiền COD về)* | `cod_collected` | `refund_pending` | `refunded`
2. **`order_status` (Stage xử lý đơn hàng trong CRM):**
   `new` → `confirmed` → `processing` → `ready_to_ship` → `shipping` → `delivered` → `completed`
   *(nhánh ngoại lệ: `delivery_failed` → `returning` → `returned`, hoặc `cancelled` / `expired`)*
3. **`fulfillment_status` (Trạng thái vận đơn hãng ship):**
   `unfulfilled` | `label_created` | `pickup_scheduled` | `picked_up` | `in_transit` | `out_for_delivery` | `delivered` | `delivery_failed` | `returning` | `returned` | `cancelled`

### 2.1 Sơ đồ End-to-End Omnichannel Flow (Website + Chat QR → Mail Auto-Paid → Đóng gói → Hãng Ship → P&L)

```mermaid
flowchart LR
  C["Website Checkout hoa Chat / AI Agent"] -->|"Rule phi ship + Giu ton kho BC 5"| ORD["Tao don DH... (source_channel, unit_cost_minor)"]
  ORD -->|"Chuyen khoan / VietQR"| PP["payment_status=unpaid, order_status=new (Gui QR qua Chat neu can)"]
  ORD -->|"COD (Thu ho khi giao)"| COD["payment_status=cod_pending, order_status=new"]
  ORD -->|"VNPay / Cong thanh toan"| VNP["payment_status=unpaid -> Callback VNPay"]

  BANK["Bank Email Poller (1-3 phut/lan) / Webhook"] -->|"Parser + Template DB"| REC{"Khop ma DH... va dung so tien?"}
  REC -->|"Khop chinh xac"| PAID["Atomic TX: payment_status=paid + confirm + outbox store.order.paid"]
  REC -->|"Thieu/Du/Khong ma/Nhieu ma"| Q["bank_email_events (unmatched/partially_paid)"]
  Q -->|"Nhan vien CRM bam Gan don + Reason"| PAID
  VNP --> PAID
  PAID -->|"Auto-confirm + Bao khach trong Chat"| CONF["order_status=confirmed + Tru ton kho / Sync ERP"]

  PP -->|"Nhan vien Xac nhan TT tay"| PAID
  COD -->|"Staff bam Xac nhan don COD"| CONF

  CONF -->|"Bam Bat dau dong goi"| PACK["order_status=processing"]
  PACK -->|"Chon hang tu nhieu doi tac (GHN/GHTK/VTP/Tu giao)"| RTS["order_status=ready_to_ship + tracking_number"]
  RTS -->|"Webhook: picked_up / in_transit"| SHIP["order_status=shipping + Timeline Event"]

  SHIP -->|"Webhook: delivered"| DEL["order_status=delivered (COD -> cod_reconciling; Tu giao -> cod_collected)"]
  DEL -->|"Doi soat COD / Qua han doi tra"| DONE["order_status=completed -> Hoa hong Sale & P&L"]

  SHIP -->|"Webhook: delivery_failed / return"| RET["delivery_failed -> returning -> returned + Nhap kho ERP + Hoan tien"]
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

1. **Cấu hình Mailbox theo Tenant & Lịch Poll 1–3 Phút (`tenant_bank_mailboxes`):**
   - Thay biến môi trường single-tenant (`BANKMAIL_TENANT_ID`, `BANKMAIL_IMAP_*`) bằng bảng DB:
     `id`, `tenant_id`, `provider` (`imap | forward_webhook`), `imap_host`, `imap_port`, `imap_user`, `encrypted_imap_secret` *(mã hóa AES-256-GCM)*, `mailbox` (mặc định `INBOX`), `receiving_account`, `bank_code`, `allowed_senders JSONB`, `require_dkim BOOLEAN DEFAULT TRUE`, `auto_confirm_order BOOLEAN DEFAULT TRUE`, `poll_interval_sec INT NOT NULL DEFAULT 60 CHECK (poll_interval_sec BETWEEN 60 AND 180)` *(khóa lịch quét **1–3 phút/lần**, mặc định `60s`)*, `is_active`, `last_polled_at`, `last_cursor`, `last_error`, `created_at`, `updated_at`.
   - Worker chạy nền trên `omni-core` dùng distributed PostgreSQL advisory/lease lock (`SELECT ... FOR UPDATE SKIP LOCKED`) để các bản replica không poll trùng một mailbox, cộng thêm nút **`[Kiểm tra mail ngay]`** (`POST .../poll-now`) cho nhân viên khi khách báo vừa chuyển khoản xong.
2. **Hợp nhất Parser + Matching Engine & Phản hồi Ngược Lại Vào Chat Đa Kênh:**
   - Khi khách tạo đơn từ **Website** hoặc từ **Chat CRM** và hệ thống sinh mã **VietQR** (nội dung chuyển khoản tự gắn mã đơn `DH...`), ngân hàng gửi email biến động số dư → `1–3 phút` sau worker (hoặc Forward Webhook) chạy `Parse()` đọc `bank_email_templates` DB + 4 parser bank VN (`mbbank`, `vietcombank`, `techcombank`, `acb`, `generic`), chuẩn hóa tiếng Việt (`NormalizeMemo`) trích mã `DH[0-9]{6}[A-HJ-NP-Z2-9]{4}` và `amount_minor`.
   - Consumer của event `store.order.paid`: ngoài gửi email xác nhận đơn Website & báo Socket.IO CRM, nếu đơn có **`source_channel = 'crm_chat'`** và **`conversation_id != nil`**, tự động gửi **tin nhắn xác nhận thanh toán thành công + cập nhật trạng thái đơn** trở lại đúng cuộc hội thoại chat đó (Zalo / LINE / WhatsApp / FB / Telegram / Webchat) cho khách hàng và sale phụ trách!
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

### 5.1 Mở rộng Trường Đa Kênh, Giá Vốn & Địa chỉ Giao Hàng trên `storefront_orders` / `storefront_order_items`
- **Bổ sung trên `storefront_orders`:**
  - Nguồn & Hội thoại đa kênh: `source_channel` (`storefront_web | crm_chat | ai_agent | external_pos`), `conversation_id UUID NULL`, `channel_type VARCHAR(32)`, `seller_user_id UUID NULL`.
  - Tách bạch 2 loại phí ship (cốt lõi cho P&L Backoffice):
    - **`shipping_fee_customer_minor`:** phí ship thực thu của khách (tính theo `shipping_pricing_rules` hoặc sale chốt ở Chat).
    - **`shipping_fee_carrier_minor`:** phí ship thực tế hãng vận chuyển thu của shop (cập nhật khi tạo vận đơn & đối soát hãng).
  - Địa chỉ giao hàng phân cấp: `shipping_recipient_name`, `shipping_recipient_phone`, `shipping_province_id`, `shipping_province_name`, `shipping_district_id`, `shipping_district_name`, `shipping_ward_code`, `shipping_ward_name`, `shipping_address_line`, `package_weight_gram` *(mặc định `200g` hoặc theo tổng khối lượng SKU)*, `package_length_cm`, `package_width_cm`, `package_height_cm`.
- **Bổ sung trên `storefront_order_items` (`000106`):**
  - **`unit_cost_minor BIGINT NOT NULL DEFAULT 0`:** Snapshot **giá vốn (COGS)** từ `products.cost_price` (`BC 5`) ngay lúc đặt/tạo đơn soạn thảo; giá nhập sau này đổi không làm sai lịch sử báo cáo lời lãi P&L.

### 5.2 Multi-Carrier Selection & Quy Tắc Định Giá Phí Ship (`shipping_pricing_rules`)

1. **Cho phép bật & dùng đồng thời nhiều hãng vận chuyển (`tenant_shipping_carriers`):**
   - Tenant có thể kết nối nhiều hãng cùng lúc (`self_delivery`, `ghn`, `ghtk`, `viettel_post`, `jt`, `spx`, `ahamove`), chọn 1 hãng mặc định (`is_default`), và khi tạo đơn hoặc đẩy ship có thể so sánh phí song song để chọn hãng tối ưu cho từng đơn (`carrier_code`).
   - Bảng `tenant_shipping_carriers`: `id`, `tenant_id`, `carrier_code`, `display_name`, `encrypted_credentials_json` *(AES-256-GCM)*, `webhook_secret`, `pickup_warehouse_json`, `is_default`, `is_active`, `created_at`, `updated_at`.
2. **Engine Quy Tắc Tính Phí Ship Dùng Chung cho Website, Chat CRM & AI Agent (`shipping_pricing_rules`):**
   - Thống nhất một công thức tính phí ship giữa Checkout Website, `OrderComposer` trong Chat và AI Copilot (`BC 7`) — không để mỗi kênh báo một giá khác nhau:
     - `pricing_mode`: `carrier_actual` *(lấy đúng báo giá API hãng thứ 3)* | `carrier_plus_markup` *(giá API + phụ phí đóng gói/nhân sự)* | `subsidized_cap` *(shop trợ giá phần vượt ngưỡng, khách trả tối đa trần quy định)* | `flat_zone` *(đồng giá theo nội thành/tỉnh)* | `free_ship_threshold` *(miễn phí khi đơn `>= threshold_minor`)*.
     - Lưu snapshot cấu hình: `rule_id`, `carrier_code`, `pricing_mode`, `flat_fee_minor`, `markup_minor`, `customer_cap_minor`, `free_ship_threshold_minor`, `province_zone` (`same_province | inter_region | nationwide`), `is_active`, `priority`.
     - Trong **CRM Chat**, nhân viên/AI vẫn có thể bấm **Ghi đè phí ship (`staff_override`)** (bắt buộc lưu `reason` & `actor_id` vào `storefront_order_events`).
3. **`storefront_shipments` & `shipment_tracking_events`:**
   - **`storefront_shipments`:** `id`, `tenant_id`, `order_id`, `order_code`, `carrier_code`, `tracking_number`, `carrier_order_id`, `service_code`, `status` (`label_created | pickup_scheduled | picked_up | in_transit | out_for_delivery | delivered | delivery_failed | returning | returned | cancelled`), `shipping_fee_minor`, `return_shipping_fee_minor`, `cod_amount_minor`, `weight_gram`, `label_url`, `estimated_delivery_at`, `shipped_at`, `delivered_at`, `cancelled_at`, `last_error`, `created_at`, `updated_at`.
   - **`shipment_tracking_events`:** `id`, `tenant_id`, `shipment_id`, `dedupe_key` (`UNIQUE (tenant_id, dedupe_key)`), `carrier_status`, `normalized_status`, `location_text`, `description`, `occurred_at`, `raw_payload_json`, `created_at`.

### 5.3 Cổng `CarrierAdapter`, Luồng Chat VietQR & Webhook Tracking Thời Gian Thực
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
- **Phase 1 (MVP — tích hợp đa hãng chọn linh hoạt):** `self_delivery` *(Shop tự giao / Grab / Ship ngoài)*, **`ghn`** *(Giao Hàng Nhanh)*, **`ghtk`** *(Giao Hàng Tiết Kiệm)*, **`viettel_post`**.
- **Phase 2:** `jt` *(J&T Express)*, `spx`, `ahamove`.
- **Luồng Chốt Đơn Đa Kênh qua Chat + VietQR (`crm_chat` / `ai_agent`):**
  1. Sale hoặc AI Agent mở `OrderComposer` ngay trong `/chat`, chọn SKU (`BC 5` kiểm tra tồn kho thực tế từ ERP/Omni), chọn địa chỉ giao, gọi `POST .../shipping/quote` lấy báo giá thực từ các hãng đã kích hoạt kèm `shipping_pricing_rules` để chốt đúng phí thu khách.
  2. Tạo đơn `DH...` (`POST /api/v1/storefront/admin/orders/from-chat`, snapshot `unit_cost_minor`, giữ tồn kho `stock_reservations`), bấm **`[Gửi VietQR & Chi tiết đơn vào Chat]`** (`POST .../send-qr-chat`) đẩy mã QR chuyển khoản (chứa mã `DH...`) thẳng vào `conversation_id` (Zalo / LINE / WhatsApp / FB / Webchat).
  3. Khi khách chuyển khoản, Worker quét email ngân hàng `1–3 phút/lần` → tự động chuyển `payment_status = 'paid'`, `order_status = 'confirmed'`, trừ tồn kho / đồng bộ ERP, và **tự đẩy tin nhắn xác nhận đã nhận tiền vào chính khung Chat đó**.
- **Webhook (`POST /api/v1/webhooks/shipping/{carrier_code}/{tenant_id}`):**
  1. Verify chữ ký / token từ `tenant_shipping_carriers.webhook_secret` (`401` fail-closed nếu sai).
  2. Chống trùng theo `(tenant_id, dedupe_key)` trên `shipment_tracking_events`.
  3. Cập nhật `storefront_shipments.status` & `storefront_orders.fulfillment_status` / `order_status` (`picked_up -> shipping`, `delivered -> delivered`). Với đơn **COD**:
     - Giao qua **hãng ship (GHN/GHTK/VTP)**: tự chuyển `payment_status = 'cod_reconciling'` chờ đối soát bảng kê tiền COD hàng tuần ở Backoffice Kế toán → chuyển `cod_collected` khi khớp tiền về bank.
     - Giao qua **`self_delivery`**: cho phép nhân viên bấm `Xác nhận đã thu COD` chuyển thẳng `cod_collected`.
  4. Ghi `storefront_order_events`, phát Socket.IO realtime về CRM và gửi thông báo cho khách.

---

## 6. Hợp Đồng REST API Đầy Đủ (Chuẩn `pkg/pagination` & Typed DTOs)

Mọi list endpoint đều dùng `?page=&page_size=` trả `PageResult[T]` (`{ items, total, page, limit, totalPages, hasNext }`) và `Zero map[string]any`:

| Nhóm | Method & Route | Chức năng & Quyền |
| :--- | :--- | :--- |
| **Admin Orders & Stages** | `GET /api/v1/storefront/admin/orders?page=&page_size=&order_status=&payment_status=&fulfillment_status=&source_channel=&carrier=&search=` | List đơn hàng phân trang & lọc theo 3 trục trạng thái + nguồn kênh |
| | `GET /api/v1/storefront/admin/orders/{code}` | Chi tiết đơn đầy đủ (items + `unit_cost_minor` nếu có quyền, địa chỉ ship, payment intents, active shipment, summary KPI) |
| | `POST /api/v1/storefront/admin/orders/from-chat` | Tạo đơn `DH...` trực tiếp từ Chat/AI Agent (gắn `conversation_id`, `source_channel='crm_chat'`, giữ tồn kho & tính phí ship rule) |
| | `POST /api/v1/storefront/admin/orders/{code}/send-qr-chat` | Sinh VietQR chứa mã `DH...` & đẩy tin `BankTransferBubble` vào hội thoại chat tương ứng (`BC 2`/`BC 4`) |
| | `POST /api/v1/storefront/orders/{code}/confirm` | Nhân viên xác nhận đã nhận tiền tay (`orders:confirm_payment`) |
| | `POST /api/v1/storefront/admin/orders/{code}/confirm-order` | Xác nhận đơn (COD hoặc đã paid → `confirmed`, `orders:fulfill`) |
| | `POST /api/v1/storefront/admin/orders/{code}/pack` | Bắt đầu đóng gói (`confirmed → processing`, `orders:fulfill`) |
| | `POST /api/v1/storefront/admin/orders/{code}/cancel` | Hủy đơn kèm `reason` bắt buộc (`orders:cancel`, nhả tồn kho / cảnh báo hoàn tiền nếu đã `paid`) |
| | `POST /api/v1/storefront/admin/orders/{code}/complete` | Chốt hoàn tất đơn sau khi giao thành công (`delivered → completed`) |
| | `POST /api/v1/storefront/admin/orders/{code}/restock` | Xác nhận đã nhận & nhập lại kho khi đơn `returning → returned` (đẩy `+qty` sang ERP nếu bật 2 chiều) |
| | `POST /api/v1/storefront/admin/orders/{code}/refund` | Ghi nhận đã hoàn tiền (`refund_pending → refunded`, kèm `amount_minor`, `reference`, `reason`, quyền `orders:refund`) |
| **Track Logs & Notes** | `GET /api/v1/storefront/admin/orders/{code}/events?page=&page_size=` | Timeline lịch sử xử lý đơn hàng đầy đủ (`storefront_order_events`) |
| | `POST /api/v1/storefront/admin/orders/{code}/notes` | Thêm ghi chú nội bộ (`INTERNAL_NOTE_ADDED`) |
| **Bank Mailbox Config** | `GET/POST /api/v1/storefront/admin/bank-mailboxes` · `PATCH/DELETE .../{id}` | Quản trị hòm thư nhận biến động số dư đa tenant (`poll_interval_sec 60–180s`, mask secret) |
| | `POST /api/v1/storefront/admin/bank-mailboxes/{id}/test` | Kiểm tra kết nối IMAP & thử parse 5 email gần nhất không ghi đơn |
| | `POST /api/v1/storefront/admin/bank-mailboxes/{id}/poll-now` | Kích hoạt quét mail thủ công ngay lập tức (bổ trợ lịch `1–3 phút/lần`) |
| **Logistics & Pricing Rules** | `GET/POST /api/v1/storefront/admin/shipping/carriers` · `PATCH/DELETE .../{id}` | Cấu hình đồng thời nhiều đối tác GHN/GHTK/Viettel Post/Self-Delivery + kho lấy hàng (`settings:edit`) |
| | `GET/POST /api/v1/storefront/admin/shipping/pricing-rules` · `PATCH/DELETE .../{id}` | Quy định giá/phí ship (trợ giá, markup, đồng giá vùng, free ship threshold) dùng chung Website & Chat |
| | `POST /api/v1/storefront/admin/shipping/quote` *(và public checkout quote)* | Trả đồng thời bảng giá gốc từng hãng ship + **giá sau quy tắc thu khách (`customer_fee_minor`)** |
| | `POST /api/v1/storefront/admin/orders/{code}/shipments` | Tạo vận đơn sang hãng ship đã chọn (hoặc tự giao), lưu `tracking_number` & `label_url` (`orders:ship`) |
| | `POST /api/v1/storefront/admin/shipments/{id}/cancel` | Hủy vận đơn khi còn `label_created`/`pickup_scheduled` để đẩy hãng khác |
| | `GET /api/v1/storefront/admin/shipments/{id}/label` | Lấy PDF/URL tem in vận đơn AWB |
| | `POST /api/v1/storefront/admin/shipments/{id}/mark-delivered` · `.../mark-failed` · `.../collect-cod` | Nhân viên cập nhật tay đối với đơn `self_delivery` (giao xong / giao thất bại / thu COD tiền mặt) |
| | `GET /api/v1/storefront/admin/shipments/{id}/tracking?page=&page_size=` | Lịch sử từng chặng giao vận của vận đơn |
| | `POST /api/v1/webhooks/shipping/{carrier_code}/{tenant_id}` | Webhook công khai nhận callback tracking từ hãng vận chuyển (HMAC/Token verified) |

---

## 7. Thiết Kế Nút Bấm & Giao Diện Xử Lý Đơn cho Nhân Viên (`omni-web-next` & `omni-web`)

### 7.1 Ma Trận Nút Bấm Nhân Viên theo Từng Stage (`StorefrontOrderDrawer` & `OrderDetailView`)

Mọi nút mutation quan trọng **bắt buộc** dùng khóa chống double-click (`inFlight Set` ở cấp module hoặc ref lock đồng bộ ngay frame đầu tiên) và mở dialog xác nhận (kèm ô nhập `reason` bắt buộc cho thao tác rủi ro):

| Trạng thái hiện tại (`order_status` / `payment_status`) | Nút Chính (`Primary CTA`) | Nút Phụ (`Secondary Actions`) | Nút Rủi Ro (`Danger` + Bắt buộc lý do) | Quyền RBAC & Hệ quả |
| :--- | :--- | :--- | :--- | :--- |
| **`new` + `unpaid` / `partially_paid`** *(CK / VietQR chưa đủ)* | **`Gửi VietQR vào Chat`** *(nếu đơn có `conversation_id`)* / **`Xác nhận thanh toán`** | `Copy hướng dẫn CK`, `Mở chat khách`, `Kiểm tra mail ngay`, `Thêm ghi chú` | **`Hủy đơn`** *(Dialog nhập lý do)* | `orders:confirm_payment` / `orders:cancel` → Đẩy QR vào chat hoặc phát `store.order.paid` |
| **`new` + `cod_pending`** *(Đơn COD mới)* | **`Xác nhận đơn COD`** | `Mở chat khách`, `Thêm ghi chú` | **`Hủy đơn`** *(Dialog nhập lý do)* | `orders:fulfill` → Chuyển `confirmed`, giữ tồn kho, ghi `ORDER_CONFIRMED` |
| **`new` + `paid`** *(Bank Mail tự paid nhưng tắt auto-confirm)* | **`Xác nhận đơn`** | `Xem giao dịch Bank Mail`, `Mở chat khách` | **`Hủy đơn & Chuyển hoàn tiền`** | `orders:fulfill` → `confirmed` |
| **`confirmed`** *(Sẵn sàng soạn hàng)* | **`Bắt đầu đóng gói`** | `In phiếu soạn hàng`, `Mở chat khách` | **`Hủy đơn`** *(nếu `paid` cảnh báo bước Hoàn tiền)* | `orders:fulfill` → `processing` |
| **`processing`** *(Đang đóng gói)* | **`Tạo vận đơn & Đẩy hãng ship`** *(mở `CreateShipmentDialog`)* | `In phiếu đóng gói`, `Thêm ghi chú` | **`Hủy đơn`** *(chưa đẩy ship)* | `orders:ship` → Gọi `CarrierAdapter`, nhận `tracking_number`, chuyển `ready_to_ship` |
| **`ready_to_ship`** *(Đã có mã vận đơn, chờ bưu tá)* | **`In tem vận đơn (AWB)`** | `Copy mã vận đơn`, `Cập nhật đã giao` *(chỉ hiện với `self_delivery`)* | **`Hủy vận đơn`** *(nếu bưu tá chưa lấy)* | `orders:ship` → Mở PDF label hoặc hủy vận đơn quay về `processing` |
| **`shipping`** *(Đang giao bởi bưu tá)* | *(Theo dõi tự động qua Webhook)* / `Cập nhật đã giao` *(chỉ `self_delivery`)* | `Xem hành trình chi tiết`, `Copy link tracking`, `Mở chat khách` | `Báo giao thất bại` *(chỉ `self_delivery`)* | Cập nhật `delivered` (`cod_reconciling` / `cod_collected`) hoặc `delivery_failed` |
| **`delivery_failed`** *(Giao không thành công)* | **`Đẩy giao lại / Gọi khách`** | `Mở chat / Gọi SĐT khách`, `Xem lý do từ shipper` | **`Xác nhận hoàn hàng`** *(nếu `self_delivery`)* | Phối hợp bưu cục hoặc ghi chú xử lý |
| **`returning`** *(Hàng đang hoàn về kho)* | **`Xác nhận đã nhận hàng & Nhập kho`** | `Xem hành trình hoàn` | — | `orders:fulfill` → Chuyển `returned`, cộng lại tồn kho (`restock` + đẩy ERP), nếu `paid` tự mở `refund_pending` |
| **`returned` hoặc `cancelled` lúc đã `paid`** | **`Ghi nhận hoàn tiền`** *(chỉ hiện khi `payment_status = refund_pending`)* | `Xem timeline & bằng chứng` | — | `orders:refund` → Nhập số tiền + mã GD hoàn → `refunded` + `REFUND_RECORDED` |
| **`delivered` + `cod_reconciling`** *(Chờ COD hãng ship về)* | *(Chờ đối soát COD Batch tại Backoffice Kế toán)* / `Thu tiền COD` *(nếu `self_delivery`)* | `Mở bảng kê Đối soát COD` | — | Link thẳng sang màn đối soát COD (`SPEC-BACKOFFICE-OPS-PNL-001`) |
| **`delivered` + `paid` / `cod_collected`** *(Đã giao & xong tiền)* | **`Hoàn tất đơn`** | `In hóa đơn VAT`, `Mở chat CSKH` | `Mở yêu cầu hoàn trả` *(Return)* | `orders:fulfill` → `completed` (chốt doanh số, hoa hồng & P&L) |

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
4. **Tạo đơn & Gửi VietQR trực tiếp trong Chat (`/chat` `OrderComposer`):**
   - Trong `OrderComposer` (nâng cấp từ `use-composer-submit.ts` & `bank-transfer-bubble.tsx`), khi chọn sản phẩm + nhập địa chỉ 3 cấp, gọi `POST .../shipping/quote` để tự áp `shipping_pricing_rules` (hoặc bật toggle ghi đè phí ship kèm lý do), bấm **`[Tạo đơn & Gửi VietQR]`** để đẩy thẳng QR thanh toán có mã `DH...` vào hội thoại. Khi mail bank khớp (`1–3 phút`), khách & sale tự nhận tin xác nhận ngay trong luồng chat.
5. **Cấu hình tại `/settings/payments`, `/settings/shipping` & `/settings/integrations/erp`:**
   - Tab **`Email đối soát tự động`** trong `/settings/payments`: form nhập IMAP Host / Port / User / App Password (ẩn mật khẩu khi edit), số tài khoản nhận, lịch poll (`60s` / `120s` / `180s`), checkbox auto-confirm khi `paid`, nút **`[Test kết nối & Đọc thử 5 mail]`** + **`[Kiểm tra mail ngay]`**.
   - Trang **`/settings/shipping`** (`Cấu hình › Đối tác giao hàng`): kết nối đồng thời nhiều hãng GHN / GHTK / Viettel Post / Tự giao + **Bảng Quy tắc Định giá Phí Ship** + địa chỉ kho lấy hàng mặc định + copy Webhook URL.
   - Màn hình Backoffice Vận hành / Doanh số / Kế toán P&L và Đồng bộ ERP xem tại [`BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md`](./BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md) và [`MULTI-ERP-INVENTORY-SYNC-SPEC.md`](../../05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md).
6. **Tương thích cả 2 Frontend (`omni-web-next` & `omni-web` Vue):**
   - `omni-web-next`: hoàn thiện `/orders/storefront`, `/orders/reconciliation`, `/chat` OrderComposer+QR, `/settings/payments` + `/settings/shipping`, `/backoffice/{operations,sales,accounting}` (gỡ bỏ flags `STOREFRONT_ORDER_DETAIL_SUPPORTED = false` & `STOREFRONT_ORDER_CANCEL_SUPPORTED = false` trong `src/api/storefront-orders.ts`).
   - `omni-web` (Vue 3 + Vuetify 4): giữ sidebar `DefaultLayout.vue` (`#251`), bổ sung `StorefrontOrdersView.vue`, `BankReconciliationView.vue` (đã ghi tại `BANK-EMAIL-RECONCILIATION-SPEC.md` §6.1), `ShippingSettingsView.vue`, `Backoffice*View.vue` và tái dùng trọn bộ API `omni-core` bên trên.

---

## 8. Lộ Trình Triển Khai Đề Xuất (Phases E1–E8 — Sẵn Sàng Cắt Issue Sau Khi Review)

| Phase | Phạm vi chính | Repo / BC |
| :--- | :--- | :--- |
| **Phase E1** | Mở rộng `storefront_orders` (3 trục trạng thái, `source_channel`, `conversation_id`, `shipping_fee_customer/carrier_minor`, địa chỉ 3 cấp), `storefront_order_items.unit_cost_minor`, `storefront_order_events` append-only, & API đơn từ Chat + gửi VietQR vào Chat + Stage CRM | `omni-core` (`BC 9` + `BC 5` stock) |
| **Phase E2** | Hợp nhất Bank Mail Reader (đa tenant `tenant_bank_mailboxes`, lịch poll **1–3 phút** lease lock, `poll-now`, auto-confirm + tự báo tin `paid` ngược vào Chat, sửa manual `Match()` phát `outbox_events`) | `omni-core` (`BC 9` `bankmail` & `reconciliation`) |
| **Phase E3** | Multi-Carrier Logistics (`CarrierAdapter`: `self_delivery`, `ghn`, `ghtk`, `viettel_post`), `shipping_pricing_rules` dùng chung Website & Chat, `storefront_shipments`, `shipment_tracking_events`, Webhook Tracking & `cod_reconciling` | `omni-core` (`BC 9` `shipping`) |
| **Phase E4** | Multi-ERP Inventory & COGS Sync (`ERPInventoryAdapter`: `kiotviet`, `pancake_pos`, `sapo`, `nhanh_vn`, `tenant_erp_connections`, `erp_warehouse_mappings`, `erp_sku_mappings`, `inventory_movements` stock ledger, Anti-Oversell 2 chiều) | `omni-core` (`BC 5` `internal/deal`) |
| **Phase E5** | Backoffice CRM Backend: Operations SLA Control Center, Omnichannel Sales & Commission Ledger, Accounting (`cod_settlement_batches`, `operating_expenses`, VAT/MISA export, `accounting_period_locks`) & P&L Unit Economics Engine + RBAC `accounting:pnl:view` | `omni-core` (`BC 9` / `BC 5` / `backoffice`) |
| **Phase E6** | Frontend **Next.js (`omni-web-next`)** Orders, Chat QR & Shipping/BankMail UI: Ma trận nút nhân viên, Stepper, `CreateShipmentDialog`, Chat Order+VietQR, `/settings/payments` + `/settings/shipping` + `/settings/integrations/erp` | `omni-web-next` |
| **Phase E7** | Frontend **Next.js (`omni-web-next`)** Backoffice Ops, Sales/Commission & Accounting P&L (`/backoffice/{operations,sales,accounting}` + `/orders/cod-reconciliation`) | `omni-web-next` |
| **Phase E8** | Frontend **Vue 3 + Vuetify 4 (`omni-web`)** Parity hoàn chỉnh: `StorefrontOrdersView`, `BankReconciliationView`, `ShippingSettingsView`, `ErpSyncSettingsView`, `BackofficeOpsView`, `BackofficeSalesView`, `BackofficeAccountingView` | `omni-web` |
