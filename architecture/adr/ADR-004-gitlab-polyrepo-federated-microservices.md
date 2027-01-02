# ADR-004: Kiến Trúc GitLab Polyrepo Federated Microservices (Toàn Hệ Sinh Thái Omni / Admatrix)

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision Makers:** Architecture / Platform Engineering
- **Supersedes / Extends:**
  - `omni-growth/docs/architecture/adr/ADR-OMNI-GROWTH-MICROSERVICES-K3S.md`
  - [`MODULAR-MONOLITH-TO-MICROSERVICES.md`](../MODULAR-MONOLITH-TO-MICROSERVICES.md)
  - [`ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](./ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md)
  - [`OMNI-ECOSYSTEM-MINDMAP.md`](../OMNI-ECOSYSTEM-MINDMAP.md)

---

## 1. Bối Cảnh & Lý Do Quyết Định

Hệ sinh thái Omni / Admatrix phục vụ đồng thời nhiều mô hình kinh doanh (bán CRM, bán micro-SaaS phân tích GEO, bán gói Seeding tổng thể, vận hành nhiều brand storefront) và **dự kiến thuê nhiều team phát triển riêng biệt** cho từng sản phẩm/service.

3 ràng buộc thực tế đã được chốt:
1. **Phân quyền mã nguồn theo team:** Git không phân quyền đọc theo thư mục trong 1 monorepo. Do đó **không gom 1 monorepo khổng lồ** — chọn **Polyrepo chuẩn hóa dưới 1 GitLab Group** để team ngoài chỉ truy cập đúng repo của họ, không thấy source lõi CRM và dữ liệu khách hàng.
2. **Nền tảng Git chính:** Chuẩn hóa toàn bộ CI/CD, Container Registry, Issues/Boards trên **GitLab** (chuyển dần các repo còn nằm ở GitHub sang cùng GitLab Group khi các PR đang mở hoàn tất).
3. **Giữ chuẩn kiến trúc DDD:** Toàn bộ Go microservices tiếp tục tuân thủ **Clean DDD 4 tầng** (`domain / application / infrastructure / interfaces`).

---

## 2. Topology Đầy Đủ Dưới GitLab Group

```text
gitlab.com/<org-group>/
├── [Foundation — quyền READ cho mọi team]
│   ├── omni-contracts          # SSOT: Protobuf (Connect-RPC), OpenAPI, NSQ Event Schemas
│   ├── omni-pkg                # Go module dùng chung: errors, logger, nsq, resilience, jwt/tenant
│   ├── omni-service-template   # Khung Go DDD + K3s deploy/k8s + CI gates + AGENTS.md
│   └── omni-docs               # SSOT tài liệu kiến trúc, ADR, runbooks
│
├── [Product & Execution Services]
│   ├── omni-core               # CRM Modular Monolith + Identity/RBAC/Entitlements (omni_db)
│   ├── omni-growth             # GEO Micro-SaaS: Audit, Spy SSOT, ActionPlan, Seeding Plan + web/ (omni_growth_db)
│   ├── omni-gateway            # [Mục tiêu tách từ core/channel] Zalo/FB/LINE/WA/TG, Browser/Proxy Pool, Seeding Executor
│   └── omni-web-next           # CRM Admin UI (Next.js)
│
├── [AI, Decision & Compute Plane]
│   ├── omni-goso               # LLM Router & Agent Runtime (System Two)
│   ├── omni-ai-plane           # Laya ONNX (System One 2 cổng), Embedding ONNX, Router9, OR-Tools Optimizer
│   └── omni-probe-worker       # Camoufox headless probe + SearXNG metasearch pool
│
├── [Infra & Edge]
│   ├── omni-k8s-infra          # K3s manifests (Kustomize/Helm), Traefik Ingress, Observability
│   └── omni-cf-edge-worker     # Cloudflare Edge Worker bắt AI crawlers & AI referrers
│
└── [Storefronts / Brand Repos — Polyrepo riêng]
    ├── omni-storefront         # Template Next.js gốc
    ├── alopin-fe               # Next.js brand
    ├── giaminhcosmetics-fe     # Next.js brand
    ├── nhachamda-fe            # Next.js landing + cart
    └── PinNamPhuong            # PHP Laravel 12
```

> **Ghi chú thực thi:** Trong giai đoạn chuyển tiếp, `omni-goso`, `system-one-laya`, `omni-optimizer` và `camoufox-probe` đang nằm ở các repo/thư mục hiện hữu (`goso/`, `omni-growth/services/`) và được vận hành theo đúng port/contract bên dưới trước khi tách repo độc lập khi giao team chuyên trách.

---

## 3. Bản Đồ Đầy Đủ Tất Cả Services, AI Plane & Ports

| Nhóm | Service | Công nghệ | Port nội bộ | Hạ tầng / Vai trò chính |
|---|---|---|:---:|---|
| **Core CRM** | `omni-core` (`api` / `worker`) | Go (Clean DDD) | `:8080` / `:8081` | **Modular Monolith** (`omni_db`): Identity, RBAC, Tenant/Project, Entitlements, Conversation, Customer, Deal/Orders, Bank Email, Finance/P&L KPI, Storefront CMS, AI Sales/RAG |
| **Growth SaaS** | `omni-growth` (`api` / `worker`) | Go (Clean DDD) | `:8098` / `:8081` | **Brain (`omni_growth_db`)**: 1-Domain Auto-Audit, GEO/AI Visibility, **Spy SSOT**, ActionPlan, Seeding Planner, Leading KPI, GSC/GA4 & Crawler Log |
| **Growth UI** | `omni-growth/web` | Next.js 15 | `:3240` (`:3000`) | `geolytis.com` / `growth.stonekitlabs.com` — giữ chung repo `omni-growth`, build/deploy container riêng |
| **CRM Admin UI** | `omni-web-next` | Next.js | `:3002` | `crmlocal.stonekitlabs.com` / production CRM UI |
| **Channel / Exec** | `omni-gateway` *(target tách từ `core/channel`)* | Go (Clean DDD) | Internal RPC / NSQ | **Hands**: Zalo, FB, LINE, WA, TG, Email, Webchat, nick clone, proxy isolation, chống checkpoint, **Seeding Executor** |
| **AI Runtime (S2)** | `omni-goso` | Go | Internal (`251`) | LLM Router & Agent Runtime (System Two) phục vụ CRM CSKH & tool calling |
| **LLM Proxy** | `router9` | Proxy / Go | `:20128` (`105`) | Gom upstream LLM API (`darkapi.dev` / `glm-5.3-flash`, OpenAI-compatible) cho `omni-growth` & batch jobs |
| **System One (S1)** | `system-one-laya` | Python / ONNX (`mmBERT-base`) | `:8095` (`105`) | **2 cổng quyết định nhanh**: Router/Handoff + Guardrail/Grounding (caps: `1.5 vCPU`, `1536Mi RAM`, không sinh văn bản tự do) |
| **Embeddings** | `embedding-onnx` *(hoặc API port)* | ONNX / API | `:8096` (`105`) | Vector embedding cho Hybrid RAG (`pgvector`), bắt buộc lưu `embedding_model` + `embedding_dim` |
| **Optimizer** | `omni-optimizer` | Python / **OR-Tools** | `:8097` | Tối ưu hóa phân bổ ngân sách, lịch seeding, và mục tiêu KPI bằng ràng buộc toán học (CP-SAT/LP) |
| **SERP & Probe** | `camoufox-probe` | Python / Browser | `:8935` | Headless browser probe 5 AI/SERP engines & site chống bot |
| **Metasearch** | `searxng` | SearXNG | `:8080` (`:8888`) | Aggregated search backend cấp kết quả thô cho `camoufox-probe` / `omni-growth` |
| **Edge** | Cloudflare AI Traffic Worker | TS/JS (Edge) | Edge | Bắt AI crawlers (`GPTBot`, `ClaudeBot`, `PerplexityBot`...) & AI referrers (`waitUntil`) |
| **Data** | Postgres `omni_db` / `omni_growth_db` | PG16 + `pgvector` | `:5432` / `:5435` | **Database-per-Service**, tuyệt đối không join/FK chéo DB |
| **Cache / Queue** | Redis + NSQ (`nsqd`/`nsqlookupd`) | Redis / NSQ | `:6379` / `:4150` | Cache/Session/Rate limit + Async Event Bus (Outbox + DLQ) |
| **Observability** | Prometheus / Grafana / Loki / Promtail | Stack chuẩn | Internal | Metrics, logs, dashboard tập trung toàn hệ sinh thái |

### Phân Bổ Node Hạ Tầng (2-node + K3s-ready)
- **Node `251` (`role=app-realtime`):** `omni-core`, `omni-web-next`, `omni-storefront`, `omni-goso`, gateways, `redis`, `nsqd` — **tuyệt đối không nhồi AI/RAG/Crawl nặng vào node này**.
- **Node `105` (`role=data-ai`):** `omni_db`, `omni_growth_db` (`pgvector`), `Laya ONNX` (`:8095`), `Embedding` (`:8096`), `router9` (`:20128`), `omni-optimizer` (`:8097`), `nsqlookupd` / worker.
- **Mở rộng K3s (`role=crawl-seed`):** Gắn thêm node crawl/seeding và autoscale `omni-growth-worker` / `camoufox-probe` bằng HPA/KEDA theo độ dài queue NSQ mà không sửa code Go.

---

## 4. Sơ Đồ Kiến Trúc Tổng Thể (End-to-End)

```mermaid
flowchart TB
  subgraph EDGE["Edge & Frontends"]
    CF["Cloudflare Edge + AI Traffic Worker"]
    CRMUI["omni-web-next (CRM UI)"]
    GWUI["omni-growth/web (geolytis.com)"]
    SF["Storefronts (alopin / giaminh / nhachamda / PinNamPhuong)"]
  end

  subgraph BIZ["Business Microservices (Clean DDD)"]
    CORE["omni-core (:8080/:8081)\nIdentity + Entitlements + CRM + P&L KPI"]
    GROWTH["omni-growth (:8098/:8081)\nAudit + Spy SSOT + Plan + Seeding Plan"]
    GW["omni-gateway (target tách từ core/channel)\nZalo/FB/WA/TG + Proxy Pool + Seeding Exec"]
  end

  subgraph AI["AI, Decision & Compute Plane"]
    GOSO["omni-goso (System Two LLM Runtime)"]
    ROUTER9["router9 (:20128 -> Upstream LLM)"]
    LAYA["Laya ONNX (:8095 System One 2 cổng)"]
    EMB["Embedding ONNX / API (:8096)"]
    OPT["omni-optimizer OR-Tools (:8097)"]
  end

  subgraph PROBE["Crawl & SERP Plane"]
    CAMO["camoufox-probe (:8935)"]
    SX["searxng (:8080)"]
  end

  subgraph DATA["Data & Messaging"]
    PG1[("omni_db (PG16)")]
    PG2[("omni_growth_db (pgvector)")]
    NSQ["NSQ + Outbox/DLQ"]
    REDIS[("Redis")]
  end

  CF --> CRMUI & GWUI & SF
  CRMUI --> CORE
  SF --> CORE
  GWUI --> GROWTH

  CORE --> PG1 & REDIS & GOSO & EMB
  CORE <-->|"NSQ + Service Token"| GROWTH
  CORE <-->|"Connect-RPC / NSQ"| GW
  GROWTH -->|"Seeding Exec / Read Proxy"| GW

  GROWTH --> PG2 & NSQ & LAYA & OPT & ROUTER9 & CAMO
  CAMO --> SX
  GOSO --> LAYA & ROUTER9
  GW --> NSQ
```

---

## 5. Ranh Giới Chống Trùng Lặp (Spy, Seeding, KPI)

| Mảng nghiệp vụ | SSOT (nằm ở đâu?) | Ghi chú dọn trùng lặp |
|---|---|---|
| **Spy đối thủ** *(Watchlist, phân tích viral, SOV, lọc lead comment)* | **`omni-growth`** | `omni-core` bỏ dần vòng crawl duplicate; chỉ nhận lead qua NSQ `growth.competitor.lead_detected` vào Lead Pool. |
| **Seeding — Lập Plan & Kịch bản** *(angle, lịch, duyệt `Laya`, tracking code)* | **`omni-growth`** | Khách chỉ mua SaaS phân tích vẫn dùng được chế độ `assisted` / export. |
| **Seeding — Thực thi Automation** *(nick clone, proxy isolation, chống checkpoint)* | **`omni-core` → tách sang `omni-gateway`** | Gắn chặt với `channel/browser` (`CrawlerRepository`, `ProfileRepository`, `FacebookSocialSeedingExecutor`). `omni-growth` chỉ ra lệnh qua contract, không nhân đôi quản lý tài khoản/proxy. |
| **KPI** | **2 tầng tách bạch** | `omni-growth` giữ **Leading / Growth KPI** (GEO score, SOV, AI traffic, số bài/tuần). `omni-core` giữ **Execution KPI & P&L** (doanh thu, lợi nhuận, ad spend, giao KPI nhân viên). |

---

## 6. Đóng Gói Thương Mại (SKU / Entitlement Matrix)

Tách hoàn toàn **gói bán cho khách** khỏi **cấu trúc repo/service**. `omni-core` (Identity) cấp JWT/claims gồm `tenant_id`, `project_id`, `features[]`, `quotas`:

| Gói bán (SKU) | Entitlement flags | Services thực chạy |
|---|---|---|
| **1. GEO Phân Tích** *(micro-SaaS)* | `growth.audit`, `growth.spy`, `growth.plan` | `omni-growth` + `ai-plane` (`Laya`/`router9`/`OR-Tools`) + `probe-worker` |
| **2. CRM Core** | `crm.chat`, `crm.deals`, `crm.storefront`, `crm.kpi_pnl` | `omni-core` + `omni-web-next` + `omni-gateway` + `omni-goso` |
| **3. Seeding Tổng Thể (Plan → Automation)** | `growth.seeding_plan`, `gateway.seeding_exec` | `omni-growth` *(Plan + Laya)* → `omni-gateway` *(Thực thi + Proxy Pool)* — không cần mua full Deal/Orders/POS |
| **4. Full Suite (Khép kín)** | Bật tất cả | Toàn hệ sinh thái: *Audit → Plan → Seeding/Content → Lead/Đơn/P&L → Tái phân tích* |

---

## 7. Quy Tắc Cho Team Mới / Service Mới

Khi thuê team mới phát triển thêm bất kỳ service nào (ví dụ `omni-ads`, `omni-affiliate`, `omni-finance`):
1. Khởi tạo từ **`omni-service-template`** (có sẵn Clean DDD, `/healthz`, `/readyz`, `/metrics`, graceful shutdown, migration job tách riêng, `AGENTS.md`, CI `go test -race`, manifest K3s).
2. Chỉ cấp quyền **Read** vào `omni-contracts` và `omni-pkg` — **không cấp quyền đọc `omni-core`** nếu không liên quan.
3. **Database-per-Service:** cấm query/join chéo DB của service khác.
4. **Contract-first:** đồng bộ bằng Connect-RPC/internal HTTP (qua retry + circuit breaker), bất đồng bộ bằng NSQ + Outbox/DLQ với `tenant_id`, `correlation_id`, `idempotency_key`.
5. **Auth chuẩn hóa:** mọi endpoint nghiệp vụ phải verify JWT/Service Token và enforce `tenant_id` (+ `project_id` khi áp dụng) cùng entitlement flag.

---

## 8. Lộ Trình Triển Khai (5 Bước An Toàn)

1. **Chốt ADR vào `omni-docs`** (tài liệu này) và cập nhật `OMNI-ECOSYSTEM-MINDMAP.md`.
2. **Tạo 2 repo nền trên GitLab:** `omni-contracts` (gom proto, OpenAPI, NSQ events) và `omni-pkg` (trích Go shared kernel).
3. **Tạo `omni-service-template`** chuẩn Clean DDD + K3s + CI gates.
4. **Dọn trùng lặp `omni-growth` ↔ `omni-core`:** chuyển SSOT Spy sang `omni-growth`; chuẩn hóa contract Seeding Plan (`omni-growth`) → Seeding Executor (`omni-core` / `omni-gateway`).
5. **Chuyển `omni-core-clean` & `omni-web-next` sang GitLab Group chính** sau khi merge xong batch PR đang mở; về sau tách `omni-gateway` khỏi `core/channel` khi giao team kênh riêng.
