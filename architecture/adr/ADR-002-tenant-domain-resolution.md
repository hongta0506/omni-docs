# ADR-002 — Định danh tenant qua hostname: cột `domain` + bảng `tenant_domains`

- **Trạng thái:** Proposed (2026-12-04)
- **Issue:** xem `docs/storefront/README.md` §"Vận hành" — ADR mở đường, code resolve là slice riêng
- **Phạm vi:** cách một request tới `acme.crmlocal.stonekitlabs.com` (hoặc domain riêng `pinshop.vn`) biết nó thuộc tenant nào
- **Bản ghi spec:** `omni-docs/architecture/CURRENT-ARCHITECTURE-AUDIT.md:49` chỉ ghi "`tenant/` — Multi-tenancy middleware", không nói tenant đến từ đâu. ADR này là nguồn đúng cho tới khi spec được bổ sung.

## 1. Bối cảnh — đo trước khi quyết

Yêu cầu đặt ra: *"tenant xác định qua domain là unique, nhiều người lên dùng, định danh bằng company ID và domain"*.

Đo thật trên `omni_db` (schema_migrations **version 136, clean**) ngày 2026-12-04:

```sql
SELECT column_name FROM information_schema.columns WHERE table_name='tenants';
-- id, name, slug, status, plan, metadata, created_at, updated_at, default_ai_agent_key
```

| Giả định | Thực tế đo được | Kết luận |
|---|---|---|
| Có cột domain unique | **Không có** cột nào chứa `domain`/`host`/`subdomain` trong toàn DB (trừ bảng catalog hệ thống của Postgres) | Phải thêm |
| Domain là định danh | `slug` mới là định danh chuỗi, unique (`tenants_slug_key`), validate `^[a-z0-9]+(?:-[a-z0-9]+)*$` | `slug` ≠ domain |
| Có code resolve theo host | Grep toàn `.go`: **0** chỗ đọc `r.Host` để tìm tenant. `FindBySlug` chỉ dùng lúc tạo tenant/setup | Chưa tồn tại |

Tenant hiện được xác định bằng đúng bốn đường:

| # | Đường | Nơi | Ai set |
|---|---|---|---|
| 1 | JWT claim `tid` | `pkg/auth/tenant_access.go:44` | `/auth/login`, `/auth/refresh`, `/auth/switch-tenant` |
| 2 | `X-Tenant-ID` | `tenant_access.go:50` — **phải khớp** `tid`, khác là `403 tenant_mismatch` | client |
| 3 | `slug` | `internal/channel/infrastructure/webchat/postgres/settings_directory.go:89` | resolve widget webchat, công khai |
| 4 | `channel_accounts.external_id` | `settings_directory.go:87` | site key storefront |

Không đường nào nhận hostname. Nên câu "tenant chạy được theo domain" hiện **không đúng**, và không phải do ai sửa hỏng — nó chưa từng có.

## 2. Quyết định

**Thêm storage trước, resolver sau.** Migration `000139` thêm hai thứ, không đụng auth:

1. `tenants.domain varchar(255)` — hostname chính, `UNIQUE` khi `NOT NULL`.
2. `tenant_domains(tenant_id, domain, is_primary, verified_at)` — mỗi tenant nhiều hostname (apex + `www` + alias), `domain` unique toàn cục, tối đa **một** `is_primary` mỗi tenant.

Resolver **không** nằm trong migration này. Lý do tách: viết resolver trước khi có cột thì không có gì để đọc, và một khi resolver chạy thì mọi thay đổi định danh tenant trở thành thay đổi bảo mật — cần slice riêng, có test riêng, review riêng.

## 3. Vì sao không dùng lại `slug`

Ba lý do đo được, không phải sở thích:

