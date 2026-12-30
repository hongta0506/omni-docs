# ADR-003: Kiến trúc PHP Storefront (`pinnamphuong.com`) + KiotViet SSOT + SePay tại PHP + Omni Webchat Plugin

- **Status:** Accepted
- **Date:** 2026-12-26 (Updated: 2026-12-30)
- **Context:** Pin Nam Phương (`tenant_id = 01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee`) thống nhất bỏ bản Next.js `omni-storefront` cho `.com` và chạy duy nhất source PHP/Laravel 12 (`Rum2001/PinNamPhuong`) trên domain chính **`https://pinnamphuong.com`**.

## Quyết định đã chốt

### 1. Domain & SEO / GEO
- **Domain chính duy nhất:** `https://pinnamphuong.com`.
- **301 Redirect:** Toàn bộ traffic từ `pinnamphuong.com.vn` (và `www.`) redirect **301** giữ nguyên path + query string về `https://pinnamphuong.com` ở tầng Nginx/Cloudflare.
- Toàn bộ `APP_URL`, `<link rel="canonical">`, `og:url`, `/sitemap.xml`, `/robots.txt`, `/feeds/google-shopping.xml`, `/llms.txt` và `/llms-full.txt` trỏ về `https://pinnamphuong.com`.
- Các URL cũ của bản Next.js `.com` (nếu khác slug PHP) được ánh xạ qua bảng `url_redirects` (301) trong PHP.
- **GEO (AI Search / LLM Citation):** Cung cấp dynamic `/llms.txt` và `/llms-full.txt`, mở quyền crawl trong `/robots.txt` cho AI bots (`GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`), bổ sung JSON-LD `FAQPage` và `CollectionPage`.

### 2. Ranh giới SSOT giữa PHP – `omni-core` – KiotViet

```mermaid
flowchart LR
    U["Khách hàng (pinnamphuong.com)"] --> PHP["PHP / Laravel 12 Storefront\n(SEO/GEO + Giỏ hàng + Voucher + SePay + Loyalty)"]
    U <--> WC["Omni Webchat Widget\n(<script> nhúng vào PHP)"]
    WC <-->|"X-Webchat-Site (siteKey)"| CORE["omni-core (CRM AI)"]
    WC -->|"onAddToCart(sku, qty)"| PHP
    PHP -->|"HTTPS REST + HMAC\n(đẩy đơn ngay + paid + RAG catalog)"| CORE
    CORE -->|"Webhook cập nhật stock/price\n& trạng thái đơn"| PHP
    KV["KiotViet (SSOT Giá & Tồn kho)"] <-->|"erpsync / webhook"| CORE
    CORE -->|"kb.catalog.sync"| RAG["Hybrid RAG (kb_chunks)\nTư vấn thiết bị → mã pin"]
    RAG --> WC
```

| Dữ liệu | Nguồn sự thật (SSOT) | Luồng đồng bộ |
|---|---|---|
| **Catalog SEO & Chuyên môn** (tên, slug, ảnh, `battery_code`, `equivalent_codes`, thông số kỹ thuật, `devices ↔ products`, bài viết, chính sách) | **PHP** | PHP → `omni-core` (Catalog + RAG `kb_chunks`) |
| **Tồn kho (`stock_quantity`) & Giá niêm yết (`base_price`)** | **KiotViet** (qua `omni-core`) | KiotViet → `omni-core` (`erpsync`) → webhook cập nhật `stock_quantity` + `base_price` xuống PHP theo `sku` |
| **Discount web (Voucher / Combo)** | **PHP** (tạm chốt 2 lớp) | PHP giữ logic voucher/combo, khi đẩy đơn gửi tường minh `unit_price`, `discount_amount`, `voucher_code`, `final_total` |
| **Khóa định danh chung** | **`sku` (khớp 1-1 Mã hàng KiotViet)** | Bắt buộc chuẩn hóa trên `products` & `product_variants` |

