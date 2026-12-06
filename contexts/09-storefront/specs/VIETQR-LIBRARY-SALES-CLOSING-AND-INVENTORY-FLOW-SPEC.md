# Đặc Tả Thư Viện VietQR Nội Bộ, Quy Trình Chốt Đơn Sales & Đồng Bộ Tồn Kho Đa Kênh

> **Mã tài liệu:** `SPEC-ECOM-QR-SALES-INV-001`  
> **Trạng thái:** DESIGN APPROVED — READY FOR IMPLEMENTATION  
> **Ngôn ngữ tài liệu:** Tiếng Việt (tên Go package, struct/method, SQL DDL, HTTP route, EMVCo TLV tags, status enum giữ nguyên tiếng Anh).  
> **Phạm vi Bounded Context:** Shared Kernel (`pkg/vietqr/`) · `BC 9 storefront` (`order`, `payment`, `bankmail`) · `BC 5 deal` (`product`, `stock`, `quote`, `erpsync`) · `BC 2 channel` · `BC 4 conversation` · `BC 7 aiagent`.  
> **Tài liệu liên quan:**
> - [`./ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](./ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md) (`SPEC-STOREFRONT-ECOM-FLOW-001`)
> - [`./BANK-EMAIL-RECONCILIATION-SPEC.md`](./BANK-EMAIL-RECONCILIATION-SPEC.md) (`SPEC-STOREFRONT-BANK-RECON-001`)
> - [`./PAYMENT-METHODS-ADAPTER-SPEC.md`](./PAYMENT-METHODS-ADAPTER-SPEC.md) (`SPEC-STOREFRONT-PAYMENT-001`)
> - [`./BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md`](./BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md) (`SPEC-BACKOFFICE-OPS-PNL-001`)
> - [`../../05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md`](../../05-deal/specs/MULTI-ERP-INVENTORY-SYNC-SPEC.md) (`SPEC-DEAL-ERP-INVENTORY-001`)
> - [`../../../architecture/NEXTGEN-GOLANG-DDD-SPEC.md`](../../../architecture/NEXTGEN-GOLANG-DDD-SPEC.md) · [`../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)

---

## §1. Kiểm Toán Hiện Trạng Thư Viện QR & Lỗ Hổng Luồng Chốt Đơn – Tồn Kho

Đối soát trực tiếp trên `omni-core-clean`, `omni-storefront`, `omni-web-next` và `omni-web` cho thấy chúng ta **đã có phần lõi kỹ thuật rất tốt** nhưng đang nằm rải rác, chưa liên thông giữa Chốt đơn Sales — Sinh ảnh QR đa kênh — Giữ/trừ tồn kho — Đối soát Mail 1–3 phút — Đồng bộ ERP:

### §1.1 Những Nền Tảng Đã Có Trong Codebase

| Thành phần | Vị trí mã nguồn thực tế | Chức năng hiện hữu |
|---|---|---|
| **EMVCo VietQR Payload Builder** | `internal/storefront/domain/payment/vietqr.go` (`BuildVietQRPayload`) | Tự sinh chuỗi EMVCo TLV chuẩn NAPAS/VietQR trên server (`A000000727`, `QRIBFTTA`, currency `704`, tag `54` amount, tag `62/08` reference, tag `63` `crc16CCITT` `0x1021`). Không gọi API ảnh bên thứ 3. |
| **OrderCode & TransferContent** | `internal/storefront/domain/order/order_code.go` (`OrderCode`, `TransferContent`) | Sinh mã đơn `DH` + `YYMMDD` + 4 ký tự Crockford Base32 (`crypto/rand`, tránh `I, O, 0, 1`), giới hạn nội dung CK `<= 25` ký tự ASCII in hoa để bank không cắt mất mã đơn. |
| **SVG QR Renderer & Public Guard** | `go.mod` (`rsc.io/qr v0.2.0`) · `internal/storefront/interfaces/http/public_order_handler.go` (`qrSVG`, `renderQRSVG`) · `omni-storefront/src/app/api/orders/[code]/qr/route.ts` | Render SVG vector ngay trong `omni-core` (`quietZone = 4`, `Cache-Control: no-store`), chặn `409 order_not_payable` nếu đơn không ở `pending_payment`, không làm lộ token qua browser URL. |
| **Inventory Available & Reservation** | `internal/deal/domain/stock/available.go` (`AvailableStock`) · `stock_reservation.go` (`Reservation`) | Công thức `Available = Quantity - Held`, invariant `EnsureCanReserve(requested)` và vòng đời `held -> committed \| released \| expired` chống bán quá tồn kho. |
| **Chat Bank Transfer UI** | `pkg/zcago/api/send_bank_card.go` (`SendBankCard`) · `omni-web-next/src/utils/special-message/bank-transfer.ts` (`parseBankTransferInfo`) | Hỗ trợ metadata `bank_transfer` (`qrImageUrl`, `amount`, `description`, `accountNumber`, `bankCode`) trên timeline CRM Chat và `zinstant.bankcard` trên Zalo. |

### §1.2 4 Lỗ Hổng Nghiêm Trọng Cần Giải Quyết Ngay

1. **Thư viện VietQR đang bị kẹt trong `internal/storefront/domain/payment/`:** Theo quy tắc DDD không import chéo `domain/` giữa các Bounded Contexts, `BC 5 deal`, `BC 2 channel`, `BC 7 aiagent` không thể dùng `BuildVietQRPayload`. Hậu quả đo được tại **`internal/deal/domain/quote/quote.go` (L86 & L134)**: code đang hardcode chuỗi VietQR lỗi (`"29380010A000000727012600069704220112%s5303704540%d5802VN"`) — sai tag `29` thay vì `38`, fix cứng BIN `970422`, thiếu length TLV đúng và **không có CRC16**, app ngân hàng sẽ từ chối quét.
2. **Mới có SVG (`renderQRSVG`), thiếu bộ render PNG & Transfer Card PNG:** Website dùng được SVG, nhưng các kênh chat (**Zalo, Messenger, Instagram, LINE, WhatsApp, Telegram**) không nhận gửi ảnh `image/svg+xml` — bắt buộc phải có PNG thuần (`512×512px`) và **Ảnh Thẻ Chuyển Khoản có chữ Tiếng Việt UTF-8 (`TransferCardPNG` `720×960px`)** để khách lưu/quét ngay trên app ngân hàng.
3. **`CreateOrderHandler` chưa gọi giữ kho:** `internal/storefront/application/order/commands.go` (L97–137) tạo `storefront_orders` + `payment_intents` (TTL 48h) nhưng **chưa gọi `BC 5 StockPort.ReserveBatch`** để giữ `stock_reservations`, dẫn tới có thể trùng đơn hoặc hết hàng mà vẫn tạo QR thu tiền khách.
4. **Chưa khép kín vòng lặp Sales Closing ↔ Inventory ↔ Bank Mail ↔ Multi-ERP:** Thiếu đặc tả hợp nhất xử lý các ca thực tế khi chốt đơn: khách chuyển thiếu (`partially_paid`) gửi QR phần còn lại, sửa đơn trước thanh toán (đổi SKU + tăng `qr_revision`), hết hạn 48h nhả kho (`order_release`), hủy đơn trước/sau khi đã trừ kho thực, hoàn hàng hỏng vs bán lại được, và đồng bộ ngược sang KiotViet/Pancake/Sapo/Nhanh/MISA.

