# Omni Ecosystem Mindmap & Architecture Map

> **Single Source of Truth (`omni-docs`).** Updated: `2027-01-02`.
> Sơ đồ tổng thể toàn hệ sinh thái **Admatrix / Omni** — kết nối `omni-core`, `omni-growth`, các storefront, `omni-ai-plane`, hạ tầng dữ liệu/queue và lộ trình **K3s**.

---

## 1. Mindmap Tổng Thể Hệ Sinh Thái (Mermaid Flowchart)

```mermaid
flowchart LR
  ROOT["OMNI ECOSYSTEM"]

  %% Branch 1: Frontends
  ROOT --> FE["Frontends (Next.js / Laravel)"]
  FE --> WEB["omni-web-next\n(CRM Admin)"]
  FE --> SF["omni-storefront\n(Template gốc)"]
  FE --> BRANDS["Brand Storefronts"]
  BRANDS --> PNP["PinNamPhuong\n(PHP Laravel 12)"]
  BRANDS --> ALO["alopin-fe\n(Next.js)"]
  BRANDS --> GM["giaminhcosmetics-fe\n(Next.js)"]
  BRANDS --> NCD["nhachamda-fe\n(Next.js Landing+Cart)"]
  FE --> GW["omni-growth Web\n(geolytis.com :3240)"]

  %% Branch 2: omni-core
  ROOT --> CORE["omni-core-clean (Go DDD :8080/:8081)"]
  CORE --> BC1["Identity & RBAC\n(Tenant / Project / Members)"]
  CORE --> BC2["Channels & Gateways\n(Zalo / FB / LINE / WA / TG / Email / Webchat)"]
  CORE --> BC3["Customer & Conversation\n(Contact / Chat / WS / Pin)"]
  CORE --> BC4["Deal / Catalog / Orders\n(Products / Combos / Bank Email)"]
  CORE --> BC5["AI Agent & Hybrid RAG\n(GoSo + KB per Project)"]
  CORE --> BC6["Storefront CMS & Content\n(Pages / Posts / Media)"]
  CORE --> BC7["Growth Bridge & KPI\n(/api/v1/growth/readiness + NSQ)"]

  %% Branch 3: omni-growth
  ROOT --> GR["omni-growth (Go DDD :8098 / Worker :8081)"]
  GR --> G1["1-Domain Auto Audit\n(Crawl + Discovery + ActionPlan)"]
  GR --> G2["GEO & AI Visibility\n(SOV / Sentiment / Rank / Charts)"]
  GR --> G3["Probe Layer\n(camoufox-probe :8935 + searxng :8888)"]
  GR --> G4["GSC / GA4 & Crawler Log\n(OAuth + AI Bot Events)"]
  GR --> G5["Self-Serve Tenants\n(/admin/tenants + Billing Phase 2)"]

  %% Branch 4: AI & Compute Plane
  ROOT --> AI["AI & Compute Plane"]
  AI --> GOSO["omni-goso\n(LLM Router / Agent Runtime - S2)"]
  AI --> ROUTER9["router9 (:20128)\n(LLM Proxy / upstream API)"]
  AI --> LAYA["Laya ONNX (:8095)\n(System One 2 Cổng)"]
  AI --> EMB["Embedding ONNX (:8096)"]
  AI --> OPT["omni-optimizer (:8097)\n(OR-Tools CP-SAT/LP)"]
  AI --> LLM["Upstream LLM API\n(darkapi.dev / glm-5.3-flash)"]

  %% Branch 5: Data & Messaging
  ROOT --> DATA["Data & Messaging"]
  DATA --> PG1["omni_db (PG16)\n229 migrations / 0 unindexed FKs"]
  DATA --> PG2["omni_growth_db (pgvector)\n13 migrations / 0 unindexed FKs"]
  DATA --> REDIS["Redis (Cache / Session / Rate Limit)"]
  DATA --> NSQ["NSQ (nsqd / nsqlookupd)\nAsync Outbox & DLQ"]

  %% Branch 6: Infra & Ops
  ROOT --> INF["Infra, Observability & Release"]
  INF --> OBS["Prometheus / Grafana / Loki / Promtail"]
  INF --> DC["Docker Compose (.251 + Local)"]
  INF --> K3S["K3s Release (omni-growth/deploy/k8s)"]
  INF --> DOCS["omni-docs (SSOT GitHub + GitLab)"]
```

---

## 2. Sơ Đồ Phân Bổ Hạ Tầng & Luồng Dữ Liệu

