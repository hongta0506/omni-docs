# Repository Ports — `internal/storefront`

> Nguồn sự thật: `omni-core/internal/storefront/application/*` & `internal/storefront/infrastructure/`

## 1. Danh sách Ports chính
- **`cart.Repository` / `cart.Store`**: Lưu trữ giỏ hàng theo `guest_token` hoặc `shopper_id`, hỗ trợ hợp nhất giỏ (`Merge`) và dọn giỏ hết hạn (`Expire`).
- **`checkout.ReservationPort` / `checkout.OrderCreator`**: Giữ chỗ tồn kho nguyên tử (atomic reservation) và chuyển đổi phiên checkout thành đơn hàng chính thức.
- **`coupon.Repository` & `coupon.BatchStore`**: CRUD mã giảm giá, kiểm tra điều kiện áp mã (`Quote`), ghi nhận lượt dùng (`Redemption`) và phát hành/import/export theo lô.
- **`promotion.Repository`**: Lưu trữ và đánh giá các chương trình khuyến mãi tự áp.
- **`reconciliation.Store` & `bankmail.Reader`**: Lưu giao dịch ngân hàng từ email, tìm đơn hàng ứng viên theo mã đơn/số tiền và cập nhật trạng thái `matched` / `ignored`.
- **`config.PaymentMethodStore` & `config.VATStore`**: Quản lý cấu hình phương thức thanh toán và thuế VAT theo `tenant_id`.
