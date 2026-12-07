# Hướng Dẫn Sử Dụng — Cụm 7: Marketing Tự Động, CSKH & Lịch Hẹn

> **Phạm vi màn hình:** Mục tiêu & Chiến dịch Kết bạn (`/marketing/triggers`), Hành trình Chăm sóc (`/marketing/sequences`), Khối nội dung (`/marketing/blocks`), Mẫu tin nhắn (`/marketing/templates`), Phiên CSKH (`/marketing/care-sessions`), Bám đuổi thủ công (`/marketing/manual-followup`), Gửi tin Hàng loạt (`/marketing/broadcasts`), Tệp khách hàng (`/marketing/lists`), Lịch hẹn (`/appointments`) và Công việc (`/tasks`).

---

## 1. Mục tiêu & Chiến dịch Kết bạn (`/marketing/triggers`)

Cấu hình các quy tắc tự động kích hoạt hành động khi khách hàng thực hiện sự kiện (như nhắn tin lần đầu, đặt hàng, quét nhóm xong...).

![Mục Tiêu & Chiến Dịch Kết Bạn](./assets/07-marketing-automation-and-appointments/01-triggers.png)
![Tạo Mục Tiêu Chiến Dịch Mới](./assets/07-marketing-automation-and-appointments/01b-triggers-new.png)

### Các bước thực hiện:
1. Vào **Marketing → Triggers** (`/marketing/triggers`).
2. Nhấn **Tạo Trigger**, chọn điều kiện kích hoạt, chọn hành động (gửi tin nhắn, gắn thẻ, chạy Sequence, gửi lời mời kết bạn) và bật trạng thái **Hoạt động**.

---

## 2. Hành trình Chăm sóc — Care Sequences (`/marketing/sequences`)

Thiết kế chuỗi tin nhắn chăm sóc tự động nhiều bước theo mốc thời gian (ví dụ: sau 1 giờ, sau 1 ngày, sau 7 ngày).

![Hành trình Chăm sóc](./assets/07-marketing-automation-and-appointments/02-sequences.png)

### Các bước thực hiện:
1. Vào **Marketing → Sequences** (`/marketing/sequences`).
2. Tạo hành trình mới, thêm từng bước gửi tin và khoảng thời gian chờ giữa các bước, sau đó gắn khách hàng hoặc Trigger vào hành trình.

---

## 3. Khối nội dung (`/marketing/blocks`) & Mẫu Tin Nhắn Gõ Tắt (`/marketing/templates`)

Xây dựng sẵn thư viện đoạn văn bản/ảnh tái sử dụng cho Broadcast và phím tắt gõ nhanh trong khung chat `/chat`.

![Khối nội dung](./assets/07-marketing-automation-and-appointments/03-blocks.png)
![Tạo Khối Nội Dung Mới](./assets/07-marketing-automation-and-appointments/03b-blocks-new.png)
![Mẫu Tin Nhắn Gõ Tắt](./assets/07-marketing-automation-and-appointments/04-templates.png)

---

## 4. Phiên Chăm Sóc (`/marketing/care-sessions`) & Bám Đuổi Thủ Công (`/marketing/manual-followup`)

Theo dõi tiến độ các phiên chăm sóc đang chạy và danh sách khách cần nhân viên chủ động nhắn lại thủ công.

![Phiên Chăm Sóc Khách Hàng](./assets/07-marketing-automation-and-appointments/05-care-sessions.png)
![Bám Đuổi Thủ Công](./assets/07-marketing-automation-and-appointments/06-manual-followup.png)

---

## 5. Gửi tin Hàng loạt (`/marketing/broadcasts`) & Tệp khách hàng (`/marketing/lists`)

Tạo tệp khách hàng (import CSV hoặc lọc từ kết quả quét Zalo/CRM) và lên lịch gửi tin nhắn hàng loạt theo trần an toàn.

![Tệp khách hàng](./assets/07-marketing-automation-and-appointments/08-lists.png)
![Gửi tin Hàng loạt](./assets/07-marketing-automation-and-appointments/07-broadcasts.png)
![Soạn Chiến Dịch Gửi Tin Hàng Loạt](./assets/07-marketing-automation-and-appointments/07b-broadcasts-new.png)

### Bể Phân phối Lead Marketing (`/marketing/lead-pool`)
![Bể Phân phối Lead Marketing](./assets/07-marketing-automation-and-appointments/11-marketing-lead-pool.png)

### Các bước chạy Broadcast:
1. Vào **Tệp khách hàng** (`/marketing/lists`) → nhấn **Import CSV** hoặc tạo tệp từ danh sách khách có sẵn.
2. Vào **Gửi tin Hàng loạt** (`/marketing/broadcasts`) → chọn **Tạo chiến dịch**, chọn kênh gửi, tệp người nhận, nội dung từ Khối nội dung/Mẫu và cấu hình độ trễ an toàn trước khi bấm chạy.

---

## 6. Lịch hẹn & Nhắc hẹn (`/appointments`) và Công việc (`/tasks`)

Quản lý lịch hẹn gặp/tư vấn với khách hàng (tự động gửi nhắc lịch trước giờ hẹn) và danh sách đầu việc của từng nhân viên.

![Lịch hẹn và Nhắc hẹn](./assets/07-marketing-automation-and-appointments/09-appointments.png)
![Quản lý Công việc & Nhiệm vụ](./assets/07-marketing-automation-and-appointments/10-tasks.png)

### Cài đặt & Xác nhận Lịch hẹn (`/settings/appointments`, `/appointments/action`):
1. Vào **Cài đặt → Lịch hẹn** (`/settings/appointments`) để cấu hình khung giờ làm việc, thời gian nhắc hẹn tự động trước giờ gặp và mẫu tin nhắn nhắc lịch.
2. Đường dẫn `/appointments/action` (hoặc `/appointment-action`) dùng để khách hàng hoặc nhân viên xác nhận, dời lịch hoặc hủy lịch hẹn nhanh qua liên kết gửi kèm.
