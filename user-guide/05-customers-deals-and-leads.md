# Hướng Dẫn Sử Dụng — Cụm 5: Khách Hàng, Tổ Chức, Phễu Cơ Hội & Chăm Sóc Lead

> **Phạm vi màn hình:** Quản lý khách hàng (`/contacts`), Doanh nghiệp B2B (`/accounts`), Phễu bán hàng (`/deals`), Giai đoạn Phễu (`/settings/deal-stages`), Khách theo Tổng mua (`/orders/segments`), và Khách hàng Đình trệ (`/leads/stuck`).

---

## 1. Quản lý Khách hàng — Hồ sơ 360° (`/contacts`)

Màn hình **Quản lý khách hàng** lưu trữ toàn bộ thông tin liên hệ thu thập từ Zalo, Facebook, Webchat, đơn hàng Website và file import.

![Quản lý khách hàng](./assets/05-customers-deals-and-leads/01-contacts.png)
![Thêm Khách Hàng Mới](./assets/05-customers-deals-and-leads/01b-contacts-create.png)

### Các bước thực hiện:
1. Vào menu **Khách hàng → Danh sách KH** (`/contacts`).
2. **Tìm kiếm & Lọc:** Tìm theo tên, SĐT, email, thẻ (Tag) hoặc nhân viên phụ trách.
3. **Thêm mới / Import:** Nhấn **Thêm khách hàng** để nhập thủ công hoặc **Import** từ tệp danh sách.
4. **Xem Hồ sơ chi tiết (`/contacts/[id]`):** Nhấn vào tên khách để xem lịch sử chat đa kênh, lịch sử đơn hàng, ghi chú nội bộ và nhật ký hoạt động.

---

## 2. Doanh nghiệp B2B Accounts (`/accounts`)

Quản lý thông tin các khách hàng tổ chức / doanh nghiệp và danh sách người liên hệ thuộc từng doanh nghiệp.

![Doanh nghiệp B2B Accounts](./assets/05-customers-deals-and-leads/02-accounts.png)

### Các bước thực hiện:
1. Vào menu **Khách hàng → Tổ chức / Doanh nghiệp** (`/accounts`).
2. Nhấn **Thêm doanh nghiệp**, nhập tên công ty, mã số thuế, ngành nghề, địa chỉ và gắn các liên hệ đại diện.

---

## 3. Phễu bán hàng — Deals (`/deals`) & Cấu hình Giai đoạn (`/settings/deal-stages`)

Quản lý cơ hội bán hàng theo dạng bảng Kanban kéo-thả qua từng bước chốt đơn.

![Phễu bán hàng Deals](./assets/05-customers-deals-and-leads/03-deals-pipeline.png)
![Tạo Cơ Hội Bán Hàng Mới](./assets/05-customers-deals-and-leads/03b-deals-create.png)

### Các bước sử dụng:
1. Vào menu **Khách hàng → Cơ hội (Deals)** (`/deals`).
2. Nhấn **Tạo cơ hội mới**, chọn khách hàng, giá trị dự kiến, ngày chốt kỳ vọng và nhân viên phụ trách.
3. Kéo thả thẻ cơ hội giữa các cột giai đoạn (Ví dụ: *Tiếp nhận → Tư vấn → Báo giá → Chốt thành công*).
4. Để thêm/sửa các cột giai đoạn, vào **Cài đặt → Giai đoạn phễu bán hàng** (`/settings/deal-stages`).

![Giai đoạn Phễu Bán hàng](./assets/05-customers-deals-and-leads/04-deal-stages.png)

---

## 4. Phân khúc Khách theo Tổng mua (`/orders/segments`)

Tự động phân nhóm khách hàng theo tần suất mua và tổng giá trị chi tiêu (VIP, Khách quen, Khách mới...) để chạy chiến dịch giữ chân.

![Khách Theo Tổng Mua](./assets/05-customers-deals-and-leads/05-purchase-segments.png)

### Các bước thực hiện:
1. Vào menu **Khách hàng → Phân khúc mua hàng** (`/orders/segments`).
2. Chọn phân khúc muốn xem để lọc nhanh danh sách khách hàng và chuyển sang danh sách gửi tin chăm sóc.

---

## 5. Khách hàng Đình trệ — Stuck Leads (`/leads/stuck`)

Phát hiện tự động các khách hàng tiềm năng đã lâu chưa có nhân viên phản hồi hoặc bị ngưng giữa chừng trong quy trình tư vấn.

![Khách Hàng Đình Trệ](./assets/05-customers-deals-and-leads/06-stuck-leads.png)

### Các bước thực hiện:
1. Vào menu **Khách hàng → Lead đình trệ** (`/leads/stuck`).
2. Nhấn **Quét lại ngay** để cập nhật danh sách mới nhất.
3. Chọn từng lead để mở lại khung chat xử lý hoặc điều chuyển cho nhân viên khác chăm sóc tiếp.

---

## 6. Hồ sơ Khách hàng 360° & Nhật ký Hoạt động (`/contacts/[id]`, `/contacts/[id]/activities`, `/contacts/[id]/profile`, `/contacts/[id]/activity-log`)

Màn hình chi tiết từng khách hàng gom toàn bộ thông tin liên hệ, lịch sử tương tác đa kênh, đơn hàng và các mốc chăm sóc về một nơi:
1. **Tổng quan Hồ sơ (`/contacts/[id]` & `/contacts/[id]/profile`):** Xem/sửa SĐT, email, thẻ (Tags), điểm Lead Score, doanh nghiệp liên kết và các kênh mạng xã hội đã hợp nhất (Zalo, Facebook, Telegram, WhatsApp, LINE).
2. **Nhật ký Hoạt động (`/contacts/[id]/activities`, `/contacts/[id]/activity-log`):** Theo dõi dòng thời gian toàn bộ cuộc gọi, tin nhắn, ghi chú nội bộ, thay đổi giai đoạn Deal và lịch hẹn gắn với khách hàng đó.
