# ADR-001 — Bề mặt storefront: BFF, không phải SPA thuần

- **Trạng thái:** Accepted (2026-11-19)
- **Issue:** #1793
- **Phạm vi:** đường bán của storefront (cart, giá, tồn kho, tạo đơn) và cách browser đi tới đó
- **Bản ghi spec:** `omni-docs/architecture/STOREFRONT-BC9-SPEC.md` §6.3 vẫn mô tả browser gọi thẳng core; ADR này là quyết định phía repo và là nguồn đúng khi hai bên lệch nhau cho tới khi spec được sửa.

## 1. Bối cảnh — ba việc phải quyết trước khi frontend code giỏ hàng

#1793 nêu ba điểm. Đo lại trên `staging` hôm nay:

| Điểm nêu trong issue | Trạng thái đo lại | Bằng chứng |
|---|---|---|
| Shopper JWT không gọi được cart: mọi procedure bán hàng là `Internal` | **Vẫn đúng, và là lựa chọn có chủ ý** | `pkg/rpcauth/policy.go` — 11 procedure trên 4 service dùng `storefrontCart = {Access: Internal, Tenant: TenantFromHeader}` |
| Migrations `000095–000101` vắng khỏi repo, cây chỉ tới `000073` | **Đã hết**: 118 cặp migration, dãy liền mạch, không lỗ hổng | `000096_storefront_cart`, `000100_shopper_accounts`, `000101_payment_intents` nằm trong `pkg/migrate/migrations/`; dựng DB trống tới v118 ra 180 bảng (§5) |
| Spec §6.3 nói browser tự gọi cart, không khớp code | **Vẫn lệch** | ADR này chốt phía code; sửa spec là PR bên `omni-docs` |

Điểm thứ hai là bug vận hành thật và đã được xử lý trước ADR này; ADR ghi lại để lần sau ai đọc issue không phải dựng lại DB mới tin.

## 2. Quyết định

**BFF.** App storefront (Next.js server) giữ credential nội bộ; browser chỉ nói chuyện với BFF. Không mở procedure bán hàng cho shopper, không thêm CORS cho browser → core.

Lý do không phải "cho tiện": ba invariant của hệ đang đứng trên đúng hình dạng này.

1. **Tenant chỉ đến từ credential, không từ body.** Với `X-Tenant-ID` + internal secret, tenant là thứ BFF khẳng định và guard ghim lại. Mở cho browser thì header đó thành dữ liệu người dùng gửi, và mỗi handler phải tự chứng minh lại — 11 chỗ thay vì 1.
2. **Giá và tồn kho không phải dữ liệu công khai.** `GetPrice`/`GetAvailability` trả giá theo tenant; mở public là mở luôn khả năng dò giá và dò tồn kho của shop khác qua tham số.
3. **Write ẩn danh cần rate-limit + CSRF.** `AddItem`/`CreateOrder` qua browser là write không có staff session. Hôm nay chặn bằng internal secret; nếu mở, phải thêm rate-limit theo IP, CSRF, và chống double-submit — ba cơ chế mới cho mỗi domain shop.

## 3. Hợp đồng BFF ↔ core

| Thành phần | Giá trị | Ai set | Ghi chú |
|---|---|---|---|
| Browser ↔ BFF | cookie `omni_access` (`HttpOnly`, `Secure`, `SameSite=Lax`) | BFF, sau `/api/v1/auth/login` | Browser không đọc được token, không cần CORS |
| Guest cart | header `X-Cart-Session` | BFF (từ cookie riêng của nó) | Token giỏ guest, đã có `expires_at` theo invariant 3 |
| BFF ↔ core | `X-Omni-Internal-Secret` | BFF, từ `OMNI_INTERNAL_WEBHOOK_SECRET` | Không bao giờ xuống browser |
| BFF ↔ core | `X-Tenant-ID` | BFF | Guard ghim theo session; session staff thì phải bằng tenant của session |
| Shopper identity | claims `aud=storefront` | `/api/v1/auth/*` | Chỉ dùng cho procedure `Shopper`, không cho `Member`/`Admin` |
| Token sai bề mặt | `401 unauthenticated: token was minted for another surface` | `pkg/rpcauth` | Hai chiều đều chặn: shopper vào staff, staff vào shopper |