---

## §2. Kiến Trúc Shared Kernel Thư Viện VietQR (`pkg/vietqr/`) — 100% Nội Bộ

Chuyển phần lõi VietQR lên Shared Kernel `omni-core/pkg/vietqr/` (chỉ phụ thuộc Go stdlib + `rsc.io/qr v0.2.0` + `golang.org/x/image` với font Tiếng Việt TTF nhúng qua `//go:embed`; **zero CGO, zero external HTTP call ra `vietqr.io`** để không rò rỉ STK/số tiền/mã đơn của tenant).

### §2.1 Cấu Trúc Package `omni-core/pkg/vietqr/`

```text
pkg/vietqr/
├── payload.go        # BuildPayload(Params), ParseAndValidate, BankBINRegistry, SanitizeTransferContent
├── svg.go            # RenderSVG(payload, SVGOptions) -> crisp vector <svg> single-path
├── png.go            # RenderPNG(payload, sizePx) -> 512x512 image/png với quietZone >= 4
├── card.go           # RenderTransferCardPNG(TransferCardSpec) -> thẻ chuyển khoản 720x960 PNG
├── assets/
│   └── Roboto-Regular.ttf / Roboto-Bold.ttf (embedded qua //go:embed)
└── vietqr_test.go    # CRC16 test vectors, TLV boundary, 25-char ASCII guard, PNG/SVG decode tests
```

### §2.2 Hợp Đồng API Nội Bộ (`pkg/vietqr`)

#### 1. `payload.go` — Chuẩn EMVCo Merchant-Presented QR
```go
package vietqr

type Params struct {
    BankBIN     string // 6 ký tự số BIN ngân hàng theo NAPAS (tag 38/01/00)
    AccountNo   string // Số tài khoản nhận tiền (tag 38/01/01)
    AmountMinor int64  // Số tiền VND (tag 54). >0 => initMethod "12" (Dynamic QR); 0 => "11" (Static QR)
    Content     string // Nội dung chuyển khoản đã chuẩn hóa ASCII <= 25 ký tự (tag 62/08)
}

func BuildPayload(p Params) (string, error)
func SanitizeTransferContent(prefix, orderCode string) (string, error)
func LookupBankBIN(bankCode string) (BankInfo, bool)
```

Cấu trúc EMVCo TLV bắt buộc (mỗi bank app VN chỉ chấp nhận đúng thứ tự + CRC16 này):
- **Tag `00` (`Payload Format Indicator`):** `"01"`
- **Tag `01` (`Point of Initiation Method`):** `"12"` nếu `AmountMinor > 0` (khóa cứng số tiền khi quét, khách không sửa nhầm); `"11"` nếu `AmountMinor == 0`
- **Tag `38` (`Merchant Account Information — VietQR / NAPAS 247`):**
  - Sub-tag `00` (GUID): `"A000000727"`
  - Sub-tag `01` (Organization): `tlv("00", BankBIN) + tlv("01", AccountNo)`
  - Sub-tag `02` (Service Code): `"QRIBFTTA"` *(chuyển nhanh 24/7 tới tài khoản)*
- **Tag `53` (`Transaction Currency`):** `"704"` *(ISO 4217 VND)*
- **Tag `54` (`Transaction Amount`):** `strconv.FormatInt(p.AmountMinor, 10)` *(chỉ phát khi `AmountMinor > 0`)*
- **Tag `58` (`Country Code`):** `"VN"`
- **Tag `62` (`Additional Data Field Template`):** Sub-tag `08` (`Purpose of Transaction`) = `SanitizeTransferContent(...)` *(chứa mã đơn `DH...`)*
- **Tag `63` (`CRC`):** Tính **CRC-16/CCITT-FALSE** (`poly=0x1021`, `init=0xFFFF`, không reflect, không xor cuối) trên toàn bộ chuỗi cộng thêm literal `"6304"`, xuất 4 ký tự hex in hoa (`%04X`).

**Danh mục `BankBINRegistry` chuẩn (Map sẵn từ `mbbank`/`vietcombank`/`techcombank`/`acb` & nhóm phổ biến):**

| `bank_code` | Tên ngân hàng | `BankBIN` | `bank_code` | Tên ngân hàng | `BankBIN` |
|---|---|---|---|---|---|
| `vcb` | Vietcombank | `970436` | `vib` | VIB | `970441` |
| `tcb` | Techcombank | `970407` | `sacombank` | Sacombank | `970403` |
| `mb` | MB Bank | `970422` | `hdbank` | HDBank | `970437` |
| `acb` | ACB | `970416` | `msb` | MSB | `970426` |
| `bidv` | BIDV | `970418` | `ocb` | OCB | `970448` |
| `vtb` | VietinBank | `970415` | `shb` | SHB | `970443` |
| `tpbank` | TPBank | `970423` | `agribank` | Agribank | `970405` |
| `vpbank` | VPBank | `970432` | `seabank` | SeABank | `970440` |

