# Omni Docs — Omni-Channel CRM Architecture & Documentation

> Tài liệu thiết kế kiến trúc, catalog nghiệp vụ, đặc tả kỹ thuật và kế hoạch di trú cho hệ thống **Omni** — Nền tảng CRM đa kênh thế hệ mới (Zalo, Telegram, WhatsApp, Facebook Messenger, ...) từ Fastify/Node.js sang **Golang Clean Architecture + DDD + Connect-RPC**.

---

## 1. Số Liệu Quy Chuẩn Hệ Thống

| Chỉ số | Giá trị | Giải thích |
|---|---|---|
| **Tổng routes thô (Raw Scan)** | **792** | Quét tự động từ toàn bộ codebase Fastify/Node.js production (bao gồm biến thể params, internal, dev routes). |
| **Routes nghiệp vụ chuẩn hóa** | **615** | Phạm vi di trú chính thức ban đầu, phân bổ trên 8 Bounded Contexts. |
| **Routes thực tế `omni-core` (`staging`)** | **1,442 HTTP + 20 gRPC** | Đo trực tiếp từ `omni-core/internal/*/interfaces/{http,grpc}` trên cả 10 Bounded Contexts (2026-12). |
| **Background Workers** | **27** | Queue workers, cron jobs, đồng bộ dữ liệu và webhooks. |
| **Bounded Contexts (BC)** | **10** | 8 BC di trú từ Fastify + BC 09 (`storefront`) & BC 10 (`content`) tại `omni-core/internal/`. |
| **Giao thức hỗ trợ** | **Multi-Protocol** | Connect-RPC (HTTP/2 Protobuf), RESTful JSON (ServeMux Go 1.22+), SSE Stream, WebSocket Hub. |

---

## 2. Mục Lục Tài Liệu Toàn Diện

### 2.1 Kiến Trúc Hệ Thống (`architecture/`)
> Thư mục chi tiết: [`architecture/README.md`](./architecture/README.md)

