# Hướng Dẫn Sử Dụng — Cụm 13: Kênh LINE (LINE Personal, LINE OA) & Sức Khỏe Kênh

> **Phạm vi màn hình:** LINE Cá nhân (`/channels/line`), Tài khoản LINE Chính thức — LINE OA (`/channels/line/oa`), Sức khỏe Webhook theo kênh (`/channels/[type]/health`) và Quản lý Hồ sơ & Định danh Kênh (`/channels/profile`).
> **Cổng tài liệu chính thức:** [`/tutorial`](/tutorial) (tài liệu tích hợp trên cả `crmlocal` và `workplace`)

---

## 1. Kết nối LINE Cá nhân (`/channels/line`)

Màn hình **LINE Cá nhân** cho phép kết nối tài khoản LINE cá nhân vào hộp thư hợp nhất CRM bằng mã QR hoặc mã PIN 6 số (kèm Proxy tĩnh), đồng bộ hội thoại và nhắn tin 2 chiều ngay trên `/chat`.

### Các bước kết nối:
1. Vào **Kênh → LINE** (`/channels/line`).
2. Nhấn **Thêm tài khoản LINE**, chọn/gắn Proxy tĩnh nếu cần.
3. Quét mã **QR** bằng ứng dụng LINE trên điện thoại (hoặc nhập mã **PIN 6 chữ số** xác nhận trên điện thoại).
4. Khi trạng thái chuyển sang *Đã kết nối*, tin nhắn mới từ LINE cá nhân sẽ đổ trực tiếp về Hộp thư hợp nhất (`/chat`).

---

## 2. Tài khoản LINE Chính thức — LINE OA (`/channels/line/oa`)

Màn hình **LINE OA** quản lý các Official Account của doanh nghiệp qua LINE Messaging API.

### Các bước cấu hình:
1. Vào **Kênh → LINE Chính thức (OA)** (`/channels/line/oa`).
2. Nhấn **Thêm LINE OA** và nhập **Channel ID**, **Channel Secret**, **Channel Access Token** lấy từ LINE Developers Console.
3. Nhấn sao chép **Webhook URL** do CRM cung cấp và dán vào mục *Webhook settings* trên LINE Developers Console, bật *Use webhook*.
4. Theo dõi hạn mức **Push Message** hàng tháng của từng LINE OA ngay trên danh sách để kiểm soát chi phí gửi tin chủ động.

---

## 3. Sức khỏe Webhook theo Kênh (`/channels/[type]/health`)

Màn hình **Sức khỏe Webhook** giám sát trạng thái nhận sự kiện theo thời gian thực cho từng loại kênh (`zalo`, `facebook`, `telegram`, `whatsapp`, `line`).

### Các thông tin theo dõi:
1. Truy cập `/channels/<loại-kênh>/health` (ví dụ `/channels/zalo/health`, `/channels/line/health`).
2. Kiểm tra từng tài khoản:
   - **Trạng thái:** *Sống*, *Chập chờn*, hoặc *Chết*.
   - **Xác minh Webhook:** *Đã xác minh* / *Chưa xác minh*.
   - **Nhận gần nhất & Sự kiện 24 giờ:** Thời điểm nhận webhook cuối cùng và tổng sự kiện trong 24h.
   - **Lỗi gần nhất:** Chi tiết mã lỗi giúp chẩn đoán nhanh khi kênh mất tín hiệu.
3. Nhấn **Sao chép URL webhook** nếu cần cấu hình lại bên nhà cung cấp.

---

## 4. Quản lý Hồ sơ & Định danh Kênh (`/channels/profile`)

Màn hình **Quản lý Hồ sơ & Định danh Kênh** cho phép xem và chỉnh sửa trực tiếp hồ sơ tài khoản kênh (đặc biệt là nick Zalo cá nhân) ngay trên CRM.

### Các thao tác chính:
1. Vào **Kênh → Hồ sơ Kênh** (`/channels/profile`) và chọn tài khoản cần quản lý.
2. Cập nhật **tên hiển thị**, **tiểu sử**, **ảnh đại diện** (tải ảnh mới, dùng lại ảnh cũ hoặc xóa ảnh).
3. Bật/tắt **trạng thái Trực tuyến**, lấy **Mã QR kết bạn**, **Đồng bộ lại từ Zalo** hoặc khôi phục phiên đăng nhập khi cần.
