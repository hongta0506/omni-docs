# Hướng Dẫn Sử Dụng — Cụm 1: Quét Zalo & Kết Nối Kênh Zalo

> **Phạm vi màn hình:** Quản lý Tài khoản Zalo Cá nhân (`/channels/zalo`, `/settings/channels/zalo`), Danh bạ Bạn bè (`/friends`), Nhóm Zalo (`/groups`), Quét nhóm & thành viên (`/marketing/group-scan`), Zalo OA (`/settings/channels/zalo/oa`), Zalo Bot (`/settings/channels/zalo/bot`), Thẻ Zalo 2 chiều (`/settings/zalo-labels`) và Trần An Toàn SDK (`/settings/sdk-limits`).

---

## 1. Kết nối & Quản lý Tài khoản Zalo Cá nhân (`/channels/zalo`)

Màn hình **Tài khoản Zalo Cá nhân** là nơi thêm, theo dõi trạng thái online/offline và cấu hình từng nick Zalo đang kết nối vào CRM.

![Quản lý Tài khoản Zalo Cá nhân](./assets/01-zalo-scan-and-channels/01-channels-zalo.png)
![Thêm Tài khoản Zalo / Quét mã QR](./assets/01-zalo-scan-and-channels/01b-channels-zalo-qr-modal.png)

### Các bước thực hiện:
1. Vào menu **Kênh liên lạc → Zalo** (`/channels/zalo`) hoặc **Cài đặt → Kênh Zalo cá nhân** (`/settings/channels/zalo`).
2. Nhấn nút **Thêm tài khoản / Quét mã QR** để tạo phiên đăng nhập mới.
3. Mở ứng dụng Zalo trên điện thoại → quét mã QR hiển thị trên màn hình → bấm **Đăng nhập** trên điện thoại.
4. Sau khi kết nối thành công, hệ thống hiển thị trạng thái **Online**, tên nick, số điện thoại và nút đồng bộ danh bạ/nhóm/tin nhắn.

> **Mẹo an toàn:** Nếu quản lý nhiều nick Zalo, hãy cấu hình Proxy/Egress riêng cho từng nick và kiểm tra ngưỡng tại mục **Trần An Toàn SDK Zalo** (Mục 7) để tránh bị khóa tính năng.

![Cài đặt Kênh Zalo Cá nhân](./assets/01-zalo-scan-and-channels/05-settings-zalo.png)
![Cài đặt Riêng tư & OTP Zalo](./assets/01-zalo-scan-and-channels/05b-settings-zalo-privacy.png)
![Cài đặt Liên lạc Nội bộ Zalo](./assets/01-zalo-scan-and-channels/05c-settings-zalo-internal.png)

---

## 2. Quản lý Danh bạ & Bạn bè Zalo (`/friends`)

Màn hình **Quản lý Danh bạ & Bạn bè** cho phép đồng bộ danh sách bạn bè từ các nick Zalo về CRM, tìm kiếm khách hàng theo số điện thoại và mở nhanh khung chat.

![Quản lý Danh bạ & Bạn bè Zalo](./assets/01-zalo-scan-and-channels/02-friends.png)

### Các bước thực hiện:
1. Vào menu **Tin nhắn → Bạn bè** (`/friends`).
2. Chọn tài khoản Zalo cần thao tác ở bộ lọc phía trên.
3. Nhấn **Đồng bộ bạn bè** để kéo danh sách bạn bè mới nhất từ Zalo về cơ sở dữ liệu CRM.
4. Dùng ô tìm kiếm để lọc theo tên hoặc SĐT, hoặc nhấn **Nhắn tin** trực tiếp trên từng dòng bạn bè để mở hội thoại tương ứng tại `/chat`.
5. Có thể thực hiện **Tìm SĐT / Gửi lời mời kết bạn** ngay tại màn hình này đối với khách hàng tiềm năng chưa kết bạn.

---

## 3. Quản lý Nhóm Zalo (`/groups`)

Màn hình **Nhóm Zalo** tổng hợp toàn bộ các nhóm chat mà các nick Zalo của doanh nghiệp đang tham gia.

![Quản lý Nhóm Zalo](./assets/01-zalo-scan-and-channels/03-groups.png)

### Các bước thực hiện:
1. Vào menu **Tin nhắn → Nhóm** (`/groups`).
2. Chọn tài khoản Zalo ở thanh chọn tài khoản (hệ thống ghi nhớ tài khoản bạn vừa chọn).
3. Nhấn **Đồng bộ nhóm** để cập nhật danh sách nhóm và số lượng thành viên mới nhất.
4. Từ danh sách nhóm, bạn có thể **Mở chat nhóm** hoặc chuyển sang màn hình **Quét nhóm & thành viên** để khai thác danh sách thành viên trong nhóm.

---

## 4. Quét Nhóm & Thành Viên Zalo (`/marketing/group-scan`)

Màn hình **Quét nhóm & thành viên** là công cụ thu thập danh sách thành viên từ các nhóm Zalo (link nhóm hoặc nhóm đã tham gia) để phục vụ chăm sóc khách hàng, phân loại lead và gửi tin nhắn theo kịch bản an toàn.