| Tài liệu | Mô tả | Trọng tâm |
|---|---|---|
| [`MASTER-ARCHITECTURE-BLUEPRINT.md`](./architecture/MASTER-ARCHITECTURE-BLUEPRINT.md) | Bản thiết kế kiến trúc tổng thể toàn diện | Phân bổ 615 endpoints vào 8 Bounded Contexts, ma trận di trú, chiến lược ORM (Bun ORM + pgx/v5), RBAC 4 cấp, Transactional Outbox, Multi-protocol interfaces. |
| [`NEXTGEN-GOLANG-DDD-SPEC.md`](./architecture/NEXTGEN-GOLANG-DDD-SPEC.md) | Đặc tả kỹ thuật Go Clean DDD | Chuẩn hóa tầng Domain (Zero external deps, ValidatedAggregate, Rich invariants), Application CQRS, Connect-RPC Protobuf contracts, SSE/WebSocket streaming. |
| [`CHANNEL-GATEWAYS-ARCHITECTURE.md`](./architecture/CHANNEL-GATEWAYS-ARCHITECTURE.md) | Kiến trúc cổng kết nối đa kênh (Channel Gateways) | Zalo Personal QR State Machine, Telegram MTProto/Bot, WhatsApp Gateway (WPPConnect/Baileys), Egress Proxy Pool (xoay vòng IP dân cư, chống checkpoint). |
| [`MODULAR-MONOLITH-TO-MICROSERVICES.md`](./architecture/MODULAR-MONOLITH-TO-MICROSERVICES.md) | Chiến lược phân rã Microservices | Đánh giá độ sẵn sàng phân rã (90%), điều kiện kích hoạt, checklist gỡ coupling (DB per service, Connect-RPC, NSQ) và runbook 4 bước bốc service độc lập. |
| [`GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md`](./architecture/GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md) | Quy chuẩn hiệu năng & chống 5 anti-patterns Go DDD | Khắc phục rò rỉ Memory/GC, N+1 query, Aggregate phình to, Context lifecycle và tư duy OOP sai lầm trong Go. |
| [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](./architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md) | Quản trị lỗi, ngoại lệ & khả năng chống chịu xuyên suốt 8 BCs | Phân loại Exception Taxonomy (Transient, Terminal, Security/Policy), Circuit Breaker, Exponential Backoff, DLQ & 3 tầng Observability (Loki/Prometheus/Postgres). |
| [`PROTOBUF-CONNECT-RPC-SPEC.md`](./architecture/PROTOBUF-CONNECT-RPC-SPEC.md) | Quy chuẩn Protobuf & Connect-RPC RPC Delivery | Chuẩn hóa schema protobuf, cấu hình Buf CLI, sinh mã nguồn Go và ánh xạ mã lỗi Connect-RPC. |
| [`ZALOCRM-FUNCTIONAL-CATALOG.md`](./archive/legacy-zalocrm/ZALOCRM-FUNCTIONAL-CATALOG.md) | Danh mục chức năng nghiệp vụ ZaloCRM cũ *(đã lưu trữ tại `archive/`)* | 792 endpoints & 27 workers phân tích từ mã nguồn Fastify, catalog 34 modules nghiệp vụ nguyên bản. |
| [`COPILOT-RAG-GUIDE-AND-AUTOMATION-ACTION-HARNESS-SPEC.md`](./contexts/07-aiagent/specs/COPILOT-RAG-GUIDE-AND-AUTOMATION-ACTION-HARNESS-SPEC.md) | RAG Hướng dẫn sử dụng & Action Harness Tự động hóa | Tra cứu RAG docs hệ thống trên GoSO Copilot toàn cục và Autonomy Gate L1 đề xuất tạo/gắn flow bám đuổi an toàn. |
| [`ROLE-BASED-RESOURCE-QUOTA-AND-USAGE-LIMIT-SPEC.md`](./architecture/ROLE-BASED-RESOURCE-QUOTA-AND-USAGE-LIMIT-SPEC.md) | Hạn mức Tài nguyên & Định mức theo Vai trò | Quy tắc quota AI & tài khoản social xuyên suốt `identity`, `channel`, `aiagent`. |
| [`CRM-FUNCTION-AND-MCP-COVERAGE-MATRIX.md`](./architecture/CRM-FUNCTION-AND-MCP-COVERAGE-MATRIX.md) | Ma trận kiểm toán Function & MCP 10 BCs | Đối soát `1,363 HTTP routes` thực tế trên 10 BCs, 5 silo cần hợp nhất và độ phủ MCP quy hoạch. |
| [`UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](./contexts/07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) | Đặc tả Unified CRM MCP Server toàn hệ thống | Kiến trúc Dual-Transport (MCP HTTP + Connect-RPC `GOSOCRMConnectorService`), 98 MCP Tools cho 10 BCs, RBAC/HITL & UI Copilot Chat. |
| [`ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](./architecture/adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md) | ADR System One (Laya/Jev) & Multi-Tenant Hybrid RAG | Kiến trúc pgvector Hybrid RAG + Laya ONNX trên server `105` cho CSKH tùy biến & tư vấn Storefront. |
| [`ADR-TENANT-PROJECT-MULTI-STOREFRONT-CHANNEL-POOL-PNL.md`](./architecture/adr/ADR-TENANT-PROJECT-MULTI-STOREFRONT-CHANNEL-POOL-PNL.md) | ADR 2 Tầng `Tenant → Project` (Đa Storefront, Channel Pool & P&L) | Tách `Project` theo loại dự án trong 1 `Tenant`, đa Storefront domain, tách pool `crawler` (Tenant) vs `seeding/sales` (Project), và sổ Lãi/Lỗ (P&L) + External Vertical Webhook (`xskt24h`). |

### 2.2 Đặc Tả 10 Bounded Contexts (`contexts/`)
> Thư mục chi tiết: [`contexts/README.md`](./contexts/README.md)

