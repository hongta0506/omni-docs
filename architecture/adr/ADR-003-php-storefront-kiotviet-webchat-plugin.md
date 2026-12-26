# ADR-003: Phương án PHP Storefront + KiotViet SSOT + Omni Webchat Plugin

- **Status:** Proposed (tạm ghi nhận để quay lại sau khi hoàn tất RAG tư vấn thiết bị → mã pin)
- **Date:** 2026-12-26
- **Context:** Pin Nam Phương (`01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee`) đang có 2 domain `pinnamphuong.com.vn` (PHP/Laravel) và `pinnamphuong.com` (`omni-storefront` Next.js).

## Quyết định đang cân nhắc
Nếu chọn phương án **không host `omni-storefront`** mà để team PHP host cả 2 domain về cùng 1 source `.com.vn`:

1. **Domain & SEO:**
   - Bắt buộc **301 redirect** 1 domain về domain chính (tránh duplicate content giữa `.com` và `.com.vn`).
   - Toàn bộ canonical, sitemap, schema, OG URL trỏ về 1 domain duy nhất.

2. **Tồn kho & RAG (SSOT = KiotViet):**
   - `KiotViet` là nguồn sự thật duy nhất (SSOT) cho tồn kho/giá.
   - `omni-core-clean` đã có khung `internal/deal/application/erpsync/` (`connection_service.go`, `stock_ledger_service.go`, `sync_worker.go`, `webhook_handler.go`) để đồng bộ KiotViet → `omni_db` → tự động bắn `kb.catalog.sync` cập nhật Hybrid RAG (`kb_chunks`).

3. **Giao tiếp PHP ↔ `omni-core`:**
   - `omni-core-clean` đã có sẵn gRPC interfaces ở `internal/deal/interfaces/grpc` và `internal/aiagent/interfaces/grpc`.
   - Tuy nhiên, nếu PHP chạy hosting/FPM thường (không cài sẵn PECL `grpc.so` + `protobuf`), khuyến nghị dùng **HTTPS REST/JSON (hoặc Connect-RPC JSON)** với API key/HMAC theo tenant cho đơn giản và ổn định. Chỉ dùng gRPC khi PHP chạy trên VPS riêng đã kiểm soát extension.

4. **Khung chat nhúng vào PHP dạng Plugin:**
   - Đóng gói webchat thành 1 `<script>` embed độc lập (kiểu Intercom/Crisp, isolated CSS/Shadow DOM) xác thực bằng `siteKey`/domain.
   - Hỗ trợ callback/URL sang giỏ hàng PHP (ví dụ `onAddToCart(sku, qty)` hoặc link `/gio-hang/them?sku=...`) để nút thêm giỏ trong chat hoạt động mượt với giỏ hàng PHP.

## Ưu tiên hiện tại
Tạm gác việc triển khai PHP plugin để ưu tiên **bổ sung dữ liệu RAG tư vấn thiết bị → mã pin phù hợp** (đang thiếu dữ liệu theo hãng/model cụ thể).
