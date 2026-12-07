# Hướng Dẫn Sử Dụng — Cụm 10: Cài Đặt Tổ Chức, Nhân Sự, Phân Quyền & Hệ Thống

> **Phạm vi màn hình:** Trung tâm Cài đặt (`/settings`), Hồ sơ cá nhân (`/settings/profile`), Cấu hình Tổ chức (`/settings/organization`), Nhân sự (`/settings/users`), Phân quyền RBAC (`/settings/permission-groups`, `/settings/rbac`), Phòng ban (`/settings/departments`), Hạn mức & Quota (`/settings/quotas`, `/settings/quota`), Thanh toán (`/settings/payments`), Thẻ & Chấm điểm & Chia Lead (`/settings/tags`, `/settings/scoring`, `/settings/crm/lead-pool`, `/settings/crm/statuses`), Nhật ký & Thông báo & API (`/settings/audit-logs`, `/settings/system-notifications`, `/settings/api`).

---

## 1. Trung tâm Cài đặt (`/settings`), Hồ sơ cá nhân (`/settings/profile`) & Tổ chức (`/settings/organization`)

![Trung tâm Cài đặt](./assets/10-organization-and-system-settings/01-settings-hub.png)
![Hồ sơ cá nhân](./assets/10-organization-and-system-settings/02-profile.png)
![Cấu hình Tổ chức](./assets/10-organization-and-system-settings/03-organization.png)

### Các bước thực hiện:
1. Vào **Cài đặt** (`/settings`) để tìm kiếm nhanh mọi mục cấu hình.
2. Tại **Hồ sơ cá nhân** (`/settings/profile`), cập nhật tên hiển thị, ảnh đại diện, đổi mật khẩu và giao diện sáng/tối.
3. Tại **Cấu hình Tổ chức** (`/settings/organization`), cập nhật tên công ty, logo thương hiệu (branding) và múi giờ mặc định.

---

## 2. Quản lý Nhân sự (`/settings/users`), Phòng ban (`/settings/departments`) & Phân quyền RBAC (`/settings/rbac`)

![Quản lý Nhân sự & Đội ngũ](./assets/10-organization-and-system-settings/04-users.png)
![Sơ đồ tổ chức & Phòng ban](./assets/10-organization-and-system-settings/07-departments.png)
![Nhóm quyền & Phân quyền theo vai trò](./assets/10-organization-and-system-settings/05-permission-groups.png)
![Phân quyền & Nhóm quyền RBAC](./assets/10-organization-and-system-settings/06-rbac.png)

### Các bước thiết lập đội ngũ:
1. Vào **Cài đặt → Nhân sự** (`/settings/users`) → nhấn **Mời / Thêm nhân viên** → nhập email, họ tên và vai trò.
2. Tạo cơ cấu phòng ban tại **Phòng ban** (`/settings/departments`) để phân nhóm sale/CSKH.
3. Tùy chỉnh chi tiết quyền xem/thêm/sửa/xóa theo từng phân hệ tại **Nhóm quyền** (`/settings/permission-groups` và `/settings/rbac`).

---

## 3. Hạn mức Tài nguyên (`/settings/quotas`, `/settings/quota`) & Thanh toán (`/settings/payments`)

![Quản lý Hạn mức & Quota AI](./assets/10-organization-and-system-settings/08-quotas.png)
![Hạn mức & Mức sử dụng](./assets/10-organization-and-system-settings/09-quota-usage.png)
![Phương thức thanh toán](./assets/10-organization-and-system-settings/10-payments.png)

### Nội dung quản lý:
- Kiểm tra hạn mức tin nhắn, số lượng nick kết nối, token/credit AI đang dùng và cấu hình thông tin tài khoản thanh toán/chuyển khoản cho đơn hàng.

---

## 4. Thẻ Khách hàng (`/settings/tags`), Chấm điểm Lead (`/settings/scoring`), Bể Chia Lead (`/settings/crm/lead-pool`) & Trạng thái CRM (`/settings/crm/statuses`)