| Bounded Context | Thư Mục | Endpoints | Nội Dung Chính |
|---|---|:---:|---|
| **1. Identity & Settings** | [`contexts/01-identity/`](./contexts/01-identity/) | 72 | User, RBAC, Department, Device Session, Invariants & Repo Port |
| **2. Channel & Gateway** | [`contexts/02-channel/`](./contexts/02-channel/) | 95 | Zalo personal, Groups, Telegram MTProto, Egress proxy pool |
| **3. Customer & Lead** | [`contexts/03-customer/`](./contexts/03-customer/) | 92 | Contact Golden Record, Lead pool, Lists, Appointments, Repo Port |
| **4. Conversation & Media** | [`contexts/04-conversation/`](./contexts/04-conversation/) | 82 | Chat inbox, Messages, Presets, Folders, Media assets, Invariants |
| **5. Deal & E-commerce** | [`contexts/05-deal/`](./contexts/05-deal/) | 85 | Deals pipeline, Quotes báo giá, Products, Order store Pancake |
| **6. Marketing & Automation** | [`contexts/06-marketing/`](./contexts/06-marketing/) | 84 | Tags, Broadcast campaigns, Sequences nuôi dưỡng, Automation, [Competitor Spy & Auto-Post (Camoufox)](./contexts/06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md) |
| **7. AI Agent & Knowledge** | [`contexts/07-aiagent/`](./contexts/07-aiagent/) | 65 | Providers, AI Agents, RAG Knowledge base, Ops Radar |
| **8. Service API & Gateway** | [`contexts/08-serviceapi/`](./contexts/08-serviceapi/) | 40 | Public API daemons, HMAC auth, Webhooks, SLA Analytics |
| **9. Storefront** | [`contexts/09-storefront/`](./contexts/09-storefront/) | 61 | Giỏ hàng, Checkout, Coupons, Đơn Website, Bank Email Reconciliation |
| **10. Content** | [`contexts/10-content/`](./contexts/10-content/) | 14 | Bài viết, Trang tĩnh, Blocks nội dung Storefront & CMS |

### 2.3 Hướng Dẫn Sử Dụng CRM AI (`user-guide/`)
> Thư mục chi tiết: [`user-guide/README.md`](./user-guide/README.md) · **Cổng tài liệu chính thức:** [`/tutorial`](/tutorial) (tài liệu tích hợp trên cả `crmlocal` và `workplace`)

* Bộ tài liệu hướng dẫn sử dụng chi tiết **14 cụm chức năng** CRM AI kèm ảnh chụp màn hình thực tế từng bước (Quét Zalo, Tồn kho Website, Content Website, Hộp thư hợp nhất, Khách hàng/Deals, Đơn hàng/Đối soát, Marketing, AI Agent/MCP/Approvals, Đa kênh & Báo cáo, Cài đặt Tổ chức, Backoffice SLA/Sales/P&L, Browser Workers/Spy, LINE & Sức khỏe kênh, Integration Hub/Vận chuyển/Egress).

### 2.3 Đặc Tả Background Workers (`workers/`)
> Thư mục chi tiết: [`workers/README.md`](./workers/README.md)

* Chi tiết **27 Background Workers** (Queue workers, Cron jobs, Realtime sync, Cleanup tasks).
* Bảng tham số: Tần suất (Schedule), Cơ chế kích hoạt (NSQ / Cron / Redis stream), Batch size, Concurrency lock.

### 2.4 Kế Hoạch & Lộ Trình Di Trú (`migration/`)
> Thư mục chi tiết: [`migration/README.md`](./migration/README.md)

| Nhóm | Tài liệu | Mô tả |
|---|---|---|
| **Chiến lược tổng thể** | [`DDD-MIGRATION-MASTER-PLAN.md`](./migration/DDD-MIGRATION-MASTER-PLAN.md) | Kế hoạch tổng thể di trú Strangler Fig 4 pha, mô hình "2 cuốn sổ" (`Contact` + `ChannelProfile`), zero-downtime DB. |
| | [`SPRINT-MIGRATION-ROADMAP.md`](./migration/SPRINT-MIGRATION-ROADMAP.md) | Lộ trình chuyển đổi 7 Sprints từ bản production `release/orbstack-mini-20260924` (Bao gồm Sprint 7: Resilience & Observability). |
| | [`MVP-RESILIENCE-SPRINT-PLAN.md`](./migration/MVP-RESILIENCE-SPRINT-PLAN.md) | Kế hoạch triển khai Resilience & Error Handling cho MVP Release (Sprint 0 - Sprint 7, Loki/Prometheus/DLQ). |
| | [`PRODUCTION-GAP-ANALYSIS.md`](./migration/PRODUCTION-GAP-ANALYSIS.md) | Phân tích chênh lệch: 177 routes core ban đầu vs 615 routes production (thiếu 438 routes, Issues A–H). |
| | [`DETAILED-MIGRATION-WBS.md`](./migration/DETAILED-MIGRATION-WBS.md) | Phân rã công việc (WBS) gồm 8 Epics lớn, chi tiết module, route và technical specs. |
| **Dữ liệu kiểm toán** | [`PROD-ROUTES-AUDIT.json`](./migration/PROD-ROUTES-AUDIT.json) | Dữ liệu thô quét tự động 792 routes từ codebase Fastify. |