### 3. Thanh toán SePay & Luồng đơn hàng (Giai đoạn hiện tại)
- **SePay chạy chính tại PHP** (đã có sẵn VietQR động + webhook `POST /api/v1/payments/sepay/webhook` với API key, IP allowlist, `Cache::lock` + `lockForUpdate` idempotent, polling trạng thái trên `/dat-hang/trang-thai-thanh-toan/{code}`).
- **Các phương thức thanh toán trên PHP:** `cod` (COD) và `bank_transfer` (VietQR/SePay).
- **Đẩy đơn sang `omni-core` (lưu chính ở PHP):**
  1. Toàn bộ quá trình tạo đơn, giữ giỏ, áp voucher/combo, sinh mã đơn `DH...`, tạo QR SePay, đối soát webhook thanh toán, tra cứu đơn và cộng điểm Loyalty đều xử lý trọn vẹn tại **PHP**.
  2. **Thời điểm sync về `omni-core`:**
     - Đơn **`bank_transfer` (SePay):** dispatch Laravel Queue Job sync về `omni-core` **ngay khi SePay xác nhận `paid`** (tránh đơn ảo/chưa thanh toán làm rác CRM, P&L và reserve nhầm kho KiotViet).
     - Đơn **`cod`:** dispatch Laravel Queue Job sync về `omni-core` **ngay lúc khách đặt đơn** để CRM/KiotViet xử lý giao hàng và trừ kho.
  3. Payload sync idempotent theo `order_code`, kèm `tenant_id`, `project_id`, `unit_price`, `discount_amount`, `voucher_code`, `final_total`, và `omni_visitor_id` / `omni_conversation_id` (nếu khách đi từ webchat).
  4. `omni-core` ghi nhận đơn CRM, đồng bộ/trừ kho KiotViet và tính P&L.
  5. Khi Sale thay đổi trạng thái đơn trên CRM (`omni-core`), bắn webhook ngược về PHP để cập nhật `/tra-cuu-don-hang` và cộng điểm Loyalty khi `completed`.

> **Lưu ý kiến trúc giai đoạn sau:** Nếu mở rộng chốt đơn trực tiếp từ nhiều kênh (Webchat / Facebook / Zalo) chung 1 tài khoản SePay, có thể cân nhắc chuyển webhook SePay về `omni-core` làm cổng thanh toán trung tâm duy nhất (hoặc tách sub-account/prefix nội dung chuyển khoản riêng cho web PHP).

### 4. Giao tiếp PHP ↔ `omni-core`
- Dùng **HTTPS REST/JSON** kèm chữ ký **HMAC-SHA256** (`X-Omni-Signature`) / API key theo `(tenant_id, project_id)` để không phụ thuộc PECL `grpc.so` trên PHP-FPM.
- `omni-core-clean` đã có sẵn khung `internal/deal/application/erpsync/` (`connection_service.go`, `stock_ledger_service.go`, `sync_worker.go`, `webhook_handler.go`) và gRPC interfaces (`internal/deal/interfaces/grpc`, `internal/aiagent/interfaces/grpc`).

### 5. Omni Webchat Plugin trên PHP
- Đóng gói webchat thành 1 `<script>` embed độc lập (isolated CSS / Shadow DOM hoặc iframe) xác thực bằng `siteKey` / domain.
- Nhúng vào layout chung `resources/views/layouts/public.blade.php` kèm callback `onAddToCart(sku, qty)` chạy trên origin `pinnamphuong.com` (dùng sẵn session cookie + `X-CSRF-TOKEN` của Laravel) để thêm vào giỏ PHP mà không vướng CORS/CSRF.
- Lưu `omni_visitor_id` & `omni_conversation_id` vào Laravel session để gửi kèm khi khách chốt đơn ở `/dat-hang` (đảm bảo attribution chat → đơn → P&L).
- Gửi context trang đang xem (`url`, `product_slug`, `battery_code`, `sku`) vào widget để RAG tư vấn đúng sản phẩm/thiết bị.

### 6. Hạ tầng Docker Local (PHP)
- Repo `PinNamPhuong` đã có `Dockerfile` (Node 22 Vite build + PHP 8.3-FPM), `docker-compose.yml` (`pnp-app`, `pnp-nginx:8088`, `pnp-mysql:8.4` port `3308`, `pnp-queue`).
- Production PHP dùng **MySQL**, test Pest dùng **SQLite `:memory:`**.
