# Multi-Project / Multi-Storefront End-to-End Wiring Specification

- **Status:** Draft (Architecture Approved; Wiring Pending)
- **Date:** 2026-12-27
- **Scope:** `omni-core-clean` (`identity`, `channel`, `deal`, `storefront`, `marketing`, `finance`), `omni-web-next`, `omni-storefront`, `omni_db`
- **SSOT Location:** `omni-docs/architecture/MULTI-PROJECT-MULTI-STOREFRONT-WIRING-SPEC.md`
- **Parent ADR:** [`ADR-TENANT-PROJECT-MULTI-STOREFRONT-CHANNEL-POOL-PNL.md`](./adr/ADR-TENANT-PROJECT-MULTI-STOREFRONT-CHANNEL-POOL-PNL.md)
- **Related ADRs:**
  - [`ADR-001-storefront-surface.md`](./adr/ADR-001-storefront-surface.md)
  - [`ADR-002-tenant-domain-resolution.md`](./adr/ADR-002-tenant-domain-resolution.md)
  - [`ADR-003-php-storefront-kiotviet-webchat-plugin.md`](./adr/ADR-003-php-storefront-kiotviet-webchat-plugin.md)
  - [`ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](./adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md)

---

## 1. Executive Summary

The **Two-Tier `Tenant → Project` model** (1 Tenant containing multiple Projects, where each `storefront`-type Project serves its own domain and storefront) is **already designed and partially implemented at the DB & overlay layer**, **but is NOT yet wired end-to-end** across `resolve-host`, `omni-storefront`, core storefront/deal handlers, and main CRM Admin pages.

| Layer | Current Status (Verified 2026-12-27) | Ready for Production Multi-Storefront? |
|---|---|---|
| **Architecture ADR** | Accepted (`ADR-TENANT-PROJECT-MULTI-STOREFRONT-CHANNEL-POOL-PNL.md`) | Yes |
| **Database Schema (`omni_db`)** | `projects` table + `project_id` on 13 tables (`000186`–`000190`). Missing on 5 content/brand/combo/location tables. **`tenant_domains` on prod `.105` has `0 rows`.** | Partial |
| **Domain → Project Resolver (`omni-core`)** | `DomainProjectResolver.ResolveHost` exists in `internal/identity/infrastructure/postgres/domain_project_resolver.go`, **but is NOT called by `GET /api/v1/internal/storefront/resolve-host`**. | No |
| **Core BC Handlers (`omni-core`)** | `internal/storefront/` and `internal/deal/` have **0 references** to `project_id`; all public catalog, order, payment, and VAT APIs are strictly `tenant_id`-scoped. | No |
| **Storefront (`omni-storefront`)** | `src/lib/tenant-resolver.ts` resolves `tenantId` from `resolve-host`, **0 references** to `project_id` / `projectId` in `src/`. | No |
| **CRM Admin (`omni-web-next`)** | `useProjectStore` + `ProjectSwitcher` (`top-nav.tsx`) + 5 overlay/settings/P&L panels exist, **but main pages (Products, Categories, Brands, Combos, Orders, Content/Banners, Chat Inbox, Analytics) do NOT filter by `activeProjectId`**. | Partial |

---

## 2. Current State Inventory (Verified Code & DB Audit)

### 2.1. Database Schema (`omni-core-clean/pkg/migrate/migrations/000186`–`000190`)

Existing migrations already applied:
- `000186_identity_projects.{up,down}.sql` — creates `projects` table (`id`, `tenant_id`, `code`, `name`, `project_type`, `is_default`, `status`, `enabled_modules`, `metadata`).
- `000187_storefront_deal_project_scoping.{up,down}.sql` — adds nullable `project_id` + index `(tenant_id, project_id)` + default-project backfill on:
  1. `tenant_domains`
  2. `products`
  3. `product_categories`
  4. `storefront_orders`
  5. `payment_method_configs`
  6. `storefront_vat_configs`
- `000188_channel_account_role_project.{up,down}.sql` — adds `account_role` + `project_id` on `channel_accounts`.
- `000189_marketing_spy_and_seeding_project_scoping.{up,down}.sql` — adds `project_id` on `spy_posts`, `social_posts`, `social_seeding_tasks`, `competitor_targets`.
- `000190_finance_pnl_and_project_ingest.{up,down}.sql` — creates `pnl_entries` & `project_ingest_keys` with `project_id`.

**Total tables with `project_id` on prod DB `.105`: 13 tables.**

**Tables MISSING `project_id` (must be added in migration `000215+`):**
1. `brands`
2. `product_combos`
3. `storefront_content_blocks`
4. `storefront_content_pages`
5. `storefront_locations`

**Data gap on prod DB `.105`:**
- `tenant_domains` currently has **0 rows**, so `DomainProjectResolver.ResolveHost` cannot resolve any live domain until storefront hostnames are seeded.

> **Note on migration directory convention:** Live migrations run from `omni-core-clean/pkg/migrate/migrations/` (latest as of 2026-12-27 is `000214_create_pinned_messages`). Always place new migrations there.

### 2.2. Backend (`omni-core-clean`)

**Existing Project-aware files:**
- `internal/identity/domain/project/project.go`
- `internal/identity/infrastructure/postgres/project_repository.go`
- `internal/identity/infrastructure/postgres/domain_project_resolver.go` (`DomainProjectResolver.ResolveHost(ctx, rawHost) (*projdom.HostResolution, error)`)
- `internal/identity/interfaces/http/project_handler.go`
- `internal/identity/interfaces/http/project_domains_handler.go`
- `internal/identity/interfaces/http/project_channel_marketing_handler.go`
- `internal/finance/interfaces/http/project_ingest_handler.go`

**Gaps identified:**
1. **`GET /api/v1/internal/storefront/resolve-host`**
   - Handler: `internal/channel/interfaces/http/webchat_public_config_handler.go` (`PublicConfigHandler.ResolveHost`, route at line 36).
   - DTO: `internal/channel/application/webchat/service.go` lines 540–545:
     ```go
     type HostResolution struct {
         TenantID       string `json:"tenantId"`
         SiteKey        string `json:"siteKey"`
         WebchatEnabled bool   `json:"webchatEnabled"`
         PrimaryOrigin  string `json:"primaryOrigin"`
     }
     ```
   - **Missing:** `projectId` (and optional `projectCode`, `projectType`). It never delegates to `DomainProjectResolver`.
2. **Core BC handlers (`internal/storefront/` and `internal/deal/`)**
   - Zero references to `project_id`.
   - Public catalog queries (products, categories, brands, combos, content blocks/pages, locations), checkout/order creation, payment configs, and VAT configs only filter by `tenant_id`.

### 2.3. Storefront (`omni-storefront`)

- `src/lib/tenant-resolver.ts` calls `GET /api/v1/internal/storefront/resolve-host?origin=...` with internal secret header and caches `TenantResolution` for `60_000ms`.
- Current `TenantResolution` type (lines 15–22):
  ```ts
  export type TenantResolution = {
    tenantId: string;
    siteKey: string | null;
    webchatEnabled: boolean | null;
    primaryOrigin: string;
    origin: string;
    source: "resolve-host" | "env-fallback";
  };
  ```
- **Missing:** `projectId` field in `TenantResolution`, and zero forwarding of `projectId` to catalog/config/cart/order/search API calls.

### 2.4. CRM Admin (`omni-web-next`)

- **Existing store:** `src/stores/project-store.ts` (`useProjectStore`, persists `omni.activeProjectId` in `localStorage`, defaults to `'all'`).
- **Existing consumers (only 5 components + store itself):**
  1. `src/components/projects/project-switcher.tsx` (mounted in `top-nav.tsx`)
  2. `src/components/layout/nav-panel/use-nav-panel.ts` (module gating)
  3. `src/components/projects/projects-settings-workspace.tsx`
  4. `src/components/projects/project-catalog-orders-panel.tsx`
  5. `src/components/pnl/pnl-dashboard-workspace.tsx`
- **NOT wired yet (main CRM Admin screens):**
  - Products (`/products`)
  - Categories (`/products/categories`)
  - Brands (`/products/brands`)
  - Combos / Bundles
  - Orders (`/orders`)
  - Storefront Content / Banners / News / Locations
  - Chat Inbox (`/chat`)
  - Analytics / Dashboard

---

## 3. Target End-to-End Architecture

### 3.1. Public Storefront Resolution & Request Flow

```mermaid
sequenceDiagram
    participant B as Browser (brand-b.com)
    participant SF as omni-storefront (Edge/SSR)
    participant CH as omni-core /resolve-host
    participant ID as DomainProjectResolver (tenant_domains)
    participant API as omni-core Storefront/Deal APIs
    participant DB as omni_db

    B->>SF: GET /san-pham/... (Host: brand-b.com)
    SF->>CH: GET /api/v1/internal/storefront/resolve-host?origin=https://brand-b.com
    CH->>ID: ResolveHost(ctx, "brand-b.com")
    ID->>DB: SELECT td.tenant_id, COALESCE(td.project_id, p.id), p.code, p.project_type
    DB-->>ID: (tenant_id, project_id)
    ID-->>CH: HostResolution
    CH-->>SF: { tenantId, projectId, projectCode, projectType, siteKey, webchatEnabled, primaryOrigin }
    Note over SF: Cache keyed by normalized origin (TTL 60s)
    SF->>API: GET /api/v1/public/storefront/products?project_id=<projectId>
    API->>DB: WHERE tenant_id = $1 AND (project_id = $2 OR $2 IS NULL)
    DB-->>API: Scoped catalog for Brand B
    API-->>SF: Response
    SF-->>B: Render Brand B storefront (theme, banners, catalog, cart, chat widget)
```

### 3.2. CRM Admin Scoping Flow

```mermaid
flowchart LR
    PS["ProjectSwitcher (top-nav.tsx)"] -->|setActiveProjectId| ST["useProjectStore (activeProjectId: 'all' | uuid)"]
    ST --> NAV["use-nav-panel (enabled_modules gating)"]
    ST --> PROD["Products / Categories / Brands / Combos"]
    ST --> ORD["Orders / Payment / VAT Config"]
    ST --> CMS["Banners / Pages / News / Locations"]
    ST --> CHAT["Chat Inbox (filter by project_id + badge)"]
    ST --> PNL["P&L Dashboard & Analytics"]
    PROD & ORD & CMS & CHAT & PNL -->|"?project_id=<uuid> (omit if 'all')"| API["omni-core HTTP Handlers"]
    API -->|"WHERE tenant_id = $1 AND ($2 = '' OR project_id = $2)"| DB[("omni_db")]
```

### 3.3. Attribution Flow (Channel → Chat → Order → P&L)

1. Each storefront webchat widget carries its project's `siteKey` (or `origin`), resolved to `(tenant_id, project_id)`.
2. Each `channel_account` with `account_role IN ('sales', 'seeding', 'hybrid')` is pinned to a `project_id`. (`crawler` accounts keep `project_id IS NULL` in the tenant-shared pool.)
3. Inbound conversations inherit `project_id` from either the webchat origin/siteKey or `channel_account.project_id`.
4. Orders created from a storefront or from a conversation stamp `storefront_orders.project_id`.
5. Automated P&L entries (`revenue`, `cogs`) inherit `storefront_orders.project_id`, rolling up cleanly per Project and per Tenant.

---

## 4. API & Data Contracts

### 4.1. `GET /api/v1/internal/storefront/resolve-host`

**Auth:** `X-Omni-Internal-Secret: <OMNI_INTERNAL_WEBHOOK_SECRET>` (unchanged).

**Updated JSON response (backward-compatible additive fields):**

```json
{
  "tenantId": "01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee",
  "projectId": "7f3c9f10-0000-4000-8000-000000000001",
  "projectCode": "pin-nam-phuong",
  "projectType": "storefront",
  "siteKey": "pk_live_...",
  "webchatEnabled": true,
  "primaryOrigin": "https://pinnamphuong.com"
}
```

**Fallback semantics:**
- If `tenant_domains.project_id` is `NULL`, return the tenant's `is_default = true` project.
- If a tenant has no row in `tenant_domains` yet (e.g. legacy `allowed_origins` match), fall back to the tenant's `is_default = true` project and log a structured warning so operators seed `tenant_domains`.

### 4.2. `omni-storefront` `TenantResolution` Type

```ts
export type TenantResolution = {
  tenantId: string;
  projectId: string | null;
  projectCode?: string | null;
  projectType?: string | null;
  siteKey: string | null;
  webchatEnabled: boolean | null;
  primaryOrigin: string;
  origin: string;
  source: "resolve-host" | "env-fallback";
};
```

### 4.3. Query & Write Semantics (Zero-Breaking Additive Rule)

| Operation | `project_id` omitted or `'all'` | `project_id = <uuid>` |
|---|---|---|
| **GET (List / Read in CRM Admin)** | Returns all rows for `tenant_id` (100% backward compatible). | Filters strictly to `tenant_id = $1 AND project_id = $2`. |
| **GET (Public Storefront)** | Falls back to tenant's `is_default = true` project (never leaks other projects' rows). | Filters strictly to `tenant_id = $1 AND project_id = $2`. |
| **POST (Create)** | Resolves & stamps tenant's `is_default = true` project ID. | Validates `project_id` belongs to `tenant_id` (reject `404`/`403` otherwise) and stamps it. |
| **PUT / PATCH (Update)** | Preserves existing `project_id` (never silently clears it to `NULL`). | Updates only if `project_id` belongs to `tenant_id`. |

> **Contract gate reminder:** Whenever adding or modifying Go HTTP routes in `omni-core-clean`, also update `omni-web-next/scripts/omni-core-routes.json` **without** the `/api/v1` prefix and verify `node scripts/contract-route-audit.mjs --gate`.

---

## 5. Database Migration Blueprint (`000215+`)

Place in `omni-core-clean/pkg/migrate/migrations/000215_storefront_content_project_scoping.{up,down}.sql`:

```sql
-- 000215_storefront_content_project_scoping.up.sql
-- Add nullable project_id to remaining storefront/catalog tables and backfill with default project.

ALTER TABLE brands
    ADD COLUMN IF NOT EXISTS project_id uuid NULL REFERENCES projects(id) ON DELETE SET NULL;
CREATE INDEX IF NOT EXISTS idx_brands_tenant_project
    ON brands (tenant_id, project_id);

ALTER TABLE product_combos
    ADD COLUMN IF NOT EXISTS project_id uuid NULL REFERENCES projects(id) ON DELETE SET NULL;
CREATE INDEX IF NOT EXISTS idx_product_combos_tenant_project
    ON product_combos (tenant_id, project_id);

ALTER TABLE storefront_content_blocks
    ADD COLUMN IF NOT EXISTS project_id uuid NULL REFERENCES projects(id) ON DELETE SET NULL;
CREATE INDEX IF NOT EXISTS idx_storefront_content_blocks_tenant_project
    ON storefront_content_blocks (tenant_id, project_id);

ALTER TABLE storefront_content_pages
    ADD COLUMN IF NOT EXISTS project_id uuid NULL REFERENCES projects(id) ON DELETE SET NULL;
CREATE INDEX IF NOT EXISTS idx_storefront_content_pages_tenant_project
    ON storefront_content_pages (tenant_id, project_id);

ALTER TABLE storefront_locations
    ADD COLUMN IF NOT EXISTS project_id uuid NULL REFERENCES projects(id) ON DELETE SET NULL;
CREATE INDEX IF NOT EXISTS idx_storefront_locations_tenant_project
    ON storefront_locations (tenant_id, project_id);

-- Backfill existing rows to each tenant's default project
UPDATE brands b
   SET project_id = p.id
  FROM projects p
 WHERE p.tenant_id = b.tenant_id AND p.is_default = true AND b.project_id IS NULL;

UPDATE product_combos pc
   SET project_id = p.id
  FROM projects p
 WHERE p.tenant_id = pc.tenant_id AND p.is_default = true AND pc.project_id IS NULL;

UPDATE storefront_content_blocks scb
   SET project_id = p.id
  FROM projects p
 WHERE p.tenant_id = scb.tenant_id AND p.is_default = true AND scb.project_id IS NULL;

UPDATE storefront_content_pages scp
   SET project_id = p.id
  FROM projects p
 WHERE p.tenant_id = scp.tenant_id AND p.is_default = true AND scp.project_id IS NULL;

UPDATE storefront_locations sl
   SET project_id = p.id
  FROM projects p
 WHERE p.tenant_id = sl.tenant_id AND p.is_default = true AND sl.project_id IS NULL;
```

**Operational note — seed `tenant_domains` on prod DB `.105`:**
Before enabling strict `project_id` resolution on public storefront endpoints, insert verified primary and `www` hostnames into `tenant_domains` mapped to each tenant's active `project_id` (and mark one `is_primary = true` per project/tenant).

**Separate housekeeping note:**
`omni-core-clean/migrations/000154_add_conversation_message_perf_indexes.{up,down}.sql` currently sits outside `pkg/migrate/migrations/` (though the 4 indexes were already applied `CONCURRENTLY` on local and `.105`). Mirror it into `pkg/migrate/migrations/` when convenient so fresh DB bootstraps include those indexes automatically.

---

## 6. Repo-by-Repo Implementation Checklist (Recommended Order)

### Step 1: `omni-core-clean` — Wire `projectId` into `resolve-host`
- [ ] Extend `webchat.HostResolution` in `internal/channel/application/webchat/service.go` with `ProjectID`, `ProjectCode`, `ProjectType`.
- [ ] Inject `DomainProjectResolver` (via an interface to keep BC decoupling clean) into `PublicConfigHandler` / `webchat.Service.ResolveHost`.
- [ ] Fall back to the tenant's `is_default = true` project when `tenant_domains` has no `project_id` or no row yet.
- [ ] Add unit tests covering: exact host match, `www.` fallback, `project_id IS NULL` fallback to default project, unknown host `404`.
- [ ] Seed real storefront domains into `tenant_domains` on local and prod DB `.105`.

### Step 2: `omni-storefront` — Propagate `projectId`
- [ ] Add `projectId`, `projectCode`, `projectType` to `TenantResolution` in `src/lib/tenant-resolver.ts`.
- [ ] Forward `X-Omni-Project-Id` header or `?project_id=` query parameter in server API fetchers for:
  - Products & search
  - Categories & brands
  - Combos
  - Content blocks (banners/sliders), news/pages, store locations
  - Cart, checkout, payment config, VAT config
- [ ] Include `projectId` (or normalized `origin`) in all Next.js fetch cache tags / ISR revalidation keys so two projects never collide in cache.
- [ ] Add optional `NEXT_PUBLIC_DEFAULT_PROJECT_ID` / env fallback only for local dev.

### Step 3: `omni-core-clean` — Scope Core Storefront, Deal & RAG
- [ ] Add migration `000215_storefront_content_project_scoping.{up,down}.sql` and apply to local + `.105`.
- [ ] Add a shared helper for validating `(tenant_id, project_id)` ownership (`ErrProjectNotFoundOrForbidden`).
- [ ] Update repositories & HTTP handlers in `internal/storefront/` and `internal/deal/`:
  - Filter reads by `project_id` when supplied (public APIs default to `is_default = true` project if omitted; admin APIs return all tenant rows if omitted/`all`).
  - Stamp `project_id` on writes (create product, category, brand, combo, order, content block/page, location, payment/VAT config).
- [ ] Tag `kb.catalog.sync` events and RAG chunk metadata with `project_id` so AI auto-reply only retrieves products/stock belonging to the storefront project where the customer is chatting.
- [ ] Ensure `storefront_orders.project_id` flows into `pnl_entries` for order revenue/COGS.

### Step 4: `omni-web-next` — Wire Main CRM Admin Pages to `useProjectStore`
- [ ] Subscribe to `const activeProjectId = useProjectStore((s) => s.activeProjectId)` and pass `project_id` (omitting when `'all'`) on:
  - Products list & create/edit drawer
  - Categories list & create/edit
  - Brands list & create/edit
  - Combos list & create/edit
  - Orders list & detail
  - Storefront Content (banners, sliders, pages, news, locations)
  - Chat Inbox (filter conversations + show project badge when `'all'` is selected)
  - Analytics / Dashboard KPIs
- [ ] Include `activeProjectId` in SWR/React Query keys or `useEffect` dependency arrays so switching projects immediately refetches without stale data.
- [ ] When creating a new record while `activeProjectId === 'all'`, show an explicit Project selector defaulting to the tenant's `is_default = true` project.
- [ ] Update `scripts/omni-core-routes.json` if any new routes are added.

---

## 7. Security, Caching & Operational Guardrails

1. **Tenant Isolation Is Never Weakened:**
   - Every SQL query MUST still include `WHERE tenant_id = $1`. `project_id` is strictly a secondary scope inside a tenant.
   - Never trust a client-supplied `project_id` without verifying it belongs to the authenticated `tenant_id`.
2. **Cache Key Partitioning:**
   - Any Redis, in-memory, CDN, or Next.js ISR cache for catalog/theme/content/payment/VAT responses MUST include `project_id` (or `host`) in its key.
3. **Zero Cross-Project AI Leakage:**
   - Webchat AI RAG retrieval MUST filter knowledge chunks by `(tenant_id, project_id)` once chunks are backfilled with `project_id`.
   - Before backfill finishes, default chunks belong to `is_default = true` project.
4. **Backward Compatibility & Rollback:**
   - Existing single-storefront tenants continue working identically with `activeProjectId === 'all'` and `is_default = true`.
   - Migration `000215` is strictly additive (`NULL`-able FK columns with `ON DELETE SET NULL`), so rollback does not break old binaries.
5. **Channel Pool Invariant:**
   - `sales` / `seeding` accounts remain pinned to a `project_id`.
   - `crawler` accounts stay in the tenant shared pool (`project_id IS NULL`) to isolate checkpoint risk.

---

## 8. Verification Matrix

| Check | Command / Verification | Expected Result |
|---|---|---|
| **DB Schema** | Query `information_schema.columns` for `project_id` on all 18 target tables | 18/18 tables present with `(tenant_id, project_id)` index |
| **Domain Seed** | `SELECT tenant_id, project_id, domain, is_primary FROM tenant_domains;` | Every live storefront domain mapped to a valid `project_id` |
| **Resolve Host API** | `GET /api/v1/internal/storefront/resolve-host?origin=https://<domain-b>` | Returns Brand B's `tenantId` AND `projectId` (same `tenantId`, distinct `projectId` from Brand A) |
| **Public Catalog Isolation** | Request products on `domain-a` vs `domain-b` | Zero cross-project product, banner, combo, or payment/VAT leakage |
| **Cross-Tenant Spoof** | Send Tenant A JWT + Tenant B `project_id` | Rejected with `403`/`404` |
| **CRM Switcher UX** | Switch `ProjectSwitcher`: `All` → `Project A` → `Project B` | Products, Orders, Content, Chat, P&L update cleanly with no stale cache |
| **Order → P&L Attribution** | Place order on `domain-b` | `storefront_orders.project_id = Project B`; P&L rolls into Project B and Tenant total |
| **Contract Gate** | `node scripts/contract-route-audit.mjs --gate` (in `omni-web-next`) | PASS (no unregistered routes) |
| **Template Isolation** | Set Project A = `battery-industrial`, Project B = `retail-minimal` | Same codebase renders two distinct RSC layouts & themes strictly per host |
| **Per-Host SEO Endpoints** | `curl https://<domain-b>/robots.txt`, `/sitemap.xml`, `/llms.txt` | Only Brand B's `primaryOrigin`, products, categories, pages, and FAQ/brand facts appear |
| **Canonical & JSON-LD** | Inspect `<head>` & `<script type="application/ld+json">` on both domains | Canonical matches current `primaryOrigin`; valid `Product` / `Organization` / `BreadcrumbList` / `FAQPage` |

---

## 9. Multi-Repo Storefront Template Strategy, SEO & GEO Architecture

### 9.1. Deployment Strategy Decision (Updated 2026-12-27)

**Decision:** Prefer **1 repository per distinct storefront / project type** (clone from a clean starter repo when launching a new e-com or vertical site), rather than stuffing all unrelated templates into a single `omni-storefront` repo.

**Why this works cleanly with `Tenant → Project`:**
- **Zero backend change:** Every cloned repo (whether full e-com, landing page, or custom vertical) connects to the **same `omni-core`** via `GET /api/v1/internal/storefront/resolve-host` → `(tenantId, projectId, primaryOrigin)` and scopes every API call with `project_id`.
- **Isolated builds & styles:** Each repo has its own CSS, fonts, dependencies, CI/CD, and deploy lifecycle — a bug or heavy library in Project B never slows down or breaks Project A.
- **No accidental cross-project leak:** Static assets, theme CSS, and custom landing sections stay physically isolated per repo.
- **Optional fallback:** Multiple very similar e-com shops *can* still share one deployed `omni-storefront` instance if desired (`resolve-host` supports both 1-app-N-domains and 1-repo-1-domain identically).

**Guardrail when cloning repos:**
- Immediately replace any brand-specific env/defaults (`NEXT_PUBLIC_SITE_URL`, `siteKey`, logo, `seo_config`) and never copy hardcoded `.json` fallback corpora or another project's domain into the cloned repo.
- Keep **API contracts** (`resolve-host`, catalog, cart, order, webchat, `kb.catalog.sync`) versioned and driven by `omni-core` so cloned repos stay thin UI shells.

### 9.2. Data Model Extension on `projects` (Additive)

Extend `projects` (or keep inside a separate migration `000216_projects_template_and_seo.{up,down}.sql`):

```sql
ALTER TABLE projects
    ADD COLUMN IF NOT EXISTS template_key varchar(64) NOT NULL DEFAULT 'storefront-default',
    ADD COLUMN IF NOT EXISTS theme_config jsonb NOT NULL DEFAULT '{}'::jsonb,
    ADD COLUMN IF NOT EXISTS seo_config jsonb NOT NULL DEFAULT '{}'::jsonb;

CREATE INDEX IF NOT EXISTS idx_projects_tenant_template
    ON projects (tenant_id, template_key);
```

**Recommended JSONB shapes:**

- `theme_config`:
  ```json
  {
    "brandName": "Pin Nam Phương",
    "logoUrl": "/api/v1/media/files/...",
    "faviconUrl": "/api/v1/media/files/...",
    "primaryColor": "#0f172a",
    "accentColor": "#dc2626",
    "fontFamily": "Inter",
    "headerVariant": "mega-menu",
    "heroVariant": "slider-with-quick-finder"
  }
  ```
- `seo_config`:
  ```json
  {
    "siteTitleTemplate": "%s | Pin Nam Phương",
    "defaultTitle": "Pin Nam Phương — Pin Maxell, Panasonic Chính Hãng",
    "defaultDescription": "Nhà phân phối pin chính hãng có hóa đơn VAT...",
    "ogImageUrl": "/api/v1/media/files/...",
    "robotsIndex": true,
    "googleSiteVerification": "",
    "organization": {
      "legalName": "CÔNG TY TNHH TM DV Pin Nam Phương",
      "phone": "+84931313979",
      "email": "contact@pinnamphuong.com",
      "sameAs": ["https://facebook.com/...", "https://zalo.me/..."]
    },
    "geo": {
      "enabled": true,
      "brandSummary": "Chuyên phân phối pin đồng hồ, pin remote xe máy, pin công nghiệp chính hãng...",
      "serviceAreas": ["TP.HCM", "Toàn quốc"],
      "warrantyPolicy": "Đổi trả 1-1 nếu lỗi nhà sản xuất...",
      "shippingPolicy": "Miễn phí vận chuyển đơn từ 150.000đ..."
    }
  }
  ```

### 9.3. `resolve-host` Additive Projection for Template & SEO

Extend `HostResolution` (Section 4.1) so `omni-storefront` resolves **both** project scope and template/brand metadata in one cached round-trip (TTL 60s):

```json
{
  "tenantId": "...",
  "projectId": "...",
  "projectCode": "pin-nam-phuong",
  "projectType": "storefront",
  "templateKey": "battery-industrial",
  "siteKey": "pk_live_...",
  "webchatEnabled": true,
  "primaryOrigin": "https://pinnamphuong.com"
}
```

### 9.4. `omni-storefront` Template Registry (Config-Driven RSC)

Organize templates under `src/templates/<template_key>/` with a single registry map:

```ts
// src/templates/registry.ts
export type StorefrontTemplateKey =
  | "storefront-default"
  | "battery-industrial"
  | "retail-minimal"
  | "landing-single-product";

export interface StorefrontTemplate {
  key: StorefrontTemplateKey;
  HomeView: ComponentType<HomeViewProps>;
  CategoryView: ComponentType<CategoryViewProps>;
  ProductDetailView: ComponentType<ProductDetailViewProps>;
  Header: ComponentType<HeaderProps>;
  Footer: ComponentType<FooterProps>;
}
```

**Mandatory SEO/GEO Contract (enforced OUTSIDE templates in shared App Router layouts/routes):**
1. **Shared Metadata Builder** (`src/lib/seo/metadata.ts`): generates `<title>`, `description`, `openGraph`, `twitter`, `alternates.canonical` strictly from `resolution.primaryOrigin` + `project.seo_config`. Templates CANNOT accidentally hardcode another brand's domain or OG tags.
2. **Shared JSON-LD Injector** (`src/lib/seo/jsonld.tsx`): emits validated Schema.org graphs per page type:
   - Homepage: `Organization` + `WebSite` (`SearchAction`) + `LocalBusiness` (from `storefront_locations` scoped by `project_id`).
   - Category page: `CollectionPage` + `BreadcrumbList`.
   - Product detail page: `Product` (SKU, brand, image URLs, `Offer` with live VND price & `InStock`/`OutOfStock` availability) + `BreadcrumbList` + optional `FAQPage`.
   - News/guide page: `Article` (`datePublished`, `dateModified`, `author`, `image`).
3. **Per-Host Crawler Endpoints (Dynamic Route Handlers):**
   - `GET /robots.txt`: generates `Sitemap: ${primaryOrigin}/sitemap.xml` and respects `seo_config.robotsIndex`.
   - `GET /sitemap.xml`: queries ONLY active products, categories, combos, news, and static pages belonging to `(tenantId, projectId)`.
   - `GET /llms.txt` & `GET /llms-full.txt` (**GEO**): serves clean Markdown summary of the brand, policies, categories, top SKUs with specs/price/stock/URL, and compatibility FAQs — strictly scoped to `projectId`.
4. **Semantic & Performance Guardrails Inside Every Template:**
   - Exactly one `<h1>` per page.
   - Explicit image `width`/`height` or `aspect-*` (prevent CLS) and `priority` on the hero LCP image only.
   - Never inject arbitrary merchant HTML into `<head>` or render critical product description/specs only after client-side hydration.

### 9.5. Multi-Storefront Duplicate Content Guardrail (Crucial for SEO)

When **1 Tenant runs multiple storefronts** with separate domains (`domain-a.com`, `domain-b.com`):
- **Distinct product lines / niches** (recommended): each project owns its own `products`, `categories`, `pages`, `news` → zero duplicate content risk; each domain builds independent topical authority and GEO citation trust.
- **Overlapping SKUs across two domains**:
  - Give the secondary storefront unique product titles, descriptions, and FAQ copy (do NOT copy-paste identical HTML verbatim across domains).
  - Or explicitly set `canonical` to the primary authoritative domain if the second site is only a campaign landing page (or set `robotsIndex: false` for short-lived ad-testing landing projects).

### 9.6. When to Add Template & SEO/GEO Fields (Recommended Sequence)

1. **Now (with Step 1–3 of Section 6):** Add `template_key`, `theme_config`, `seo_config` on `projects` + return `templateKey` in `resolve-host` + keep metadata/JSON-LD/`robots.txt`/`sitemap.xml`/`llms.txt` **outside** individual templates.
2. **Next:** Start with **2 clean templates** (`storefront-default` + `battery-industrial` extracted from current Pin Nam Phương layout) before expanding to `retail-minimal` or `landing-single-product`.
3. **Later (CRM Admin UI):** Add a **Template & SEO/GEO** tab inside `projects-settings-workspace.tsx` so operators can pick a template, preview colors/logo, edit brand summary/policies for `/llms.txt`, and verify sitemap/schema health per project.
