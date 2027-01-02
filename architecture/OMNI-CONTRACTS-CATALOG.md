# Omni Contracts Catalog (NSQ Events & Internal Sync APIs)

> **Single Source of Truth (`omni-docs`).** Updated: `2027-01-02`.
> Repo nền đã khởi tạo trên GitLab theo [`ADR-004`](./adr/ADR-004-gitlab-polyrepo-federated-microservices.md):
> - **`omni-contracts`:** `https://gitlab.com/hong.taxuan/omni-contracts` (8 NSQ JSON Schemas, 21 proto files, `openapi/internal-sync.yaml`, `buf.yaml`)
> - **`omni-pkg`:** `https://gitlab.com/hong.taxuan/omni-pkg` (`v0.1.0` — `auth`, `errors`, `logger`, `migrate`, `outbox`, `pagination`, `resilience`, `uid`)
>
> **Bước tiếp theo:** `omni-growth` đã chuyển xong sang `gitlab.com/hong.taxuan/omni-pkg v0.1.0` (đã xóa `omni-growth/pkg/` duplicate, toàn bộ test + 3 binary PASS). Còn lại: chuyển `omni-core-clean` (khi hết batch PR đang mở) và generate/verify struct từ `omni-contracts`.

---

## 1. Quy Ước Chung Cho Mọi Event & API

- **Envelope / Correlation:** mọi message đều mang `tenant_id` (UUID), `idempotency_key` (deterministic hash), và `correlation_id` (tùy chọn khi trace).
- **Idempotency bắt buộc:** consumer lưu receipt theo `idempotency_key` — nhận lặp message phải trả ACK thành công và không tạo bản ghi trùng.
- **Retry & DLQ:** lỗi transient retry có backoff; lỗi terminal hoặc vượt `maxAttempts` đẩy sang topic `.dlq` tương ứng kèm `error_classification`, `attempts`, `raw_payload`.
- **Versioning:** chỉ thêm field optional (backward-compatible). Đổi tên/xóa/đổi kiểu field bắt buộc mở version mới (`v2`).

---

## 2. Danh Mục NSQ Topics (Async Event Bus)

### 2.1. Chiều `omni-growth` → `omni-core` (Brain → Hands)

| Topic | DLQ Topic | Idempotency Key | Payload chính | Trạng thái code |
|---|---|---|---|---|
| `growth.action_plan.approved` | `growth.action_plan.dlq` | `sha256(tenant_id + "\|" + audit_id)` | `{tenant_id, audit_id, idempotency_key, action_plan_json}` (`kpi_targets`, `website_tasks`, `seeding_plan`, `competitor_watchlist`) | **LIVE** (`growthbridge/events.go`, `audit/repositories.go`) |
| `growth.competitor.lead_detected` | `growth.competitor.lead_dlq` | `sha256(tenant_id + "\|" + signal_id)` | `{tenant_id, signal_id, source_url, author, intent_summary, confidence, idempotency_key}` | **LIVE** (`growthbridge/competitor_lead.go`, `competitor_store.go`) |
| `growth.kb.upsert_requested` | *(target DLQ)* | deterministic hash `(tenant_id, draft_id/key)` | FAQ / Prompt Gap từ GEO Audit cần đồng bộ vào `/ai/knowledge` (Hybrid RAG) | **PRODUCER LIVE** (`geo_store.go`), consumer `omni-core` cần nối hoàn chỉnh |
| `growth.citation_gap.detected` | *(nội bộ growth)* | deterministic hash | Tín hiệu domain thiếu trích dẫn trên AI engine | **LIVE** (`geoprobe_store.go`) |
| `growth.hallucination.detected` | *(nội bộ growth)* | deterministic hash | Cảnh báo AI trả lời sai thông tin brand | **LIVE** (`geoprobe_store.go`) |

### 2.2. Chiều `omni-core` → `omni-growth` (Hands → Brain / Lagging KPI)

