# Content Bounded Context (`internal/content`)

> Bounded Context thứ 10 của Omni Core. Phụ trách nội dung biên tập (editorial content): bài viết (`posts`), trang tĩnh (`pages`), phân loại (`terms`) và kho media gắn nội dung, phục vụ Website Storefront và CMS trong CRM.

---

## 1. Thông Tin Quy Chuẩn

| Mục | Giá trị |
|---|---|
| **Package Go** | `omni-core/internal/content` |
| **Tầng** | `domain/`, `application/`, `infrastructure/postgres/`, `interfaces/http/` |
| **Domain Core** | `internal/content/domain/content.go` (`Status`: `draft`, `published`, `archived`; `ParseSlug`, `ParseBlocks`) |
| **Application** | `internal/content/application/service.go` |
| **Infrastructure** | `internal/content/infrastructure/postgres/content_repository.go` |
| **HTTP Handler** | `internal/content/interfaces/http/content_handler.go` |

---

## 2. Ranh Giới Nghiệp Vụ & Bất Biến

1. **Tách biệt khỏi Product/Commerce:** `internal/content` chỉ phục vụ trang/bài viết (`posts`, `pages`), hoàn toàn không phụ thuộc vào `internal/deal` hay `internal/storefront`.
2. **Slug chuẩn URL (`wordpressSlug`):** Mọi slug phải khớp `^[a-z0-9]+(?:-[a-z0-9]+)*$` để tương thích đường dẫn WordPress cũ và không tạo URL lỗi 404.
3. **Structured `Blocks`:** Trường `body_blocks` được kiểm tra là JSON container (object hoặc array) và lưu/trả nguyên vẹn byte (`Blocks []byte`) không re-marshal làm sai thứ tự khóa.
4. **Chống lộ thông tin Draft cross-tenant:** Lỗi `ErrNotFound` được trả đồng nhất cho bản ghi không tồn tại hoặc thuộc tenant khác ở trạng thái chưa xuất bản.
5. **Quản trị Storefront Content Blocks & Pages:** Các thao tác CRUD/publish/reorder block & page cho admin UI nằm ở `internal/storefront/interfaces/http/content_handler.go` (`/storefront/content`).
