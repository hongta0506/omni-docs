# Storefront catalog — kiểm tra schema và function trong `omni-core-clean`

> Đo ngày **2026-11-18** trên `omni-core-clean` (nhánh `fix/zalo-outbound-echo-dedupe`, `3165bde3`) + DB đang chạy
> (`omni-postgres` / `omni_db`). Mỗi kết luận đều có bằng chứng dạng `path:line`. Mục đích: trả lời đúng một câu hỏi —
> **storefront có đọc được catalog chưa, và nếu chưa thì thiếu cái gì** — trước khi ai viết script migrate từ WordPress.

## 0. Đo trên cái gì (bắt buộc đọc trước)

Storefront BC **không nằm trên `main` của cả hai remote**. Nó chỉ tồn tại trên các nhánh feature:

| Ref | Ghi chú |
|---|---|
| `feat/1732-storefront-bc-skeleton` | khung BC + `internal/storefront/**` |
| `feat/1733-storefront-cart-api` | CartService |
| `feat/1734-catalog-service` | `internal/deal/interfaces/http/catalog_read.go`, `internal/deal/interfaces/grpc/catalog_server.go` |
| checkout local `fix/zalo-outbound-echo-dedupe` @ `3165bde3` | trạng thái tích hợp dùng để đo trong tài liệu này |

Hai `main` **phân kỳ**: GitHub `main` = `783d101c` (1.283 commit, 2026-11-16), GitLab `main` = `3483aa68` (9 commit,
2026-11-05) — không bên nào là tổ tiên của bên kia. GitLab `main` là bản mirror cũ; **GitHub là nguồn sự thật cho code
Go**, đúng như quy ước tracker. Hệ quả: `git ls-tree -r origin/main -- internal/storefront` → **0 file**; mọi số liệu
dưới đây đo trên checkout tích hợp, không phải trên `main`.

### Một thứ đã có mà tài liệu này từng nói là "không có"

Trên `feat/1734-catalog-service` **đã có** một đường đọc danh sách sản phẩm:

```go
// internal/deal/interfaces/http/handler.go:184
mux.HandleFunc("GET /api/v1/catalog", h.CatalogRead)
```

Nhưng nó không phục vụ được shop, vì:

| Vấn đề | Bằng chứng |
|---|---|
| Không phải bề mặt công khai | đọc tenant từ header `X-Tenant-ID` (`catalog_read.go:52-64`), thiếu header → 401 |
| Lọc danh mục bằng **một** varchar | `postgres_repository.go:178` — `List(ctx, tenantID, category, status, query, limit, offset)` → `WHERE p.category = ?`; shop có 88 lượt thuộc 10 danh mục |
| Không có slug/ảnh/giá sale | `ProductAggregate` (`internal/deal/domain/product/product.go:63-83`) không model các trường đó |
| Không có danh mục | không bảng, không endpoint |

Nên câu đúng là: **chưa có bề mặt catalog công khai cho storefront**, chứ không phải "không có gì đọc sản phẩm".

## 1. Kết luận ngắn

| Câu hỏi | Trả lời | Bằng chứng |
|---|---|---|
| Có bảng `products` chưa? | **Có**, đang **0 row** | `migrations/000048_products_plan_public_fields.up.sql`, `000054_products_pricebook_fields.up.sql`; `select count(*) from products` → 0 |
| Bảng đó dùng được cho catalog bán hàng chưa? | **Chưa** — shape là *bảng giá SaaS* (plan/nick/quota), thiếu `slug`, `currency`, `sale_price`, danh mục, ảnh | cột: xem §2 |
| Aggregate sản phẩm có model hoá mô tả/ảnh/`is_public`? | **Không** | `internal/deal/domain/product/product.go:63-83` |
| Cột `description`/`includes_text`/`is_public` có code nào dùng? | **Chỉ** luồng pricebook | `internal/deal/infrastructure/product/pricebook_repository.go`, `public_pricebook.go` (153 dòng cả hai) |
| Storefront đọc catalog qua đâu? | **Không có đường công khai** (chỉ có `GET /api/v1/catalog` nội bộ, xem §0) | `api/proto/storefront/v1/storefront.proto` — 4 service, **14 RPC**, không có catalog |
| Có API giá/tồn nội bộ? | **Có**, 2 RPC | `api/proto/deal/v1/*.proto:450` `CatalogService { GetPrice, GetAvailability }` |
| Có public REST catalog? | **Không** (404 khi đo trên `:8080`) | public routes: `/api/v1/public/org-branding`, `/api/v1/public/pricebook` |
| Có bảng nội dung (bài viết/trang) chưa? | **Không có bảng nào** | truy vấn `pg_tables ~ '^(posts|pages|articles|content|cms)'` → 0 |