| Topic | Idempotency Key | Payload chính | Trạng thái code |
|---|---|---|---|
| `core.lead.created` | `lead_id` | `{tenant_id, lead_id, attribution_source, ai_engine?, landing_url?, idempotency_key, occurred_at}` | **LIVE** (`growthbridge/publisher.go`, `kpi/ingest_event.go`) |
| `core.order.attributed` | `order_id` | `{tenant_id, order_id, amount, currency?, attribution_source, campaign_id?, idempotency_key, occurred_at}` | **LIVE** (`growthbridge/publisher.go`, `kpi/ingest_event.go`) |

---

## 3. Danh Mục Internal Sync HTTP / RPC APIs

| Producer | Method & Endpoint | Auth | Mục đích | Trạng thái |
|---|---|---|---|---|
| `omni-core` | `GET /api/v1/growth/readiness?market=...` | `Authorization: Bearer <OMNI_CORE_SERVICE_TOKEN>` + `X-Tenant-ID` (fail-closed) | Kiểm tra kênh kết nối (`facebook_connected`, `zalo_connected`, `video_social_connected`, `seeding_accounts_count`, `storefront_connected`) | **LIVE** (`cmd/server/growth_readiness.go`, pending deploy `.251` + token) |
| `omni-core` *(target `omni-gateway`)* | `POST /api/v1/service/messages/send` | `Bearer <OMNI_CORE_SERVICE_TOKEN>` + `X-Tenant-ID` | `omni-growth` (`GatewayAdapter`) bắn bài seeding / message qua kênh native của `omni-core` | **CLIENT LIVE** (`seeding/adapters/gateway_adapter.go`) |
| `omni-core` | `/storefront/content` | Service Token + `X-Tenant-ID` | `omni-growth` đẩy draft nội dung xử lý Prompt Gap sang Storefront CMS | **CLIENT LIVE** (`geo/dispatch_gap.go`) |
| `camoufox-probe` | `POST /v1/jobs/seeding-post` | `Bearer <CAMOUFOX_API_KEY>` | Thực thi seeding anti-bot channels (FB Groups, TikTok, Reddit, Forums) | **CLIENT LIVE** (`seeding/adapters/camoufox_adapter.go`) |
| `system-one-laya` | HTTP `:8095` | `SYSTEM_ONE_SECRET` | System One 2 cổng (Router/Handoff + Guardrail/Grounding) | **LIVE (`105`)** |
| `omni-optimizer` | HTTP `:8097` (`/healthz`, optimize) | `OPTIMIZER_SECRET` | Giải bài toán tối ưu phân bổ ngân sách/KPI/seeding (OR-Tools) | **LIVE** |

---

## 4. Vòng Lặp KPI 2 Chiều (Target vs Actual)

```text
omni-growth (Brain)
  ├─ Tính Target / Leading KPI (GEO score, SOV, AI traffic, seeding posts/week)
  └─ Phát growth.action_plan.approved (kèm kpi_targets[]) ──────────► omni-core (Hands)
                                                                          ├─ Lưu ActionPlanReceipt (idempotent)
                                                                          ├─ Giao Execution KPI & P&L nhân viên
                                                                          ├─ Thực thi Seeding / Content / Sales
                                                                          └─ Phát core.lead.created
  ◄───────────────────────────────────────────────────────────────────────── & core.order.attributed
  └─ Cập nhật Lagging KPI (Lead, Đơn, Doanh thu quy chiếu AI/Seeding)
```

---

## 5. Checklist Khi Tách Repo `omni-contracts`
1. Tạo `gitlab.com/<org-group>/omni-contracts` với `buf.yaml`, `buf.gen.yaml`.
2. Di chuyển toàn bộ JSON Schema của 7 topics ở Mục 2 vào `events/`.
3. Tạo contract proto/OpenAPI cho các endpoints Mục 3 trong `proto/` & `openapi/`.
4. Bật CI `buf lint` + `buf breaking` chặn PR phá vỡ tương thích ngược.
5. Cả `omni-core`, `omni-growth` (và `omni-gateway` sau này) import generated code từ `omni-contracts` thay vì tự copy struct.