1. **Không cùng không gian tên.** `slugRegex = ^[a-z0-9]+(?:-[a-z0-9]+)*$` (`tenant.go:20`) từ chối dấu chấm. `pinshop.vn` không phải slug hợp lệ. Dùng chung một cột nghĩa là phải nới regex, và nới nó là mở đường cho slug chứa `.` `_` `/` trong URL.
2. **`slug` đã có hai consumer.** `SettingsDirectory.ByTenant` (`settings_directory.go:89`) và bước dò trùng khi tạo tenant (`commands.go:30`) đều phụ thuộc nghĩa hiện tại của `slug`. Đổi nghĩa là đổi hai hành vi cùng lúc, không có test nào bắt được sự đổi đó ở phía khách.
3. **Một tenant có thể nhiều host.** Apex `pinshop.vn` + `www.pinshop.vn` + domain cũ chưa hết hạn. Một cột varchar không biểu diễn được; một bảng thì được, và `is_primary` trả lời câu "URL chuẩn là host nào".

## 4. Hợp đồng dữ liệu

| Cột | Kiểu | Ràng buộc | Ý nghĩa |
|---|---|---|---|
| `tenants.domain` | `varchar(255)` | unique khi `NOT NULL` | hostname chính, đã chuẩn hoá |
| `tenant_domains.domain` | `varchar(255)` | `UNIQUE` | mọi hostname tenant đáp |
| `tenant_domains.is_primary` | `boolean` | tối đa 1 `true`/tenant | host canonical cho URL |
| `tenant_domains.verified_at` | `timestamptz` | `NULL` = chưa xác minh | **resolver phải bỏ qua** khi `NULL` |

**Chuẩn hoá trước khi ghi hoặc so sánh** — resolver chịu trách nhiệm, nhưng migration nói rõ để không ai ghi giá trị thô:

```
Host header  →  lowercase  →  bỏ scheme  →  bỏ port  →  bỏ trailing dot  →  so sánh
```

`ACME.Shop.VN:443.` và `acme.shop.vn` là **một** host, không phải hai.

## 5. Điều ADR này cố ý KHÔNG quyết

Ba câu phải trả lời trong slice resolver, không phải ở đây:

1. **Host thắng hay JWT thắng?** Nếu `acme.crm` nhưng JWT mang `tid` của `beta`, ai đúng? Đề xuất: **JWT thắng**, host chỉ dùng khi **chưa có session** (dựng branding, login page). Lý do: `tenant_access.go:50` đã chốt nguyên tắc "header không được mở rộng quyền", host cũng phải vậy.
2. **404 hay fallback?** Host lạ → `404 unknown tenant` hay rơi về `default`? Đề xuất: **404**, vì fallback âm thầm đưa khách sang workspace khác.
3. **Cache bao lâu?** Tra DB mỗi request là thêm một query vào đường nóng. Đề xuất: cache theo host, TTL ngắn, invalidate khi sửa `tenant_domains`.

## 6. Kiểm chứng migration (đo thật, không suy đoán)

Chạy trên `omni_db` local, `version 136 clean`:

| Bước | Lệnh | Kết quả |
|---|---|---|
| up | `psql -f 000139_...up.sql` | `ALTER TABLE`, 3 `CREATE INDEX`, `CREATE TABLE`, `INSERT 0 0`, `UPDATE 0` |
| cấu trúc | `\d tenants`, `\d tenant_domains` | `domain varchar(255) NULL`; 4 index đúng tên |
| trùng domain khác tenant | `INSERT tenant_domains ('acme.test')` ×2 | `ERROR: duplicate key ... tenant_domains_domain_key` |
| hai primary cùng tenant | `INSERT ... is_primary=true` ×2 | `ERROR: ... tenant_domains_one_primary_per_tenant` |
| trùng `tenants.domain` | `UPDATE tenants SET domain='acme.test'` ×2 | `ERROR: ... tenants_domain_key` |
| down | `psql -f 000139_...down.sql` | `DROP TABLE`, `DROP INDEX`, `ALTER TABLE`; `\d tenants` còn **0** dấu vết `domain` |

Không phải file chưa chạy. Ba constraint bắn đúng ở lần vi phạm đầu tiên.
