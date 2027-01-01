# Unified Observability & Alerting Plan (Omni Platform)

Kế hoạch hợp nhất hệ thống giám sát (Logs + Metrics + Uptime + Alerting) cho toàn bộ hệ sinh thái **Omni** (`omni-core-clean`, `omni-growth`, `omni-goso`, `omni-web-next`, `omni-storefront`, server `105` AI Plane, NSQ, Postgres, Cloudflare Tunnel).

> Mở rộng từ thiết kế log cơ bản tại [OBSERVABILITY-LOGS-GRAFANA.md](../architecture/OBSERVABILITY-LOGS-GRAFANA.md) vốn chỉ mới có `Loki + Promtail + Grafana` cho `omni-core` và **chưa** có Metrics, Uptime probe hay Alerting.

---

## 1. Kiến trúc tổng thể (1 stack, 3 trụ cột)

```mermaid
flowchart LR
  subgraph Workloads["Workloads (Local / VPC 251 + 105)"]
    CORE["omni-core (:8080/metrics)"]
    GOSO["omni-goso"]
    GW["meta / line gateways"]
    GAPI["omni-growth-api (:8098/metrics)"]
    GWRK["omni-growth-worker (:8081/metrics)"]
    GOPT["omni-optimizer (:8097/healthz)"]
    GWEB["omni-growth-web (:3240)"]
    LAYA["105 Laya ONNX (:8095/healthz)"]
    EMB["105 Embedding (:8096/healthz)"]
    NSQ["NSQ (:4151/stats)"]
    PG["Postgres / pgvector"]
  end

  subgraph Collect["Thu thập"]
    PROMTAIL["Promtail (docker.sock JSON)"]
    PROM["Prometheus (scrape /metrics)"]
    BB["Blackbox Exporter (HTTP probe)"]
  end

  subgraph Store["Lưu trữ & Hiển thị"]
    LOKI["Loki (:3100, retention 14d)"]
    GRAF["Grafana (:3300 local / nội bộ)"]
  end

  subgraph Alert["Cảnh báo"]
    GA["Grafana Alerting / Alertmanager"]
    TG["Telegram Bot Ops Channel"]
  end

  Workloads -->|"stdout JSON"| PROMTAIL --> LOKI --> GRAF
  CORE & GAPI & GWRK & GOPT & NSQ --> PROM --> GRAF
  GWEB & LAYA & EMB & CORE & GAPI --> BB --> PROM
  LOKI --> GA
  PROM --> GA
  GA --> TG
```

**Vì sao không tách lẻ nhiều tool?**
- `Grafana` là màn hình **duy nhất** (xem cả LogQL từ Loki lẫn PromQL từ Prometheus và quản lý Alert Rules bắn Telegram).
- **Không** chạy trùng với `next-server:3000`: bind Grafana ở **`127.0.0.1:3300:3000`** trên local (trên production `251` bind qua VPN/Tailscale hoặc Cloudflare Access, không public trực tiếp).

---

## 2. Phạm vi giám sát theo từng lớp

| Lớp | Thành phần | Tín hiệu thu thập | Nguồn |
|---|---|---|---|
| **Logs tập trung** | Toàn bộ container `omni-*` và `compose-*` | JSON `level`, `msg`, `bounded_context`, `submodule`, `action_taken`, `execution_duration_ms`, `error_classification` | `Promtail` đọc `/var/run/docker.sock` → `Loki` |
| **Metrics ứng dụng** | `omni-core`, `omni-growth-api`, `omni-growth-worker` | Request rate, error rate (5xx), latency p95/p99, Go heap/goroutines | `Prometheus` scrape `GET /metrics` |
| **Uptime / Readiness** | `growth.stonekitlabs.com`, `growth-api.stonekitlabs.com`, `omni-optimizer:8097`, `105:8095` (Laya), `105:8096` (Embedding), `omni-core:8080` | HTTP status 200, TLS/Tunnel sống, probe latency | `Blackbox Exporter` → `Prometheus` |
| **Queue / DB** | `omni-nsqd`, `omni-postgres`, `compose-postgres-1` | NSQ depth/requeue/timeout; PG connections, disk usage, pgvector query health | NSQ `/stats`, Postgres exporter / healthcheck |
| **Business / AI Pipeline** | `omni-growth` Auto-Audit & `omni-core` AI reply | `AUDIT_RUN_FAILED`, `AUDIT_RAG_EMBED_FAILED`, `AUDIT_ACTION_PLAN_OPTIMIZE_FAILED`, circuit breaker open, LLM 429/5xx | LogQL alert rules trên `Loki` |

