# API Mapping — `internal/storefront` (Đầy Đủ 61 HTTP Routes + 4 Connect-RPC Services)

> **Bounded Context:** `internal/storefront` (`09-storefront`)  
> **Nguồn sự thật:** `omni-core/internal/storefront/interfaces/http/` (61 routes trên `staging`, kiểm toán 2026-12-06) + `omni-core/internal/storefront/interfaces/grpc/`  
> **Specs chuyên sâu:** [`STOREFRONT-BC9-SPEC.md`](./specs/STOREFRONT-BC9-SPEC.md) · [`STOREFRONT-COUPON-VOUCHER-SPEC.md`](./specs/STOREFRONT-COUPON-VOUCHER-SPEC.md) · [`PAYMENT-METHODS-ADAPTER-SPEC.md`](./specs/PAYMENT-METHODS-ADAPTER-SPEC.md) · [`BANK-EMAIL-RECONCILIATION-SPEC.md`](./specs/BANK-EMAIL-RECONCILIATION-SPEC.md) · [`ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](./specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md)

---

## 1. Connect-RPC & Public / Shopper Endpoints

### 1.1 Connect-RPC Services (`interfaces/grpc/`)
| Service File | Connect-RPC Service | Chức Năng Chính |
|---|---|---|
| `cart_handler.go` | `storefront.v1.CartService` | `GetCart`, `AddItem`, `UpdateItem`, `RemoveItem` cho giỏ hàng guest & shopper |
| `checkout_service.go` | `storefront.v1.CheckoutService` | Tính phí, áp coupon/promotion và tạo đơn hàng Storefront |
| `payment_service.go` | `storefront.v1.PaymentService` | Khởi tạo giao dịch thanh toán (VietQR / cổng ngoài) & kiểm tra trạng thái |
| `shopper_service.go` & `account_order_service.go` | `storefront.v1.ShopperService` | Hồ sơ shopper và lịch sử đơn theo tài khoản |

### 1.2 Public HTTP Endpoints (`/api/v1/public/storefront/*`, Shopper & Payment Callback)
| Method | Endpoint | Handler | Mô Tả Nghiệp Vụ |
|---|---|---|---|
| `POST` | `/api/v1/public/storefront/cart/merge` | `cart_merge_handler.go:mergeCart` | Hợp nhất giỏ guest vào giỏ shopper sau đăng nhập |
| `POST` | `/api/v1/public/storefront/coupon-quote` | `public_coupon_handler.go:quote` | Kiểm tra hợp lệ & tính tiền giảm coupon cho giỏ hiện tại |
| `POST` | `/api/v1/public/storefront/checkout/quote` | `public_order_handler.go:quote` | Báo giá nhanh trước khi đặt đơn (gồm phí ship, giảm giá, VAT) |
| `POST` | `/api/v1/public/storefront/checkout` | `public_order_handler.go:checkout` | Đặt hàng Storefront chính thức |
| `GET` | `/api/v1/public/storefront/orders/{code}` | `public_order_handler.go:getOrder` | Tra cứu trạng thái đơn công khai theo mã đơn |
| `GET` | `/api/v1/public/storefront/qr/{code}` | `public_order_handler.go:qrSVG` | Sinh ảnh mã VietQR thanh toán cho đơn hàng |
| `GET` | `/api/v1/storefront/orders` | `shopper_orders_handler.go:list` | Lịch sử đơn hàng của shopper đã đăng nhập |
| `GET` | `/api/v1/storefront/orders/{code}` | `shopper_orders_handler.go:get` | Chi tiết đơn hàng của shopper |
| `POST` | `/storefront/payment/callback` | `payment_webhook_handler.go` | Webhook nhận xác nhận thanh toán từ cổng thanh toán |
| `GET` | `/api/v1/internal/storefront/resolve-host` | `webchat_public_config_handler.go` | **(Phase W1 `#2143`)** Internal resolver (`X-Omni-Internal-Secret`) ánh xạ `origin`/`host` → `{tenantId, siteKey, webchatEnabled, primaryOrigin}` từ `webchat_allowed_origins` |
| `GET` | `/api/v1/public/storefront/content/blocks` | `content_handler.go:publicBlocks` | Lấy danh sách content blocks đang `published` cho trang chủ & Nav/Footer |
| `GET` | `/api/v1/public/storefront/content/pages/{slug}` | `content_handler.go:publicPage` | *(DEPRECATED cho Static Pages — hợp nhất về BC 10 `GET /api/v1/content/pages/{slug}`, giữ backfill ở `#2145`)* |

---

## 2. Admin Orders & Account Orders (`/api/v1/storefront/admin/*`)

| Method | Endpoint | Handler | Mô Tả Nghiệp Vụ |
|---|---|---|---|
| `GET` | `/api/v1/storefront/admin/orders` | `admin_order_handler.go:listOrders` | Danh sách đơn hàng Storefront trong CRM (phân trang, lọc trạng thái) |
| `POST` | `/api/v1/storefront/orders/{code}/confirm` | `admin_order_handler.go:confirmOrder` | Xác nhận đơn Storefront để chuyển xử lý giao hàng |
| `GET` | `/api/v1/storefront/account/orders` | `account_orders_handler.go:list` | Danh sách đơn hàng gắn với tài khoản doanh nghiệp / B2B (`accounts`) |
| `GET` | `/api/v1/storefront/account/orders/{code}` | `account_orders_handler.go:get` | Chi tiết đơn hàng gắn với `accounts` |

---

## 3. Admin Coupons, Coupon Batches & Discount Ledger (15 Routes)

| Method | Endpoint | Handler | Mô Tả Nghiệp Vụ |
|---|---|---|---|
| `GET` | `/api/v1/storefront/coupons` | `admin_coupon_handler.go:listCoupons` | Danh sách mã giảm giá (phân trang) |
| `POST` | `/api/v1/storefront/coupons` | `admin_coupon_handler.go:createCoupon` | Tạo mới mã giảm giá đơn lẻ |
| `GET` | `/api/v1/storefront/coupons/{id}` | `admin_coupon_handler.go:getCoupon` | Xem chi tiết cấu hình mã giảm giá |
| `PATCH` | `/api/v1/storefront/coupons/{id}` | `admin_coupon_handler.go:patchCoupon` | Cập nhật một phần thông tin mã giảm giá |
| `PUT` | `/api/v1/storefront/coupons/{id}` | `admin_coupon_handler.go:patchCoupon` | Cập nhật toàn bộ cấu hình mã giảm giá |
| `POST` | `/api/v1/storefront/coupons/{id}/pause` | `admin_coupon_handler.go:deactivateCoupon` | Tạm dừng áp dụng coupon |
| `POST` | `/api/v1/storefront/coupons/{id}/deactivate` | `admin_coupon_handler.go:deactivateCoupon` | Hủy kích hoạt coupon |
| `GET` | `/api/v1/storefront/coupons/{id}/redemptions` | `admin_coupon_handler.go:couponHistory` | Lịch sử lượt đổi / sử dụng của coupon |
| `POST` | `/api/v1/storefront/coupons/batches` | `admin_coupon_handler.go:issueCouponBatch` | Phát hành lô mã coupon hàng loạt |
| `POST` | `/api/v1/storefront/coupons/batch` | `admin_coupon_handler.go:issueCouponBatch` | Alias phát hành lô mã coupon |
| `GET` | `/api/v1/storefront/coupon-batches/{id}` | `admin_coupon_handler.go:getCouponBatch` | Xem thông tin lô coupon |
| `GET` | `/api/v1/storefront/coupon-batches/{id}/codes` | `admin_coupon_handler.go:listBatchCodes` | Danh sách mã con trong lô (phân trang) |
| `GET` | `/api/v1/storefront/coupon-batches/{id}/export` | `admin_coupon_handler.go:exportBatchCodes` | Xuất file CSV/Excel các mã trong lô |
| `POST` | `/api/v1/storefront/coupons/batch/import` | `admin_coupon_handler.go:importBatchCodes` | Nhập lô mã coupon từ tệp bên ngoài |
| `GET` | `/api/v1/storefront/discounts/redemptions` | `discount_ledger_handler.go:listLedger` | Sổ cái lịch sử áp dụng coupon & promotion toàn hệ thống |

---

## 4. Admin Promotions (7 Routes)

| Method | Endpoint | Handler | Mô Tả Nghiệp Vụ |
|---|---|---|---|
| `GET` | `/api/v1/storefront/promotions` | `admin_promotion_handler.go:listPromotions` | Danh sách chương trình khuyến mãi tự áp |
| `POST` | `/api/v1/storefront/promotions` | `admin_promotion_handler.go:createPromotion` | Tạo mới chương trình khuyến mãi |
| `GET` | `/api/v1/storefront/promotions/{id}` | `admin_promotion_handler.go:getPromotion` | Chi tiết chương trình khuyến mãi |
| `PATCH` | `/api/v1/storefront/promotions/{id}` | `admin_promotion_handler.go:patchPromotion` | Cập nhật một phần chương trình khuyến mãi |
| `PUT` | `/api/v1/storefront/promotions/{id}` | `admin_promotion_handler.go:patchPromotion` | Cập nhật toàn bộ chương trình khuyến mãi |
| `GET` | `/api/v1/storefront/promotions/preview` | `admin_promotion_handler.go:previewPromotions` | Mô phỏng (dry-run) số tiền giảm với giỏ mẫu |
| `POST` | `/api/v1/storefront/promotions/{id}/deactivate` | `admin_promotion_handler.go:deactivatePromotion` | Tắt chương trình khuyến mãi |

---

## 5. Payment Methods, VAT, Order Sources & Bank Email Reconciliation (12 Routes)

| Method | Endpoint | Handler | Mô Tả Nghiệp Vụ |
|---|---|---|---|
| `GET` | `/api/v1/storefront/payment-methods` | `admin_config_handler.go:listMethods` | Danh sách phương thức thanh toán đã cấu hình |
| `PUT` | `/api/v1/storefront/payment-methods/{provider}` | `admin_config_handler.go:putMethod` | Cập nhật bật/tắt & cấu hình cổng thanh toán |
| `GET` / `PUT` | `/api/v1/storefront/vat-config` | `admin_config_handler.go:vatConfig` | Đọc / cập nhật cấu hình thuế GTGT (VAT) Storefront |
| `GET` | `/api/v1/storefront/order-sources` | `order_sources_handler.go:list` | Danh sách nguồn đồng bộ đơn bán lẻ |
| `GET` | `/api/v1/storefront/order-sources/status` | `order_sources_handler.go:status` | Trạng thái kết nối các nguồn đơn hàng |
| `PUT` | `/api/v1/storefront/order-sources/{source}` | `order_sources_handler.go:put` | Cập nhật cấu hình nguồn đơn |
| `POST` | `/api/v1/storefront/order-sources/{source}/sync` | `order_sources_handler.go:sync` | Kích hoạt đồng bộ đơn hàng thủ công |
| `POST` | `/api/v1/internal/bank-email` | `reconciliation_handler.go:IngestBankEmail` | Tiếp nhận email biến động số dư ngân hàng nội bộ |
| `GET` | `/api/v1/storefront/reconciliation` | `reconciliation_handler.go:ListReconciliation` | Hàng đợi giao dịch ngân hàng cần đối soát (phân trang) |
| `POST` | `/api/v1/storefront/reconciliation/{id}/match` | `reconciliation_handler.go:MatchReconciliation` | Khớp thủ công giao dịch ngân hàng vào mã đơn hàng |
| `POST` | `/api/v1/storefront/reconciliation/{id}/ignore` | `reconciliation_handler.go:IgnoreReconciliation` | Đánh dấu bỏ qua giao dịch không phải đơn hàng |

---

## 6. Admin Storefront Content Blocks & Legacy Pages (12 Routes)

> **Quyết định Single Source of Truth (2026-12-07):**
> - **BC 09 (`storefront_content_blocks`)** chỉ sở hữu **Khối Trang Chủ** và **Nav & Footer** (`/storefront/content` tabs tương ứng).
> - **Trang tĩnh (Static Pages) & Bài viết (Posts)** được hợp nhất hoàn toàn về **BC 10 (`content_pages`, `content_posts` — `/api/v1/admin/content/{pages,posts}`)**. Nhóm route `/api/v1/storefront/admin/content/pages*` và bảng `storefront_content_pages` được đánh dấu **DEPRECATED** sau khi backfill sang `content_pages` (`omni-core#2145`, `omni-web-next#800`).

| Method | Endpoint | Handler | Mô Tả Nghiệp Vụ |
|---|---|---|---|
| `GET` | `/api/v1/storefront/admin/content/blocks` | `content_handler.go:adminBlocks` | Danh sách các khối nội dung trang chủ / landing |
| `POST` | `/api/v1/storefront/admin/content/blocks` | `content_handler.go:createBlock` | Tạo mới block nội dung |
| `PUT` | `/api/v1/storefront/admin/content/blocks/{id}` | `content_handler.go:updateBlock` | Sửa cấu hình / nội dung block |
| `POST` | `/api/v1/storefront/admin/content/blocks/{id}/publish` | `content_handler.go:setBlockPublished(true)` | Xuất bản block lên Storefront |
| `POST` | `/api/v1/storefront/admin/content/blocks/{id}/unpublish` | `content_handler.go:setBlockPublished(false)` | Gỡ xuất bản block |
| `POST` | `/api/v1/storefront/admin/content/blocks/reorder` | `content_handler.go:reorderBlocks` | Sắp xếp lại thứ tự hiển thị các blocks |
| `GET` | `/api/v1/storefront/admin/content/pages` | `content_handler.go:adminPages` | *(DEPRECATED — chuyển tab Trang tĩnh sang BC 10 `GET /api/v1/admin/content/pages`, xem `#2145`/`#800`)* |
| `GET` | `/api/v1/storefront/admin/content/pages/{slug}` | `content_handler.go:adminPage` | *(DEPRECATED — dùng BC 10 `content_pages`)* |
| `POST` | `/api/v1/storefront/admin/content/pages` | `content_handler.go:createPage` | *(DEPRECATED — dùng BC 10 `POST /api/v1/admin/content/pages`)* |
| `PUT` | `/api/v1/storefront/admin/content/pages/{slug}` | `content_handler.go:updatePage` | *(DEPRECATED — dùng BC 10 `PUT /api/v1/admin/content/pages/{id}`)* |
| `POST` | `/api/v1/storefront/admin/content/pages/{slug}/publish` | `content_handler.go:setPagePublished(true)` | *(DEPRECATED — dùng BC 10 `POST /api/v1/admin/content/pages/{id}/publish`)* |
| `POST` | `/api/v1/storefront/admin/content/pages/{slug}/unpublish` | `content_handler.go:setPagePublished(false)` | *(DEPRECATED — dùng BC 10 `content_pages`)* |

---

## 7. Tích Hợp MCP Tools (`crm_storefront_*`)

- **8 MCP Tools chuẩn (`SPEC-ARCH-MCP-FULL-001` §5.9):** `crm_storefront_list_orders`, `crm_storefront_confirm_order`, `crm_storefront_list_coupons_promotions`, `crm_storefront_create_or_issue_coupon`, `crm_storefront_list_reconciliation_queue`, `crm_storefront_match_bank_reconciliation`, `crm_storefront_get_payment_vat_config`, `crm_storefront_list_content_blocks` — xem [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md).
