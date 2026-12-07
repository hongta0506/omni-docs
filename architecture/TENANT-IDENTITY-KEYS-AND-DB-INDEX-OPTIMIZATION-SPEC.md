# Đặc Tả Định Danh Doanh Nghiệp Tenant (MST · SĐT · Website) & Tối Ưu Index PostgreSQL

> **Mã tài liệu:** `SPEC-ARCH-DB-IDX-001`  
> **Trạng thái:** APPROVED FOR IMPLEMENTATION (2026-12-07)  
> **Phạm vi:** `omni-core` (`BC 1 identity`, `pkg/migrate/migrations/`, `scripts/db/`) · `omni-web-next` (`/settings/organization`) · `omni-web` (`OrgProfilePage.vue`, `OrgSettings.vue`)  
> **Tài liệu liên quan:**
> - [`./MASTER-ARCHITECTURE-BLUEPRINT.md`](./MASTER-ARCHITECTURE-BLUEPRINT.md)
> - [`./CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](./CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)
> - [`./GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md`](./GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md)
> - [`./STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](./STANDARD-GITHUB-ISSUE-SPECIFICATION.md)
> - [`../contexts/01-identity/README.md`](../contexts/01-identity/README.md) · [`../contexts/01-identity/api-mapping.md`](../contexts/01-identity/api-mapping.md)

---

## §1. Bối Cảnh & Hiện Trạng Kiểm Toán (5 Whys Audit)

### §1.1 Thiếu Khóa Định Danh Doanh Nghiệp Chống Trùng Tenant (`tenants`)
Hiện tại bảng `tenants` (khởi tạo từ `000005_identity_tables.up.sql`, bổ sung `default_ai_agent_key` tại `000055` và `domain` tại `000139_tenant_domain_resolution.up.sql`) mới chỉ ràng buộc duy nhất theo `slug` (kỹ thuật URL nội bộ) và `domain` (routing storefront/workspace):
- Một doanh nghiệp có thể đăng ký/được tạo lặp lại với nhiều `slug` khác nhau (`abc-corp`, `abc-jsc`, `abc-hcm`) dù cùng **Mã số thuế (MST / Tax Code)**, cùng **Hotline / SĐT doanh nghiệp**, hoặc cùng **Website chính thức**.
- `GET /api/v1/organization` và `PUT /api/v1/organization` cũng như CRUD `POST/PUT /api/v1/admin/tenants` chưa quản lý các trường định danh pháp lý/vận hành này như cột first-class kèm chuẩn hóa canonical & partial unique index.

### §1.2 Kết Quả Rà Soát Index Toàn Cục (`160` Migrations · `235` Bảng)
Kiểm toán tĩnh toàn bộ 160 file `.up.sql` (`000001` đến `000160_create_shipping_carriers_rules_and_shipments.up.sql`) trên 235 bảng cho thấy 3 vấn đề rõ rệt:
1. **22 bảng không có bất kỳ câu lệnh `CREATE INDEX` tường minh nào**, trong đó nhiều bảng thuộc hot-path transactional/sync (`warehouse_stocks`, `system_outbound_dlq`, `message_reactions`, `zalo_group_members`, `order_platform_order_items`, `order_store_sync_jobs`, `lead_sources`, `ai_agent_context_files`) dẫn tới `Seq Scan` trên các truy vấn join/filter thường xuyên.
2. **Thiếu composite index đa-tenant trên các bảng hot-path lớn:** `conversations` chỉ có các single-column index tách rời (`tenant_id`, `status`, `assigned_to`, `last_message_at DESC`), chưa có composite inbox index `(tenant_id, status, last_message_at DESC) WHERE deleted_at IS NULL`; `contacts` chỉ có `idx_contacts_primary_phone (primary_phone)` thiếu `tenant_id` dẫn đầu.
3. **Tồn tại index trùng lặp toàn phần (exact duplicates) & dư thừa (shadowed):** VD `idx_tenants_slug` trùng với `UNIQUE(slug)`, `idx_users_email` trùng với `UNIQUE(email)`, `idx_product_images_product` trùng `uq_product_images_position`, `idx_deal_stages_tenant` trùng `idx_deal_stages_tenant_order`, `idx_messages_conv_channel_msg_id` trùng `uq_messages_conversation_channel_msg`, `idx_messages_conv_sent_at` bị `idx_messages_conversation_sent_at` phủ, `idx_privacy_audit_logs_tenant` bị `idx_privacy_audit_logs_tenant_created` phủ. **Tuy nhiên** cần bảo vệ nghiêm ngặt các cặp trông giống nhau nhưng khác phạm vi như `idx_channel_accounts_tenant` vs `uq_channel_accounts_one_webchat (WHERE channel_type = 'webchat')` hay `idx_products_public_plans` vs `idx_products_public`.

