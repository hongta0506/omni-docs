# Use Cases — `internal/storefront`

1. **UC-SF-01 — Thêm giỏ hàng & Hợp nhất khi đăng nhập:** Shopper guest thêm sản phẩm (`cart_handler.go`) → khi đăng nhập gọi `POST` hợp nhất giỏ (`cart_merge_handler.go`).
2. **UC-SF-02 — Báo giá Coupon & Tạo đơn Storefront:** Gọi `quote` kiểm tra coupon + promotion → `checkout` giữ tồn kho và tạo đơn + sinh QR chuyển khoản (`qrSVG`).
3. **UC-SF-03 — Xác nhận & Đối soát đơn Website:** CRM staff xem `/orders/storefront`, hệ thống tự động hoặc thủ công khớp email ngân hàng (`bankmail` poller + `reconciliation_handler.go`).
4. **UC-SF-04 — Phát hành lô mã giảm giá:** Admin tạo/import lô mã (`admin_coupon_handler.go`), theo dõi sổ cái giảm giá (`discount_ledger_handler.go`).
