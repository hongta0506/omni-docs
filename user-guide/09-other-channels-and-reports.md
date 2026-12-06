# Hướng Dẫn Sử Dụng — Cụm 9: Đa Kênh Khác (Telegram, WhatsApp, Facebook, Webchat) & Báo Cáo

> **Phạm vi màn hình:** Quản lý tài khoản Telegram (`/channels/telegram`), WhatsApp (`/channels/whatsapp`), Facebook Cá nhân (`/channels/facebook`), Cấu hình Webchat Website (`/settings/channels/webchat`), Hàng đợi tin gửi lỗi DLQ (`/channels/dlq`), Đường ra Egress (`/settings/egress`), Hệ thống Báo cáo (`/reports/overview`, `/reports/nick-fleet`, `/reports/engagement`, `/reports/audit`) và Phân tích BI (`/analytics`).

---

## 1. Kết nối Telegram (`/channels/telegram`), WhatsApp (`/channels/whatsapp`) & Facebook (`/channels/facebook`)

Ngoài Zalo, CRM hỗ trợ kết nối tập trung các kênh nhắn tin quốc tế và mạng xã hội phổ biến.

![Quản lý tài khoản Telegram](./assets/09-other-channels-and-reports/01-channels-telegram.png)
![Tài khoản Telegram Bot API](./assets/09-other-channels-and-reports/01b-telegram-bot.png)
![Proxy Telegram](./assets/09-other-channels-and-reports/01c-telegram-proxies.png)
![Quản lý tài khoản WhatsApp](./assets/09-other-channels-and-reports/02-channels-whatsapp.png)
![WhatsApp Cloud API](./assets/09-other-channels-and-reports/02b-whatsapp-cloud-api.png)
![Quản lý tài khoản Facebook Cá nhân](./assets/09-other-channels-and-reports/03-channels-facebook.png)
![Facebook Pages](./assets/09-other-channels-and-reports/03b-facebook-pages.png)

### Các bước kết nối nhanh:
1. Vào **Kênh liên lạc** → chọn **Telegram** (`/channels/telegram`), **WhatsApp** (`/channels/whatsapp`) hoặc **Facebook** (`/channels/facebook`).
2. Nhấn **Thêm tài khoản / Kết nối mới**:
   - **Telegram:** Kết nối tài khoản cá nhân (SĐT + OTP) hoặc Bot Token (`/settings/channels/telegram`).
   - **WhatsApp:** Quét mã QR WhatsApp Web hoặc nhập Cloud API Token (`/settings/channels/whatsapp/cloud-api`).
   - **Facebook:** Kết nối Fanpage qua OAuth hoặc tài khoản cá nhân.

---

## 2. Cấu hình Webchat Website Storefront (`/settings/channels/webchat`)

Cho phép cấu hình khung chat trực tuyến nhúng trên Website Storefront (tiêu đề, lời chào, màu chủ đạo, danh sách domain được phép kết nối).

![Cấu hình Webchat](./assets/09-other-channels-and-reports/04-settings-webchat.png)

### Các bước cấu hình:
1. Vào **Cài đặt → Kênh → Webchat** (`/settings/channels/webchat`).
2. Bật công tắc **Kích hoạt Webchat**, điền **Tiêu đề**, **Lời chào mở đầu** và **Màu nhấn (Accent Color)**.
3. Thêm **Origin / Domain Website** được phép (ví dụ `https://yourstorefront.com`) vào danh sách allowlist → nhấn **Lưu**.

---

## 3. Hàng đợi Tin gửi lỗi — DLQ (`/channels/dlq`) & Đường ra Egress (`/settings/egress`)

Màn hình **DLQ** lưu lại các tin nhắn gửi đi bị lỗi tạm thời (mất kết nối kênh, quá giới hạn tốc độ) để nhân viên kiểm tra nguyên nhân và gửi lại hàng loạt.

![Hàng đợi tin gửi lỗi DLQ](./assets/09-other-channels-and-reports/05-channels-dlq.png)

### Các bước xử lý DLQ:
1. Vào `/channels/dlq`, lọc theo kênh hoặc mã lỗi.
2. Nhấn **Gửi lại** từng tin hoặc **Gửi lại theo lô** sau khi đã khắc phục kết nối nick.
3. Với quản trị viên hệ thống có quyền `master_org`, có thể cấu hình Proxy/IP đường ra tại `/settings/egress`.

---

## 4. Hệ thống Báo cáo Quản trị (`/reports/*`) & Phân tích BI (`/analytics`)

Theo dõi hiệu suất toàn doanh nghiệp qua các bộ báo cáo chuyên sâu.

![Báo cáo Tổng quan Quản trị](./assets/09-other-channels-and-reports/07-reports-overview.png)
![Báo cáo Dàn Tài khoản & Nick](./assets/09-other-channels-and-reports/08-reports-nick-fleet.png)
![Báo cáo Tương tác & CSKH](./assets/09-other-channels-and-reports/10-reports-engagement.png)
![Báo cáo Kiểm toán & Sức khỏe Hệ thống](./assets/09-other-channels-and-reports/11-reports-audit.png)
![Phân tích Dữ liệu BI](./assets/09-other-channels-and-reports/12-analytics.png)

### Các loại báo cáo chính:
- **Tổng quan Quản trị (`/reports/overview`):** Tin nhắn, đơn hàng, doanh thu và SLA theo ngày/tuần/tháng.
- **Dàn Tài khoản & Nick (`/reports/nick-fleet`):** Tình trạng online/offline, sản lượng gửi tin của từng nick Zalo/Telegram/WhatsApp.
- **Tương tác & CSKH (`/reports/engagement`):** Tốc độ phản hồi, lượng hội thoại xử lý theo nhân viên và AI.
- **Kiểm toán & Sức khỏe Hệ thống (`/reports/audit`) & BI (`/analytics`):** Thống kê truy cập, độ ổn định dịch vụ và biểu đồ chuyên sâu.