---

## §2. Đặc Tả Định Danh Duy Nhất Tenant (`DB-1`)

### §2.1 Lược Đồ DB & Migration An Toàn
Bổ sung migration mới (`000161+`) trên `tenants`:

| Cột | Kiểu DB | Ràng buộc Unique (Partial Index) | Ghi chú nghiệp vụ |
|---|---|---|---|
| `tax_code` | `VARCHAR(32)` nullable | `uq_tenants_tax_code ON tenants (tax_code) WHERE tax_code IS NOT NULL AND tax_code <> ''` | Mã số thuế / Enterprise Registration Code đã chuẩn hóa |
| `phone` | `VARCHAR(32)` nullable | `uq_tenants_phone ON tenants (phone) WHERE phone IS NOT NULL AND phone <> ''` | Hotline / SĐT đại diện doanh nghiệp chuẩn hóa |
| `website` | `VARCHAR(512)` nullable | Không unique trực tiếp (giữ URL gốc hiển thị cho user) | URL hiển thị (`https://company.vn/gioi-thieu`) |
| `website_normalized` | `VARCHAR(255)` nullable | `uq_tenants_website_normalized ON tenants (website_normalized) WHERE website_normalized IS NOT NULL AND website_normalized <> ''` | Canonical host để chống trùng lặp dù khác `http/https`, `www.`, dấu `/` cuối |

- **Quan hệ giữa `website_normalized` và `domain` (`000139`):** Cột `tenants.domain` hiện tại phục vụ hostname/subdomain routing của workspace hoặc storefront, có thể trống hoặc là subdomain nội bộ; còn `website` / `website_normalized` là website doanh nghiệp chính thức nhập trong Hồ sơ Tổ chức / Quản trị Tenant. Hai trường độc lập nhau về mục đích nghiệp vụ và đều phải cho phép `NULL` khi tenant chưa khai báo (không dùng chuỗi rỗng `''` khi lưu xuống DB nếu trống — normalize empty string thành `nil`/`NULL`).

### §2.2 Quy Tắc Chuẩn Hóa Canonical (Go Domain Helpers — Pure Functions)
Đặt tại `omni-core/internal/identity/domain/tenant/` (zero external I/O, kèm unit test table-driven):

1. **`NormalizeTaxCode(raw string) (string, error)`**
   - Trim khoảng trắng đầu/cuối, loại bỏ dấu gạch ngang `-`, dấu chấm `.`, khoảng trắng nội bộ; chuyển UPPERCASE.
   - Rỗng sau chuẩn hóa → trả `""` (cho phép bỏ trống khi chưa cập nhật; không validate bắt buộc nếu field optional, nhưng nếu **khác rỗng** phải đạt regex chuẩn `^[0-9]{10}(?:[0-9]{3})?$` (MST Việt Nam 10 hoặc 13 số) hoặc mã doanh nghiệp quốc tế `^[A-Z0-9]{6,20}$`). Ví dụ `"0312345678-001"` → `"0312345678001"`. Trả `ErrInvalidTaxCode` nếu sai định dạng.
2. **`NormalizePhone(raw string) (string, error)`**
   - Trim, bỏ khoảng trắng, `.`, `-`, `(`, `)`.
   - Chuẩn hóa đầu số Việt Nam phổ biến sang E.164 (`+84...`):
     - Nếu bắt đầu bằng `0` và dài 10–11 chữ số → đổi `0` đầu thành `+84`.
     - Nếu bắt đầu bằng `84` (không dấu `+`) và dài 11–12 số → thêm `+`.
     - Cho phép số quốc tế `+[1-9][0-9]{7,14}`.
   - Ví dụ `"0901 234 567"` và `"+84901.234.567"` cùng chuẩn hóa thành `"+84901234567"`. Trả `ErrInvalidPhone` nếu sai định dạng.