#### 2. `svg.go` & `png.go` — Render Vector & Raster Cho Web / Mobile / Chat
- **`RenderSVG(payload string, opts SVGOptions) ([]byte, error)`:** Dùng `qr.Encode(payload, qr.M)`, vẽ 1 `<path>` duy nhất trên nền `#ffffff`, bắt buộc **`quietZone >= 4` modules** mỗi cạnh để camera/app ngân hàng không đọc sai viền.
- **`RenderPNG(payload string, sizePx int) ([]byte, error)`:** Sinh `image/png` nền trắng, mặc định `sizePx = 512`, `quietZone = 4` modules, co giãn theo số nguyên (nearest-neighbor / exact pixel rect, không anti-alias làm mờ cạnh QR).

#### 3. `card.go` — Render Thẻ Chuyển Khoản PNG (`RenderTransferCardPNG`) Cho Kênh Chat
```go
type TransferCardSpec struct {
    ShopName        string    // Tên shop / thương hiệu hiển thị trên đầu thẻ
    OrderCode       string    // Mã đơn DH261206K7M2
    BankName        string    // VD: Vietcombank (VCB)
    BankBIN         string    // VD: 970436
    AccountNo       string    // Số tài khoản nhận
    AccountName     string    // Tên chủ tài khoản (in hoa)
    AmountMinor     int64     // Số tiền phải thanh toán (VD: 1250000 -> "1.250.000 đ")
    TransferContent string    // Nội dung CK (VD: "OMNI DH261206K7M2")
    ExpiresAt       time.Time // Hạn thanh toán (48h)
}

func RenderTransferCardPNG(spec TransferCardSpec) ([]byte, error)
```
Bố cục thẻ PNG **`720 × 960px`** (tỷ lệ dọc thân thiện màn hình điện thoại Zalo/Messenger):
1. **Header (`110px`):** Logo/Tên shop + pill `"QUÉT MÃ VIETQR THANH TOÁN ĐƠN HÀNG"` + mã đơn `DH...` + badge số tiền nổi bật.
2. **QR Centerpiece (`480px`):** Khung trắng bo góc chứa QR `440 × 440px` (`quietZone >= 4`), ở dưới là nhãn `"NAPAS 24/7 · Quét bằng mọi App Ngân Hàng"`.
3. **Thông tin đối soát (`290px`):** Ngân hàng, Số tài khoản, Chủ tài khoản, Số tiền (`1.250.000 đ`), và **ô highlight nổi bật `NỘI DUNG CHUYỂN KHOẢN: OMNI DH261206K7M2` + dòng lưu ý `"Giữ nguyên nội dung để hệ thống tự xác nhận trong 1–3 phút"` + hạn giữ hàng**.

### §2.3 Di Trú Các Điểm Gọi Hiện Có Sang `pkg/vietqr`

| File hiện tại | Hành động di trú bắt buộc | Lý do |
|---|---|---|
| `internal/storefront/domain/payment/vietqr.go` | Giữ signature `BuildVietQRPayload` làm thin adapter gọi `pkg/vietqr.BuildPayload`, xóa code `tlv`/`crc16CCITT` trùng lặp | Giữ backward-compatibility cho mọi test hiện tại trong `storefront` |
| `internal/storefront/interfaces/http/public_order_handler.go` | Thay `renderQRSVG` bằng `pkg/vietqr.RenderSVG`, bổ sung hỗ trợ `.png` (`RenderPNG`) cho tải ảnh về điện thoại | Dùng chung 1 renderer có test `quietZone` |
| **`internal/deal/domain/quote/quote.go` (L86 & L134)** | **Xóa chuỗi hardcode `"29380010..."`**. Khi Quote phát hành link/QR thanh toán, gọi `pkg/vietqr.BuildPayload` với Bank Config thật của tenant + `OrderCode` liên kết (hoặc `QuoteCode` chỉ làm draft preview nội bộ) | Sửa triệt để bug sinh VietQR sai chuẩn EMVCo không quét được ở phân hệ Quote |

---

## §3. Quy Chuẩn Mã Đơn (`OrderCode`) & Nội Dung Chuyển Khoản (`TransferContent`)

1. **Định dạng `OrderCode`:** `DH` + `YYMMDD` + `4 ký tự Crockford Base32` (`ABCDEFGHJKMNPQRSTVWXYZ23456789` — loại bỏ `I, O, 0, 1` để khách đọc từ điện thoại gõ tay không nhầm; regex `^DH[0-9]{6}[A-HJ-NP-Z2-9]{4}$`). Ví dụ: `DH261206K7M2`.
2. **Định dạng `TransferContent`:**
   - Công thức: `SanitizeTransferContent(tenant.TransferPrefix, orderCode)` = `UPPER(ASCII_ONLY(prefix)) + orderCode` (ví dụ `OMNIDH261206K7M2` hoặc `SHOP DH261206K7M2` nếu còn dư chiều dài, tổng **bắt buộc `<= 25` ký tự ASCII**).
   - **Invariant bảo vệ:** Nếu tenant đặt `TransferPrefix` khiến tổng vượt 25 ký tự, hệ thống cắt gọn `prefix` khi cấu hình (tối đa `12` ký tự ASCII cho prefix vì `OrderCode` dài `12` ký tự + 1 dấu cách tùy chọn = `25`) — **tuyệt đối không để ngân hàng cắt cụt 4 ký tự đuôi của `OrderCode`**, vì đó là 4 ký tự phân biệt đơn hàng trong ngày.
3. **Liên kết Quote (`BG-...`) → Order (`DH...`):**
   - Báo giá (`BG-2026-001`) trong `BC 5` mang tính chất chào giá. Khi khách đồng ý chốt đơn từ Quote, Sale bấm **`[Chốt đơn & Tạo QR thanh toán]`** (`POST /api/v1/deal/quotes/{id}/convert-to-order`), hệ thống sinh đơn hàng chính thức `DH...` gắn `quote_id`, **rồi mới sinh QR theo mã `DH...`** và giữ tồn kho. Nhờ đó, tiền về ngân hàng luôn có mã `DH...` duy nhất để Bank Mail Worker đối soát tự động mà không bao giờ đụng độ với `BG-...`.

---

## §4. Full Flow Chốt Đơn Sales Đa Kênh → Gửi QR → Tồn Kho → Bank Mail → ERP

### §4.1 Sơ Đồ Tuần Tự End-to-End (Chat / AI Copilot / Storefront Checkout)

