# Project KPI, Pacing, Attribution & Multi-Platform P&L Spec

- **Status:** Draft (Approved direction — 2026-12-31)
- **Repos:** `omni-core-clean` (Go API, migrations, workers), `omni-web-next` (CRM Admin UI)
- **Existing Foundation:** `internal/finance/domain/pnl` (`pnl_entries` with `project_id`), `GET/POST /api/v1/pnl/entries`, `GET /api/v1/pnl/summary`, `PNLDashboardWorkspace` in `omni-web-next`.

---

## 1. Goals

1. **Monthly → Weekly → Daily KPI pacing:** Every project defines a monthly target that is automatically broken down into weekly and daily targets, with automatic **catch-up re-planning** when actuals fall behind.
2. **Post & traffic-level attribution:** Track performance down to individual posts, campaigns, and traffic sources (impressions, clicks, sessions, leads/inbox, orders, revenue, ad spend, ROAS, CPL).
3. **Strict RBAC (default: own data only):** Project staff only see their own data by default. Viewing full project KPIs or sensitive P&L fields (`cogs`, `operating_cost`, `net_profit`, `margin_pct`) requires explicit permissions.
4. **Threshold alerts with pluggable adapters:** Ship the **in-CRM notification bell** first behind an `AlertNotifier` adapter interface so Zalo, Telegram, Email, or Slack can be added later without changing alert rules.
5. **Multi-platform ingestion:** Extend `pnl_entries` (`source = ads_sync`) and attribution metrics with pluggable API connectors starting with **Meta Ads**, **Google Ads**, and **Google Analytics 4 (GA4)**.

---

## 2. Data Model

All new tables MUST include `tenant_id UUID NOT NULL` and `project_id UUID NOT NULL` (with FK to `projects(id)`) plus `created_at` / `updated_at`.

### 2.1 `project_kpi_targets` (Monthly master target)
| Column | Type | Notes |
|---|---|---|
| `id` | `UUID PK` | |
| `tenant_id` | `UUID NOT NULL` | |
| `project_id` | `UUID NOT NULL` | |
| `period_key` | `TEXT NOT NULL` | `YYYY-MM` (unique per `tenant_id, project_id, period_key`) |
| `target_revenue_vnd` | `BIGINT NOT NULL` | Monthly revenue goal |
| `target_orders` | `INT NOT NULL` | Monthly order goal |
| `target_leads` | `INT NOT NULL DEFAULT 0` | Monthly inbox/lead goal |
| `target_traffic_sessions` | `INT NOT NULL DEFAULT 0` | Monthly traffic goal |
| `target_net_profit_vnd` | `BIGINT` | Optional profit target |
| `min_margin_pct` | `NUMERIC(6,2)` | Minimum acceptable net margin % |
| `max_ad_spend_vnd` | `BIGINT` | Monthly ad spend cap |
| `min_roas` | `NUMERIC(8,2)` | Minimum ROAS floor |
| `max_operating_cost_vnd` | `BIGINT` | Monthly OPEX cap |
| `distribution_mode` | `TEXT NOT NULL` | `even` \| `weighted_weekday` \| `custom` |
| `updated_by` | `UUID` | |

### 2.2 `project_kpi_slices` (Weekly / Daily breakdown & catch-up re-plan)
| Column | Type | Notes |
|---|---|---|
| `id` | `UUID PK` | |
| `target_id` | `UUID NOT NULL FK` | References `project_kpi_targets(id)` |
| `tenant_id`, `project_id` | `UUID NOT NULL` | Denormalized for fast indexed queries |
| `granularity` | `TEXT NOT NULL` | `week` \| `day` |
| `slice_start`, `slice_end` | `DATE NOT NULL` | Inclusive date bounds |
| `planned_revenue_vnd` | `BIGINT NOT NULL` | Original baseline target |
| `replanned_revenue_vnd` | `BIGINT NOT NULL` | Adjusted target after carry-over gap |
| `planned_orders`, `replanned_orders` | `INT NOT NULL` | |
| `planned_leads`, `replanned_leads` | `INT NOT NULL DEFAULT 0` | |
| `planned_ad_spend_vnd` | `BIGINT` | Budget cap for slice |
| `action_plan_note` | `TEXT` | Owner/PM recovery plan when behind |
| `status` | `TEXT NOT NULL` | `on_track` \| `warning` \| `at_risk` \| `achieved` \| `missed` |

**Catch-up re-plan rule:**
- When a `day` or `week` closes below `planned_revenue_vnd`, compute `gap = max(0, target_remaining - actual_to_date)`.
- Redistribute `gap` across remaining days/weeks in the month (respecting `distribution_mode`) into `replanned_*` columns.
- Never overwrite `planned_*` columns so baseline vs adjusted history stays auditable.

### 2.3 `project_staff_kpi_targets` (Per-user KPI for default own-data view)
Links `(tenant_id, project_id, user_id, period_key)` with individual targets (`target_revenue_vnd`, `target_orders`, `target_leads`, `target_posts`) so staff see their own pacing by default.

