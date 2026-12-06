# Business Specification — `internal/storefront`

> Đặc tả nghiệp vụ Bounded Context 09 (`Storefront`) — phục vụ shopper bên ngoài và quản trị thương mại điện tử trong CRM.

## 1. Mục tiêu nghiệp vụ
1. Cho phép khách hàng duyệt giỏ hàng, giữ tồn kho khi chốt đơn (`checkout`), áp dụng mã giảm giá (`coupon`) hoặc khuyến mãi tự động (`promotion`) mà không cần tài khoản nhân viên CRM.
2. Cho phép nhân viên CRM theo dõi đơn Website (`/orders/storefront`), cấu hình thanh toán/VAT, phát hành coupon theo lô và đối soát chuyển khoản tự động từ email ngân hàng (`/orders/reconciliation`).

## 2. Quy tắc nghiệp vụ cốt lõi
- **Hợp nhất giỏ hàng:** Khi khách vãng lai đăng nhập vào tài khoản shopper, giỏ hàng guest được hợp nhất (`cart_merge`) mà không mất sản phẩm đã chọn.
- **Giữ chỗ tồn kho (Reservation):** Phiên checkout giữ chỗ tồn kho trong thời hạn nhất định; quá hạn chưa thanh toán sẽ tự động nhả tồn (`expire`).
- **Đối soát ngân hàng:** Email biến động số dư đi qua `/api/v1/internal/bank-email` → parse số tiền & nội dung chuyển khoản → khớp mã đơn tự động hoặc đưa vào hàng chờ khớp thủ công (`MatchReconciliation` / `IgnoreReconciliation`).
