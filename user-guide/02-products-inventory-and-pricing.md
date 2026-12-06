# Hướng Dẫn Sử Dụng — Cụm 2: Sản Phẩm, Tồn Kho Website, Bảng Giá & Khuyến Mãi

> **Phạm vi màn hình:** Sản phẩm & Danh mục bán lẻ (`/products`), Tồn kho Website (`/products/inventory`), Bảng giá (`/pricebook`), Mã giảm giá (`/promotions/coupons`), Khuyến mãi tự áp (`/promotions/promotions`), và Kết nối Kênh Bán Lẻ & POS (`/settings/retail`).

---

## 1. Quản lý Sản phẩm & Danh mục bán lẻ (`/products`)

Màn hình **Sản phẩm & Danh mục bán lẻ** quản lý toàn bộ SKU, giá bán, mô tả, hình ảnh, danh mục hiển thị trên Website Storefront và tư vấn bán hàng trong CRM.

![Sản phẩm & Danh mục bán lẻ](./assets/02-products-inventory-and-pricing/01-products.png)
![Biểu mẫu Thêm sản phẩm mới](./assets/02-products-inventory-and-pricing/01b-products-create-modal.png)

### Các bước thực hiện:
1. Vào menu **Sản phẩm → Sản phẩm** (`/products`).
2. **Tìm kiếm & Lọc:** Dùng thanh tìm kiếm theo tên/SKU hoặc lọc theo danh mục sản phẩm.
3. **Thêm sản phẩm mới:**
   - Nhấn nút **Thêm sản phẩm**.
   - Nhập **Tên sản phẩm**, **Mã SKU**, **Danh mục**, **Giá niêm yết**, **Giá khuyến mãi**, **Đơn vị tính** và mô tả chi tiết.
   - Tải hoặc chọn hình ảnh từ **Kho Phương Tiện (DAM)** (`/media`).
   - Chọn trạng thái **Đang bán / Hiển thị trên Website** và nhấn **Lưu**.
4. **Quản lý biến thể & thuộc tính:** Với sản phẩm có nhiều kích thước/màu sắc, cấu hình giá và SKU riêng cho từng biến thể để đồng bộ chính xác với tồn kho và giỏ hàng Storefront.

---

## 2. Quản lý Tồn kho Website (`/products/inventory`)

Màn hình **Tồn kho** theo dõi số lượng hàng thực tế trong kho, số lượng đang giữ chỗ theo đơn hàng Website Storefront và số lượng khả dụng để bán.

![Quản lý Tồn kho Website](./assets/02-products-inventory-and-pricing/02-products-inventory.png)

### Các bước thực hiện:
1. Vào menu **Sản phẩm → Tồn kho** (`/products/inventory`) (hoặc bấm tab **Tồn kho** từ màn hình Sản phẩm).
2. **Theo dõi chỉ số tồn kho:**
   - **Tồn thực tế (On-hand):** Số lượng hàng hiện có trong kho.
   - **Đang giữ chỗ (Reserved):** Số lượng đang nằm trong các đơn hàng chờ thanh toán / chờ xác nhận từ Website.
   - **Khả dụng (Available):** Số lượng khách hàng có thể đặt mua ngay trên Website Storefront.
3. **Điều chỉnh / Nhập – Xuất kho:**
   - Chọn sản phẩm cần cập nhật → nhấn **Điều chỉnh tồn kho** (Nhập kho, Xuất hủy, Kiểm kê).
   - Nhập số lượng chênh lệch hoặc số lượng mới + lý do điều chỉnh → nhấn **Xác nhận**.
   - Hệ thống tự động cập nhật tồn khả dụng lên Website Storefront và cảnh báo khi tồn dưới ngưỡng tối thiểu.

---

## 3. Bảng Giá (`/pricebook`)

Màn hình **Bảng giá** hỗ trợ cấu hình chính sách giá bán lẻ, giá sỉ hoặc giá theo gói dịch vụ/khách hàng.

