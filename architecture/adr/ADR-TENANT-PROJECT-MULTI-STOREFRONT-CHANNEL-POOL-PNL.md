# ADR: Two-Tier Tenant → Project Architecture (Multi-Storefront, Channel Pool Role Separation & Project P&L)

- **Status:** Accepted
- **Date:** 2026-12-20
- **Scope:** `omni-core` (`identity`, `channel`, `deal`, `storefront`, `marketing`), `omni-web-next`, `omni-storefront`, and external verticals (`xskt24h`, `football`)
- **SSOT Location:** `omni-docs/architecture/adr/ADR-TENANT-PROJECT-MULTI-STOREFRONT-CHANNEL-POOL-PNL.md`
- **Related ADRs:**
  - [`ADR-001-storefront-surface.md`](./ADR-001-storefront-surface.md)
  - [`ADR-002-tenant-domain-resolution.md`](./ADR-002-tenant-domain-resolution.md)
  - [`ADR-CHANNEL-LIBRARY-FIRST-VS-CAMOUFOX.md`](./ADR-CHANNEL-LIBRARY-FIRST-VS-CAMOUFOX.md)
  - [`ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](./ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md)

---

## 1. Context & Problem Statement

The Omni Platform currently isolates every entity strictly at the `tenant_id` level, and treats `storefront`, `products`, `orders`, `channel_accounts`, `spy_targets`, and `social_seeding_tasks` as 1-to-1 with `tenant_id`.

In real operation, a single operator / company (**1 Tenant**) needs to:
1. **Launch and test multiple physical product lines / storefronts** (e.g., *Pin Nam Phương*, *Physical Product B*, *Physical Product C*) under one team, one CRM login, one shared inbox, and one consolidated P&L — without creating separate tenants or switching accounts repeatedly.
2. **Manage non-ecommerce verticals** (e.g., *XSKT24h*, *Football*) in the **same CRM / Marketing / P&L backoffice** while keeping their heavy core domain databases (`lottery`, `nakama`, crawlers) strictly **decoupled** from `omni_db`.
3. **Separate social account pools by operational role:**
   - **Seeding / Sales accounts** MUST be pinned strictly to a `project_id` so persona, wall history, proxy, and rate-limits never leak across niches (e.g., a battery-seeding account never comments on cosmetics).
   - **Crawler / Spy accounts** SHOULD be pooled at the `tenant_id` level (`project_id = NULL`, shared pool) to scrape Facebook Groups / TikTok keywords and route qualified posts/leads to the target `project_id` — isolating crawler checkpoint risk from real sales/CSKH accounts.
4. **Measure real P&L (Lãi / Lỗ) per Project and rolled up per Tenant:**
   - Revenue − COGS (`products.cost_price`) − Ad Spend − Seeding/Proxy/Operational Costs − Shipping/Refunds = Net Profit per Project, enabling fast scale/kill decisions on physical product tests.

---

## 2. Core Architectural Decisions

### 2.1. Four-Layer Separation Rule (What to Unify vs. What to Split)

| Layer | Decision | Rationale |
|---|---|---|
| **Core domain DB of non-ecommerce verticals** (`xskt24h`, `football`) | **Keep strictly separate** | High-burst crawlers/Nakama/lottery traffic must never contend with `omni_db` CRM/Chat. Push only business events (leads, revenue, ad spend) into `omni-core` via Webhook/API. |
| **CRM + Marketing + P&L DB (`omni_db`)** | **Unified Multi-Tenant + Project-scoped** | Single source of truth for customers, omnichannel inbox, marketing attribution, and cross-project P&L rollups. |
| **Admin Frontend (`omni-web-next`)** | **Single unified Admin UI with module gating by `project_type`** | Avoid duplicating Auth, RBAC, Chat, CRM, Marketing, and P&L UIs. Switching Project filters data and hides irrelevant modules (e.g., hide Catalog/Storefront on `media_portal` projects). |
| **Public Frontends (`omni-storefront`, `xskt24h` web, etc.)** | **Separate apps / deployments** | Independent SEO, performance profiles, UX, and release cycles. `omni-storefront` serves N `storefront`-type projects via `Host` → `(tenant_id, project_id)` resolution. |

---

### 2.2. Two-Tier Model: `Tenant` → `Project`

- **`Tenant` (Legal Entity / Owner / SaaS Security Boundary):**
  - Remains the **mandatory security & RLS boundary** across all BCs (`tenant_id` stays required everywhere).
  - Owns: Staff users, RBAC, shared CRM customer directory (enabling cross-sell visibility), shared Crawler Pool, and Tenant-wide consolidated P&L.
- **`Project` (Business Unit / Brand / Product Line inside a Tenant):**
  - New table `projects` (`000186+`):
    - `id uuid PRIMARY KEY`
    - `tenant_id uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE`
    - `code varchar(64) NOT NULL` (unique per `tenant_id`, slug format)
    - `name varchar(255) NOT NULL`
    - `project_type varchar(32) NOT NULL` — enum: `'storefront' | 'media_portal' | 'service' | 'custom'`
    - `is_default boolean NOT NULL DEFAULT false` (exactly 1 default project per tenant, auto-backfilled for all existing tenants)
    - `status varchar(24) NOT NULL DEFAULT 'active'` (`'active' | 'paused' | 'archived'`)
    - `enabled_modules jsonb NOT NULL DEFAULT '[]'` (e.g. `["crm","chat","marketing","pnl","catalog","orders","storefront"]` for `storefront`; `["crm","chat","marketing","pnl","integrations"]` for `media_portal`)
    - `metadata jsonb NOT NULL DEFAULT '{}'` (branding badge color, default currency, persona/AI notes)
    - `created_at / updated_at timestamptz`

**Zero-Breaking Additive Rollout Rule:**
- Every existing tenant gets an auto-backfilled `default` project (`is_default = true`, `project_type = 'storefront'`).
- All new `project_id` columns on existing tables are **nullable** (or backfilled to `default_project_id`), with query semantics:
  - `project_id` omitted / `all` → returns all rows for `tenant_id` (100% backward compatible with all existing API callers!).
  - `project_id = <uuid>` → filters strictly to that project.

---

### 2.3. Multi-Storefront Domain Resolution (`tenant_domains.project_id`)

- Migration `000139_tenant_domain_resolution.up.sql` already created `tenant_domains (id, tenant_id, domain, is_primary, verified_at)`.
- **Extension:** Add nullable `project_id uuid REFERENCES projects(id) ON DELETE SET NULL` to `tenant_domains`, `products`, `product_categories`, `storefront_orders`, and `storefront_configs` (payment/VAT/theme).
- **Resolution flow:**
  - Incoming `omni-storefront` request with `Host: sp-b.stonekitlabs.com` resolves `(tenant_id, project_id)` from `tenant_domains`.
  - Public catalog, theme, cart, and order creation automatically scope to `project_id` (falling back to the tenant's `is_default = true` project when `project_id IS NULL`).
  - Result: **1 Tenant can launch N independent physical-product storefronts** on N domains without creating new tenants.

---

### 2.4. Channel Account Pool Separation (`account_role` + `project_id`)

Add two fields to `channel_accounts` (`internal/channel/domain/account/channel_account.go`):
- `account_role varchar(24) NOT NULL DEFAULT 'sales'` — enum: `'sales' | 'seeding' | 'crawler' | 'hybrid'`
- `project_id uuid NULL REFERENCES projects(id) ON DELETE SET NULL`

**Strict Operational Invariants:**
1. **`seeding` and `sales` accounts** MUST belong to a specific `project_id` (or default project).
   - `SeedingHTTPHandler` (`POST /api/v1/social/posts/{id}/seeding`) and `SeedingAndMetricsWorker` MUST filter candidate seeding accounts by `tenant_id = $1 AND project_id = $2 AND account_role IN ('seeding', 'hybrid')`.
   - Prevents cross-niche persona leakage and protects brand trust.
2. **`crawler` accounts** live in the **Tenant Shared Pool** (`project_id IS NULL`, `account_role = 'crawler'`).
   - Used exclusively by `SpyHTTPHandler` / group-scan / TikTok crawler jobs.
   - Completely isolated from `sales`/`seeding` accounts so crawler checkpoints never disrupt live customer inbox sessions.
3. **Crawler Capacity Guidelines (Operational Reality):**
   - **Facebook Groups (Private/Joined):** Safe envelope is **3–5 new group joins/day/account** and **~30–60 active groups/account** with clean residential/4G proxy and staggered 2–6h crawl intervals.
     - 30–100 high-signal groups → **2–3 crawler accounts** suffice.
     - 200–500+ groups → require a **sharded crawler pool (8–15 accounts)** with automatic group reassignment on checkpoint (`crawler_pool_shard`).
     - Prefer lightweight public crawl for Public groups; reserve joined crawler accounts for Private groups.
   - **TikTok (Public videos/hashtags/comments):** **0–2 accounts (or guest session + rotating proxy)** suffice for broad discovery; dedicated accounts are only required for `seeding`/DM (`project_id`-scoped).

**End-to-End Spy → Seeding → Inbox → P&L Attribution Flow:**
1. `spy_targets` (`internal/marketing/interfaces/http/spy_handler.go`) gains `project_id uuid REFERENCES projects(id)`.
2. Tenant `crawler` pool scrapes assigned groups/keywords → stores `spy_posts` tagged with target's `project_id`.
3. `System One` (Laya on `105`) / keyword rules score buying intent → enqueues seeding/outreach tasks for that `project_id`.
4. `SeedingAndMetricsWorker` picks **only** `seeding` accounts of that `project_id` (with separate proxy + daily cap) to comment/engage.
5. Resulting inbound conversations inherit `channel_account.project_id` (badge visible in `/chat` unified inbox) → orders & revenue attribute to `project_id`.

---

### 2.5. Project & Tenant P&L (Lãi / Lỗ) Ledger

- Existing `products` (`internal/deal/domain/product/product_entity.go`) already tracks `cost_price int64` (COGS per unit).
- Introduce a lightweight, auditable **`pnl_entries`** ledger table (and automated order COGS/revenue aggregation):
  - `id, tenant_id, project_id (NULL = shared tenant overhead), entry_date, entry_type ('revenue' | 'cogs' | 'ad_spend' | 'seeding_proxy' | 'shipping_refund' | 'operating_cost' | 'external_revenue'), amount_vnd bigint, source ('manual' | 'order_auto' | 'webhook_external' | 'ads_sync'), reference_id, note, metadata, created_by, created_at`
- **P&L Formula per Project (and Tenant Rollup):**
  - `Gross Revenue` (completed `storefront_orders` + `external_revenue` webhooks from `xskt24h`/other verticals)
  - `− COGS` (unit `cost_price * qty` snapshot at order time)
  - `− Ad Spend` (FB/TikTok/Google ads input or synced)
  - `− Seeding / Proxy / Tooling Cost`
  - `− Shipping / COD / Refund Loss`
  - `− Allocated Shared Overhead` (optional tenant-level split)
  - `= Net Profit & Margin % & ROAS`
- **External Vertical Ingestion (`xskt24h`, `football`):**
  - Authenticated webhook/API endpoint `POST /api/v1/projects/{project_id}/ingest/events` accepting `lead`, `revenue`, `expense` events idempotently (`idempotency_key`), updating CRM contacts + `pnl_entries` without coupling external DBs into `omni_db`.

---

## 3. Phased Delivery Roadmap (Mapped to Sprint Issues)

| Phase | Goal | Backend (`omni-core`) | Frontend (`omni-web-next`) |
|---|---|---|---|
| **Phase 1** | **Project Entity & Multi-Storefront** | `projects` table + default backfill + CRUD API; `project_id` on `tenant_domains`, `products`, `storefront_orders`, `storefront_configs`; Host → `(tenant_id, project_id)` resolver | Project Switcher + Project Settings modal + sidebar module gating by `project_type` |
| **Phase 2** | **Channel Pool Role Separation & Spy→Seeding Routing** | `account_role` + `project_id` on `channel_accounts`; `project_id` on `spy_targets` & `social_seeding_tasks`; enforce project-scoped seeding pool & tenant-shared crawler pool + shard failover | Channel Account Role/Project selector + Project badges in `/chat` & `/marketing/spy` + Seeding Pool filter |
| **Phase 3** | **Project P&L & External Vertical Webhook** | `pnl_entries` ledger + order COGS snapshot + P&L summary/rollup API (per Project & Tenant); `POST /api/v1/projects/{id}/ingest/events` for `xskt24h`/external apps | Project & Tenant P&L Dashboard (Revenue, COGS, Ads, Proxy/Seeding, Net Profit, ROAS, manual cost entry & CSV export) |

---

## 4. Guardrails & Non-Goals

- **Non-Goal:** Migrating `xskt24h` (`lottery`, `nakama`) or `football` operational tables into `omni_db`. They remain separate DBs and only push business events to `omni-core`.
- **Non-Goal:** Replacing `tenant_id` with `project_id`. `tenant_id` remains the root security/isolation key on every table and query.
- **Backward Compatibility:** All existing API endpoints without `project_id` continue returning tenant-scoped data (or defaulting to `is_default = true` on writes).
