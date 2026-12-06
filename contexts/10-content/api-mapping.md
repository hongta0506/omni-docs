# API Mapping — `internal/content` & Storefront Content

> Nguồn sự thật: `internal/content/interfaces/http/content_handler.go` & `internal/storefront/interfaces/http/content_handler.go`

## 1. Public Read API (`internal/content`)

| Method | Endpoint | Handler | Mô tả |
|---|---|---|---|
| `GET` | `/api/v1/content/posts` | `ContentHTTPHandler.ListPosts` | Danh sách bài viết đã xuất bản (phân trang) |
| `GET` | `/api/v1/content/posts/{slug}` | `ContentHTTPHandler.GetPost` | Chi tiết bài viết theo slug |
| `GET` | `/api/v1/content/pages` | `ContentHTTPHandler.ListPages` | Danh sách trang tĩnh đã xuất bản |
| `GET` | `/api/v1/content/pages/{slug}` | `ContentHTTPHandler.GetPage` | Chi tiết trang tĩnh theo slug |

## 2. Storefront Content Blocks & Pages (`internal/storefront/interfaces/http/content_handler.go`)

| Nhóm | Handler | Chức năng |
|---|---|---|
| Public Blocks / Pages | `publicBlocks`, `publicPage` | Trả về các block và trang đang `published` cho Storefront |
| Admin Blocks | `adminBlocks`, `createBlock`, `updateBlock`, `setBlockPublished`, `reorderBlocks` | Quản trị khối nội dung trang chủ / landing trong CRM (`/storefront/content`) |
| Admin Pages | `adminPages`, `adminPage`, `createPage`, `updatePage`, `setPagePublished` | Tạo, sửa, xuất bản / gỡ xuất bản trang nội dung |
