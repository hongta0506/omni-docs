# Use Cases — `internal/content`

1. **UC-CT-01 — Xuất bản bài viết / trang mới:** Admin tạo bài viết/trang tại `/storefront/content` (`internal/storefront/interfaces/http/content_handler.go`) → nhập slug hợp lệ (`[a-z0-9-]+`), `body_blocks` và chuyển trạng thái `published`.
2. **UC-CT-02 — Đọc nội dung công khai trên Storefront:** Storefront Next.js gọi `GET /api/v1/content/posts`, `GET /api/v1/content/posts/{slug}`, `GET /api/v1/content/pages`, `GET /api/v1/content/pages/{slug}` (`internal/content/interfaces/http/content_handler.go`) để render SSR/ISR.
3. **UC-CT-03 — Sắp xếp & Ẩn/Hiện Content Blocks:** Admin thay đổi thứ tự block (`reorderBlocks`) hoặc gỡ xuất bản (`unpublish`) mà không làm mất dữ liệu nháp.
