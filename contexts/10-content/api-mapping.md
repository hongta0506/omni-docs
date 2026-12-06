# API Mapping — `internal/content` & Storefront Content

> Nguồn sự thật: `internal/content/interfaces/http/content_handler.go` & `internal/storefront/interfaces/http/content_handler.go`

## 1. Public Read API (`internal/content`)

| Method | Endpoint | Handler | Mô tả |
|---|---|---|---|
| `GET` | `/api/v1/content/posts` | `ContentHTTPHandler.ListPosts` | Danh sách bài viết đã xuất bản (phân trang) |
| `GET` | `/api/v1/content/posts/{slug}` | `ContentHTTPHandler.GetPost` | Chi tiết bài viết theo slug |
| `GET` | `/api/v1/content/pages` | `ContentHTTPHandler.ListPages` | Danh sách trang tĩnh đã xuất bản |
| `GET` | `/api/v1/content/pages/{slug}` | `ContentHTTPHandler.GetPage` | Chi tiết trang tĩnh theo slug |

## 2. Admin CRUD & Publish API (`internal/content/interfaces/http/content_handler.go`, `#2022`)

| Method | Endpoint | Handler | Mô tả |
|---|---|---|---|
| `GET` | `/api/v1/admin/content/posts` | `ContentHTTPHandler.AdminListPosts` | Liệt kê tất cả bài viết CMS (gồm draft & published) |
| `POST` | `/api/v1/admin/content/posts` | `ContentHTTPHandler.AdminCreatePost` | Tạo bài viết mới (mặc định draft) |
| `PUT` | `/api/v1/admin/content/posts/{id}` | `ContentHTTPHandler.AdminUpdatePost` | Cập nhật nội dung / SEO bài viết theo ID |
| `POST` | `/api/v1/admin/content/posts/{id}/publish` | `ContentHTTPHandler.AdminPublishPost` | Xuất bản bài viết lên Storefront/Blog |
| `DELETE` | `/api/v1/admin/content/posts/{id}` | `ContentHTTPHandler.AdminDeletePost` | Xóa bài viết CMS |
| `GET` | `/api/v1/admin/content/pages` | `ContentHTTPHandler.AdminListPages` | Liệt kê tất cả trang tĩnh CMS (draft & published) |
| `POST` | `/api/v1/admin/content/pages` | `ContentHTTPHandler.AdminCreatePage` | Tạo trang tĩnh mới |
| `PUT` | `/api/v1/admin/content/pages/{id}` | `ContentHTTPHandler.AdminUpdatePage` | Cập nhật nội dung trang tĩnh theo ID |
| `POST` | `/api/v1/admin/content/pages/{id}/publish` | `ContentHTTPHandler.AdminPublishPage` | Xuất bản trang tĩnh lên Storefront |
| `DELETE` | `/api/v1/admin/content/pages/{id}` | `ContentHTTPHandler.AdminDeletePage` | Xóa trang tĩnh CMS |

## 3. Storefront Content Blocks & Pages (`internal/storefront/interfaces/http/content_handler.go`)

| Nhóm | Handler | Chức năng |
|---|---|---|
| Public Blocks / Pages | `publicBlocks`, `publicPage` | Trả về các block và trang đang `published` cho Storefront |
| Admin Blocks | `adminBlocks`, `createBlock`, `updateBlock`, `setBlockPublished`, `reorderBlocks` | Quản trị khối nội dung trang chủ / landing trong CRM (`/storefront/content`) |
| Admin Pages | `adminPages`, `adminPage`, `createPage`, `updatePage`, `setPagePublished` | Tạo, sửa, xuất bản / gỡ xuất bản trang nội dung |

## 4. Tích Hợp MCP Tools (`crm_content_*`)

- **5 MCP tools chuẩn** cho Content CMS (`crm_content_list_posts_pages`, `crm_content_get_by_slug`, `crm_content_upsert_post_draft`, `crm_content_publish_item`, `crm_content_manage_storefront_block`) xem tại [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (§5.10).