3. **`NormalizeWebsite(raw string) (rawClean string, normalizedHost string, err error)`**
   - Trim khoảng trắng. Nếu rỗng → `"", "", nil`.
   - Nếu thiếu scheme (`://`) → tạm gắn `https://` để parse qua `net/url.Parse`.
   - Kiểm tra scheme chỉ nhận `http` hoặc `https`; Reject IPv4/localhost/invalid host không chứa `.` (ngoại trừ dev test hoặc reject rõ bằng `ErrInvalidWebsite` nếu thiếu TLD/dấu chấm).
   - Lowercase host, bỏ tiền tố `www.`, bỏ port mặc định `:80` / `:443`.
   - Ví dụ `"HTTPS://WWW.AdMatrix.VN/"` và `"http://admatrix.vn/contact?utm=1"` cùng cho `normalizedHost = "admatrix.vn"`, đồng thời giữ `rawClean` (URL sạch có scheme) để hiển thị UI.

### §2.3 Guarded Backfill & Chống Dirty Migration
- Nếu trong `tenants.metadata->'settings'` đã từng lưu các key như `taxCode` / `tax_code`, `phone`, `website`, migration backfill chỉ điền vào dòng đích khi:
  - Giá trị sau chuẩn hóa không rỗng,
  - Không trùng với dòng khác có `ROW_NUMBER() OVER (PARTITION BY <norm_col> ORDER BY created_at ASC) = 1` (ưu tiên tenant tạo sớm nhất),
  - Đếm / bỏ qua an toàn các bản ghi đụng độ (không ném lỗi unique constraint làm `schema_migrations` bị dirty trên dữ liệu prod hiện hữu).
- Tạo 3 partial unique index `uq_tenants_tax_code`, `uq_tenants_phone`, `uq_tenants_website_normalized` trong `DO $$` block bảo vệ `IF NOT EXISTS` (kiểm tra cả `pg_indexes` và duplicate guard trước khi `CREATE UNIQUE INDEX`).

### §2.4 Error Contract (`409 Conflict`) & REST API Specification
- **Mã lỗi `pkg/errors` (`CodeConflict` → HTTP `409 Conflict`):**
  Bắt buộc pre-check trong CQRS Command Handler **và** map Postgres SQLSTATE `23505` (`pgconn.PgError.ConstraintName`) ở PostgreSQL Repository / HTTP layer để loại bỏ hoàn toàn race condition:

| Constraint / Điều kiện | HTTP Status | `code` | `field` | Message (VI) |
|---|---|---|---|---|
| `slug` / `tenants_slug_key` | `409` | `ERR_TENANT_SLUG_EXISTS` | `slug` | `Slug tổ chức đã được sử dụng` |
| `tax_code` / `uq_tenants_tax_code` | `409` | `ERR_TENANT_TAX_CODE_EXISTS` | `tax_code` | `Mã số thuế đã được đăng ký cho doanh nghiệp khác` |
| `phone` / `uq_tenants_phone` | `409` | `ERR_TENANT_PHONE_EXISTS` | `phone` | `Số điện thoại này đã thuộc về tổ chức khác` |
| `website_normalized` / `uq_tenants_website_normalized` | `409` | `ERR_TENANT_WEBSITE_EXISTS` | `website` | `Website này đã được liên kết với tổ chức khác` |

- Payload JSON `409` trả về cấu trúc đồng nhất với `omni-core/pkg/errors`:
  ```json
  {
    "code": "ERR_TENANT_TAX_CODE_EXISTS",
    "field": "tax_code",
    "error": "Mã số thuế đã được đăng ký cho doanh nghiệp khác",
    "message": "Mã số thuế đã được đăng ký cho doanh nghiệp khác"
  }
  ```
