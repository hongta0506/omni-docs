# Hướng Dẫn Sử Dụng — Cụm 6: Đơn Hàng, Đơn Website, Đối Soát & Báo Giá

> **Phạm vi màn hình:** Quản lý đơn hàng (`/orders`), Đơn hàng Storefront (`/orders/storefront`), Đối soát chuyển khoản (`/orders/reconciliation`), Quản lý Báo giá (`/quotes`), Hợp đồng (`/contracts`) và Đơn chưa gắn khách (`/order-buyers`).

---

## 1. Quản lý Đơn hàng tổng hợp (`/orders`)

Tập trung toàn bộ đơn hàng tạo từ khung chat CRM, nhân viên bán hàng và các kênh tích hợp.

![Quản lý đơn hàng](./assets/06-orders-quotes-and-reconciliation/01-orders.png)

### Các bước thực hiện:
1. Vào menu **Bán hàng → Đơn hàng** (`/orders`).
2. Dùng bộ lọc theo trạng thái (*Mới, Đang xử lý, Đã giao, Đã hủy*), nguồn đơn hoặc khoảng thời gian.
3. Nhấn **Tạo đơn hàng**, chọn khách hàng, thêm sản phẩm từ danh mục (`/products`), áp mã giảm giá nếu có và xác nhận lưu.

---

## 2. Đơn hàng Website Storefront (`/orders/storefront`)

Theo dõi riêng các đơn hàng khách đặt trực tiếp trên Website Storefront (giỏ hàng online, thanh toán chuyển khoản / COD).

![Đơn hàng Storefront](./assets/06-orders-quotes-and-reconciliation/02-storefront-orders.png)

### Các bước xử lý đơn Website:
1. Vào menu **Bán hàng → Đơn Storefront** (`/orders/storefront`).
2. Kiểm tra thông tin người nhận, sản phẩm đặt mua (đã trừ/giữ chỗ tồn kho tại `/products/inventory`), mã khuyến mãi và trạng thái thanh toán.
3. Cập nhật trạng thái xác nhận đơn, đóng gói và mã vận đơn.

---

## 3. Đối soát Chuyển khoản Ngân hàng (`/orders/reconciliation`)

Tự động đối chiếu email/biến động giao dịch ngân hàng với các đơn hàng chờ thanh toán trên Website và CRM.

![Đối soát chuyển khoản](./assets/06-orders-quotes-and-reconciliation/03-reconciliation.png)

### Các bước thực hiện:
1. Vào menu **Bán hàng → Đối soát** (`/orders/reconciliation`).
2. Kiểm tra danh sách giao dịch ngân hàng hệ thống đã đọc tự động.
3. Với các giao dịch khớp mã đơn, hệ thống tự động đánh dấu đã thanh toán; với giao dịch chuyển sai nội dung, chọn **Khớp thủ công** để gắn đúng vào đơn hàng tương ứng.

---

## 4. Quản lý Báo giá (`/quotes`) & Hợp đồng (`/contracts`)

Tạo báo giá gửi khách hàng và chuyển đổi thành hợp đồng khi khách xác nhận.

![Quản lý Báo giá](./assets/06-orders-quotes-and-reconciliation/04-quotes.png)
![Tạo Báo Giá Mới](./assets/06-orders-quotes-and-reconciliation/04b-quotes-create.png)

### Các bước thực hiện:
1. Vào **Bán hàng → Báo giá** (`/quotes`) → nhấn **Tạo báo giá** → chọn khách hàng, sản phẩm/bảng giá, chiết khấu, hạn hiệu lực → xuất hoặc gửi khách qua chat.
2. Khi khách đồng ý, chuyển sang quản lý hợp đồng tại `/contracts`.

![Hợp đồng](./assets/06-orders-quotes-and-reconciliation/05-contracts.png)

---

## 5. Đơn Chưa Gắn Khách — Order Buyers (`/order-buyers`)

Xử lý các đơn hàng (nhất là đơn import hoặc đơn khách vãng lai Website) chưa liên kết được với hồ sơ khách hàng cố định trong CRM.

![Đơn Chưa Gắn Khách](./assets/06-orders-quotes-and-reconciliation/06-order-buyers.png)

### Các bước thực hiện:
1. Vào menu **Bán hàng → Người mua hàng** (`/order-buyers` hoặc `/orders/buyers`).
2. Xem các đơn chưa gắn khách tại `/orders/unlinked` hoặc phân khúc người mua tại `/orders/segments`.
3. Chọn bản ghi chưa gắn khách → gắn vào hồ sơ khách hàng có sẵn (theo SĐT/Email) hoặc tạo khách hàng mới chỉ với một thao tác.

---

## 6. Đối soát COD Vận chuyển (`/orders/cod-reconciliation`) & Chi tiết Báo giá (`/quotes/[id]`)

- **Đối soát COD (`/orders/cod-reconciliation`):** Đối chiếu tiền thu hộ COD hãng vận chuyển báo về với giá trị đơn thực thu (chi tiết xem [Cụm 11](./11-backoffice-operations-sales-accounting.md)).
- **Chi tiết Báo giá (`/quotes/[id]`, `/bao-gia/[id]`):** Xem phiên bản báo giá, xuất PDF/link gửi khách và chuyển thẳng sang đơn hàng hoặc hợp đồng.
