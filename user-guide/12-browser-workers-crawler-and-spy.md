# Hướng Dẫn Sử Dụng — Cụm 12: Trình Duyệt Worker, Crawler Đa Kênh & Kho Spy Đối Thủ

> **Phạm vi màn hình:** Trình duyệt Worker & Hồ sơ Sticky (`/channels/browser-workers`), Crawler Sharding & Đăng bài tự động (`/channels/browser-workers/crawler`), Kênh Instagram (`/channels/instagram`), Kênh TikTok (`/channels/tiktok`), Kho Spy Đối Thủ (`/social/spy`) và Hạ tầng Worker & Đối soát Container (`/settings/worker-infra`).
> **Cổng tài liệu chính thức:** [`/tutorial`](/tutorial) (tài liệu tích hợp trên cả `crmlocal` và `workplace`)

---

## 1. Trình duyệt Worker & Hồ sơ Sticky (`/channels/browser-workers`)

Màn hình **Trình duyệt Worker & Hồ sơ Sticky** (dành cho Quản trị viên) quản lý các node trình duyệt **Camoufox**, tài nguyên RAM/CPU và hồ sơ trình duyệt gắn **Proxy tĩnh 1:1** cho Instagram, TikTok, Facebook.

![Trình duyệt Worker & Hồ sơ Sticky](../contexts/06-marketing/assets/camoufox-ui/02-channel-browser-workers-admin.jpg)

### Các bước quản lý:
1. Vào **Kênh → Trình duyệt Worker** (`/channels/browser-workers`).
2. **Theo dõi Dung lượng Node & Pool Worker:**
   - Kiểm tra trạng thái từng node (*Trực tuyến, Suy giảm, Ngoại tuyến*), số CPU core, RAM trống khả dụng (luôn dành tối thiểu 2 GB RAM dự phòng hệ thống; mỗi slot crawl cần ~1.25 GB RAM).
   - Xem số container đang chạy theo 3 nhóm: *Thu thập (Crawl)*, *Đăng nhập (Login)*, *Đăng bài (Post)*.
3. **Quản lý Hồ sơ Sticky & Proxy Tĩnh 1:1:**
   - Lọc hồ sơ theo nền tảng (*Instagram, TikTok, Facebook*), theo dõi dung lượng profile (cảnh báo khi vượt ngưỡng cấu hình) và khởi chạy phiên đăng nhập từ xa qua **noVNC** khi cần xác thực lại.

---

## 2. Crawler Sharding & Đăng bài Tự động (`/channels/browser-workers/crawler`)

Màn hình **Crawler Sharding & Đăng bài Tự động** theo dõi các job thu thập dữ liệu (sharding theo nhiều worker) và các job đăng bài tự động lên mạng xã hội kèm bằng chứng thực thi (screenshot/proof).

![Crawler Sharding & Đăng bài Tự động](../contexts/06-marketing/assets/camoufox-ui/03-marketing-crawler-sharding-proof.jpg)

### Các bước theo dõi:
1. Vào `/channels/browser-workers/crawler` (hoặc chuyển tab **Crawler Sharding & Đăng bài tự động** từ màn hình Browser Workers).
2. Kiểm tra trạng thái phân mảnh job (*Đang chạy, Hoàn tất, Lỗi*), worker đang giữ shard và log thực thi.
3. Xem ảnh/video bằng chứng (Proof) sau mỗi lượt đăng bài tự động hoặc kích hoạt chạy lại job bị lỗi.

---

## 3. Kết nối Instagram (`/channels/instagram`) & TikTok (`/channels/tiktok`) qua noVNC

Cho phép đăng nhập tài khoản Instagram / TikTok trực tiếp trên trình duyệt cách ly (Camoufox + noVNC) để lưu phiên (Sticky Profile) phục vụ theo dõi đối thủ và đăng bài.

![Kết nối Instagram & TikTok qua noVNC](../contexts/06-marketing/assets/camoufox-ui/01-channel-instagram-tiktok-novnc.jpg)

### Các bước thực hiện:
1. Vào **Kênh → Instagram** (`/channels/instagram`) hoặc **Kênh → TikTok** (`/channels/tiktok`).
2. Nhấn tạo phiên kết nối mới, gắn Proxy tĩnh 1:1 cho tài khoản.
3. Thao tác đăng nhập trực tiếp trên khung **noVNC** nhúng sẵn (hỗ trợ nhập OTP/2FA/captcha thủ công an toàn) → lưu hồ sơ Sticky để tái sử dụng cho các lượt crawl và đăng bài sau.

---

## 4. Kho Spy Đối Thủ (`/social/spy`)

**Kho Spy Đối Thủ** giúp theo dõi kênh/fanpage/tài khoản đối thủ qua Camoufox, tự động phát hiện bài đăng đang **Viral**, phân tích AI (Hook mở đầu, Kêu gọi hành động CTA, trụ cột nội dung) và chuyển thẳng sang **AI Content Studio** (`/social/posts`) để viết lại thành bài bán hàng của shop.

![Kho Spy Đối Thủ](../contexts/06-marketing/assets/camoufox-ui/05-marketing-competitor-spy-feed.jpg)

### Các bước sử dụng:
1. Vào menu **Marketing / Mạng xã hội → Kho Spy Đối Thủ** (`/social/spy`).
2. **Tab Watchlist Đối thủ:** Thêm URL/tài khoản đối thủ cần theo dõi, chọn nền tảng và bật/tắt trạng thái (*Đang theo dõi / Tạm dừng*).
3. **Tab Bảng tin Viral:**
   - Lọc theo nền tảng, đối thủ, trụ cột nội dung hoặc bật bộ lọc **Chỉ bài Viral**.
   - Xem điểm Viral (`Viral Xđ`), biến động tương tác 24h (`Biến động 24h`) và khung **Phân tích AI Giai đoạn 2** (*Hook mở đầu*, *Kêu gọi hành động*).
   - Nhấn nút tạo/viết lại nội dung để đưa bài Spy làm nguồn tham chiếu sang `/social/posts`.

---

## 5. Hạ tầng Worker & Đối soát Container (`/settings/worker-infra`)

Màn hình quản trị hạ tầng giúp đối soát container trình duyệt thực tế với bản ghi DB, dọn dẹp container treo/mồ côi và kiểm tra tình trạng cụm server worker.

![Hạ tầng Worker & Đối soát Container](../contexts/06-marketing/assets/camoufox-ui/04-settings-containers-reconciliation.jpg)

### Các bước thực hiện:
1. Vào **Cài đặt → Hạ tầng Worker** (`/settings/worker-infra`).
2. Chạy đối soát container để phát hiện container lệch trạng thái hoặc vượt ngưỡng RAM/dung lượng.
3. Thu hồi/khởi động lại container lỗi để giải phóng slot crawl cho hệ thống.
