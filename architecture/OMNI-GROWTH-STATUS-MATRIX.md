# Omni Growth & GEO OS — Status Matrix & Ecosystem Map

> **Single Source of Truth (`omni-docs`).** Updated: `2027-01-01`.
> Track work across repos using this matrix + [GitLab `omni-growth` Issues](https://gitlab.com/hong.taxuan/omni-growth/-/issues).

---

## 1. Ecosystem Architecture & Completion Map

```mermaid
flowchart LR
  U["User / Brand"] --> GW["omni-growth Web (3240)\n[DONE: Slices 1-5, Responsive]"]
  GW --> GA["omni-growth API (8098)\n[DONE]"]

  subgraph PROBE["Live Probe Layer [DONE]"]
    CF["camoufox-probe (8935)\nGoogle AIO + Bing + DDG + Brave\n+ Per-Engine Circuit Breaker"]
    SX["SearXNG (8888)\nMetasearch JSON Fallback"]
    CF --> SX
  end

  subgraph AI["AI Plane [DONE]"]
    LY["Laya ONNX (8095)"]
    EM["Embedding (8096)"]
    OR["OR-Tools Optimizer (8097)"]
    LLM["LLM Router (20128)"]
  end

  subgraph CORE["Omni Ecosystem"]
    OC["omni-core (8080)\n[PARTIAL: readiness PR pushed,\nOMNI_CORE_SERVICE_TOKEN wiring]"]
    OW["omni-web-next (CRM Admin)\n[PENDING: cleanup #26]"]
    SF["omni-storefront\n[PENDING: docs SSOT #25]"]
  end

  subgraph DATA["Integrations"]
    GSC["Google GSC / GA4 OAuth\n[CODE DONE, chờ 4 env vars]"]
    CBOT["AI Bot Crawler Events\n[DONE]"]
    SOC["Public Social GEO Check\n[DONE]"]
    AUTH["Signup + Tenant-Owner + Billing\n[PENDING: #28]"]
  end

  GA --> PROBE
  GA --> AI
  GA --> OC
  GA --> DATA
  OC <-->|"NSQ Bridge\n(ActionPlan / Lead / Order)"| GA
  OW --> OC
  SF --> OC
```

---

## 2. Module Status Matrix

| Module | Repo / Service | Status | Notes / Blocker | Issue |
|---|---|---|---|---|
| Slice 1 — Laya ONNX Visibility/Sentiment/Rank | `omni-growth` | `DONE` | Weighted visibility, net sentiment, competition ranking (`4ec5423`) | — |
| Slice 2 — Snapshots + `bing_web` + readiness adapter | `omni-growth` | `DONE` | `migration 000009`, live Bing SERP (`0fd3288`) | — |
| Option A — Marketplace/Retailer separation + primary-domain filter | `omni-growth` | `DONE` | `EXCLUDED_PROBE_DOMAINS=stonekitlabs.com`, `inferCitationSourceType` (`16679d2`) | — |
| Slice 3A — Google GSC/GA4 OAuth (read-only) | `omni-growth` | `PARTIAL` | Code + `migration 000010` done; waiting on `GOOGLE_OAUTH_*` + `PUBLIC_WEB_URL` | #27 |
| Slice 3B — Public Social Profile GEO check | `omni-growth` | `DONE` | Checks reachability, `og:title`, domain backlink, NAP (`16679d2`) | — |
| Slice 4 — Report Charts + Client View + PDF | `omni-growth` | `DONE` | Recharts 5 charts, `Δ` delta, Client View toggle, `@media print` (`1decac4`) | — |
| Slice 5 — `duckduckgo` + AI Bot Crawler Log + Responsive FE | `omni-growth` | `DONE` | `migration 000011`, mobile/tablet CSS (`5fbb17e`) | — |
| Probe Resilience — `brave_web` + SearXNG + Circuit Breaker | `omni-growth` | `DONE` | 5 live engines, cooldown 15m on block/challenge (`3dbaf17`) | — |
| Core Readiness Endpoint `GET /api/v1/growth/readiness` | `omni-core-clean` | `PARTIAL` | Implemented fail-closed on `feat/growth-readiness-endpoint` (`289140bb`); PR/MR pending merge | #27 |
| NSQ Growth Bridge (`ActionPlan` / `Lead` / `Order`) | `omni-core-clean` | `DONE` | Real Postgres receipt store + DLQ in `internal/marketing/application/growthbridge/`; dead draft removed | — |
| Cross-repo `docs/` SSOT consolidation | Multi-repo | `PENDING` | `omni-growth/docs` (4), `omni-web-next/docs` (3), `omni-storefront/docs` (484) | #25 |
| Repo hygiene (stale build dirs / untracked files) | `omni-web-next`, `omni-storefront` | `PARTIAL` | `.next-oldbuildroot-1135/` cleanup; triage `ExecutiveGeoScorecard.tsx` & `SESSION_HANDOFF.md` | #26 |
| Self-serve Signup, Tenant↔User Mapping & Pricing Tiers | `omni-growth`, `omni-core` | `PENDING` | Deferred — design standalone SaaS + Omni bundle tiers | #28 |

---

## 3. Milestones

1. **M1 — Core Readiness Live:** Merge `omni-core-clean` `feat/growth-readiness-endpoint`, share `OMNI_CORE_SERVICE_TOKEN` between `omni-core` and `omni-growth`, verify `200 OK` live readiness JSON.
2. **M2 — Google OAuth Live:** Provision OAuth client for `geolytis.com`, set 4 `GOOGLE_OAUTH_*` env vars + `PUBLIC_WEB_URL`.
3. **M3 — Hygiene & Observability:** Finish `#25` (SSOT consolidation), `#26` (untracked/stale cleanup), and add container healthchecks (`#27`).
4. **M4 — Commercial SaaS Layer (`#28`):** Tenant↔Owner mapping table, Super Admin view, Free/Starter/Pro/Omni Bundle quotas.