```mermaid
sequenceDiagram
    actor KH as Khach hang
    participant SALE as Sale / AI Copilot / Web
    participant ORD as BC 9 Order & Payment
    participant QR as pkg/vietqr + Media Store
    participant INV as BC 5 Stock & ERP Sync
    participant CHAT as BC 2/4 Channel Dispatcher
    participant MAIL as Bank Mail Worker (1-3p)

    SALE->>INV: 1. Kiem tra ton kho (Available = Quantity - Held) & unit_cost_minor
    INV-->>SALE: Available >= qty (tra danh sach kho & gia ship rule)
    SALE->>ORD: 2. POST orders/from-chat hoac Checkout (Idempotency-Key)
    ORD->>INV: 3. ReserveBatch(orderCode, items, ttl=48h) [SELECT ... FOR UPDATE]
    alt Het ton kho
        INV-->>ORD: ErrInsufficientStock
        ORD-->>SALE: 409 ERR_INSUFFICIENT_STOCK (Chan chot don am)
    else Du ton kho
        INV-->>ORD: Reservation(held) + inventory_movements(order_reserve)
        ORD->>ORD: 4. Tao storefront_orders + payment_intents + order_events (hoac bu tru Release neu loi DB)
        ORD->>QR: 5. BuildPayload(EMVCo DH...) + RenderTransferCardPNG (720x960)
        QR-->>ORD: TransferCardPNG + qr_payload + qr_image_url
        ORD->>CHAT: 6. Push anh TransferCardPNG + Text summary + BankTransferBubble vao hoi thoai
        CHAT-->>KH: Nhan ma QR kem so tien & noi dung CK "OMNI DH261206K7M2"
    end

    KH->>KH: 7. Quet QR & Chuyen khoan ngan hang
    MAIL->>MAIL: 8. IMAP Poll 1-3p / Webhook -> Parse & NormalizeMemo (DH...)
    alt So tien du (amount >= remaining)
        MAIL->>ORD: 9a. TX: status='paid'/'confirmed', bank_email_events='matched', outbox 'store.order.paid'
        ORD->>INV: 10a. CommitReservation(orderCode): Quantity -= qty, Held -= qty, log order_ship_deduct
        INV->>INV: 11a. Queue PushStockDelta(-qty) -> KiotViet / Pancake / Sapo / Nhanh / MISA
        ORD->>CHAT: 12a. Auto-push tin nhan xac nhan "Da nhan thanh toan don DH..." vao hoi thoai
        ORD-->>KH: Thong bao thanh toan thanh cong & chuan bi giao van
    else Chuyen thieu tien (0 < amount < remaining)
        MAIL->>ORD: 9b. TX: payment_status='partially_paid', cong paid_minor, GIU NGUYEN stock held
        ORD-->>SALE: 10b. Canh bao Queue + Nut 1-click "Gui QR phan tien con thieu"
    end
```

### §4.2 Chi Tiết Từng Giai Đoạn Vận Hành

#### Stage 1 — Pre-Check Tồn Kho & Báo Giá Phí Ship (Trước Khi Lên Đơn)
1. Khi Sale mở `OrderComposer` trong `/chat`, tạo đơn từ `Quote` đã duyệt, hoặc khách vào giỏ hàng Storefront, hệ thống gọi đọc `AvailableStock` theo từng cặp `(product_id, warehouse_id)`:
   `Available = warehouse_stocks.quantity - SUM(stock_reservations.quantity WHERE status = 'held' AND expires_at > NOW())`
2. Khóa chọn số lượng vượt `Available` trên UI (hoặc hiển thị rõ: `"Kho HCM: Còn 5 · Đang giữ cho đơn chờ CK: 2"`).
3. Nếu tenant bật multi-carrier shipping (`SPEC-STOREFRONT-ECOM-FLOW-001` §5), gọi `POST /api/v1/storefront/admin/orders/shipping/quote` áp `shipping_pricing_rules` (free ship / bù giá / phụ thu) để chốt `shipping_minor`, `vat_minor`, `total_minor` và snapshot **`unit_cost_minor`** (COGS bình quân từ `products.cost_price` hoặc bảng `erp_sku_mappings.last_erp_cost_minor`).

#### Stage 2 — Chốt Đơn & Giữ Kho Đồng Bộ (Anti-Oversell Saga Pattern)
Do `BC 5` (Stock) và `BC 9` (Storefront Orders) có thể tách repository/schema nhưng chạy cùng PostgreSQL cluster trong `omni-core`:
1. Bắt buộc kiểm tra `Idempotency-Key` (header HTTP) để bấm đúp nút `[Tạo đơn & Gửi QR]` không sinh 2 đơn và không giữ kho 2 lần.
2. Sinh `OrderCode` (`DH...`) và `payment_intent` (TTL mặc định `48h` cho chuyển khoản ngân hàng).
3. **Bước giữ kho (`BC 5 StockPort.ReserveBatch`):** Trong transaction DB khóa dòng **`SELECT quantity FROM warehouse_stocks WHERE ... FOR UPDATE`**, xác minh `AvailableStock.EnsureCanReserve(qty)` cho **toàn bộ line items** (all-or-nothing), ghi:
   - `stock_reservations`: `key = OrderCode`, `status = 'held'`, `expires_at = NOW() + 48h` (đối với đơn `cod`: TTL dài hoặc `held_until_confirmed`).
   - `inventory_movements`: `movement_type = 'order_reserve'`, `qty_delta = 0`, `held_delta = +qty`, `ref_order_code = OrderCode`.
4. **Bước lưu đơn (`BC 9`) & Bù trừ Saga:**
   - Lưu `storefront_orders` (`order_status = 'new'`, `payment_status = 'unpaid'`, `stock_state = 'reserved'`), `storefront_order_items`, `payment_intents` và `storefront_order_events` (`ORDER_CREATED_FROM_CHAT` / `STORE_ORDER_CREATED` + `STOCK_RESERVED`).
   - **Compensating Action:** Nếu bước lưu `storefront_orders` lỗi sau khi đã giữ kho, handler gọi ngay `StockPort.ReleaseByKey(ctx, tenantID, orderCode, "order_create_rollback")` trước khi trả lỗi cho client để tuyệt đối không bị "treo giữ kho ma" (*phantom hold*).

