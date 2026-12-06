# Workflows — `internal/content`

## 1. Luồng Tạo, Xuất Bản & Phục Vụ Nội Dung Storefront

```mermaid
sequenceDiagram
    participant Admin as CRM Editor (/storefront/content)
    participant AdminAPI as storefront/content_handler.go
    participant DB as PostgreSQL (content)
    participant PublicAPI as internal/content/content_handler.go
    participant Web as Storefront Next.js

    Admin->>AdminAPI: Tạo / Sửa bài viết hoặc trang (slug, body_blocks)
    AdminAPI->>DB: Lưu bản ghi (status = draft)
    Admin->>AdminAPI: Bấm Xuất bản (publish)
    AdminAPI->>DB: Cập nhật status = published, published_at = NOW()
    Web->>PublicAPI: GET /api/v1/content/posts/{slug} hoặc pages/{slug}
    PublicAPI->>DB: Select where tenant_id=? AND status='published'
    PublicAPI-->>Web: Trả JSON + body_blocks nguyên vẹn byte
```
