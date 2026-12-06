# Test Matrix — `internal/content`

> Nguồn sự thật: `omni-core/internal/content/**/*_test.go`

| Tầng | Test File | Kịch Bản Kiểm Thử |
|---|---|---|
| **Domain** | `domain/content_test.go` | Validate `ParseSlug` (từ chối rỗng, ký tự hoa/đặc biệt, dấu `-` ở đầu/cuối), `ParseBlocks` (chỉ nhận JSON object/array), quy tắc `Status.Valid()` & `Status.Public()` |
| **Infrastructure (Postgres)** | `infrastructure/postgres/content_repository_integration_test.go` | Lưu & đọc `posts`/`pages` theo `tenant_id`, bảo toàn nguyên vẹn byte `body_blocks`, lọc đúng bản ghi `published` |
| **HTTP Interface** | `interfaces/http/content_handler_test.go` | `GET /api/v1/content/posts`, `GET /api/v1/content/posts/{slug}`, `GET /api/v1/content/pages`, `GET /api/v1/content/pages/{slug}`, xác thực internal secret & chống lộ `draft` cross-tenant (`404`) |