Đường bán hiện tại, đúng 11 procedure:

| Procedure | Rule |
|---|---|
| `storefront.v1.CartService/{GetCart,AddItem,UpdateItem,RemoveItem}` | Internal + TenantFromHeader |
| `deal.v1.CatalogService/{GetPrice,GetAvailability}` | Internal + TenantFromHeader |
| `deal.v1.StockService/{ReserveStock,ReserveStockBatch,CommitReservation,ReleaseReservation}` | Internal + TenantFromHeader |
| `deal.v1.OrderService/CreateOrder` | Internal + TenantFromHeader |

## 4. Quyết định này được thi hành bằng test, không bằng văn bản

`pkg/rpcauth/policy_test.go` → `TestStorefrontSalePathIsBackendOnly`: liệt kê procedure đang phục vụ của 4 service trên và đòi đúng rule `{Internal, TenantFromHeader}`. Test cũ (`TestEveryProcedure`) chỉ nói "shopper token không qua được rule Internal"; nó **không** nói cart phải là Internal. Đổi `GetCart` sang `Shopper` thì matrix vẫn xanh trong khi quyết định đã đổi — test mới đỏ và chỉ tên ADR.

Kiểm chứng ngược, chạy thật: sửa `GetCart` thành `shopperSelf`

```
--- FAIL: TestStorefrontSalePathIsBackendOnly
    policy_test.go:55: /storefront.v1.CartService/GetCart has rule {Access:5 Tenant:2}, want {Access:1 Tenant:3}.
        The storefront sale path is backend-only: the browser calls the Next.js BFF ...
```

trả lại `storefrontCart` → `ok omni-core/pkg/rpcauth 1.177s`.

## 5. Đo lại phần schema (AC: dựng môi trường mới từ `git clone`)

DB Postgres 16 trống, chạy `cmd/migrate up` với DSN trỏ vào nó:

```
{"msg":"Applied migrations up to version 118 (dirty=false)","execution_duration_ms":2922}
Migration successful! Current version: 118 (dirty: false)
```

```
select tablename from pg_tables where schemaname='public' and tablename in
  ('carts','cart_items','checkout_sessions','shopper_accounts','payment_intents','coupons','stock_reservations');
-- cart_items, carts, checkout_sessions, coupons, payment_intents, shopper_accounts, stock_reservations
-- tổng: 180 bảng
```

## 6. Hệ quả

- Frontend gọi BFF; BFF là nơi duy nhất giữ internal secret. Không cần CORS, không cần mở policy.
- Mọi màn hình giỏ/checkout đi qua server: Next.js route handler, không phải client fetch tới core.
- Guest → shopper merge làm ở BFF + core theo invariant 3 (một giỏ, không hai).

## 7. Điều kiện đảo ngược quyết định

Chọn SPA là một ADR mới, không phải một dòng sửa policy. Tối thiểu phải có:

- [ ] Policy: 11 procedure trên đổi sang rule `Shopper`/`Anonymous` có kiểm soát, và `TestStorefrontSalePathIsBackendOnly` sửa cùng PR.
- [ ] CORS theo domain shop (hiện repo chỉ có `Access-Control-Allow-Origin` trong `internal/channel/interfaces/ws/socketio_hub.go`).
- [ ] Rate limit cho write ẩn danh + CSRF/double-submit.
- [ ] Chấp nhận công khai giá và tồn kho, hoặc thêm một lớp lọc giá theo kênh.
- [ ] Probe thật: cart bằng shopper JWT trả 200, preflight đúng, và không procedure staff nào nhận shopper token.

Cho tới khi đó: giữ nguyên policy, và test ở §4 sẽ chặn thay đổi vô ý.
