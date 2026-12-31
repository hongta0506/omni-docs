# ADR: Tách `omni-growth` Thành Golang Microservices Chuẩn K3s/K8s Cho Hệ Sinh Thái GEO, KPI, Seeding & Competitor Intelligence

- **Status:** Accepted (Ready for Implementation)
- **Date:** 2026-12-31
- **Decision Makers:** Architecture / Platform Engineering
- **Related Docs:**
  - [`architecture/OMNI-GROWTH-GEO-PLATFORM-SPEC.md`](../OMNI-GROWTH-GEO-PLATFORM-SPEC.md)
  - [`architecture/OMNI-GROWTH-GO-DDD-ARCHITECTURE.md`](../OMNI-GROWTH-GO-DDD-ARCHITECTURE.md)
  - [`architecture/MODULAR-MONOLITH-TO-MICROSERVICES.md`](../MODULAR-MONOLITH-TO-MICROSERVICES.md)
  - [`architecture/adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](./ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md)
  - [`architecture/PROJECT-KPI-PNL-SPEC.md`](../PROJECT-KPI-PNL-SPEC.md)

---

## 1. Bối Cảnh & Vấn Đề

Hệ thống đang mở rộng sang bài toán **Growth & GEO Operating System** khép kín 4 trụ cột:
1. **Landing Page 1-Domain Auto-Audit:** nhập 1 domain → tự động phát hiện brand, từ khóa/prompt, top đối thủ, chấm điểm GEO/AI Visibility và sinh **Action Plan**.
2. **KPI & Growth Execution Engine:** nhận Action Plan từ Landing Page → quản trị bộ KPI 2 tầng (Leading + Lagging) và điều phối thực thi.
3. **Storefront GEO Optimization & Cloudflare AI Traffic:** `/llms.txt`, `/llms-full.txt`, JSON-LD, content/FAQ theo Prompt Gap, đo AI crawlers & AI referrals.
4. **All-Channel Social Seeding & Continuous Competitor Listening:** tạo tín hiệu thương hiệu đa kênh & lắng nghe đối thủ liên tục, tận dụng **Hybrid RAG** và **System One (`Laya` ONNX 2 cổng)**.

Nếu tiếp tục nhồi toàn bộ khối này vào repo `omni-core`:
- **Rủi ro hiệu năng & ổn định:** Tải crawl, batch LLM prompt, lắng nghe hàng nghìn comment đối thủ và seeding có tính chất bursty/nặng I/O — dễ gây nghẽn tài nguyên và ảnh hưởng trực tiếp tới CRM/Chat realtime.
- **Rủi ro tốc độ phát triển & CI:** Repo `omni-core` đã có 8 Bounded Contexts lớn; thêm nhiều agent làm song song sẽ tăng xung đột route/migration/PR và kéo dài thời gian build/test.
- **Khó scale độc lập:** Cần scale ngang riêng các worker crawl/listener/batch-prompt mà không phải nhân bản toàn bộ CRM core.

---

## 2. Quyết Định Kiến Trúc

### 2.1. Tách riêng repo & microservice **`omni-growth`** viết bằng **100% Golang (Clean DDD)**
Tất cả thành phần có thể làm bằng Go đều làm bằng **Go** để tối ưu hiệu năng (concurrency goroutine, tiêu thụ RAM thấp, static binary ~20MB, cold-start nhanh):

| Service / Repo | Ngôn ngữ | Trách nhiệm chính | Database / State |
|---|---|---|---|
| **`omni-core`** *(giữ gọn)* | Go | CRM lõi (Identity, Conversation, Channels, Deal/Catalog, Storefront CMS, AI Sales) | `omni_db` (`105`) |
| **`omni-growth`** *(repo mới — 2 binary: `cmd/api`, `cmd/worker`)* | **Go (DDD)** | 1-Domain Auto-Audit, Keyword/Competitor Discovery, ActionPlan, KPI Engine, Storefront GEO API, All-Channel Seeding Planner & Dispatcher, Competitor Listening Aggregator | **`omni_growth_db`** (`pgvector` trên `105`, tách hoàn toàn khỏi `omni_db`) |
| **`omni-ai-plane`** *(đã chạy trên `105`)* | Python / ONNX / Go | `Laya` System One ONNX (`8095`), Embedding ONNX (`8096`), `router9` (`20128`) | Stateless / Model volumes |
| **`camoufox-worker`** *(đã có)* | Python / Browser | Chỉ dùng làm executor phụ cho các kênh/site chống bot bắt buộc headless browser | Stateless pool |
| **Cloudflare AI Traffic Worker** | TS/JS (Edge) | 1 Worker chung trên Cloudflare Edge bắt AI crawlers & AI referrers (`waitUntil`) cho toàn bộ storefront | Stateless Edge |
| **Frontends** | Next.js | `landing-page` (Public Audit), `omni-web-next` (CRM Growth/KPI/Seeding/Spy), `omni-storefront` (`/llms.txt`, JSON-LD, attribution) | Stateless |

### 2.2. Cách ly dữ liệu & Giao tiếp liên service
1. **Database-per-Service:** `omni-growth` sử dụng database riêng **`omni_growth_db`** (cùng cụm Postgres `pgvector:16-alpine` trên `105`), **tuyệt đối không query/join chéo bảng** với `omni_db`.
2. **Async Event Bus (ưu tiên):** Giao tiếp giữa `omni-growth` ↔ `omni-core` qua **NSQ** với `tenant_id`, `correlation_id`, `idempotency_key` và **Transactional Outbox + DLQ** (`growth_outbound_dlq`):
   - `growth.action_plan.approved` → `omni-core` khởi tạo Project/KPI/Storefront content tasks & Spy targets.
   - `growth.competitor.lead_detected` → `omni-core` đẩy cơ hội vào `Lead Pool`.
   - `growth.kb.upsert_requested` → `omni-core` đồng bộ FAQ/Prompt Gap vào `/ai/knowledge`.
   - `core.order.attributed` / `core.lead.created` → `omni-growth` cập nhật Lagging KPI.
3. **Sync Internal API (chỉ khi cần đọc nhanh):** HTTP/Connect-RPC nội bộ có Bearer service token + `X-Tenant-ID` xác thực, bọc `pkg/resilience.ExecuteWithRetry` + Circuit Breaker.

### 2.3. Chuẩn K8s/K3s-Native ngay từ đầu (không rewrite khi scale)
- Mọi binary Go (`cmd/api`, `cmd/worker`) phải đạt chuẩn **12-factor & K8s-native**:
  - Stateless hoàn toàn, cấu hình qua env/Secret/ConfigMap.
  - Endpoints `/healthz` (liveness), `/readyz` (readiness kiểm tra DB/NSQ/AI plane), `/metrics` (Prometheus).
  - Graceful shutdown trên `SIGINT`/`SIGTERM` (drain HTTP + hoàn tất job NSQ đang chạy trước khi thoát).
  - Migration tách thành job/CLI riêng (`cmd/migrate`, `AUTO_MIGRATE=false`) để chạy như **K8s Pre-Upgrade Job / init step** (tránh crash-loop khi migration lỗi).
  - Multi-stage `Dockerfile` (distroless/alpine) + thư mục `deploy/k8s/` (`Deployment`, `Service`, `HPA`, `Job`, `ConfigMap`) đi kèm repo ngay từ commit khởi tạo.
- **Lộ trình hạ tầng 2 bước không downtime:**
  - **Bước 1:** Triển khai `omni-growth` trên **K3s** (nhẹ ~400–500MB RAM cho control-plane, chuẩn 100% K8s API) hoặc chạy tạm Docker Compose chuẩn hóa ở node `105` trong giai đoạn bootstrap đầu tiên, tách node label `role=app-realtime` (`251`) và `role=data-ai` (`105`).
  - **Bước 2:** Khi tăng tenant/tải crawl, gắn thêm node `role=crawl-seed` vào cụm K3s và bật autoscale (`HPA` / `KEDA`) cho `omni-growth-worker` theo độ dài queue NSQ mà **không sửa 1 dòng code Go**.

---

## 3. Hệ Quả & Trade-offs

- **Ưu điểm:**
  - Bảo vệ tuyệt đối CRM realtime trên `.251` khỏi tải nặng của Crawl/Audit/Listening/Seeding.
  - Nhiều AI Agent & Developer có thể phát triển `omni-growth` song song mà không đụng chạm `omni-core`.
  - Hiệu năng tối đa nhờ Go goroutine pools + System One ONNX lọc ~90% nhiễu trước khi gọi `System Two`.
  - Sẵn sàng chạy trên K3s/K8s ngay khi cần scale ngang.
- **Trade-offs cần kiểm soát:**
  - Cần giữ kỷ luật contract event/API giữa `omni-growth` và `omni-core` (versioned schemas trong `omni-docs`).
  - Toàn bộ kỷ luật Go DDD & CI Gates (`AGENTS.md` + `verify_agents_rules.sh` + `go test -race`) phải được copy và kích hoạt ngay từ ngày đầu trong repo `omni-growth` để không sinh nợ kỹ thuật.
