# Repository Ports — `internal/content`

> Nguồn sự thật: `omni-core/internal/content/application/service.go` & `internal/content/infrastructure/postgres/content_repository.go`

## 1. Ports & Persistence
- **`ContentRepository` (`infrastructure/postgres/content_repository.go`)**:
  - Truy vấn danh sách `posts` và `pages` theo `tenant_id` với phân trang chuẩn và điều kiện lọc `status = 'published'` cho public API.
  - Truy xuất chi tiết theo `slug` đã qua chuẩn hóa `domain.ParseSlug`.
  - Lưu trữ `body_blocks` dạng JSONB/byte-identical (`domain.Blocks`) không làm thay đổi thứ tự khóa JSON.
- **Tích hợp Admin Storefront Content (`internal/storefront/application/content/`)**:
  - Cung cấp các command tạo, cập nhật, xuất bản/gỡ xuất bản (`setBlockPublished`, `setPagePublished`) và sắp xếp thứ tự block (`reorderBlocks`).