- **Endpoints phạm vi `DB-1`:**
  - `GET /api/v1/organization`: bổ sung `taxCode`, `phone`, `website` (và `tax_code`, `website_normalized` hoặc camelCase nhất quán — quy chuẩn JSON contract trả camelCase `taxCode`, `phone`, `website` đồng bộ với `GET/PUT /api/v1/organization` và `memberCount`).
  - `PUT /api/v1/organization`: cho phép `Owner` cập nhật `name`, `taxCode`, `phone`, `website` (cộng `status` riêng Master Owner như hiện hành), qua `CreateTenantHandler.Update` + kiểm tra unique + ghi `logger.LogAudit` (`TENANT_IDENTITY_UPDATED`).
  - `GET /api/v1/admin/tenants?page=&page_size=&search=`: endpoint phân trang chuẩn dành cho Master Owner, dùng `pagination.PaginationParam` (`Normalize()` → `Limit/Offset`), tìm kiếm SQL trên `name`, `slug`, `tax_code`, `phone`, `website_normalized` (`ILIKE` / normalized match), **batch `COUNT(*)` member theo `GROUP BY tenant_id` (1 query thay cho vòng lặp N+1)**, trả `PageResult[TenantAdminSummary]` (`{ items, total, page, page_size, total_pages, has_next }`).
  - `POST /api/v1/admin/tenants` & `PUT /api/v1/admin/tenants/{id}`: nhận thêm `taxCode`, `phone`, `website`, chuẩn hóa & check unique, trả `409` có cấu trúc thay vì `400 Bad Request` chung chung khi vi phạm unique.
  - `GET /api/v1/auth/tenants`: giữ nguyên wrapper `{ tenants, isMaster, homeOrgId }` cho Org Switcher, có thể đính kèm thêm trường optional `taxCode`, `phone`, `website` trên mỗi `TenantRow` mà không phá vỡ tương thích ngược.

---

## §3. Tracking Issues & Sprint Boards