#### Stage 3 — Sinh QR Theo Mã Đơn & Gửi Đa Kênh
1. **Kiểm tra điều kiện sinh QR (`OrderPayableGuard`):**
   - Chỉ được sinh QR khi `payment_status IN ('unpaid', 'partially_paid')` **VÀ** `order_status NOT IN ('cancelled', 'expired', 'refunded')`.
   - Số tiền nhúng vào tag `54` = **`remaining_minor = total_minor - paid_minor`**.
   - Nếu đơn đã `paid`, `cancelled`, hoặc `expired`: trả **`409 Conflict` (`order_not_payable`)** — cấm xuất ảnh QR hoặc nội dung CK mới để khách không chuyển nhầm vào đơn đã hủy.
2. **Render & Lưu Cache Ngắn Hạn / Signed Media URL:**
   - Gọi `InstructionsBuilder` lấy `bank_account` mặc định (hoặc tài khoản ngân hàng chỉ định của shop/chi nhánh) → `pkg/vietqr.BuildPayload(Params{BankBIN, AccountNo, AmountMinor: remainingMinor, Content: transferContent})`.
   - Render `TransferCardPNG` (`720×960px`) bằng `pkg/vietqr.RenderTransferCardPNG`. Upload vào media storage nội bộ (`pkg/storage`) để lấy URL HTTPS ngắn hạn gửi ra kênh ngoài (Zalo, FB, LINE...), đồng thời cung cấp endpoint proxy nội bộ `cache-control: no-store`.
3. **Chiến lược gửi từng kênh (`POST /api/v1/storefront/admin/orders/{code}/send-qr-chat`):**

| Kênh / Bề mặt | Cơ chế gửi QR thực tế | Fallback nếu lỗi upload ảnh |
|---|---|---|
| **Zalo Personal (`zcago`) & Zalo OA** | Gửi **Ảnh `TransferCardPNG`** + 1 tin text đi kèm chứa STK, Số tiền, Nội dung CK (`OMNI DH...`) để khách dễ copy-paste.<br>*(Lưu ý: `pkg/zcago/api/send_bank_card.go` chỉ gửi card ngân hàng cơ bản không kèm số tiền & nội dung CK nên **chỉ gửi bổ sung**, tuyệt đối không thay thế `TransferCardPNG`)* | Gửi link trang thanh toán public kèm nội dung CK & STK |
| **Facebook Messenger / Instagram / LINE / WhatsApp / Telegram** | Dùng adapter `ChannelOutbound` của `BC 2` gửi Attachment **Ảnh `TransferCardPNG`** + caption hướng dẫn (số tiền + `transferContent` + hạn 48h) | Gửi tin văn bản chuẩn hóa + link trang đơn hàng `/orders/{code}` |
| **CRM Chat Timeline (`omni-web-next` & `omni-web`)** | Ghi 1 bản ghi tin nhắn `content_type = 'bank_transfer'` với JSON khớp `parseBankTransferInfo()` (`omni-web-next/src/utils/special-message/bank-transfer.ts`) gồm `bankName`, `bankCode`, `accountNumber`, `accountName`, `amount`, `description`, `qrImageUrl`, `orderCode` để hiển thị card tương tác đẹp ngay trong luồng chat | Text message có nút `[Copy STK]` & `[Copy Nội dung CK]` |
| **Website Storefront (`omni-storefront`)** | Gọi route proxy Next `/api/orders/{code}/qr` → `GET /api/v1/public/storefront/qr/{code}.svg` (hoặc `?format=png` / `card_png` để khách bấm **"Tải ảnh QR"** về máy mở App Ngân hàng quét từ thư viện ảnh) | Hiển thị block `PayInstructions` copy thủ công |

#### Stage 4 — Khách Chuyển Khoản → Bank Mail Worker (1–3p) → Tự Trừ Kho & Đồng Bộ ERP
1. **Bank Mail Worker (`1–3 phút/lần` qua IMAP hoặc Webhook Forward thời gian thực):**
   - Đọc email biến động số dư → `NormalizeMemo` trích xuất `order_code` (`DH...`) và `amount_minor` + `bank_txn_ref`.
   - Khóa `UNIQUE (tenant_id, bank_txn_ref)` & `UNIQUE (tenant_id, message_id)` chống cộng tiền trùng.
2. **Nhánh 4A — Đủ tiền hoặc Trả dư (`amount_minor >= remaining_minor`):**
   - Trong 1 transaction DB tại `BC 9`:
     - Cập nhật `paid_minor += amount_minor`, nếu dư ghi `overpaid_minor = paid_minor - total_minor` (ghi event `ORDER_OVERPAID_FLAGGED` để CSKH hoàn tiền thừa nếu cần).
     - Chuyển `payment_status = 'paid'`, `paid_at = NOW()`. Nếu `order_status == 'new'`, chuyển tiếp **`order_status = 'confirmed'`** (theo policy auto-confirm khi đã trả tiền).
     - Ghi `bank_email_events.status = 'matched'`, `storefront_order_events` (`PAYMENT_CONFIRMED_BY_EMAIL`), và `outbox_events` (`store.order.paid`).
   - Outbox consumer thực hiện đồng bộ sang các BC liên quan (idempotent theo `orderCode`):
     - **`BC 5 StockPort.CommitReservation(orderCode)`:** Chuyển `stock_reservations.status` từ `'held'` → `'committed'` *(lặp lại trên đơn đã `committed` là no-op theo invariant `stock_reservation.go:116`)*, trừ thực **`warehouse_stocks.quantity -= qty`**, cập nhật `storefront_orders.stock_state = 'committed'`, và ghi `inventory_movements` (`movement_type = 'order_ship_deduct'`, `qty_delta = -qty`, `held_delta = -qty`, `unit_cost_minor`).
     - **`BC 5 ERPSyncWorker`:** Đưa job `PushStockDelta(-qty)` vào hàng đợi để trừ kho tương ứng trên **KiotViet / Pancake POS / Sapo / Nhanh.vn / Haravan / MISA** (nếu bật `push_only` hoặc `bidirectional`; lỗi 429/5xx đẩy retry backoff -> `system_outbound_dlq`).
     - **`BC 5 Deal / Quote & Seller Commission:** Nếu đơn liên kết với `deal_id` / `quote_id`, chuyển Quote → `Accepted` / Deal → `Won` và ghi nhận hoa hồng cho `assigned_sale_id` + hạch toán Doanh thu / Giá vốn COGS trên Backoffice P&L.
     - **`BC 2 / BC 4 Auto-Reply Chat:** Nếu đơn có `conversation_id`, tự đẩy tin xác nhận thanh toán vào khung chat cho khách (`"Đã nhận chuyển khoản 1.250.000đ cho đơn DH261206K7M2. Shop đang đóng gói giao bạn nhé!"`) và cập nhật badge của `BankTransferBubble` trên CRM UI thành **`Đã thanh toán ✓`**.