![Bảng Giá](./assets/02-products-inventory-and-pricing/03-pricebook.png)

### Các bước thực hiện:
1. Vào `/pricebook` từ menu **Sản phẩm / Bán hàng**.
2. Xem danh sách bảng giá hoặc các gói sản phẩm/dịch vụ đang áp dụng.
3. Nhấn **Tạo bảng giá / Chỉnh sửa** để thiết lập đơn giá riêng theo nhóm khách hàng hoặc kênh bán, sau đó kích hoạt để áp dụng khi tạo Báo giá (`/quotes`) và Đơn hàng (`/orders`).

---

## 4. Quản lý Mã Giảm Giá (`/promotions/coupons`)

Màn hình **Mã giảm giá** tạo và theo dõi các mã voucher dùng trên Website Storefront khi khách hàng thanh toán hoặc dùng trong đơn hàng CRM.

![Quản lý Mã Giảm Giá](./assets/02-products-inventory-and-pricing/04-coupons.png)
![Tạo Mã Giảm Giá Mới](./assets/02-products-inventory-and-pricing/04b-coupons-create-modal.png)

### Các bước thực hiện:
1. Vào menu **Marketing → Mã giảm giá** (`/promotions/coupons`).
2. Nhấn **Tạo mã giảm giá**:
   - Nhập **Mã code** (ví dụ `WELCOME10`), **Loại giảm** (theo `%` hoặc số tiền cố định `VNĐ`), **Giá trị đơn tối thiểu** và **Mức giảm tối đa**.
   - Chọn **Thời gian hiệu lực** (từ ngày – đến ngày) và **Giới hạn lượt sử dụng** (tổng lượt / mỗi khách).
   - Nhấn **Lưu & Kích hoạt**.
3. Theo dõi số lượt đã sử dụng và trạng thái hết hạn ngay trên bảng danh sách.

---

## 5. Quản lý Chương Trình Khuyến Mãi Tự Áp (`/promotions/promotions`)

Màn hình **Khuyến mãi tự áp** cấu hình các chương trình ưu đãi tự động trừ tiền hoặc tặng quà khi đơn hàng thỏa điều kiện (không cần khách nhập mã).

![Khuyến mãi tự áp](./assets/02-products-inventory-and-pricing/05-promotions.png)
![Tạo Chương Trình Khuyến Mãi Mới](./assets/02-products-inventory-and-pricing/05b-promotions-create-modal.png)

### Các bước thực hiện:
1. Vào menu **Marketing → Khuyến mãi** (`/promotions/promotions`).
2. Nhấn **Tạo chương trình khuyến mãi** → đặt tên chương trình, điều kiện áp dụng (theo tổng giá trị giỏ hàng, nhóm sản phẩm hoặc danh mục) và thời gian chạy.
3. Bật trạng thái **Đang hoạt động** để Website Storefront tự động tính ưu đãi ở bước giỏ hàng & checkout.

---

## 6. Kết nối Kênh Bán Lẻ & POS (`/settings/retail`)

Màn hình **Kênh Bán Lẻ & POS** cho phép đồng bộ sản phẩm, tồn kho và đơn hàng giữa CRM/Website với phần mềm bán lẻ bên ngoài (như KiotViet, Pancake POS...).

![Kết nối Kênh Bán Lẻ & POS](./assets/02-products-inventory-and-pricing/06-settings-retail.png)

### Các bước thực hiện:
1. Vào **Cài đặt → Kênh bán lẻ & POS** (`/settings/retail`).
2. Chọn nhà cung cấp POS cần kết nối (KiotViet / Pancake...).
3. Nhập **Retailer / Shop ID** và **API Key / Client Secret** → nhấn **Kiểm tra kết nối & Lưu**.
4. Bật tùy chọn **Đồng bộ tồn kho định kỳ** để số lượng tồn kho Website luôn khớp với kho tại cửa hàng.