### 2.4 `marketing_platform_connections` (External connector credentials)
| Column | Type | Notes |
|---|---|---|
| `id` | `UUID PK` | |
| `tenant_id`, `project_id` | `UUID NOT NULL` | Strictly scoped per project |
| `platform` | `TEXT NOT NULL` | `meta_ads` \| `google_ads` \| `ga4` \| `tiktok_ads` |
| `external_account_id` | `TEXT NOT NULL` | Ad account ID / GA4 property ID |
| `display_name` | `TEXT NOT NULL` | |
| `encrypted_credentials` | `BYTEA/TEXT` | Encrypted OAuth token / service account JSON (never returned in API) |
| `status` | `TEXT NOT NULL` | `active` \| `paused` \| `error` |
| `last_synced_at` | `TIMESTAMPTZ` | |
| `last_error` | `TEXT` | |

### 2.5 `marketing_metric_daily` (Post / campaign / traffic snapshots)
Normalized daily fact table for drill-down and idempotent `pnl_entries` sync:
- Key: `UNIQUE (tenant_id, project_id, metric_date, platform, entity_level, external_entity_id)`
- `entity_level`: `account` \| `campaign` \| `adset` \| `ad` \| `post` \| `landing_page` \| `source_medium`
- Columns: `external_entity_name`, `parent_entity_id`, `post_url`, `utm_source`, `utm_campaign`, `owner_user_id` (nullable, links post/campaign to responsible staff), `impressions`, `reach`, `clicks`, `sessions`, `leads`, `orders`, `revenue_vnd`, `ad_spend_vnd`, `raw_metrics JSONB`.
- **P&L sync:** Aggregated daily `ad_spend_vnd` per `(project_id, platform, metric_date)` writes idempotently into `pnl_entries` with `entry_type = 'ad_spend'`, `source = 'ads_sync'`, `idempotency_key = '<platform>:<account_id>:<YYYY-MM-DD>'`.

### 2.6 `kpi_alert_rules` & `kpi_alert_events`
- `kpi_alert_rules`: `(tenant_id, project_id, metric, operator, threshold_value, window, severity, channels[], cooldown_hours, enabled)`.
- `kpi_alert_events`: `(tenant_id, project_id, rule_id, period_key, dedup_key, severity, title, message, payload JSONB, dispatched_channels JSONB, status, created_at)`.

---

## 3. Alert Adapter Architecture

```go
type AlertMessage struct {
    TenantID  uuid.UUID
    ProjectID uuid.UUID
    EventID   uuid.UUID
    Severity  string // info | warning | critical
    Title     string
    Body      string
    LinkURL   string
    RecipientUserIDs []uuid.UUID
}

type AlertNotifier interface {
    Channel() string // "in_app" | "zalo" | "telegram" | "email" | "webhook"
    Send(ctx context.Context, msg AlertMessage) error
}
```

- **Phase 1:** Implement `InAppBellNotifier` (writes to CRM notifications table + bell unread counter).
- **Phase 2+:** Register `TelegramNotifier`, `ZaloNotifier`, `EmailNotifier` with zero changes to threshold evaluation or dedup logic.

---

## 4. RBAC & Data Visibility Matrix

Default principle: **Least privilege — a user only sees their own data unless granted explicit permission.**

| Role / Permission | Own KPI & Leads/Orders/Posts | Full Project KPI & Traffic | Manage KPI Targets & Re-plan | View Sensitive P&L (`cogs`, `opex`, `net_profit`, `margin`) | Manage Ad/GA4 Connections |
|---|:---:|:---:|:---:|:---:|:---:|
| Staff (default, no extra perm) | ✅ | ❌ | ❌ | ❌ | ❌ |
| `kpi.view_project` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `kpi.manage_target` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `pnl.view_profit` | ✅ | ✅ | ❌ | ✅ | ❌ |
| `marketing.manage_connectors` | ✅ | ✅ | ❌ | ❌ | ✅ |
| Tenant Owner / Admin | ✅ | ✅ | ✅ | ✅ | ✅ |

- **Server-side enforcement only:** API strips `cogs`, `operating_cost`, `shipping_refund`, `net_profit`, `margin_pct` from responses when caller lacks `pnl.view_profit`.
- Without `kpi.view_project`, queries automatically filter `owner_user_id = current_user_id`.

---

## 5. Multi-Platform Connector Interface

```go
type MetricConnector interface {
    Platform() string // "meta_ads" | "google_ads" | "ga4"
    ValidateConnection(ctx context.Context, conn Connection) error
    FetchDailyMetrics(ctx context.Context, conn Connection, from, to time.Time) ([]DailyMetricRow, error)
}
```

- Scheduled worker runs daily (plus manual "Sync now" endpoint) per active connection.
- Retries with exponential backoff; updates `last_synced_at` / `last_error` without blocking other projects.
- Strictly idempotent upsert into `marketing_metric_daily` + idempotent `pnl_entries` (`ads_sync`).

---

## 6. Phased Rollout

1. **Phase 1 — KPI Targets, Weekly/Daily Pacing & Catch-up Re-plan** (`omni-core` + `omni-web-next`)
2. **Phase 2 — Strict RBAC & Default Own-Data Enforcement** (depends on `project_members` `#75`)
3. **Phase 3 — Alert Engine + `AlertNotifier` Adapter + In-App Bell** (CRM bell first)
4. **Phase 4 — Marketing Metric Schema + Connectors (Meta Ads, Google Ads, GA4) + Post/Traffic Drill-down + Auto `ads_sync` to P&L**
