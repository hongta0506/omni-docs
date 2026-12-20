# Storefront Corpus Import Runbook (Hướng A)

## 1. Seed Master Tenant (`content_pages` & `content_posts`)

### Local Master Workspace (`00000000-0000-0000-0000-000000000001`)

1. **Dry-run (plan only, zero writes):**
   ```bash
   go run ./cmd/import-wordpress \
     --corpus-dir /mnt/data/Company/Admatrix/omni-storefront/content/corpus \
     --tenant-id 00000000-0000-0000-0000-000000000001 \
     --dry-run
   ```

2. **Apply to Postgres:**
   ```bash
   go run ./cmd/import-wordpress \
     --corpus-dir /mnt/data/Company/Admatrix/omni-storefront/content/corpus \
     --tenant-id 00000000-0000-0000-0000-000000000001 \
     --apply
   ```

3. **Verify idempotency (second `--apply` must report `inserted: 0, updated: 0`):**
   ```bash
   go run ./cmd/import-wordpress \
     --corpus-dir /mnt/data/Company/Admatrix/omni-storefront/content/corpus \
     --tenant-id 00000000-0000-0000-0000-000000000001 \
     --apply
   ```

### Staging Tenant (`5905a7aa-b66a-4904-a467-81365e19e99a`)

```bash
go run ./cmd/import-wordpress \
  --corpus-dir /path/to/omni-storefront/content/corpus \
  --tenant-id 5905a7aa-b66a-4904-a467-81365e19e99a \
  --database-url "$STAGING_DATABASE_URL" \
  --apply
```

---

## 2. Safe Cleanup of Empty Duplicate Local Tenant (`c42323ad-eb1b-42f7-af5b-195451cd8030`)

Before archiving or deleting the duplicate `pinnamphuong` local tenant (`c42323ad-eb1b-42f7-af5b-195451cd8030`), assert `0` rows across products, orders, conversations, and content:

```sql
SELECT
  (SELECT COUNT(*) FROM products WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030') AS products_cnt,
  (SELECT COUNT(*) FROM orders WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030') AS orders_cnt,
  (SELECT COUNT(*) FROM conversations WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030') AS conversations_cnt,
  (SELECT COUNT(*) FROM content_pages WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030') AS content_pages_cnt,
  (SELECT COUNT(*) FROM content_posts WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030') AS content_posts_cnt;
```

Only if **all 5 counts equal `0`**, archive/delete inside a transaction:

```sql
BEGIN;
DELETE FROM tenants
WHERE id = 'c42323ad-eb1b-42f7-af5b-195451cd8030'
  AND NOT EXISTS (SELECT 1 FROM products WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030')
  AND NOT EXISTS (SELECT 1 FROM orders WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030')
  AND NOT EXISTS (SELECT 1 FROM conversations WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030')
  AND NOT EXISTS (SELECT 1 FROM content_pages WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030')
  AND NOT EXISTS (SELECT 1 FROM content_posts WHERE tenant_id = 'c42323ad-eb1b-42f7-af5b-195451cd8030');
COMMIT;
```
