# API Mapping — `internal/storefront`

> Nguồn sự thật: `omni-core/internal/storefront/interfaces/http/`

## 1. Nhóm Public / Shopper Endpoints

| Handler File | Methods | Chức năng |
|---|---|---|
| `cart_handler.go` | `cart` | Đọc / thêm / cập nhật / xóa sản phẩm trong giỏ |
| `cart_merge_handler.go` | `mergeCart` | Hợp nhất giỏ guest vào giỏ shopper sau khi đăng nhập |
| `public_coupon_handler.go` | `quote` | Kiểm tra và tính số tiền giảm của mã coupon cho giỏ hiện tại |
| `public_order_handler.go` | `checkout`, `quote`, `getOrder`, `qrSVG` | Đặt hàng Storefront, báo giá nhanh, tra cứu đơn và sinh mã QR thanh toán |
| `shopper_orders_handler.go` | `list`, `get` | Lịch sử đơn hàng của shopper đã đăng nhập |
| `payment_webhook_handler.go` | webhook | Nhận callback xác nhận thanh toán từ cổng thanh toán |

## 2. Nhóm Admin CRM Endpoints

| Handler File | Methods | Chức năng |
|---|---|---|
| `admin_order_handler.go` | `listOrders`, `confirmOrder` | Danh sách đơn Storefront & xác nhận đơn trong CRM |
| `account_orders_handler.go` | `list`, `get` | Xem đơn hàng gắn với tài khoản khách hàng (`accounts`) |
| `admin_coupon_handler.go` | `listCoupons`, `createCoupon`, `getCoupon`, `patchCoupon`, `deactivateCoupon`, `couponHistory`, `issueCouponBatch`, `exportBatchCodes`, `importBatchCodes`, `getCouponBatch`, `listBatchCodes` | Quản trị mã giảm giá & phát hành theo lô (batch) |
| `admin_promotion_handler.go` | `listPromotions`, `createPromotion`, `getPromotion`, `patchPromotion`, `previewPromotions`, `deactivatePromotion` | Quản trị khuyến mãi tự áp |
| `discount_ledger_handler.go` | `listLedger` | Sổ cái lịch sử áp dụng giảm giá |
| `admin_config_handler.go` | `listMethods`, `putMethod`, `vatConfig` (`GET/PUT /api/v1/storefront/vat-config`) | Cấu hình phương thức thanh toán & VAT |
| `order_sources_handler.go` | `list`, `status`, `put`, `sync` | Quản lý & đồng bộ nguồn đơn bán lẻ |
| `reconciliation_handler.go` | `POST /api/v1/internal/bank-email`, `GET /api/v1/storefront/reconciliation`, `POST /api/v1/storefront/reconciliation/{id}/match`, `POST /api/v1/storefront/reconciliation/{id}/ignore` | Tiếp nhận email ngân hàng & đối soát thủ công/tự động |
| `content_handler.go` | `adminBlocks`, `adminPages`, `create*`, `update*`, `set*Published`, `reorderBlocks` | Quản trị block và trang nội dung Storefront |
