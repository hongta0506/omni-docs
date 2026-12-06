# Test Matrix — `internal/storefront`

> Nguồn sự thật: `omni-core/internal/storefront/**/*_test.go`

| Module | Test Files Tiêu Biểu | Kịch Bản Kiểm Thử Chính |
|---|---|---|
| **Cart & Merge** | `application/cart/{commands,expire,merge}_test.go` | Thêm/cập nhật giỏ, hết hạn giỏ tự động, hợp nhất giỏ guest → shopper không mất/trùng item |
| **Checkout & Price Matrix** | `application/checkout/{create_session,expire,place_order,price_cart,price_matrix,reserve}_test.go` | Tính giá giỏ hàng, giữ chỗ tồn kho (`reserve`), nhả giữ chỗ khi hết hạn (`expire`), đặt đơn idempotent |
| **Coupon & Batch** | `application/coupon/{audit,batch_commands,batch_import,code_generator,commands}_test.go` | Sinh mã lô coupon, import CSV, giới hạn lượt dùng & audit log |
| **Promotion** | `application/promotion/{commands,preview}_test.go` | Tạo khuyến mãi tự áp, preview mức giảm giá theo điều kiện giỏ |
| **Order & Account Orders** | `application/order/{observability,order}_test.go`, `application/accountorder/{audit,service}_test.go` | Vòng đời đơn hàng Storefront & truy vấn đơn theo tài khoản khách |
| **Payment & Bank Mail Reconciliation** | `application/payment/{bank_transfer,bank_transfer_e2e,commands,reconcile,reconcile_metrics,reconcile_worker}_test.go`, `application/bankmail/{auth,bankmail,poller,sender}_test.go` | Parse email ngân hàng, đối soát tự động E2E, xử lý lệch tiền & metrics |
