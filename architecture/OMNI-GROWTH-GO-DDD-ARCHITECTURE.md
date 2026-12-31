# Go DDD Architecture & Agent Rules Blueprint: `omni-growth`

- **Status:** Accepted (Mandatory Standard for `omni-growth` Repo from Day 1)
- **Date:** 2026-12-31
- **Inherits From:**
  - `omni-core-clean/AGENTS.md` (9+ CI Quality Gates, Check 1T–22)
  - [`architecture/NEXTGEN-GOLANG-DDD-SPEC.md`](./NEXTGEN-GOLANG-DDD-SPEC.md)
  - [`architecture/GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md`](./GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md)
  - [`architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](./CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)

---

## 1. Cấu Trúc Thư Mục Repo `omni-growth` (Chuẩn Go Clean DDD + K8s-Native)

Tách rõ **3 binary** (`cmd/api`, `cmd/worker`, `cmd/migrate`) để trên K3s/K8s có thể scale độc lập API và Worker, đồng thời chạy migration như Pre-Upgrade Job (`AUTO_MIGRATE=false`):

```text
omni-growth/
├── AGENTS.md                               # Kế thừa toàn bộ rules & CI gates từ omni-core
├── Dockerfile                              # Multi-stage build (distroless/alpine, ~20MB)
├── Makefile                                # test-race, lint, verify-rules, migrate, build
├── go.mod                                  # github.com/hongta0506/omni-growth (Go 1.24+)
├── cmd/
│   ├── api/                                # Stateless HTTP + Connect-RPC + SSE server (/healthz, /readyz)
│   │   ├── main.go
│   │   ├── wire_growth.go
│   │   └── wiring_audit_test.go            # Bắt buộc: chống nil port / stub wiring (Check 22)
│   ├── worker/                             # NSQ worker pool (Audit, Crawl, Listening, Seeding, KPI)
│   │   ├── main.go
│   │   └── wire_workers.go
│   └── migrate/                            # CLI migration độc lập (AUTO_MIGRATE=false)
│       └── main.go
├── migrations/                             # Sequential pairs: 000001_init.up.sql / .down.sql
├── deploy/
│   ├── k8s/                                # K3s/K8s manifests (Deployment, Service, HPA, ConfigMap, Job)
│   └── compose/                            # docker-compose.yml cho dev/staging bootstrap
├── scripts/
│   └── ci/
│       ├── verify_agents_rules.sh          # Diff & --tree quality gates (Check 1T..22)
│       ├── detect_mock_fallback.awk
│       ├── detect_unpaginated_lists.awk
│       └── detect_wiring_and_stubs.awk
├── pkg/                                    # Shared Kernel (Zero business logic)
│   ├── auth/                               # TenantID / ServiceClaims từ context
│   ├── errors/                             # Transient | Terminal | SecurityPolicy + HTTP/RPC map
│   ├── logger/                             # Structured JSON stdout + LogAudit (Loki-ready)
│   ├── pagination/                         # PaginationParam, Normalize(), PageResult[T]
│   ├── resilience/                         # ExecuteWithRetry (backoff+jitter) + CircuitBreaker
│   ├── outbox/                             # Transactional Outbox + growth_outbound_dlq
│   ├── migrate/                            # Versioned SQL migration runner
│   └── uid/                                # UUIDv7 / UUIDv4 helpers
└── internal/                               # 5 Bounded Contexts nội bộ của omni-growth
    ├── audit/                              # BC 1: 1-Domain Auto-Audit & Discovery
    │   ├── domain/
    │   │   ├── run/                        # AuditRun Aggregate Root, ValidatedAuditRun, Events, Repo Port
    │   │   ├── discovery/                  # BrandProfile, KeywordSet, PromptSet, CompetitorCandidate VOs
    │   │   └── actionplan/                 # ActionPlan Aggregate + JSON Contract v1.0
    │   ├── application/
    │   │   ├── run/                        # commands/ (StartAudit, CompleteAudit, ApproveActionPlan) & queries/
    │   │   └── actionplan/                 # commands/ & queries/
    │   ├── infrastructure/
    │   │   ├── postgres/                   # Bun/pgx repos + DB models (ORM tags CHỈ ở đây)
    │   │   ├── crawler/                    # Bounded Go HTTP/HTML/Sitemap/JSON-LD crawler
    │   │   ├── aiplane/                    # Clients gọi router9 (20128), Laya ONNX (8095), Embedding (8096)
    │   │   └── nsq/                        # Consumers & Outbox publishers
    │   └── interfaces/
    │       ├── http/                       # Go 1.22+ ServeMux handlers + SSE progress stream
    │       └── grpc/                       # Connect-RPC internal service
    ├── kpi/                                # BC 2: Growth KPI Scorecard & Weekly Closed-Loop Review
    │   ├── domain/{scorecard,metric,review}/
    │   ├── application/{scorecard,review}/{commands,queries}/
    │   ├── infrastructure/postgres/
    │   └── interfaces/http/
    ├── geo/                                # BC 3: Storefront GEO Optimizer & Cloudflare AI Traffic
    │   ├── domain/{llmsdoc,telemetry,gap}/
    │   ├── application/{llmsdoc,telemetry,gap}/{commands,queries}/
    │   ├── infrastructure/{postgres,omnicore_client}/
    │   └── interfaces/http/                # POST /api/v1/growth/telemetry/ai-traffic, GET /llms.txt spec
    ├── competitor/                         # BC 4: Competitor Benchmark & Continuous Listening
    │   ├── domain/{watchlist,signal,benchmark}/
    │   ├── application/{watchlist,signal,benchmark}/{commands,queries}/
    │   ├── infrastructure/{postgres,listener,aiplane,omnicore_bridge}/
    │   └── interfaces/http/
    └── seeding/                            # BC 5: All-Channel Social Seeding Planner & Executors
        ├── domain/{campaign,post,channel_port}/
        ├── application/{campaign,post}/{commands,queries}/
        ├── infrastructure/
        │   ├── postgres/
        │   └── adapters/                   # gateway_adapter.go, camoufox_adapter.go, assisted_adapter.go
        └── interfaces/http/
```

---

## 2. Quy Tắc Go DDD Bắt Buộc Ngay Từ Commit Đầu Tiên (Kế Thừa `omni-core`)

### 2.1. Ranh Giới 4 Tầng Nghiêm Ngặt
1. **`domain/` = Pure Go (Zero external deps):**
   - Không import `net/http`, `bun`, `pgx`, `nsq`, `redis`, hay bất kỳ SDK bên thứ 3 nào.
   - Không gắn `bun:`/`db:`/`sql:` struct tags trong `domain/`.
   - Mọi mutation đi qua **Aggregate Root** và **Value Object** tự validate; Repository Port chỉ nhận `*Validated<Aggregate>`.
2. **`application/` = Pragmatic CQRS:**
   - **Write path:** Command → Load/Construct Aggregate → Enforce Invariants → Persist + Transactional Outbox → bắt buộc gọi `logger.LogAudit(ctx, ...)`.
   - **Read path:** Query → Scan trực tiếp từ DB Model sang Read Projection DTO (không hydrate toàn bộ Domain Aggregate).
   - Mọi `List*`/`Query*`/`Search*` bắt buộc nhúng `pagination.PaginationParam`, gọi `Normalize()`, trả `*pagination.PageResult[T]`.
3. **`infrastructure/` = Persistence, Workers & External Adapters:**
   - Mọi gọi mạng ngoài (`router9`, `Laya`, `Embedding`, `omni-core`, `camoufox-worker`, crawl web đối thủ) bắt buộc bọc `pkg/resilience.ExecuteWithRetry` + Circuit Breaker + timeout tường minh.
   - Lỗi hết retry của outbound job bắt buộc ghi `growth_outbound_dlq`.
4. **`interfaces/` = Delivery (HTTP ServeMux Go 1.22+ / Connect-RPC / SSE):**
   - **Cấm `map[string]any` / `map[string]interface{}`** trong JSON response — 100% typed DTO structs.
   - **Zero Silent Mock Fallback:** Khi `err != nil` hoặc dependency lỗi → trả đúng HTTP `4xx/5xx` qua `pkg/errors`; cấm tuyệt đối trả giả `{"ok": true}` hay `uuid.New()`.

### 2.2. Hiệu Năng & Concurrency (Đặc Thù Workload Crawl / Batch LLM)
1. **Bounded Worker Pools (Zero unbounded `go func()`):**
   - Crawler: tối đa `N` goroutine/pod với per-domain rate limiter (`golang.org/x/time/rate`) và response body size limit (vd `max 5MB/page`).
   - Batch Prompt Runner (`router9`): bounded semaphore + context timeout per prompt + circuit breaker khi upstream 429/5xx.
2. **Context Lifecycle:** Không truyền HTTP `r.Context()` vào background goroutine; dùng `context.WithoutCancel(r.Context())` kèm deadline hoặc đẩy sang NSQ.
3. **Zero N+1 SQL & Small Aggregates:** Aggregate chỉ giữ ID + metadata + summary metrics (không nhét hàng nghìn `signals` hay `crawled_pages` vào 1 slice trong RAM). Luôn batch query bằng `IN` / `JOIN` / `pgx.Batch`.
4. **Tenant Isolation:** `tenant_id` luôn lấy từ `auth.ClaimsFromContext(ctx)` (hoặc `audit_token` cho phiên public landing page trước onboarding), tuyệt đối không tin `tenant_id` do LLM hay raw body giả mạo.
5. **Idiomatic Go:** Accept interfaces, return structs; định nghĩa interface ở package tiêu dùng; cấm prefix `I*` và suffix `*Impl`.

### 2.3. Bộ CI Quality Gates Kích Hoạt Ngay Từ Ngày Đầu
Repo `omni-growth` chạy bắt buộc 2 lệnh trước mọi commit/PR (giống `omni-core`):
```bash
bash scripts/ci/verify_agents_rules.sh --tree
go test -race ./...
```
Bao gồm các chốt chặn cứng:
- **Check 1T:** Zero silent mock fallback trong HTTP/gRPC handlers.
- **Check 18T:** `gofmt -l` 100% sạch trên `cmd/`, `internal/`, `pkg/`.
- **Check 19:** Mọi command handler trong `internal/*/application/**/commands/*.go` bắt buộc gọi `logger.LogAudit`.
- **Check 20:** Mọi hàm `List*`/`Query*`/`Search*` bắt buộc phân trang qua `pagination.PaginationParam`.
- **Check 22:** `wiring_audit_test.go` + `detect_wiring_and_stubs.awk` cấm stub production và `nil` port wiring.
- **Zero `fmt.Println`/`log.Printf`** trong `internal/**`.
- **Zero `bun:`/`db:` tag** trong `internal/*/domain/**`.
- **Zero `map[string]any`** trong `internal/*/interfaces/http/**`.

---

## 3. Hợp Đồng Cơ Sở Dữ Liệu (`omni_growth_db`) & Growth RAG

Các nhóm bảng chính trong `omni_growth_db` (Postgres 16 + `pgvector` trên `105`):
- `audit_runs`, `audit_crawled_pages`, `audit_action_plans`
- `growth_kpi_scorecards`, `growth_kpi_snapshots`
- `geo_ai_traffic_events` (partition theo tháng để purge gọn), `geo_llms_snapshots`
- `competitor_watchlists`, `competitor_signals`, `competitor_benchmarks`
- `seeding_campaigns`, `seeding_posts`, `seeding_channel_metrics`
- `growth_kb_documents`, `growth_kb_chunks` (`vector(512)` / `halfvec` + `tsvector` GIN index, phân loại `kb_namespace`: `brand_storefront | competitor_intel | geo_citation_history | industry_playbook`)
- `growth_outbox_events`, `growth_outbound_dlq`

---

## 4. Hợp Đồng Event NSQ Giữa `omni-growth` ↔ `omni-core`

| Topic NSQ | Producer | Consumer | Payload cốt lõi | Idempotency Key |
|---|---|---|---|---|
| `growth.action_plan.approved` | `omni-growth` | `omni-core` | `tenant_id`, `audit_id`, `action_plan_json` | `sha256(tenant_id, audit_id)` |
| `growth.competitor.lead_detected` | `omni-growth` | `omni-core` | `tenant_id`, `signal_id`, `source_url`, `author`, `intent_summary`, `confidence` | `sha256(tenant_id, signal_id)` |
| `growth.kb.upsert_requested` | `omni-growth` | `omni-core` | `tenant_id`, `source_type`, `title`, `content`, `category_tag` | `sha256(tenant_id, source_ref_id, content_hash)` |
| `core.lead.created` | `omni-core` | `omni-growth` | `tenant_id`, `lead_id`, `attribution_source`, `ai_engine`, `landing_url` | `lead_id` |
| `core.order.attributed` | `omni-core` | `omni-growth` | `tenant_id`, `order_id`, `amount`, `attribution_source`, `campaign_id` | `order_id` |