### 2.5 Scripts Công Cụ (`scripts/`)

| File | Mô tả |
|---|---|
| [`scan-prod-routes.js`](./scripts/scan-prod-routes.js) | Script Node.js quét tự động toàn bộ Fastify routes, HTTP methods và controllers từ codebase monolith ZaloCRM. |
| [`scan-omni-web.js`](./scripts/scan-omni-web.js) | Quét tự động toàn bộ API endpoint calls và HTTP methods từ codebase frontend `omni-web`. |
| [`compare-web-vs-core.js`](./scripts/compare-web-vs-core.js) | So khớp tự động giữa frontend calls (`omni-web`) và Go ServeMux routes (`omni-core`), phát hiện lệch 404/405. |
| [`check-bp-count.js`](./scripts/check-bp-count.js) | Kiểm toán và đối soát số lượng endpoint table trong Master Architecture Blueprint với backend Go. |

### 2.6 Vận Hành & Hạ Tầng Cục Bộ (`operations/`)

| File | Mô tả | Trọng tâm |
|---|---|---|
| [`ENV-CONFIG-SPEC.md`](./operations/ENV-CONFIG-SPEC.md) | Đặc tả biến môi trường toàn diện | Chuẩn hóa 12-factor cấu hình runtime cho Postgres, Redis, NSQ, SOCKS5 pool, R2/S3 storage và AI providers. |
| [`LOCAL-DEV-AND-DOCKER.md`](./operations/LOCAL-DEV-AND-DOCKER.md) | Hướng dẫn môi trường phát triển cục bộ & Docker stack | Docker Compose setup Postgres 16 (extensions: uuid, unaccent, pg_trgm), Redis 7, NSQ, Loki & Grafana. |
| [`DATABASE-MIGRATION-SPEC.md`](./operations/DATABASE-MIGRATION-SPEC.md) | Quy chuẩn migration & seeding dữ liệu gốc | Quản lý schema qua Bun ORM, quy tắc advisory lock, zero-downtime expand-contract, và seeding dữ liệu baseline. |
| [`ZALO-HISTORY-SYNC.md`](./operations/ZALO-HISTORY-SYNC.md) | Đặc tả đồng bộ lịch sử chat Zalo | Luồng operation `202` + polling `status`, `lastMsgID` pagination, giới hạn mobile consent & CMD 590/591. |

### 2.7 Quy Chuẩn, Lưu Trữ & Quy Trình Phát Triển

| File | Mô tả |
|---|---|
| [`AGENTS.md`](./AGENTS.md) | Tài liệu chuẩn duy nhất cho AI coding agents: Docs-First, Preload Skills, 4-Layer DDD layout, Go Performance & Anti-Patterns, Git/Sprint Board, Engineering Rigor & DB Migrations/Seeds. |
| [`CLAUDE.md`](./CLAUDE.md) | File trỏ gọn về [`AGENTS.md`](./AGENTS.md) và các tài liệu lõi cho Claude Code. |
| [`archive/README.md`](./archive/README.md) | Tài liệu lịch sử ZaloCRM v1 đã lưu trữ (`ZALOCRM-FUNCTIONAL-CATALOG.md` & 12 sơ đồ cũ). |

---

## 3. Bản Đồ 8 Bounded Contexts DDD