3. **Nhánh 4B — Chuyển thiếu tiền (`0 < amount_minor < remaining_minor`):**
   - Cập nhật `paid_minor += amount_minor`, đặt **`payment_status = 'partially_paid'`**.
   - **QUAN TRỌNG:** **KHÔNG** auto xác nhận `paid`, **KHÔNG** gọi `CommitReservation` trừ `quantity` thực, mà **giữ nguyên `stock_reservations.status = 'held'`** (gia hạn TTL thêm +24h tránh mất hàng trong lúc chờ khách chuyển nốt), đồng thời đẩy giao dịch vào **Hàng chờ Đối soát (`BankReconciliationView`)** và báo Sale bấm **`[Gửi QR phần tiền còn thiếu]`** (tự sinh QR mới với `AmountMinor = total_minor - paid_minor`).

#### Stage 5 — Ngoại Lệ: Sửa Đơn, Hết Hạn 48h, Hủy Đơn, Hoàn Hàng & Đơn COD
1. **Sửa SKU / Số lượng / Phí ship TRƯỚC khi thanh toán:**
   - Gọi `PATCH .../orders/{code}/items` → tính chênh lệch từng SKU: tăng SL thì `ReserveBatch(delta)` (chặn 409 nếu thiếu kho), giảm SL thì `ReleasePartial(delta)`.
   - Tăng `qr_revision += 1`, hủy mã QR cũ trong cache và nhắc Sale bấm gửi lại QR mới có số tiền cập nhật.
2. **Hết hạn thanh toán (`48h` TTL Expiration Cron mỗi 5 phút):**
   - `expire.go` chuyển đơn `unpaid` quá hạn sang `order_status = 'expired'`, `payment_status = 'expired'`.
   - Gọi `BC 5 StockPort.ExpireReservation(orderCode)`: `stock_reservations.status = 'expired'`, ghi `inventory_movements` (`order_release`, `held_delta = -qty`), `Available` tự động tăng trở lại cho khách khác mua.
   - Nếu khách lỡ chuyển khoản *sau* khi đơn đã `expired`: Bank Mail Worker phát hiện `order.status == 'expired'` → đặt `bank_email_events.status = 'unmatched'` (`reason = 'late_payment_for_expired_order'`) đưa vào Review Queue để Admin kiểm tra kho còn hay hết trước khi bấm **`[Khôi phục đơn & giữ kho lại]`** hoặc **`[Hoàn tiền]`**.
3. **Hủy đơn (`CancelOrder`):**
   - Hủy khi chưa trừ kho thực (`stock_state = 'reserved'`): gọi `ReleaseReservation(orderCode)` (`held_delta = -qty`).
   - Hủy sau khi đã trừ kho thực (`stock_state = 'committed'`, trước khi bàn giao ĐVVC): ghi `return_restock` (`qty_delta = +qty`), đẩy `PushStockDelta(+qty)` về ERP; nếu `payment_status == 'paid'` thì đánh dấu `refund_pending` cho Kế toán xử lý hoàn tiền.
4. **Giao thất bại & Hoàn hàng (`returning` → `returned`):**
   - **Tuyệt đối không cộng kho tự động** ngay khi ĐVVC báo `returning` trên webhook (tránh hàng thất lạc hoặc vỡ hỏng bị đưa lên web bán nhầm).
   - Chỉ khi hàng về tới kho vật lý và thủ kho kiểm hàng bấm **`POST /api/v1/storefront/admin/orders/{code}/restock`**:
     - `condition = 'sellable'`: ghi `inventory_movements (return_restock, qty_delta = +qty)` + đẩy `PushStockDelta(+qty)` lên ERP.
     - `condition = 'damaged'`: ghi `manual_adjust` / `damaged_writeoff` sang kho hàng lỗi để Kế toán ghi nhận chi phí hao hụt, **không** cộng vào `Available` bán hàng.
5. **Đơn COD (Thanh toán khi nhận hàng):**
   - Tạo đơn COD qua `OrderComposer` hoặc Storefront vẫn chạy **`OrderReserve` ngay lập tức** (chống bán trùng SKU với đơn chuyển khoản).
   - Trừ kho thực (`order_ship_deduct`) khi Sale/Kho bấm **Xác nhận đơn (`confirmed`)** hoặc **Bắt đầu đóng gói (`packing_started`)** theo cấu hình `tenant_ecom_settings.cod_deduct_stage`. Thu hộ COD đối soát xong mới chuyển `payment_status = 'paid'`.

---

## §5. Ma Trận Biến Động Đơn Hàng ↔ Tồn Kho ↔ ERP ↔ QR