| Mã | Repo | Phạm vi chính | Issue / Tracking Link | Board Column |
|---|---|---|---|---|
| **DB-1** | `hongta0506/omni-core` | Tenant `tax_code`, `phone`, `website` canonical unique, `409` contract, `GET /api/v1/admin/tenants` phân trang + audit N+1 | [`omni-core#2129`](https://github.com/hongta0506/omni-core/issues/2129) | Project #11 · `Todo` |
| **DB-2** | `hongta0506/omni-core` | Audit 160 migrations / 235 bảng: thêm 11 hot-path/FK/partial indexes, drop index trùng thực sự an toàn, `scripts/db/audit_indexes.sql` | [`omni-core#2130`](https://github.com/hongta0506/omni-core/issues/2130) | Project #11 · `Todo` |
| **DB-3** | `hong.taxuan/omni-web-next` | UI `MST`, `SĐT`, `Website` trên `/settings/organization` & Master Tenant modal, map lỗi `409` theo từng input, search & pagination, `vi/en/zh` | [`omni-web-next#798`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/798) | GitLab Board `Development` · `Todo` (`P1`) |
| **DB-4** | `hongta0506/omni-web` | Vue 3.5 + Vuetify 4 (`hsLight`) parity trong `OrgSettings.vue` / `OrgProfilePage.vue` & Tenant dialogs, `:error-messages` `409` | [`omni-web#286`](https://github.com/hongta0506/omni-web/issues/286) | Project #11 · `Todo` |

---

## §4. Đặc Tả Tối Ưu Database Index Toàn Hệ Thống (`DB-2`)

### §4.1 11 Nhóm Index Hot-Path / FK / Partial Còn Thiếu (Ưu Tiên Cao)

Tất cả các index bổ sung đều dùng `CREATE INDEX IF NOT EXISTS ...` (hoặc `DO $$ ...` guard đối với `UNIQUE` trên bảng đã có dữ liệu prod):

| # | Bảng (Migration gốc) | Tình trạng hiện tại | Index mới đề xuất | Query Pattern / Lý do |
|---|---|---|---|---|
| 1 | `warehouse_stocks` (`000077`) | **0 index** | `DO $$` guarded `uq_warehouse_stocks_product_warehouse ON warehouse_stocks (product_id, warehouse_id)` (+ fallback non-unique `idx_warehouse_stocks_product_warehouse`) & `idx_warehouse_stocks_warehouse ON warehouse_stocks (warehouse_id)` | Upsert & tra cứu tồn kho theo `(product_id, warehouse_id)` khi chốt đơn / sync ERP |
| 2 | `system_outbound_dlq` (`000077`) | **0 index** | `idx_system_outbound_dlq_pending ON system_outbound_dlq (status, created_at) WHERE status IN ('pending', 'failed')` & `idx_system_outbound_dlq_bc_event ON system_outbound_dlq (bounded_context, event_type, created_at DESC)` | Worker quét retry / UI Ops lọc DLQ theo BC |
| 3 | `message_reactions` (`000077`) | **0 index** | `idx_message_reactions_message_created ON message_reactions (message_id, created_at)` + `DO $$` guarded `uq_message_reactions_msg_user_emoji (message_id, user_id, emoji)` | Nạp reaction theo danh sách `message_id` trong khung chat |
| 4 | `zalo_group_members` (`000077`) | **0 index** | `idx_zalo_group_members_group_user ON zalo_group_members (group_id, zalo_user_id)` & `idx_zalo_group_members_phone ON zalo_group_members (phone_number) WHERE phone_number IS NOT NULL AND phone_number <> ''` | Quét thành viên nhóm Zalo & match SĐT sang CRM lead |
| 5 | `order_platform_order_items` (`000026`) | **0 index** | `idx_order_platform_order_items_order ON order_platform_order_items (order_id)` & `idx_order_platform_order_items_sku ON order_platform_order_items (sku) WHERE sku IS NOT NULL AND sku <> ''` | Join chi tiết dòng đơn TMĐT theo `order_id` và thống kê theo SKU |
| 6 | `order_store_sync_jobs` (`000026`) | **0 index** | `idx_order_store_sync_jobs_tenant_started ON order_store_sync_jobs (tenant_id, started_at DESC)` | Lịch sử đồng bộ đơn hàng theo tenant mới nhất |
| 7 | `lead_sources` (`000046`) | **0 index** | `idx_lead_sources_org_state ON lead_sources (org_id, state)` | Danh sách nguồn lead active của mỗi tenant (`org_id`) |
| 8 | `ai_agent_context_files` (`000015`) | **0 index** | `idx_ai_agent_context_files_tenant_agent ON ai_agent_context_files (tenant_id, agent_id, created_at DESC)` | Nạp tài liệu context của từng AI agent theo tenant |
| 9 | `conversations` (`000001`, `000002`, `000060`) | Chỉ có index 1 cột rời | `idx_conversations_tenant_inbox ON conversations (tenant_id, status, last_message_at DESC) WHERE deleted_at IS NULL` & `idx_conversations_tenant_assignee_last ON conversations (tenant_id, assigned_to, last_message_at DESC) WHERE deleted_at IS NULL AND assigned_to IS NOT NULL` | Truy vấn danh sách hội thoại inbox phân trang theo tenant + status/assignee không phải `BitmapAnd` + sort disk |
| 10 | `contacts` (`000001`) | `primary_phone` thiếu `tenant_id` | `idx_contacts_tenant_primary_phone ON contacts (tenant_id, primary_phone) WHERE primary_phone IS NOT NULL AND primary_phone <> ''` | Tra cứu/dedup khách hàng theo SĐT trong đúng tenant boundary |
| 11 | `webhook_delivery_attempts` (`000001`), `notification_logs` (`000077`), `contact_attempts` (`000077`) | Thiếu composite filter/sort theo tenant | `idx_webhook_attempts_tenant_sub_created ON webhook_delivery_attempts (tenant_id, subscription_id, created_at DESC)`; `idx_notification_logs_tenant_status_created ON notification_logs (tenant_id, status, created_at DESC)`; `idx_contact_attempts_tenant_contact ON contact_attempts (tenant_id, contact_id, attempted_at DESC)` | Truy vấn log delivery/cảnh báo phân trang & lịch sử chạm khách hàng không seq-scan toàn bộ dữ liệu của tenant |

### §4.2 Kiểm Toán Index Trùng Lặp — Drop An Toàn vs Giữ Lại Có Chủ Đích

1. **Drop trực tiếp (verified 100% redundant full duplicates):**
   - `tenants`: `DROP INDEX IF EXISTS idx_tenants_slug;` (cột `slug` đã có constraint `UNIQUE` → `tenants_slug_key` từ `000005_identity_tables.up.sql`).
   - `users`: `DROP INDEX IF EXISTS idx_users_email;` (cột `email` đã có constraint `UNIQUE` → `users_email_key` từ `000005_identity_tables.up.sql`).
   - `product_images`: `DROP INDEX IF EXISTS idx_product_images_product;` (`(product_id, position)` non-unique trùng hoàn toàn với `uq_product_images_position UNIQUE (product_id, position)` trong `000120`).
   - `messages`: `DROP INDEX IF EXISTS idx_messages_conv_sent_at;` (`(conversation_id, sent_at)` từ `000067` bị `idx_messages_conversation_sent_at (conversation_id, sent_at DESC)` từ `000001` phủ hoàn toàn với B-tree backward/forward scan).
   - `privacy_audit_logs`: `DROP INDEX IF EXISTS idx_privacy_audit_logs_tenant;` (`(tenant_id)` là left-prefix bị phủ hoàn toàn bởi `idx_privacy_audit_logs_tenant_created (tenant_id, created_at DESC)`).

2. **Drop động có điều kiện (`DO $$` kiểm tra `pg_indexes` + `pg_index` trước khi drop):**
   - `deal_stages`: kiểm tra nếu đồng thời tồn tại `idx_deal_stages_tenant` và `idx_deal_stages_tenant_order` cùng định nghĩa `(tenant_id, order_index)` không có `WHERE` → drop `idx_deal_stages_tenant`.
   - `messages`: kiểm tra nếu đồng thời tồn tại `idx_messages_conv_channel_msg_id` và `uq_messages_conversation_channel_msg` cùng key `UNIQUE (conversation_id, channel_message_id)` và cùng predicate non-empty → drop 1 bản trùng (`idx_messages_conv_channel_msg_id`).
   - Lưu ý **KHÔNG dùng `CONCURRENTLY` trong file `.up.sql` chuẩn của `golang-migrate`** vì mỗi migration mặc định chạy trong transaction; mọi `CREATE INDEX` thường dùng `IF NOT EXISTS`, kèm ghi chú runbook `CREATE INDEX CONCURRENTLY` trong script bảo trì ngoài transaction nếu chạy hot trên DB prod cỡ lớn.

3. **Danh sách BẮT BUỘC GIỮ LẠI (False Positives — KHÔNG ĐƯỢC DROP):**
   - `channel_accounts`: giữ cả `idx_channel_accounts_tenant (tenant_id)` (non-unique toàn bảng) VÀ `uq_channel_accounts_one_webchat (tenant_id) WHERE channel_type = 'webchat'` (partial unique chỉ phủ dòng `webchat`).
   - `payment_intents`: giữ cả `idx_payment_intents_order (tenant_id, order_id) WHERE order_id IS NOT NULL` VÀ `uq_payment_intents_pending_order (tenant_id, order_id) WHERE order_id IS NOT NULL AND status = 'pending'`.
   - `tenant_domains`: giữ cả `idx_tenant_domains_tenant (tenant_id)` VÀ `tenant_domains_one_primary_per_tenant (tenant_id) WHERE is_primary`.
   - `products`: giữ cả `idx_products_public_plans (WHERE kind = 'plan' AND is_public)` VÀ `idx_products_public (WHERE status = 'published' AND is_deleted = false)` vì điều kiện partial `WHERE` khác nhau hoàn toàn.

### §4.3 Script Chẩn Đoán `scripts/db/audit_indexes.sql`
Cung cấp script SQL read-only để Dev/DBA chạy định kỳ trên staging/prod nhằm kiểm chứng:
1. Liệt kê unused indexes (`idx_scan = 0`, loại trừ PK/Unique constraint và mới tạo).
2. Bảng nóng có tỷ lệ `seq_scan > idx_scan` với `n_live_tup > 1000`.
3. Phát hiện index invalid (`NOT indisvalid`) hoặc trùng cặp `(indrelid, indkey, indpred, indisunique)`.
4. Bộ truy vấn mẫu `EXPLAIN (ANALYZE, BUFFERS)` cho inbox `conversations`, lookup `tenants` theo `tax_code`/`phone`/`website_normalized`, `warehouse_stocks`, `system_outbound_dlq`, `message_reactions`.

---

## §5. Đặc Tả Giao Diện (`DB-3` Next.js · `DB-4` Vue)

### §5.1 Trường Nhập & Validation Client-Side
Áp dụng cho cả màn hình Hồ sơ Tổ chức (`omni-web-next`: `/settings/organization` → `org-profile-tab.tsx` & `use-org-brand-form.ts`; `omni-web`: `OrgProfilePage.vue` & `OrgSettings.vue`) và luồng Master Owner tạo/sửa/tìm kiếm Tenant:
- **Mã số thuế (`taxCode`):** Input monospace/text, gợi ý định dạng (`VD: 0312345678` hoặc `0312345678-001`), badge/tooltip giải thích *"Dùng để định danh pháp lý duy nhất và xuất hóa đơn — không thể trùng với tổ chức khác"*.
- **Số điện thoại / Hotline (`phone`):** Input `tel`, gợi ý `VD: 0901 234 567` hoặc `+84...`, cho phép bỏ trống hoặc chuẩn hóa định dạng SĐT hợp lệ.
- **Website chính thức (`website`):** Input `url`, gợi ý `https://company.vn`, tooltip giải thích *"Hệ thống so khớp trùng lặp theo tên miền chuẩn (bỏ qua http/https và www.)"*.

### §5.2 State Machine Ánh Xạ Lỗi `409 Conflict` & Thanh Tìm Kiếm Master
1. **Field-Level Inline Conflict Error Mapping:** Khi `PUT /api/v1/organization`, `POST /api/v1/admin/tenants`, hoặc `PUT /api/v1/admin/tenants/{id}` trả `HTTP 409`:
   - `ERR_TENANT_TAX_CODE_EXISTS` → bôi đỏ + gắn lỗi inline trực tiếp dưới input **Mã số thuế** + focus/scroll tới trường lỗi.
   - `ERR_TENANT_PHONE_EXISTS` → bôi đỏ + gắn lỗi inline trực tiếp dưới input **Số điện thoại**.
   - `ERR_TENANT_WEBSITE_EXISTS` → bôi đỏ + gắn lỗi inline trực tiếp dưới input **Website**.
   - `ERR_TENANT_SLUG_EXISTS` → bôi đỏ + gắn lỗi inline trực tiếp dưới input **Slug** (modal tạo/sửa tenant).
   - Luôn hiển thị thông báo thực từ server nếu là lỗi khác (`400`, `403`, `500`), **tuyệt đối không mock success fallback**.
2. **Master Owner Tenant List Search & Pagination:**
   - Khi role là Master Owner, danh sách tổ chức gọi `GET /api/v1/admin/tenants?page=&page_size=&search=` với ô tìm kiếm debounced (300ms) cho phép tra nhanh theo **Tên, Slug, MST, SĐT, Website**, kèm phân trang server-side (`PageResult`).
   - Card/Row mỗi tenant hiển thị các chip/metadata `MST`, `SĐT`, `Website` (khi có dữ liệu).

---

## §6. Chiến Lược Kiểm Thử & Tiêu Chí Nghiệm Thu

| Issue | Gate & Test Yêu Cầu |
|---|---|
| **DB-1** | Unit test domain (`NormalizeTaxCode`, `NormalizePhone`, `NormalizeWebsite`), handler/repo test cho `409 Conflict` từng mã `ERR_TENANT_*_EXISTS`, SQL pagination & search test `GET /api/v1/admin/tenants`, migration up/down test trên dữ liệu có trùng metadata (không dirty migration), `bash scripts/ci/verify_agents_rules.sh` & `go test -race ./internal/identity/...` |
| **DB-2** | Migration up/down idempotent trên DB có dữ liệu mẫu trùng ở `warehouse_stocks` / `message_reactions`, kiểm tra `pg_indexes` bảo toàn các partial unique index (`uq_channel_accounts_one_webchat`, `uq_payment_intents_pending_order`, `tenant_domains_one_primary_per_tenant`, `idx_products_public_plans`), xác nhận 11 index mới + 0 full duplicates, chạy `psql -v ON_ERROR_STOP=1 -f scripts/db/audit_indexes.sql` sạch không lỗi |
| **DB-3** | `omni-web-next`: `<= 350L/file`, `<= 10 useState`, đủ khóa i18n `vi`/`en`/`zh`, zero mock data, test ánh xạ lỗi `409`, pass `typecheck`, `pnpm test`, `pnpm run lint:ratchet`, `pnpm run build` |
| **DB-4** | `omni-web`: Vue 3.5 + Vuetify 4 (`hsLight`), `< 500L/SFC`, `:error-messages` ánh xạ `409`, `v-tooltip`, `OrgProfilePage.dom.spec.ts` / test pass, `pnpm run build` & `pnpm test` pass |
