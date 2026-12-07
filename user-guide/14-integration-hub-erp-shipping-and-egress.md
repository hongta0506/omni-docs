# Hướng Dẫn Sử Dụng — Cụm 14: Integration Hub, Custom Connector, ERP, Vận Chuyển & Egress Proxy

> **Phạm vi màn hình:** Trung tâm Tích hợp (`/integrations` & `/settings/integrations`), Custom Connector & Mapper Sandbox (`/settings/integrations/custom`), Tích hợp ERP (`/settings/integrations/erp`), Hãng Vận chuyển & Quy tắc Ship (`/settings/shipping`) và Egress Proxy / Đường ra (`/egress`, `/settings/egress`, `/duong-ra`).
> **Cổng tài liệu chính thức:** [`/tutorial`](/tutorial) (tài liệu tích hợp trên cả `crmlocal` và `workplace`)

---

## 1. Trung tâm Tích hợp — Integration Hub (`/integrations` & `/settings/integrations`)

**Integration Hub** tập trung toàn bộ kết nối bên ngoài của doanh nghiệp: kênh mạng xã hội, thanh toán/VietQR, hãng vận chuyển, phần mềm ERP và các API tùy chỉnh (**Native**, **Custom REST**, **Custom Carrier**).

![Catalog Trung tâm Tích hợp](../architecture/assets/integration-hub-catalog.jpg)

### Các bước sử dụng:
1. Vào **Tích hợp** (`/integrations`) hoặc **Cài đặt → Tích hợp** (`/settings/integrations`).
2. Tìm và lọc các tích hợp theo nhóm (*Thanh toán, Vận chuyển, ERP, Custom REST*).
3. Nhấn **Cấu hình** để nhập thông tin xác thực hoặc chuyển tới cấu hình chi tiết từng nhóm.

---

## 2. Custom Connector & Mapper Sandbox (`/settings/integrations/custom`)

Cho phép đội ngũ kỹ thuật tự kết nối với bất kỳ hệ thống REST API hoặc hãng vận chuyển nội bộ nào mà không cần viết lại code hệ thống.

![Custom Connector & Mapper Sandbox](../architecture/assets/integration-hub-mapper-sandbox.jpg)

### Các bước thiết lập:
1. Vào **Cài đặt → Tích hợp → Custom Connector** (`/settings/integrations/custom`).
2. **Cấu hình Xác thực & Token:** Chọn phương thức xác thực (*API Key*, *Basic Auth*, hoặc *OAuth2 Client Credentials* kèm Token Endpoint HTTPS).
3. **Khai báo Endpoint & Map Field:** Định nghĩa URL endpoint và ánh xạ (map) các trường dữ liệu giữa CRM và hệ thống đích.
4. **Chạy thử trên Sandbox & Xem Log:** Kiểm tra payload gửi đi/nhận về trực tiếp trên giao diện (**Log**) trước khi bật chính thức.

---

## 3. Tích hợp ERP (`/settings/integrations/erp`)

Kết nối CRM với phần mềm ERP/Kế toán để đồng bộ đơn hàng, tồn kho và đối soát công nợ.

### Các bước cấu hình:
1. Vào **Cài đặt → Tích hợp → ERP** (`/settings/integrations/erp`).
2. Nhập thông tin kết nối hệ thống ERP, chọn chiều đồng bộ (đơn hàng, khách hàng, tồn kho) và kiểm tra trạng thái đồng bộ trên `/backoffice/operations`.

---

## 4. Hãng Vận chuyển & Quy tắc Tính Phí Ship (`/settings/shipping`)

Màn hình **Vận chuyển** quản lý kết nối API các hãng ship phổ biến (*GHN, GHTK, Viettel Post, J&T, SPX, Ahamove, Tự giao*) và thiết lập công thức tính phí vận chuyển cho đơn hàng.

### Các bước cấu hình:
1. Vào **Cài đặt → Vận chuyển** (`/settings/shipping`).
2. **Thêm hãng vận chuyển:** Nhấn **Thêm hãng vận chuyển**, nhập mã hãng, tên hiển thị, JSON thông tin kết nối API, chọn kích hoạt hoặc đặt làm **Mặc định**; sao chép **Webhook URL** dán vào portal hãng vận chuyển.
3. **Thiết lập Quy tắc tính phí ship:** Hỗ trợ 5 chế độ:
   - *Theo phí thực tế hãng VC*
   - *Phí hãng + phụ thu*
   - *Đồng giá theo vùng*
   - *Freeship theo giá trị đơn* (khi đạt ngưỡng freeship)
   - *Trần phí (shop bù phần vượt)*

---

## 5. Egress Proxy & Đường ra (`/egress`, `/settings/egress`, `/duong-ra`)

Quản lý pool **Proxy tĩnh / IP dân cư (Egress)** dùng cho các tài khoản Zalo, Facebook, Telegram và Camoufox Browser Workers nhằm hạn chế checkpoint và tách biệt IP giữa các nick.

### Các bước quản lý:
1. Vào **Đường ra / Egress** (`/egress`, `/duong-ra` hoặc `/settings/egress`).
2. Thêm/kiểm tra danh sách proxy (HTTP/SOCKS5), test độ trễ & IP đầu ra.
3. Gắn proxy theo tỷ lệ 1:1 hoặc nhóm tài khoản tại màn hình cấu hình kênh tương ứng.