![Quản lý Thẻ Khách hàng](./assets/10-organization-and-system-settings/11-tags.png)
![Cài đặt Chấm điểm Lead](./assets/10-organization-and-system-settings/12-scoring.png)
![Bể Phân phối Lead Tự động](./assets/10-organization-and-system-settings/13-lead-pool.png)
![Trạng thái Chăm sóc Khách hàng](./assets/10-organization-and-system-settings/14-crm-statuses.png)

### Các bước cấu hình vận hành CRM:
1. **Thẻ Khách hàng (`/settings/tags`):** Tạo bộ nhãn màu phân loại khách (Khách mới, VIP, Quan tâm giá...).
2. **Chấm điểm Lead (`/settings/scoring`):** Gán điểm cộng/trừ theo hành vi tương tác để ưu tiên khách nóng.
3. **Bể Phân phối Lead (`/settings/crm/lead-pool`):** Thiết lập chia đều (Round-Robin) hoặc chia theo phòng ban khi có khách mới.
4. **Trạng thái CRM (`/settings/crm/statuses`):** Định nghĩa các bước trạng thái chăm sóc chuẩn của doanh nghiệp.

---

## 5. Nhật ký Quản trị (`/settings/audit-logs`), Thông báo Hệ thống (`/settings/system-notifications`) & API Keys (`/settings/api`)

![Nhật ký Quản trị](./assets/10-organization-and-system-settings/15-audit-logs.png)
![Thông báo Hệ thống](./assets/10-organization-and-system-settings/16-system-notifications.png)
![Khóa API & Webhook](./assets/10-organization-and-system-settings/17-api-keys.png)
![API Tokens & Developer Gateway](./assets/10-organization-and-system-settings/21-dev-public-token.png)
![Sao lưu & Phục hồi dữ liệu](./assets/10-organization-and-system-settings/19-dev-backup.png)
![Cờ tính năng thử nghiệm (Feature Flags)](./assets/10-organization-and-system-settings/20-dev-feature-flags.png)

### Các bước sử dụng:
- **Nhật ký Quản trị:** Tra cứu lịch sử đăng nhập, thay đổi quyền và thao tác nhạy cảm phục vụ kiểm toán.
- **Thông báo Hệ thống:** Cấu hình nhận cảnh báo rớt nick, cảnh báo SLA và thông báo nội bộ.
- **Khóa API & Webhook:** Tạo API Key và cấu hình Webhook URL để tích hợp CRM với hệ thống ERP/kế toán bên ngoài.
- **Công cụ Developer (`/settings/dev/backup`, `/settings/dev/feature-flags`, `/settings/dev/public-token`):**
  - `/settings/dev/backup`: Tạo bản sao lưu dữ liệu cấu hình/hệ thống và khôi phục khi cần.
  - `/settings/dev/feature-flags`: Bật/tắt các tính năng thử nghiệm (Feature Flags) theo tenant.
  - `/settings/dev/public-token`: Quản lý Public Token phục vụ nhúng widget/Storefront hoặc gọi API công khai.

---

## 6. Cài đặt Cá nhân, Thanh toán Gói cước & Giới hạn Tốc độ Kênh

1. **Cài đặt Cá nhân (`/settings/personal/*`):**
   - `/settings/personal/profile`: Cập nhật họ tên, avatar cá nhân.
   - `/settings/personal/password`: Đổi mật khẩu đăng nhập.
   - `/settings/personal/notifications`: Tùy chọn bật/tắt âm thanh và thông báo tin nhắn mới.
   - `/settings/personal/sessions`: Xem danh sách thiết bị đang đăng nhập và thu hồi phiên từ xa.
   - `/settings/personal/theme`: Chọn giao diện Sáng / Tối / Theo hệ thống.
2. **Thanh toán & Gói cước Tổ chức (`/settings/org/billing`):** Xem gói dịch vụ hiện tại, lịch sử hóa đơn và nâng cấp hạn mức.
3. **Giới hạn Tốc độ Kênh (`/settings/channels/rate-limit`):** Cấu hình giãn cách gửi tin (rate limit) theo từng kênh để bảo vệ tài khoản khỏi khóa spam.
4. **Thông báo & Vai trò (`/settings/notifications`, `/settings/roles`):** Tùy chỉnh kênh nhận thông báo hệ thống và danh sách vai trò chuẩn.