![Quét nhóm & thành viên Zalo](./assets/01-zalo-scan-and-channels/04-group-scan.png)

### Các bước thực hiện:
1. Vào menu **Tin nhắn → Quét nhóm** (`/marketing/group-scan`).
2. **Chọn tài khoản Zalo thực hiện quét:** Ưu tiên nick phụ hoặc nick đã tham gia nhóm mục tiêu.
3. **Chọn nguồn quét:**
   - Chọn trực tiếp từ danh sách nhóm đã đồng bộ, **hoặc** dán **Link mời nhóm Zalo** (`https://zalo.me/g/...`).
4. **Cấu hình giới hạn & tốc độ quét:** Thiết lập số lượng thành viên tối đa mỗi lượt và độ trễ giữa các request theo trần an toàn SDK.
5. Nhấn **Bắt đầu quét** → theo dõi tiến trình realtime (đang chạy / hoàn thành / số thành viên thu được).
6. Sau khi hoàn tất:
   - Xem danh sách thành viên đã quét (UID, tên hiển thị, avatar, trạng thái bạn bè).
   - Chuyển thành **Danh sách khách hàng / Lead Pool** hoặc chạy **Gửi kết bạn / Nhắn tin chăm sóc** theo lịch hẹn an toàn.

---

## 5. Quản lý Zalo Official Account (OA) (`/settings/channels/zalo/oa`) & Zalo Bot (`/settings/channels/zalo/bot`)

Dành cho doanh nghiệp kết nối **Zalo OA chính thức** (gửi ZNS, tin nhắn OA) và **Zalo Bot**.

![Quản lý Zalo Official Account (OA)](./assets/01-zalo-scan-and-channels/06-settings-zalo-oa.png)
![Kênh Zalo OA](./assets/01-zalo-scan-and-channels/06b-channels-zalo-oa.png)

### Các bước kết nối Zalo OA:
1. Vào **Cài đặt → Zalo OA** (`/settings/channels/zalo/oa`).
2. Nhấn **Kết nối Zalo OA** → đăng nhập tài khoản quản trị OA trên cổng Zalo và cấp quyền OAuth cho CRM.
3. Kiểm tra trạng thái token (`Active`) và cấu hình AI Agent tự động trả lời cho OA nếu cần.

![Quản lý Zalo Bot](./assets/01-zalo-scan-and-channels/07-settings-zalo-bot.png)
![Kênh Zalo Bot](./assets/01-zalo-scan-and-channels/07b-channels-zalo-bot.png)

### Các bước cấu hình Zalo Bot:
1. Vào **Cài đặt → Zalo Bot** (`/settings/channels/zalo/bot`).
2. Nhập **Bot Token** / thông tin bot từ Zalo Bot Creator và lưu cấu hình để kích hoạt webhook nhận & phản hồi tin nhắn tự động.

---

## 6. Quản lý Thẻ Zalo 2 Chiều (`/settings/zalo-labels`)

Tính năng **Thẻ Zalo 2 Chiều** giúp đồng bộ nhãn phân loại khách hàng giữa ứng dụng Zalo và CRM trên nhiều tài khoản cùng lúc.

![Quản lý Thẻ Zalo 2 Chiều](./assets/01-zalo-scan-and-channels/08-zalo-labels.png)

### Các bước thực hiện:
1. Vào **Cài đặt → Thẻ Zalo** (`/settings/zalo-labels`).
2. Chọn tài khoản Zalo cần đồng bộ nhãn → nhấn **Đồng bộ nhãn từ Zalo**.
3. Tạo mới, đổi màu hoặc gộp nhãn; khi gắn/gỡ nhãn trong khung chat CRM, nhãn trên app Zalo của nhân viên cũng được cập nhật đồng bộ 2 chiều.

---

## 7. Cài đặt Trần An Toàn SDK Zalo (`/settings/sdk-limits`)

Màn hình **Trần An Toàn SDK Zalo (Safety Limits)** giúp kiểm soát tần suất gửi tin nhắn, kết bạn và quét nhóm nhằm bảo vệ nick Zalo khỏi bị khóa hoặc hạn chế tính năng.

![Cài đặt Trần An Toàn SDK Zalo](./assets/01-zalo-scan-and-channels/09-sdk-limits.png)

### Các thông số nên thiết lập trước khi chạy quét/gửi hàng loạt:
1. Vào **Cài đặt → Giới hạn SDK** (`/settings/sdk-limits`).
2. Thiết lập **Số lượng tin nhắn tối đa / giờ / ngày** cho mỗi nick.
3. Thiết lập **Số lượt kết bạn / quét thành viên tối đa / ngày** và **Khoảng nghỉ tối thiểu (giây)** giữa các thao tác.
4. Nhấn **Lưu cấu hình** — toàn bộ tác vụ Quét nhóm, Chiến dịch Broadcast và Tự động nhắn tin sẽ tự động tuân thủ giới hạn này.