Hệ thống được quy hoạch thành **8 Bounded Contexts** chuẩn Clean Architecture trong backend Go (`omni-core/internal/`):

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   OMNI CORE SYSTEM                                     │
│                         (Golang DDD Clean Architecture Monolith)                       │
├────────────────────┬────────────────────┬────────────────────┬─────────────────────────┤
│ 1. Identity &      │ 2. Channel &       │ 3. Customer &      │ 4. Conversation &       │
│    Settings        │    Gateway         │    Lead            │    Media                │
│ internal/identity  │ internal/channel   │ internal/customer  │ internal/conversation   │
│ (72 endpoints)     │ (95 endpoints)     │ (92 endpoints)     │ (82 endpoints)          │
├────────────────────┼────────────────────┼────────────────────┼─────────────────────────┤
│ 5. Deal &          │ 6. Marketing &     │ 7. AI Agent &      │ 8. Service API &        │
│    E-commerce      │    Automation      │    Knowledge       │    Gateway              │
│ internal/deal      │ internal/marketing │ internal/aiagent   │ internal/serviceapi     │
│ (85 endpoints)     │ (84 endpoints)     │ (65 endpoints)     │ (40 endpoints)          │
└────────────────────┴────────────────────┴────────────────────┴─────────────────────────┘
```

Mỗi Bounded Context tuân thủ nghiêm ngặt mô hình 4 tầng độc lập:
1. **Domain (`domain/`)**: Zero external dependencies (chỉ dùng stdlib + `google/uuid`). Chứa Aggregates, Value Objects, Domain Events và Repository Ports (chỉ nhận `*Validated<Aggregate>`).
2. **Application (`application/`)**: Tách biệt Command (write) và Query (read) theo mô hình lightweight CQRS. Điều phối domain và ports, không chứa business logic.
3. **Infrastructure (`infrastructure/`)**: Triển khai persistence qua PostgreSQL (`Bun ORM` + `pgx/v5`), Redis stream, Transactional Outbox pattern, external clients.
4. **Interfaces (`interfaces/`)**: Đa giao thức — Connect-RPC (`grpc/`), RESTful HTTP (`http/`), Realtime streaming (`ws/` hoặc `stream/`).

---

## 4. Tầm Nhìn Đa Kênh (Multi-Channel Routing)

Omni Core là **Channel-Agnostic** (hoàn toàn không phụ thuộc vào một kênh cụ thể nào). Mọi tương tác kênh đều đi qua các gateway tương ứng:

| Kênh | Cơ chế kết nối | Package / Service | Trạng thái |
|---|---|---|---|
| **Zalo Cá Nhân** | WebSocket + HTTP sidecar (zca-js) | `internal/channel/interfaces/http/zalo` | Đang hoạt động |
| **Zalo OA / Bot** | Official API Webhook | `internal/channel/interfaces/http/integrations` | Đang hoạt động |
| **Telegram Personal** | MTProto protocol | `internal/channel/interfaces/http/telegram` | Đang hoạt động |
| **WhatsApp** | WPPConnect / Baileys Gateway RPC | `internal/channel/infrastructure/whatsapp` | Đang hoạt động (Issue #59) |
| **Facebook Messenger** | Meta Graph API Webhook | Gateway sidecar | Đang hoạt động |
| **Webchat Website** | Public HTTP + SSE Stream (`wc_token`) | `internal/channel/application/webchat` | Đang hoạt động |
| **LINE Cá Nhân** | Sidecar Node 24 (`@evex-dev/linejs`, Connect-RPC, E2EE + QR/PIN) | `omni-gateway-line` + `internal/channel/infrastructure/line` ([Spec](./contexts/02-channel/specs/LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md)) | Planned — Phase 1 |
| **LINE Official Account (OA)** | LINE Messaging API v2 Webhook + Reply/Push (Go Native) | `internal/channel/infrastructure/lineoa` ([Spec](./contexts/02-channel/specs/LINE-OA-OFFICIAL-API-SPEC.md)) | Planned — Phase 2 |
| **Egress Proxy Pool** | Quản lý pool proxy dân cư chống khóa tài khoản | `internal/channel` | Đang hoạt động |

---

## 5. Repositories Liên Quan Trong Hệ Sinh Thái

| Repo | Vai trò | Công nghệ |
|---|---|---|
| **`hongta0506/omni-core`** | Backend chính — Core Go DDD Clean Architecture đa kênh | Go 1.26+, Bun ORM, pgx/v5, Connect-RPC, NSQ |
| **`hongta0506/omni-docs`** | **Repo này** — Tài liệu kiến trúc, specs, WBS và HDSD | Markdown, JSON |
| **`hong.taxuan/omni-web-next`** | Frontend CRM AI hợp nhất | Next.js 16, React 19, Tailwind CSS v4 |
| **`hong.taxuan/omni-storefront`** | Website Storefront thương mại điện tử & Webchat widget | Next.js 16, React 19 |
| `ZaloCRM` | Codebase monolith cũ (Fastify/Node.js/Prisma) — cơ sở đối soát | Node.js, Fastify, Prisma |
| `goso` | Gateway AI — Universal Harness, LLM router, Gate Approval | Go, Python |
