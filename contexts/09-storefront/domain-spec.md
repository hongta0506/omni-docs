# Domain Specification — `internal/storefront`

> Nguồn sự thật: `omni-core/internal/storefront/domain/`

## 1. Các Subdomain Chính

| Subdomain | Thư mục `domain/` | Trách nhiệm |
|---|---|---|
| **Auth & Shopper** | `domain/auth`, `domain/shopper` | Principal của shopper tách biệt khỏi nhân viên CRM (`staff`), phiên đăng nhập và hồ sơ người mua |
| **Cart** | `domain/cart` | Giỏ hàng theo guest/shopper, quy tắc phân loại dòng hàng và hết hạn giỏ |
| **Checkout** | `domain/checkout` | Phiên chốt đơn, tính tổng giá và giữ chỗ tồn kho trước khi tạo đơn chính thức |
| **Coupon, Promotion & Discount** | `domain/coupon`, `domain/promotion`, `domain/discount` | Quy tắc giảm giá theo `%` / cố định, giới hạn lượt dùng, khuyến mãi tự áp và sổ cái giảm giá |
| **Order** | `domain/order` | Đơn hàng Storefront, trạng thái xác nhận & lịch sử đơn theo shopper |
| **Payment** | `domain/payment` | Giao dịch thanh toán, webhook provider và cấu hình phương thức thanh toán / VAT |
| **Reconciliation** | `domain/reconciliation` | Trạng thái đối soát giao dịch ngân hàng (`pending`, `matched`, `ignored`) |
| **Content** | `domain/content` | Block & page nội dung chuyên biệt của Storefront |

## 2. Invariants Cốt Lõi

1. **Idempotent Checkout & Reservation:** Giữ hàng và tạo đơn không được trừ tồn kho hai lần khi client retry.
2. **Tách biệt Principal:** Token/cookie shopper không bao giờ truy cập được endpoint nội bộ CRM staff và ngược lại.
3. **Không lưu dữ liệu thẻ:** `payment` chỉ lưu `provider_txn_id` và trạng thái giao dịch; không lưu số thẻ hoặc CVV.
4. **Đối soát an toàn:** Một giao dịch ngân hàng chỉ được khớp tối đa một lần vào đơn hàng mục tiêu (`MatchReconciliation`).