---

## 3. Bộ Alert Rules chuẩn (bắn Telegram)

| Mức | Rule | Điều kiện kích hoạt | Ý nghĩa |
|---|---|---|---|
| **P0 (Critical)** | `ServiceDown` | `probe_success == 0` trong `1m` | `api`, `web`, `omni-optimizer`, `laya`, `embed` hoặc `omni-core` sập |
| **P0 (Critical)** | `AuditPipelineFailing` | `>= 3` log `AUDIT_RUN_FAILED` trong `10m` | Auto-Audit đang lỗi liên tiếp |
| **P1 (Warning)** | `CircuitBreakerOpen` | Log chứa `circuit breaker open` (`>= 1` trong `5m`) | Upstream (Laya/LLM/Embedding) mất kết nối hoặc 401/5xx |
| **P1 (Warning)** | `RAGOrOptimizerDegraded` | `AUDIT_RAG_EMBED_FAILED` hoặc `AUDIT_ACTION_PLAN_OPTIMIZE_FAILED` trong `10m` | Audit vẫn hoàn tất nhưng mất enrichment RAG/OR |
| **P1 (Warning)** | `High5xxRate` | Tỷ lệ HTTP 5xx `> 5%` trong `5m` | Lỗi backend tăng đột biến |
| **P1 (Warning)** | `NSQBacklogHigh` | Channel depth `> 500` hoặc tăng liên tục `15m` | Worker kẹt / consumer chết |
| **P2 (Info/Cap)** | `DiskAlmostFull` | `/`, `/mnt/data` hoặc `/var/lib/docker-mnt` `> 88%` | Sắp đầy đĩa (nguy cơ PG/Docker crash) |

---

## 4. Lộ trình triển khai 3 giai đoạn

### Phase 1 — Local Stack (tái sử dụng `omni-core-clean/deploy/observability/`)
- Bật **`loki` + `promtail` + `grafana`** (Grafana map `127.0.0.1:3300:3000` để tránh đụng `next-server:3000`).
- Dự trù dung lượng: ~`820 MB` image (`/var/lib/docker-mnt` hiện còn `~4.2G` trống → còn dư `~3.4G`).
- Giới hạn retention Loki: `72h` trên local để không phình đĩa.
- Xác nhận LogQL đọc được cả `{service="omni-core"}` lẫn `{container="compose-api-1"}` (`action_taken="AUDIT_RAG_EMBEDDED"`, `AUDIT_ACTION_PLAN_OPTIMIZED`).

### Phase 2 — Metrics + Uptime + Telegram Alerting
- Thêm `prometheus` + `blackbox-exporter` vào compose observability (dùng chung 1 file `deploy/observability/docker-compose.yml` có thể chạy độc lập với `omni-core` và `omni-growth`).
- Tạo provision sẵn:
  - Datasources: `Loki` + `Prometheus`.
  - Dashboards: `Omni Overview (All Services)`, `Omni Growth Auto-Audit & AI Plane`, `NSQ & Postgres Health`.
  - Contact point: **Telegram Bot** (token/chat_id đọc từ `.env`, **không** commit vào git).
  - Bật 7 Alert Rules ở mục 3.

### Phase 3 — Production (`251` + `105` / K3s)
- Deploy stack monitoring tập trung (khuyến nghị đặt trên `105` hoặc node ops riêng để `251` chết vẫn bắn được cảnh báo).
- Mở Promtail trên cả `251` và `105` đẩy về Loki trung tâm qua VPC `10.40.96.x`.
- Đặt retention Loki `14–30` ngày, Prometheus `15` ngày, backup dashboard provisioning trong Git.
- Không expose Grafana/Loki/Prometheus ra internet công khai (chỉ qua VPN/Tailscale hoặc Cloudflare Access).

---

## 5. An toàn & quy ước
- **Zero secret leaks:** Telegram bot token, Grafana admin password, Bearer tokens chỉ nằm trong `.env` / secret manager.
- **Tách biệt repo:** tài liệu kiến trúc & runbook observability của toàn hệ thống Omni lưu duy nhất tại `omni-docs` (`origin` GitHub + `gitlab`).
- **Tài nguyên tối thiểu trên local:** luôn giới hạn `mem_limit` (`loki: 256m`, `promtail: 128m`, `prometheus: 256m`, `grafana: 256m`) và `retention` ngắn.