Nói thẳng: **phần "function" cho catalog bán hàng gần như chưa viết**. Cái đang có là hạ tầng cart/checkout/payment/
shopper (14 RPC, chạy được) + giá và tồn kho nội bộ (2 RPC). Next storefront hiện gọi REST tạm cho auth vì
`gen/ts/storefront/v1` từng chưa có — **nay đã có**: `storefront_pb.ts` (protobuf-es v2 sinh cả message
lẫn `GenService` schema cho 5 service; `@connectrpc/connect` v2 dùng trực tiếp, không cần file `_connect.ts` riêng). Ghi chú trong `omni-storefront/src/api/auth.ts` nói "does not exist yet (#1793)" là **đã cũ**.

## 2. Schema `products` — có gì, thiếu gì

Cột hiện có (DB thật, **30 cột**):

```
id, tenant_id, sku, barcode, name, name_unaccent, price, cost_price,
stock_quantity, stock_status, category, external_id, source,
created_at, updated_at, version, is_deleted, deleted_at, sync_status,
plan_code, description, includes_text, excludes_text, kind, sort_order,
is_active, is_public, floor_year_price, nick_limit, ip_quota
```

Đây là shape của **bán license/nick theo gói**: `plan_code`, `floor_year_price`, `nick_limit`, `ip_quota`,
`includes_text`/`excludes_text`. Thêm vào bởi `000048` và `000054`.

Thiếu cho catalog bán pin (đối chiếu site WordPress, 81 sản phẩm):

| Thiếu | Vì sao chặn | Nguồn dữ liệu đã đo |
|---|---|---|
| `slug` | parity URL 1:1 — `/san-pham/pin-maxell-cr2032h-vi-2-vien-chinh-hang/` phải sinh từ đúng slug này | 81 slug đã có trong inventory |
| `currency` | giá VND nhưng không có cột tiền tệ; `Money` ở cart port là `{AmountMinor, Currency}` (`internal/storefront/application/cart/ports.go:24-28`) | Store API trả `currency_code: VND` |
| `sale_price` (hoặc `compare_at_price`) | site cũ hiển thị giá gạch: 60.000 → 45.000. Bảng hiện tại chỉ có một `price` | đo trên 1 SP thật |
| danh mục nhiều-nhiều | `category` là **một varchar**; WP có 81 SP nhưng **88 lượt** thuộc danh mục | crawl 10 danh mục |
| ảnh (gallery + ảnh chính) | không có cột/bảng ảnh nào; PDP cần ảnh chính + gallery | 530 media, mỗi SP 1–N ảnh |
| thông số kỹ thuật có cấu trúc | WP nhét thông số vào mô tả HTML; Next cần bảng specs | 9 khối builder trên 1 PDP |
| `weight`/kích thước | cần cho phí ship nếu tính theo cân | chưa đo được (⚠️ cần DB) |

## 3. Function — đã viết tới đâu

### 3a. Có, chạy được

| Thành phần | Vị trí | Phạm vi |
|---|---|---|
| Cart RPC | `storefront.proto:97` `CartService` | GetCart, AddItem, UpdateItem, RemoveItem |
| Checkout RPC | `storefront.proto:149` | CreateSession, Reserve, PlaceOrder |
| Shopper RPC | `storefront.proto:192` | Register, Login, GetProfile |
| Payment RPC | `storefront.proto:258` | CreateIntent, ConfirmIntent, GetIntent, Refund |
| Giá + tồn nội bộ | `deal.proto:450` `CatalogService` | GetPrice, GetAvailability |
| Adapter storefront→deal | `internal/storefront/infrastructure/client/deal_catalog.go` | `Price`, `AvailableStock`; comment ghi rõ "read-only view, storefront never writes deal data" |
| Pricebook công khai | `internal/deal/infrastructure/product/public_pricebook.go:27` | `ListPublicPlans` (gói SaaS) |

### 3b. Chưa có (đúng những thứ storefront cần để bán pin)