| Sự kiện nghiệp vụ | `order_status` | `payment_status` | `stock_reservations` | `quantity` (On Hand) | `held` | `available` | `inventory_movements.type` | ERP Sync (`PushStockDelta`) | Cho phép sinh QR? |
|---|---|---|---|---|---|---|---|---|---|
| **1. Chốt đơn CK/QR (Website / Chat)** | `new` | `unpaid` | Tạo `held` (TTL 48h) | `0` | `+qty` | `-qty` | `order_reserve` | Chưa đẩy *(hoặc giữ tùy adapter)* | **Có (`remaining = total`)** |
| **2. Bank Mail xác nhận đủ tiền (`1–3p`)** | `confirmed` | `paid` | `held` → `committed` | `-qty` | `-qty` | `0` *(giữ nguyên phần còn)* | `order_ship_deduct` | **Đẩy `-qty`** *(async queue + DLQ)* | **Không** (`409 order_not_payable`) |
| **3. Khách chuyển thiếu tiền** | `new` | `partially_paid` | Giữ `held` (+24h) | `0` | `0` | `0` | — | Chưa đẩy | **Có (`remaining = total - paid`)** |
| **4. Quá hạn `48h` không CK** | `expired` | `expired` | `held` → `expired` | `0` | `-qty` | `+qty` | `order_release` | Không | **Không** (`409 order_not_payable`) |
| **5. Hủy đơn chưa xuất / chưa `paid`** | `cancelled` | `unpaid` | `held` → `released` | `0` | `-qty` | `+qty` | `order_release` | Không | **Không** (`409 order_not_payable`) |
| **6. Hủy đơn đã `paid` (trước bàn giao)** | `cancelled` | `refund_pending` | `committed` → `released` | `+qty` | `0` | `+qty` | `return_restock` | **Đẩy `+qty`** | **Không** |
| **7. Đơn hoàn về (`sellable` restock)** | `returned` | `refund_pending`/`paid` | Đã `committed` | `+qty` | `0` | `+qty` | `return_restock` | **Đẩy `+qty`** | **Không** |
| **8. Đơn hoàn về (`damaged` hỏng)** | `returned` | `refund_pending`/`paid` | Đã `committed` | `0` *(kho hàng bán)* | `0` | `0` | `manual_adjust` *(damaged log)* | Không cộng hàng bán | **Không** |

---

## §6. Hợp Đồng API, Mở Rộng Schema DB & MCP Tools Cho GoSO Copilot

### §6.1 Endpoints Liên Quan QR, Chốt Đơn & Tồn Kho

| Nhóm | Method & Route | Chức năng chính |
|---|---|---|
| **Public QR** | `GET /api/v1/public/storefront/qr/{code}.svg` & `.png` | Xuất ảnh QR VietQR kèm `order_access_token` (`Cache-Control: no-store`, chặn `409` nếu không payable) |
| **Admin Bank Config** | `GET/POST /api/v1/storefront/admin/bank-accounts?page=&page_size=` · `PATCH/DELETE .../{id}` | Quản trị nhiều tài khoản ngân hàng nhận tiền theo tenant (`bank_bin`, `account_no` mã hóa/mask khi trả về danh sách, `transfer_prefix`, `is_default`) |
| **Tạo đơn từ Chat** | `POST /api/v1/storefront/admin/orders/from-chat` | Bắt buộc `Idempotency-Key`; pre-check + giữ kho `BC 5`; snapshot `unit_cost_minor`; sinh `DH...` + `payment_intent` |
| **Convert Quote → Order** | `POST /api/v1/deal/quotes/{id}/convert-to-order` | Chuyển `BG-...` sang `storefront_order` (`DH...`), giữ kho và sinh VietQR chuẩn EMVCo thay thế string cũ của `quote.go` |
| **Gửi QR đa kênh Chat** | `POST /api/v1/storefront/admin/orders/{code}/send-qr-chat` | Body `{ conversation_id, channel, bank_account_id?, include_bank_card?, amount_override_reason? }`: sinh `TransferCardPNG`, upload media, dispatch sang Zalo/FB/LINE/WA/TG + timeline CRM |
| **Tải / Tạo lại QR nội bộ** | `GET /api/v1/storefront/admin/orders/{code}/qr?format=svg\|png\|card_png` · `POST .../regenerate-qr` | Nhân viên xem trước/tải thẻ PNG hoặc tạo lại QR sau khi sửa đơn / chuyển thiếu (`remaining_minor`) |
| **Kho & Lịch sử kho** | `GET /api/v1/deal/inventory/availability?product_ids=&warehouse_id=` · `GET /api/v1/deal/inventory/movements?page=&page_size=&ref_order_code=` | Đọc số lượng `quantity`, `held`, `available` cho `OrderComposer` & truy vết biến động theo mã `DH...` |

### §6.2 Bổ Sung Schema PostgreSQL (Zero Cross-BC FK)

1. **`tenant_bank_accounts` (`BC 9` — quản lý tài khoản nhận QR & cấu hình đối soát theo từng ngân hàng):**
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `bank_code TEXT NOT NULL` (`vcb`/`mb`/`tcb`/`acb`...), `bank_bin VARCHAR(12) NOT NULL`, `account_no TEXT NOT NULL`, `account_name TEXT NOT NULL`, `transfer_prefix VARCHAR(12) NOT NULL DEFAULT 'OMNI'`, `is_default BOOLEAN NOT NULL DEFAULT FALSE`, `is_active BOOLEAN NOT NULL DEFAULT TRUE`, `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`.
   - Partial Unique Index: `UNIQUE (tenant_id) WHERE is_default = TRUE AND is_active = TRUE`.
2. **Mở rộng cột trên `storefront_orders` (`BC 9`):**
   - `paid_minor BIGINT NOT NULL DEFAULT 0`
   - `overpaid_minor BIGINT NOT NULL DEFAULT 0`
   - `stock_state TEXT NOT NULL DEFAULT 'none' CHECK (stock_state IN ('none','reserved','committed','released','restocked'))`
   - `qr_revision INT NOT NULL DEFAULT 1`
   - `qr_last_sent_at TIMESTAMPTZ NULL`, `qr_last_sent_channel TEXT NOT NULL DEFAULT ''`, `qr_media_url TEXT NOT NULL DEFAULT ''`

### §6.3 MCP Tools Cho AI Copilot / GoSO Tham Gia Chốt Đơn (Đọc vs HITL)

Theo chuẩn phân tầng `Unified CRM MCP` (`UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`):
- **`crm_deal_check_stock` (`Tier T0 — Auto Read`):** GoSO kiểm tra nhanh `available` theo SKU/kho trước khi tư vấn khách trong chat.
- **`crm_storefront_create_order_draft` (`Tier T1/T2 — HITL Proposal Card`):** GoSO tổng hợp địa chỉ, SKU, phí ship → tạo **Proposal Card** cho Sale kiểm tra lại tồn kho & giá trên khung chat trước khi bấm `[Duyệt tạo đơn & giữ kho]`.
- **`crm_storefront_send_order_qr` (`Tier T1 — HITL Confirm`):** Chỉ phát `TransferCardPNG` cho đơn `DH...` ra khách hàng **sau khi Sale xác nhận** (tránh bot gửi nhầm số tiền hoặc gửi QR cho đơn đã hủy).

