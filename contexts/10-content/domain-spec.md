# Domain Specification — `internal/content`

> Nguồn sự thật: `omni-core/internal/content/domain/content.go`

## 1. Value Objects & Trạng Thái

- **`Status`**:
  - `draft` (`StatusDraft`): Bản nháp, chỉ hiển thị ở giao diện quản trị CRM.
  - `published` (`StatusPublished`): Đã xuất bản (`Status.Public() == true`), cho phép API public phục vụ Storefront.
  - `archived` (`StatusArchived`): Đã lưu trữ, ngừng hiển thị công khai.
- **`ParseSlug(raw string)`**:
  - Trim khoảng trắng; từ chối rỗng (`ErrEmptySlug`) hoặc không khớp `^[a-z0-9]+(?:-[a-z0-9]+)*$` (`ErrInvalidSlug`).
- **`Blocks` (`[]byte`) & `ParseBlocks`**:
  - Chỉ chấp nhận JSON object hoặc JSON array (`ErrInvalidBlocks`); giữ nguyên byte gốc để đảm bảo tính idempotent khi import/diff nội dung page builder.

## 2. Domain Errors

| Lỗi | Phân loại | Ý nghĩa |
|---|---|---|
| `ErrEmptySlug` | Terminal | Thiếu slug |
| `ErrInvalidSlug` | Terminal | Slug chứa ký tự không hợp lệ hoặc dấu `-` ở đầu/cuối |
| `ErrPublishedWithoutDate` | Terminal | Nội dung `published` bắt buộc có `published_at` |
| `ErrInvalidStatus` | Terminal | Trạng thái không nằm trong `{draft, published, archived}` |
| `ErrInvalidBlocks` | Terminal | `body_blocks` không phải JSON object/array |
| `ErrNotFound` | Terminal | Không tìm thấy hoặc không có quyền truy cập cross-tenant |
