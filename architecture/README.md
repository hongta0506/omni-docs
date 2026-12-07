# Omni Core Architecture Documentation

Hệ thống tài liệu kiến trúc kỹ thuật xuyên suốt toàn nền tảng **Omni Core** (Go Backend Clean DDD + Connect-RPC + Next.js Frontends).

> **Lưu ý cấu trúc gọn:** Các đặc tả chi tiết thuộc về riêng từng Bounded Context đã được chuyển về `../contexts/<bc>/specs/`; các Architecture Decision Records nằm tại `./adrs/`; tài liệu di trú lịch sử ZaloCRM v1 nằm tại [`../archive/README.md`](../archive/README.md).

---

## 1. Kiến Trúc Cốt Lõi & Xuyên Suốt Hệ Thống (`architecture/`)

| Tài liệu | Trọng tâm |
|---|---|
| [`MASTER-ARCHITECTURE-BLUEPRINT.md`](./MASTER-ARCHITECTURE-BLUEPRINT.md) | Bản thiết kế kiến trúc tổng thể: 8+ Bounded Contexts, ma trận 615 endpoints, ORM (Bun + pgx/v5), RBAC 4 cấp, Outbox, Multi-protocol. |
| [`CRM-FUNCTION-AND-MCP-COVERAGE-MATRIX.md`](./CRM-FUNCTION-AND-MCP-COVERAGE-MATRIX.md) | Ma trận kiểm toán function thực tế (`1,363 HTTP routes`) & độ phủ Unified MCP trên toàn bộ 10 Bounded Contexts (`01-identity` → `10-content`). |
| [`NEXTGEN-GOLANG-DDD-SPEC.md`](./NEXTGEN-GOLANG-DDD-SPEC.md) | Quy chuẩn Go Clean DDD: Domain zero-deps, `ValidatedAggregate`, CQRS commands/queries, Connect-RPC & streaming. |
| [`GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md`](./GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md) | Quy chuẩn hiệu năng & 5 anti-patterns Go DDD (Memory/GC, Pragmatic CQRS, Aggregate bloat, Context lifecycle, OOP traps). |
| [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](./CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md) | Exception Taxonomy, Retry + Jitter, Circuit Breaker, DLQ & Observability 3 lớp. |
| [`OBSERVABILITY-LOGS-GRAFANA.md`](./OBSERVABILITY-LOGS-GRAFANA.md) | Chuẩn log Loki, metrics Prometheus và dashboard Grafana ([`dashboards/goso-agent-lifecycle.json`](./dashboards/goso-agent-lifecycle.json)). |
| [`CHANNEL-GATEWAYS-ARCHITECTURE.md`](./CHANNEL-GATEWAYS-ARCHITECTURE.md) | Kiến trúc cổng đa kênh (Zalo OA vs zca-js/zcago, Telegram MTProto, WhatsApp, Egress Proxy Pool). |
| [`MODULAR-MONOLITH-TO-MICROSERVICES.md`](./MODULAR-MONOLITH-TO-MICROSERVICES.md) | Chiến lược và runbook 4 bước tách Bounded Context thành Microservice độc lập. |
| [`PROTOBUF-CONNECT-RPC-SPEC.md`](./PROTOBUF-CONNECT-RPC-SPEC.md) | Chuẩn schema Protobuf, Buf CLI, codegen Go/TS và ánh xạ mã lỗi `connect.Code`. |
| [`TIERED-STORAGE-CLIENT-EDGE-CACHE-SPEC.md`](./TIERED-STORAGE-CLIENT-EDGE-CACHE-SPEC.md) | Kiến trúc phân tầng lưu trữ 4 lớp (Zero-Raw-Message, IndexedDB Dexie.js, 7-day rolling buffer, OLAP). |
| [`ROLE-BASED-RESOURCE-QUOTA-AND-USAGE-LIMIT-SPEC.md`](./ROLE-BASED-RESOURCE-QUOTA-AND-USAGE-LIMIT-SPEC.md) | Đặc tả `SPEC-ARCH-QUOTA-001` về hạn mức tài nguyên AI và tài khoản mạng xã hội theo vai trò. |
| [`INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md`](./INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md) | **Hybrid 3-Tier Integration Hub (`SPEC-ARCH-INTEGRATION-HUB-001`)**: `pkg/fieldmap/` Declarative JSONPath Mapper, Custom ERP/Carrier Connectors + SSRF Guard, Live Dry-Run Sandbox & Layout UI (`/settings/integrations`). |
| [`TENANT-IDENTITY-KEYS-AND-DB-INDEX-OPTIMIZATION-SPEC.md`](./TENANT-IDENTITY-KEYS-AND-DB-INDEX-OPTIMIZATION-SPEC.md) | **Tenant Business Keys & PostgreSQL Index Optimization (`SPEC-ARCH-DB-IDX-001`)**: Ràng buộc duy nhất `tax_code`, `phone`, `website_normalized` + kiểm toán 160 migrations (bổ sung 11 hot-path/FK/partial indexes, drop index trùng an toàn, `scripts/db/audit_indexes.sql`). |
| [`STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](./STANDARD-GITHUB-ISSUE-SPECIFICATION.md) | Template chuẩn bắt buộc cho mọi GitHub Issue / PR của Backend và Frontend. |

---

## 2. Kiến Trúc Frontend (`FRONTEND-*.md`)

| Tài liệu | Trọng tâm |
|---|---|
| [`FRONTEND-NEXTJS-ARCHITECTURE-SPEC.md`](./FRONTEND-NEXTJS-ARCHITECTURE-SPEC.md) | Kiến trúc chuẩn CRM Next.js 16 (App Router, React 19, Tailwind v4, shadcn/ui, Zustand, TanStack Query). |
| [`FRONTEND-STOREFRONT-NEXTJS-SPEC.md`](./FRONTEND-STOREFRONT-NEXTJS-SPEC.md) | Đặc tả app Storefront Next.js cho shopper công khai (`omni-storefront`). |
| [`FRONTEND-NAV-LAYOUT-SPEC.md`](./FRONTEND-NAV-LAYOUT-SPEC.md) | Bố cục điều hướng 3 tầng (9 rail + 69 panel CRM, Website workspace, layout budgets). |
| [`FRONTEND-I18N-INTERNATIONALIZATION-SPEC.md`](./FRONTEND-I18N-INTERNATIONALIZATION-SPEC.md) | Quy chuẩn đa ngôn ngữ Frontend (`vi` / `en`). |
| [`FRONTEND-I18N-AUDIT.md`](./FRONTEND-I18N-AUDIT.md) | Báo cáo kiểm toán i18n kết hợp [`scripts/i18n-audit.py`](../scripts/i18n-audit.py). |

---

## 3. Quyết Định Kiến Trúc (`adrs/`)

| ADR | Nội dung |
|---|---|
| [`ADR-FRONTEND-WORKSPACE-VS-SEPARATE-APP.md`](./adrs/ADR-FRONTEND-WORKSPACE-VS-SEPARATE-APP.md) | Phân ranh giới CRM Website workspace (`omni-web-next`) vs Storefront công khai (`omni-storefront`). |
| [`ADR-STOREFRONT-BC-VS-SEPARATE-SERVICE.md`](./adrs/ADR-STOREFRONT-BC-VS-SEPARATE-SERVICE.md) | Đặt Storefront làm Bounded Context 09 trong `omni-core` trước khi tách service. |
| [`ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md`](./adrs/ADR-LINE-DUAL-CHANNEL-AND-SIDECAR-GATEWAY.md) | Tách sidecar Node 24 (`omni-gateway-line` + `@evex-dev/linejs`) cho LINE Cá nhân và Go Native cho LINE OA. |
| [`ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md`](./adrs/ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md) | Phân tách vòng đời Lead vs Customer Golden Record. |
| [`BOUNDED-CONTEXT-BC7-AIAGENT-VS-BC8-SERVICEAPI.md`](./adrs/BOUNDED-CONTEXT-BC7-AIAGENT-VS-BC8-SERVICEAPI.md) | Ranh giới giữa AI Agent (`07-aiagent`) và Service API (`08-serviceapi`). |

---

## 4. Đặc Tả Chuyên Sâu Theo Bounded Context (`contexts/<bc>/specs/`)

- **Channel (`02-channel`):** [`ZALO-GROUP-MEMBER-SCRAPING-AUTOMATION-SPEC.md`](../contexts/02-channel/specs/ZALO-GROUP-MEMBER-SCRAPING-AUTOMATION-SPEC.md), [`MULTI-CHANNEL-BROWSER-WORKER-SPEC.md`](../contexts/02-channel/specs/MULTI-CHANNEL-BROWSER-WORKER-SPEC.md), [`STOREFRONT-WEBCHAT-CHANNEL-SPEC.md`](../contexts/02-channel/specs/STOREFRONT-WEBCHAT-CHANNEL-SPEC.md), [`LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md`](../contexts/02-channel/specs/LINE-PERSONAL-GATEWAY-LINEJS-SPEC.md), [`LINE-OA-OFFICIAL-API-SPEC.md`](../contexts/02-channel/specs/LINE-OA-OFFICIAL-API-SPEC.md)
- **Customer (`03-customer`):** [`CUSTOMER-APPOINTMENT-SCHEDULING-SPEC.md`](../contexts/03-customer/specs/CUSTOMER-APPOINTMENT-SCHEDULING-SPEC.md)
- **Marketing (`06-marketing`):** [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](../contexts/06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md) (Camoufox Competitor Spy, AI Content Studio, Approval & Auto-Post) · [`CAMOUFOX-CRM-UI-DESIGN-SPEC.md`](../contexts/06-marketing/specs/CAMOUFOX-CRM-UI-DESIGN-SPEC.md) (6-Screen Stonekitlabs CRM UI & RBAC Navigation Design)
- **Conversation (`04-conversation`):** 10 specs về Chat Filter, Unread Count, Media Rendering/Queue/Picker, Forwarding, Reaction Sync, Quote/Reply Sync, Read Receipts, Human Takeover Lease ([`contexts/04-conversation/README.md`](../contexts/04-conversation/README.md)).
- **AI Agent (`07-aiagent`):** 11 specs trọng tâm, nổi bật [`UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../contexts/07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (`SPEC-ARCH-MCP-FULL-001` — Unified MCP Server cho toàn bộ 10 BCs), Agent Hands MCP, Floating Copilot Widget, Inbound Debounce & Re-engagement, Translation Flow, Copilot RAG & Action Harness, GoSO UI/Migration/Bridge/Dual-Transport ([`contexts/07-aiagent/README.md`](../contexts/07-aiagent/README.md)).
- **Storefront (`09-storefront`):** [`STOREFRONT-BC9-SPEC.md`](../contexts/09-storefront/specs/STOREFRONT-BC9-SPEC.md), [`STOREFRONT-COUPON-VOUCHER-SPEC.md`](../contexts/09-storefront/specs/STOREFRONT-COUPON-VOUCHER-SPEC.md), [`PAYMENT-METHODS-ADAPTER-SPEC.md`](../contexts/09-storefront/specs/PAYMENT-METHODS-ADAPTER-SPEC.md), [`BANK-EMAIL-RECONCILIATION-SPEC.md`](../contexts/09-storefront/specs/BANK-EMAIL-RECONCILIATION-SPEC.md).
- **Lịch sử ZaloCRM v1:** [`ZALOCRM-FUNCTIONAL-CATALOG.md`](../archive/legacy-zalocrm/ZALOCRM-FUNCTIONAL-CATALOG.md).