```mermaid
flowchart TD
  CF["Cloudflare Edge / Tunnel\n(DNS, TLS, AI Traffic Worker)"] --> WEB251["omni-web-staging (.251:3002)"]
  CF --> SF251["omni-storefront-staging (.251:3210)"]
  CF --> GWK3S["K3s Ingress (geolytis.com / growth-api)"]

  WEB251 --> CORE251["omni-core-staging (.251:18080/18081)"]
  SF251 --> CORE251
  CORE251 --> GOSO251["omni-goso (.251)"]
  CORE251 --> PG105["Postgres omni_db (.105)"]
  CORE251 <-->|"NSQ + Readiness Bearer Token"| GRAPI["omni-growth-api (K3s)"]

  GWK3S --> GRAPI
  GWK3S --> GRWEB["omni-growth-web (K3s)"]
  GRAPI --> PGGR["Postgres omni_growth_db (pgvector)"]
  GRAPI --> PROBE["camoufox-probe :8935 -> searxng :8080"]
  GRAPI --> AI105["AI Plane (.105: 8095/8096/20128)"]
  GRWRK["omni-growth-worker (K3s HPA)"] --> PGGR
  GRWRK --> OPTK3S["omni-optimizer :8097"]
  GRWRK --> NSQ105["NSQ (.105:4150/4161)"]
```

---

## 3. Trạng Thái Hiện Tại Theo Trụ Cột

| Trụ cột | Repo / Service | Trạng thái | Ghi chú / Tài liệu liên quan |
|---|---|---|---|
| **CRM Core & Multi-Project** | `omni-core-clean` | `LIVE` | `main` `71a2346b`, `000229` (94 FK indexes → 0 missing), healthcheck added |
| **Growth & GEO Engine** | `omni-growth` | `LIVE (Local)` | `omni-pkg v0.1.0` migrated (89 files, `pkg/` duplicate removed), Slices 1–5 done, 5 SERP engines, `0` unindexed FKs |
| **Growth Readiness Bridge** | `omni-core-clean` ↔ `omni-growth` | `LOCAL OK / PROD PENDING` | PR `#2785`/`#2786` merged; cần redeploy `.251` + set `OMNI_CORE_SERVICE_TOKEN` |
| **K3s Release Packaging** | `omni-k8s-infra` (ArgoCD) + `omni-growth/deploy/k8s` | `READY` | GitOps App-of-Apps + Kustomize (`staging`/`prod`) + Traefik Ingress; xem [`K3S-RELEASE-RUNBOOK.md`](../operations/K3S-RELEASE-RUNBOOK.md) |
| **Google GSC / GA4 OAuth** | `omni-growth` | `BLOCKED` | Chờ 4 env vars của `geolytis.com` (Issue `#27`) |
| **Storefronts & Brand Repos** | `omni-storefront`, `alopin-fe`, `giaminhcosmetics-fe`, `nhachamda-fe`, `PinNamPhuong` | `ACTIVE` | Multi-project scoping & riêng từng repo |
| **Docs SSOT** | `omni-docs` | `ACTIVE` | Consolidation còn lại ở Issue `#25` |
| **Foundation Repos** | `omni-contracts`, `omni-pkg`, `omni-service-template` | `BOOTSTRAPPED` | GitLab private repos: `omni-contracts` (`7842672`), `omni-pkg` (`v0.1.0`), `omni-service-template` (Go DDD + K3s, `go test` & 3 builds PASS) |

---

## 4. Liên Kết Nhanh
- Kiến trúc GitLab Polyrepo Federated Microservices: [`ADR-004-gitlab-polyrepo-federated-microservices.md`](./adr/ADR-004-gitlab-polyrepo-federated-microservices.md)
- Contract Catalog (NSQ & Internal Sync APIs): [`OMNI-CONTRACTS-CATALOG.md`](./OMNI-CONTRACTS-CATALOG.md)
- JWT, Entitlement & Service Auth Spec: [`JWT-ENTITLEMENT-AND-SERVICE-AUTH-SPEC.md`](./JWT-ENTITLEMENT-AND-SERVICE-AUTH-SPEC.md)
- Roadmap & Status Matrix: [`OMNI-GROWTH-STATUS-MATRIX.md`](./OMNI-GROWTH-STATUS-MATRIX.md)
- Master Blueprint Go DDD: [`MASTER-ARCHITECTURE-BLUEPRINT.md`](./MASTER-ARCHITECTURE-BLUEPRINT.md)
- Project KPI & P&L Spec: [`PROJECT-KPI-PNL-SPEC.md`](./PROJECT-KPI-PNL-SPEC.md)
- K3s Release Runbook: [`K3S-RELEASE-RUNBOOK.md`](../operations/K3S-RELEASE-RUNBOOK.md)
- Observability Plan: [`UNIFIED-OBSERVABILITY-PLAN.md`](../operations/UNIFIED-OBSERVABILITY-PLAN.md)