1. **Không có `CatalogService` trong `storefront/v1`** → Next không có RPC để liệt kê sản phẩm/danh mục, chỉ hỏi được
   giá **khi đã biết `product_id` uuid**. Không có `product_id` thì không bắt đầu được.
2. **Không có truy vấn list/detail cho sản phẩm vật lý.** `internal/deal/application/product/` chỉ có
   Create/Update/Delete/TriggerSync (`commands.go:30,78,117,143`) + `queries.go`/`product_queries.go`. Không có
   "list products theo danh mục cho shopper".
3. **Không có danh mục.** Không bảng, không RPC, không endpoint. WP có 10 danh mục với cây cha–con.
4. **Không có public REST catalog** → hai đường `/api/v1/public/catalog/categories` và `/api/v1/public/products`
   mà storefront Next đang chờ đều **404** (đo trực tiếp trên `:8080`).
5. **Không có bảng nội dung** → 86 bài / 15 trang không có chỗ lưu, nên cũng không có API đọc.
6. **Không có lệnh import.** `cmd/` có `migrate` (ETL DSN→DSN), `seed`, `rescue_whatsapp_media`, `server`. Không có
   gì đọc WordPress.

### 3c. Chi tiết dễ sai khi đọc code

- `internal/deal/domain/product/product.go:63-83`: aggregate **không** chứa `description`, `kind`, `is_public`,
  `sort_order`, `plan_code` dù các cột này tồn tại trong DB. Nghĩa là CREATE/UPDATE product qua aggregate bỏ qua
  chúng; chỉ pricebook đọc trực tiếp bằng SQL. Ai thêm trường cho storefront phải đi qua aggregate, hoặc chấp nhận
  một đường ghi thứ hai (không nên).
- `Catalog.Price` trả `Money{AmountMinor, Currency}` với currency fallback `"VND"` nếu rỗng
  (`internal/storefront/infrastructure/client/deal_catalog.go:58-62`) — tức thiếu `currency` trong bảng sản phẩm đang được **che bằng fallback**, không phải
  đã được giải quyết.
- `products.category` là varchar đơn trị: nếu migrate 88 lượt danh mục vào đây, phải chọn 1 danh mục chính và
  **mất** phần còn lại → cần bảng nối, không được nhồi.

## 4. Việc phải làm, chia theo lớp (đã lên issue)

| Lớp | Việc | Issue (GitHub) |
|---|---|---|
| Schema | `slug`, `description`, `images`, `variants`, `status` | **#1791** (đã có từ trước) |
| Schema | `sale_price`, `currency`, `product_specs` | **#1826** |
| API đọc | categories tree + product list + PDP | **#1796** (đã có từ trước) |
| Nội dung | bảng `content_posts`/`content_pages`/`content_terms`/`content_media` + read API (86 bài / 15 trang / 530 media) | **#1827** |
| Đơn hàng | bù shape đơn cho lịch sử Woo (phí ship, thuế, phương thức, địa chỉ, mã đơn, coupon, status history) | **#1828** |
| Import | `cmd/import-wordpress` — NDJSON vào, idempotent, `--dry-run` đối chiếu | **#1829** |

Thứ tự bắt buộc: **#1791 + #1826 → #1796** rồi mới #1829 (import cần chỗ ghi + đường đọc để kiểm). #1827/#1828 song song được.

> **Tracker rule:** issue cho Go ở **GitHub** (`hongta0506/omni-core`) và phải nằm trên board
> **#11 "Omni — Delivery Sprint Board"**; issue cho frontend mới ở GitLab. Các issue trên đã được add vào board với
> `Status = Todo`.

## 5. Điều chỉnh lại tài liệu storefront

`omni-storefront/docs/ecom/MIGRATION-WORDPRESS-TO-NEXT.md` giả định catalog là REST `/api/v1/public/catalog/...`.
Sự thật trong repo này: bề mặt shopper là **Connect RPC** (`storefront/v1`), còn public REST chỉ có hai endpoint
không liên quan catalog. Nên đường đúng cho Next là **Connect client từ `gen/ts/storefront/v1`**, không phải REST tự
đặt. REST `/api/v1/public/catalog/...` chỉ nên tồn tại nếu cần cho crawler/SEO — và nếu có thì nó phải là lớp mỏng
gọi cùng application service, không phải nguồn sự thật thứ hai.
