# API Mapping — `internal/content` & Storefront Content

> **Nguồn sự thật:** `omni-core/internal/content/interfaces/http/content_handler.go` (BC 10 — Trang tĩnh & Bài viết) & `omni-core/internal/storefront/interfaces/http/content_handler.go` (BC 09 — Khối Trang Chủ & Nav/Footer)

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

## 3. Storefront Content Blocks & Ranh Giới Với BC 09 (`internal/storefront/interfaces/http/content_handler.go`)

> **Quyết định kiến trúc (2026-12-07):** Hợp nhất **Trang tĩnh** và **Bài viết** về **BC 10 (`content_pages`, `content_posts`)**; **BC 09 (`storefront_content_blocks`)** chỉ quản lý **Khối Trang Chủ** và **Nav & Footer**. Bảng `storefront_content_pages` (BC 09) được backfill sang `content_pages` (`ON CONFLICT (tenant_id, slug) DO NOTHING`) và **DEPRECATED** trên CRM tab **Trang tĩnh**.

| Nhóm | Handler | Chức năng |
|---|---|---|
| Public Blocks | `publicBlocks` | Trả về các block (`home`, `nav`, `footer`) đang `published` cho Storefront |
| Admin Blocks | `adminBlocks`, `createBlock`, `updateBlock`, `setBlockPublished`, `reorderBlocks` | Quản trị khối nội dung trang chủ / nav & footer trong CRM (`/storefront/content`) |
| Admin Pages *(DEPRECATED)* | `adminPages`, `adminPage`, `createPage`, `updatePage`, `setPagePublished` | *(DEPRECATED — chuyển về BC 10 `/api/v1/admin/content/pages*` theo `#2145` / `omni-web-next#800`)* |

## 4. Tích Hợp MCP Tools (`crm_content_*`)

- **5 MCP tools chuẩn** cho Content CMS (`crm_content_list_posts_pages`, `crm_content_get_by_slug`, `crm_content_upsert_post_draft`, `crm_content_publish_item`, `crm_content_manage_storefront_block`) xem tại [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (§5.10).

## 5. Tracking Issues & Corpus Ingestion (Pin Nam Phương — Hướng A)

| Phase | Repo | Issue | Deliverables Chính |
|---|---|---|---|
| **C1** | `omni-core` | [`#2145`](https://github.com/hongta0506/omni-core/issues/2145) | Importer đọc trực tiếp `content/corpus/{pages,posts}.json` (9 static pages + 86 posts) vào BC 10 (`--tenant-id`, `--dry-run`, idempotent) + migration backfill từ `storefront_content_pages` + runbook Hướng A |
| **C2** | `omni-web-next` | [`#800`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/800) | Đấu tab **Trang tĩnh** trên `/storefront/content` sang BC 10 (`/api/v1/admin/content/pages*`), hoàn thiện CRUD/Publish với `listAdminPagesV2`, bỏ phụ thuộc `storefront_content_pages` |
| **C3** | `omni-storefront` | [`#275`](https://gitlab.com/hong.taxuan/omni-storefront/-/work_items/275) | Chuyển `static-pages.ts` & `posts.ts` sang fetch live `GET /api/v1/content/{pages,posts}` theo `resolveTenantForRequest()` (`#274`), ISR cache tags + revalidate, fallback an toàn về `content/corpus/*.json` |

- **Target Tenant Pin Nam Phương (Hướng A):**
  - Local Master (`crmlocal`): `Default Workspace` (`00000000-0000-0000-0000-000000000001`). Tenant rỗng trùng tên `pinnamphuong` (`c42323ad-eb1b-42f7-af5b-195451cd8030`) chỉ được archive/xóa sau bước pre-check 0 dòng theo runbook tại `#2145`.
  - Staging: `StoneKitLabs` (`5905a7aa-b66a-4904-a467-81365e19e99a`, tham chiếu `omni-storefront#269`).