---

## §7. Giao Diện Chốt Đơn & Gửi QR Cho Sale (`omni-web-next` & `omni-web`)

1. **Trong `OrderComposer` ở màn `/chat`:**
   - Khi gõ chọn SKU, hiện badge realtime **`Còn X khả dụng (Đang giữ Y)`** và vô hiệu hóa vượt số `Available` (`409` trả thông báo chi tiết theo từng kho).
   - Chọn tài khoản ngân hàng nhận QR (nếu shop có nhiều ngân hàng) → nút chính **`[Tạo đơn & Gửi VietQR vào Chat]`**.
   - Nếu là khách chuyển thiếu (`partially_paid`), hiện nút màu hổ phách **`[Gửi QR phần thiếu: XXX đ]`** thay thế nút gửi toàn bộ.
2. **Trong Bong Bóng `BankTransferBubble` trên Luồng Chat (`omni-web-next` & `omni-web`):**
   - Hiển thị preview ảnh `TransferCardPNG` + mã đơn `DH...` + trạng thái trực tiếp trên góc card:
     - `Chờ thanh toán` (vàng hổ phách + đếm ngược TTL `48h`)
     - `Thanh toán một phần` (`Đã nhận X / Y đ`)
     - `Đã thanh toán ✓` (xanh ngọc — tự nhảy realtime qua Socket/WebSocket ngay khi Bank Mail 1–3p khớp giao dịch)
     - `Đã hết hạn / Đã hủy` (xám — làm mờ ảnh QR & ẩn nút gửi lại QR cũ)
   - Nút tác vụ nhanh ngay trên panel chi tiết đơn: `[Gửi lại QR vào Chat]`, `[Tải ảnh QR PNG]`, `[Xem biến động kho DH...]`.

---

## §8. Bảo Mật, Bất Biến & Ma Trận Kiểm Thử (12 Kịch Bản Bắt Buộc)

### §8.1 Các Bất Biến Bắt Buộc Khi Implement

1. **Zero External QR SaaS Leak:** 100% EMVCo string & ảnh QR SVG/PNG phải sinh nội bộ qua `omni-core/pkg/vietqr`. Cấm gọi API ảnh QR bên thứ 3 mang theo số tài khoản & số tiền của khách.
2. **Zero Negative Available Stock:** Mọi nhánh tạo đơn (Website, Chat Sales, AI Copilot duyệt Proposal, Convert Quote) bắt buộc đi qua `StockPort.ReserveBatch` (`SELECT ... FOR UPDATE`).
3. **Payable Guard trước khi xuất QR:** Đơn `paid`, `cancelled`, `expired` trả `409 order_not_payable` trên cả endpoint Public lẫn Admin Send QR.
4. **Idempotent Payment & Stock Commit:** Trùng email ngân hàng chặn bởi `UNIQUE (tenant_id, bank_txn_ref)` & `Message-ID`; retry consumer outbox gọi `CommitReservation` lần 2 phải là no-op (không trừ kho 2 lần).

### §8.2 Ma Trận Kiểm Thử Bắt Buộc

| # | Kịch bản test | Kết quả kỳ vọng |
|---|---|---|
| **1** | **EMVCo TLV & CRC16 Vector (`pkg/vietqr`)** | `BuildPayload` với VCB/MB/TCB tạo đúng tag `38`, `54`, `62/08`, `63`; sửa 1 bit CRC fail validation |
| **2** | **Chặn `TransferContent > 25` ASCII & Tiếng Việt có dấu** | `SanitizeTransferContent("Cửa Hàng Áo Đẹp ", "DH261206K7M2")` chuẩn hóa không dấu, cắt prefix giữ trọn 12 ký tự `DH261206K7M2`, tổng `<= 25` |
| **3** | **Decode lại ảnh `RenderPNG` & `RenderTransferCardPNG`** | Ảnh PNG `720×960px` không bị vỡ cạnh, giữ đủ `quietZone >= 4`, decode ngược lại bằng QR reader khớp 100% payload EMVCo |
| **4** | **Race condition mua sản phẩm cuối cùng** | 2 request (`1 Website + 1 Chat Sales`) cùng đặt `qty = 1` khi `Available = 1` -> đúng 1 đơn thành công (`201`), 1 đơn nhận `409 ERR_INSUFFICIENT_STOCK`, `Available` dừng ở `0` |
| **5** | **Saga Rollback khi lỗi lưu `BC 9`** | Mock `SaveWithIntent` trả DB error sau khi `ReserveBatch` chạy -> `ReleaseByKey` chạy bù trừ, `stock_reservations` không giữ `held` treo |
| **6** | **Gửi QR qua `send-qr-chat` cho Zalo/Messenger/LINE** | Phát thành công attachment PNG + ghi `BankTransferBubble` lên CRM timeline với `qr_last_sent_channel` cập nhật |
| **7** | **Bank Mail khớp đủ tiền -> Paid & Trừ kho & ERP** | Worker parse email 1–3p -> `paid` + `confirmed` -> `Commit` trừ `quantity`, ghi `order_ship_deduct`, queue `PushStockDelta(-qty)` sang ERP, auto-push tin chat xác nhận |
| **8** | **Khách chuyển thiếu tiền (`partially_paid`)** | Đơn giữ nguyên `held`, nhận số dư vào `paid_minor`, gửi QR tiếp theo có tag `54 = total - paid` |
| **9** | **Hết hạn `48h` không thanh toán** | Cron `expire.go` chuyển `expired`, nhả `held` (`order_release`), request tải/gửi QR sau đó bị chặn `409 order_not_payable` |
| **10** | **Chuyển tiền muộn sau khi đơn `expired`** | Bank Mail Worker không tự set `paid`, đưa vào Review Queue với cảnh báo `late_payment_for_expired_order` |
| **11** | **Hủy đơn trước xuất vs Hoàn hàng về kho** | Hủy trước commit -> `order_release`; hoàn hàng `sellable` -> `+qty` & ERP push; hoàn `damaged` -> không cộng `Available` |
| **12** | **Quote `BG-...` chuyển sang Order `DH...`** | Không dùng chuỗi QR hardcode cũ ở `quote.go`; phát hành `DH...` + QR đúng `BankBIN` của tenant + giữ kho đồng bộ |
