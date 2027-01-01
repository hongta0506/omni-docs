# Unified Observability & Alerting Plan (Omni Platform — Full Inventory)

Kế hoạch hợp nhất hệ thống giám sát (**Logs + Metrics + Uptime + Channel/DLQ Health + Frontend Errors + External Dead-man + Alerting**) cho **toàn bộ** hệ sinh thái Omni trên cả **Local**, **VPS `251`**, **AI Plane `105`** và **Cloudflare Edge**.

> Mở rộng từ [OBSERVABILITY-LOGS-GRAFANA.md](../architecture/OBSERVABILITY-LOGS-GRAFANA.md). Tài liệu này là **SSOT** để dựng stack monitoring & alert rules không bỏ sót bất kỳ service hay kênh nào.

---

## 1. Kiến trúc 4 lớp (Không bỏ sót điểm mù)

```mermaid
flowchart LR
  subgraph L1["Lớp 1: Backend & Infra Containers"]
    CORE["omni-core / omni-core-staging"]
    GOSO["omni-goso (502 / upstream check)"]
    GW["meta / fb-daemon / line / mailserver"]
    CAMO["camoufox-worker (browser/AIO/seeding)"]
    GROWTH["omni-growth (api/web/worker/optimizer)"]
    AI105["105: Laya ONNX (:8095) & Embedding (:8096)"]
    INFRA["NSQ + DLQ / Redis / Postgres / pgvector"]
    CF["Cloudflare Tunnel & ai-traffic-worker"]
  end

  subgraph L2["Lớp 2: Thu thập & Probes"]
    PROMTAIL["Promtail (JSON + regex fallback)"]
    PROM["Prometheus (metrics + NSQ + PG)"]
    BB["Blackbox Exporter (HTTP/TLS/502 probe)"]
    DLQ["NSQ DLQ & Channel Silence Watcher"]
  end

  subgraph L3["Lớp 3: Frontend & External"]
    FE["GlitchTip / Sentry (web-next, growth/web, storefront)"]
    DM["External Dead-man Ping (Healthchecks.io / UptimeRobot)"]
  end

  subgraph L4["Lớp 4: Lưu trữ & Cảnh báo"]
    LOKI["Loki (:3100)"]
    GRAF["Grafana (:3300 local / VPN prod)"]
    TG["Telegram Ops Channel (P0 / P1 / P2)"]
  end

  L1 -->|"stdout/stderr"| PROMTAIL --> LOKI --> GRAF
  CORE & GOSO & GROWTH & INFRA --> PROM --> GRAF
  CORE & GOSO & GW & CAMO & GROWTH & AI105 & CF --> BB --> PROM
  INFRA --> DLQ --> PROM
  FE --> TG
  LOKI --> GRAF
  PROM --> GRAF
  GRAF -->|"Alert Rules"| TG
  GRAF -.->|"heartbeat 1m"| DM -.->|"nếu monitoring chết"| TG
```

---

## 2. Danh mục kiểm kê toàn bộ thành phần cần monitor

### 2.1. Core Backend & Microservices
| Service | Nơi chạy | Tín hiệu bắt buộc | Lỗi đặc trưng cần bắt |
|---|---|---|---|
| `omni-core` / `omni-core-staging` | Local + `251` | `/healthz`, `/metrics`, JSON logs | 5xx, panic, DB pool cạn, gọi GoSo/AI/gateway trả `502`/`504`/timeout, AI reply không chạy |
| **`omni-goso`** | Local + `251` | `/healthz`, `/metrics` (hoặc reverse-proxy probe), logs | **502 Bad Gateway**, upstream timeout khi `omni-core` gọi sang GoSo, lỗi DB init/schema, 401/403/5xx từ LLM/provider bên trong GoSo |
| `omni-web` / `omni-web-staging` (`omni-web-next`) | Local + `251` | HTTP `200`, SSR error logs, **GlitchTip/Sentry** | Next.js SSR 500, API proxy 502, hydration/JS runtime errors, CORS |
| `omni-storefront-staging` | `251` | HTTP `200`, SSR logs, **GlitchTip/Sentry** | Checkout/catalog lỗi, 5xx, chậm tải trang |
| `omni-gitlab-runner` | `251` | Container state, logs | Runner offline / kẹt CI job |

### 2.2. Omni Growth & GEO OS (`omni-growth`)
| Service | Nơi chạy | Tín hiệu bắt buộc | Lỗi đặc trưng cần bắt |
|---|---|---|---|
| `omni-growth-api` (`compose-api-1`) | Local (sau lên VPC) | `/healthz`, `/readyz`, `/metrics`, JSON logs | `AUDIT_RUN_FAILED`, `AUDIT_RAG_EMBED_FAILED`, `AUDIT_ACTION_PLAN_OPTIMIZE_FAILED`, circuit breaker open, 5xx |
| `omni-growth-worker` (`compose-worker-1`) | Local (sau lên VPC) | `:8081/healthz`, `:8081/metrics`, logs | Mất kết nối `nsqd`, topic consumer lỗi, retry/DLQ tăng |
| `omni-growth-web` (`compose-web-1`) | Local (sau lên VPC) | HTTP `200` qua `growth.stonekitlabs.com`, **GlitchTip/Sentry** | SSR/client 500, Cloudflare `1010`/`502`/`521`, API timeout |
| `omni-optimizer` (OR-Tools CP-SAT) | Local (sau lên VPC) | `:8097/healthz`, `solve_time_ms`, logs | `INFEASIBLE` bất thường, `DEGRADED_FALLBACK`, timeout, OOM (`mem_limit 1024m`) |
| `compose-postgres-1` (`omni_growth_db` + pgvector) | Local (sau lên VPC) | `pg_isready`, connections, disk, SQL check | Đầy đĩa, `growth_kb_chunks WHERE embedding IS NULL` bất thường, query lỗi |

### 2.3. Gateways & Toàn bộ kênh Omni
| Kênh / Service | Nơi chạy | NSQ Topics / DLQ | Lỗi đặc trưng cần bắt |
|---|---|---|---|
| **Meta / Messenger / IG** (`omni-meta-gateway`) | Local + `251` | `meta.inbound.events`, `meta.outbound.messages`, `meta.sync.tasks`, **`meta.inbound.dlq`**, **`meta.outbound.dlq`** | Token hết hạn (`OAuthException 190`), webhook đứt, rate limit, DLQ `> 0` |
| **Facebook Automation** (`omni-fb-gateway-daemon`) | `251` | `facebook.sync.tasks`, `social.publish.jobs`, `social.seeding.tasks` | Cookie/session die, checkpoint, publish fail liên tiếp |
| **Line** (`omni-line-gateway` / `line-gateway`) | Local + `251` | `line.sync.tasks` | Channel token lỗi, webhook `401`/`5xx`, sync treo |
| **Zalo** | Qua `omni-core` / worker | `zalo.outbound.messages`, `zalo.phonesync.ingest`, `zalo.sync.tasks` | Mất session, outbound fail, sync ngừng chạy |
| **WhatsApp** | Qua `omni-core` / worker | `whatsapp.history.sync`, `whatsapp.outbound.messages`, `whatsapp.sync.tasks` | Mất kết nối/disconnect, outbound fail |
| **Telegram** | Qua `omni-core` / worker | `telegram.outbound.messages`, `telegram.sync.tasks` | Bot token/403 blocked/429 flood |
| **Email** (`mailserver` / `webmail` + IMAP/SMTP) | `251` | `email.inbound.events`, `email.outbound.messages` | IMAP/SMTP auth fail, bounce tăng, bank-alert email parser lỗi |
| **Autoreply / Conversation** | Qua `omni-core` | `autoreply.outbound.messages`, `conversation.sync.buffer`, `channel.receipt.events` | AI reply bật nhưng outbound fail / kẹt buffer |

### 2.4. Crawler, Browser Automation & AI Plane
| Service | Nơi chạy | Tín hiệu bắt buộc | Lỗi đặc trưng cần bắt |
|---|---|---|---|
| **`camoufox-worker`** | `omni-core-clean/services/camoufox-worker` (khi deploy) | Container state, `/healthz`, `social.crawler.tasks`, **`social.crawler.dlq`**, logs | Crash Chromium/Camoufox, OOM/zombie tabs, proxy/IP block, captcha gate, `social.crawler.dlq > 0` |
| **Laya ONNX** (`system-one-laya`) | `105:8095` | `:8095/healthz`, latency, HTTP 401/5xx | Down, circuit breaker open, `SYSTEM_ONE_SECRET` sai (`401`), CPU quá tải |
| **Embedding Service** (`MiniLM-L12-v2`, 512d) | `105:8096` | `:8096/healthz`, latency, HTTP 5xx | Down, timeout, sai dimension (`!= 512`) |
| **LLM Provider** (`darkapi.dev` / Router9) | External API | HTTP status (`401/402/429/5xx`), latency, empty/invalid JSON | Hết quota/key lỗi, timeout, trả JSON sai schema |
| **KB / RAG Workers** | Qua `omni-core` | `kb.catalog.sync`, `kb.ingest.jobs` | Ingest lỗi, catalog sync dừng, embedding thiếu |

### 2.5. Hạ tầng dữ liệu, Queue & Edge
| Thành phần | Tín hiệu bắt buộc | Lỗi đặc trưng cần bắt |
|---|---|---|
| `omni-nsqd` + `omni-nsqlookupd` | `:4151/stats` (depth, requeue, timeout, in_flight, DLQ) | Consumer disconnect, backlog tăng, DLQ `> 0` |
| `omni-postgres` / `omni-redis` | Healthcheck, connections, memory, disk | Down, OOM Redis, pool saturation, disk `> 88%` |
| **Cloudflare Tunnel & `ai-traffic-worker`** | External HTTPS probe (`growth.stonekitlabs.com`, `growth-api.stonekitlabs.com`, `workplace.stonekitlabs.com`) + CF Worker errors | `502`/`521`/`522`/`530`/`1010` |
| **Host Disk / RAM / CPU** | `/`, `/mnt/data`, `/var/lib/docker-mnt` (local + `251` + `105`) | Đầy đĩa Docker, OOM kill container |

### 2.6. Dịch vụ Host (Systemd), Nginx, Cron, Storefronts & Nghiệp vụ bổ sung
*(Phát hiện thêm sau khi rà soát `251` systemd/crontab/ports và toàn bộ repos trong workspace)*

| Thành phần | Nơi chạy | Tín hiệu bắt buộc | Lỗi đặc trưng cần bắt |
|---|---|---|---|
| **`nginx.service`** (reverse proxy `:80/:443`) | `251` | Access/error log (file tail qua Promtail) + **TLS cert expiry** | **`502`/`504` upstream**, SSL hết hạn `< 14 ngày`, reload fail |
| **`omni-webhook.service`** (Staging CD Webhook) | `251` (systemd native) | `journald` / Promtail + `/healthz` | Crash, webhook GitHub/GitLab fail → deploy tự động dừng im lặng |
| **Host `postgres` (`:5432`)** | `251` (native systemd) | `postgres_exporter` / connection & WAL disk | Khác với Docker PG — down, cạn connection, backup lỗi |
| **Cron backup** (`/root/mail-backup.sh` `30 3 * * *`) | `251` | File log / exit code → dead-man ping (`Healthchecks.io`) | Backup fail hoặc dừng chạy im lặng nhiều ngày |
| **Tenant Storefronts & vệ tinh** (`PinNamPhuong`: `pnp-app`, `pnp-queue`, `pnp-nginx`, `pnp-mysql`; `alopin-fe`, `giaminhcosmetics-fe`, `nhachamda-fe`, `landing-page`) | Local / prod | HTTP probe `200`, `pnp-queue` backlog/failed jobs, `pnp-mysql` health | Web sập, queue Laravel kẹt/fail job, lỗi thanh toán/đơn hàng |
| **Business critical flows** (`internal/finance` bank-alert email → payment, `internal/deal` orders, `internal/aiagent` AI reply) | `omni-core` | LogQL/metrics theo bounded context (`finance`, `deal`, `aiagent`) | Bank-alert email ngừng đọc, order/webhook thanh toán lỗi, AI reply timeout/skip hàng loạt |
| **Dev/Tooling** (`cloudflared`, `rem-graph-mcp.service`, SSH tunnel `105`) | Local | Process/port check (`:8111`, `:8095`, `:8096`) | Rớt tunnel → `growth.stonekitlabs.com` trả `502/530` hoặc mất Laya/Embedding |
| **Server `105` container/host** | `10.40.96.3` | Node exporter + Docker state + Promtail đẩy về trung tâm | CPU saturation (ONNX), OOM, disk đầy |

---

## 3. Bộ Alert Rules chuẩn (bắn Telegram theo mức độ)

| Mức | Rule | Điều kiện | Kênh/Scope |
|---|---|---|---|
| **P0** | `ServiceDown` | `probe_success == 0` trong `1m` | `omni-core`, `omni-goso`, `omni-meta-gateway`, `line-gateway`, `omni-fb-gateway-daemon`, `camoufox-worker`, `growth-api`, `growth-web`, `omni-optimizer`, `laya`, `embed` |
| **P0** | `GoSo502OrUpstreamError` | `omni-core` gọi `omni-goso` trả `502`/`503`/`504` hoặc timeout (`>= 3` lần / `5m`) | `omni-core` ↔ `omni-goso` |
| **P0** | `NSQDLQNonEmpty` | `meta.inbound.dlq`, `meta.outbound.dlq`, hoặc `social.crawler.dlq` depth `> 0` | Meta / Camoufox / Crawler |
| **P0** | `AuditPipelineFailing` | `AUDIT_RUN_FAILED >= 3` trong `10m` | `omni-growth` |
| **P0** | `MonitoringDeadMan` | External ping ngừng nhận trong `3m` | Chính stack monitoring / host |
| **P1** | `CircuitBreakerOpen` | Log `circuit breaker open` `>= 1` trong `5m` | Laya / LLM / Embedding / OR |
| **P1** | `ChannelTokenOrAuthError` | Log `OAuthException 190`, `401 unauthorized`, `checkpoint`, `auth rejected` | Meta / FB / Line / Zalo / WhatsApp / Telegram / Email / Laya / darkapi |
| **P1** | `ChannelSilence` | Kênh đang bật có `0` inbound/outbound hoặc `outbound_failed >= 3` trong khung giờ hoạt động | Toàn bộ kênh Omni |
| **P1** | `CamoufoxFailureSpike` | Crash/OOM/timeout/captcha `>= 3` lần / `15m` | `camoufox-worker` |
| **P1** | `RAGOrOptimizerDegraded` | `AUDIT_RAG_EMBED_FAILED` hoặc `AUDIT_ACTION_PLAN_OPTIMIZE_FAILED` trong `10m` | `omni-growth` |
| **P1** | `High5xxRate` | HTTP 5xx `> 5%` trong `5m` | Tất cả HTTP APIs |
| **P1** | `NSQBacklogHigh` | Channel depth `> 500` hoặc tăng liên tục `15m` | Tất cả NSQ channels |
| **P1** | `DataQualityAnomaly` | `growth_kb_chunks WHERE embedding IS NULL` tăng hoặc `audit_crawled_pages = 0` khi `completed` | `omni-growth` |
| **P2** | `DiskAlmostFull` | `/`, `/mnt/data`, `/var/lib/docker-mnt` `> 88%` | Local / `251` / `105` |
| **P1** | `TLSCertExpiringSoon` | `probe_ssl_earliest_cert_expiry - time() < 14*86400` | Mọi domain `nginx` / Cloudflare |
| **P1** | `BackupOrCronMissed` | `/root/mail-backup.sh` không ping thành công trong `26h` | `251` cron backup |
| **P1** | `SystemdUnitDown` | `nginx`, `omni-webhook`, `postgresql` không active | `251` host services |
| **P1** | `StorefrontQueueFailed` | `pnp-queue` failed jobs `> 0` hoặc `pnp-app` HTTP `!= 200` | `PinNamPhuong` & các storefront |

---

## 4. Lộ trình triển khai 4 giai đoạn

1. **Phase 1 — Local Logs (`Loki + Promtail + Grafana`):**
   - Compose tách riêng tại `deploy/observability/` (không đụng `omni-core-clean/docker-compose.yml` khi có session khác sửa).
   - Grafana map **`127.0.0.1:3300:3000`** (tránh trùng `next-server:3000`).
   - Promtail parse **JSON (`level`, `msg`, `bounded_context`, `action_taken`, `error_classification`) + regex fallback (`ERROR|FATAL|panic|Exception|502 Bad Gateway|OAuthException|circuit breaker open`)** để bắt cả container không ghi JSON (`postgres`, `nginx`, `next`, `camoufox`).
   - Retention Loki trên local: `72h`.
2. **Phase 2 — Metrics + Probes + DLQ + Telegram Alerting:**
   - Thêm `Prometheus` + `Blackbox Exporter` + exporter/script nhẹ scrape `omni-nsqd /stats` (bao gồm cả **3 DLQ**) và probe `/healthz` cho `omni-core`, `omni-goso`, gateways, `camoufox-worker`, `growth`, `105:8095`, `105:8096`.
   - Cấu hình `Grafana Alerting` → Telegram Bot với đủ bảng rule mục 3.
3. **Phase 3 — Frontend Errors & Data Quality:**
   - Gắn **GlitchTip / Sentry** cho `omni-web-next`, `omni-growth/web`, `omni-storefront`.
   - Thêm SQL check định kỳ cho RAG embedding thiếu / audit rỗng / AI reply không gửi.
4. **Phase 4 — Production Cross-Node (`251` ↔ `105`):**
   - Đặt Monitoring trung tâm trên **`105`** (hoặc ops node riêng) để theo dõi **`251`**, và `Promtail` trên cả hai máy đẩy về qua VPC `10.40.96.x`.
   - Gắn 1 external dead-man ping (Healthchecks.io / UptimeRobot free) canh chính Grafana.
   - Không public trực tiếp Grafana/Loki/Prometheus ra internet (chỉ VPN/Tailscale hoặc Cloudflare Access).

---

## 5. An toàn & quy ước
- **Zero secret leaks:** Telegram bot token, Grafana password, Sentry DSN, Cloudflare tunnel token chỉ lưu trong `.env` / secret manager.
- **Không phá tài nguyên local:** đặt `mem_limit` (`loki: 256m`, `promtail: 128m`, `prometheus: 256m`, `grafana: 256m`) và retention ngắn (`72h`).
- **Tài liệu duy nhất tại `omni-docs`** (push đồng bộ `origin` GitHub + `gitlab`).

---

## 6. Snapshot kiểm tra thực tế (2027-01-01)

Kết quả audit trực tiếp trên **Local** và **VPS `251` (`posedius`)** trước khi triển khai Phase 1:

### 6.1. Hiện trạng stack Monitoring / Logs
- **Chưa chạy** container monitoring nào ở cả **local** lẫn **`251`** (`Loki`, `Promtail`, `Grafana`, `Prometheus`, `Alertmanager`, `Uptime Kuma`, `Sentry` = `0`).
- **Có sẵn trong repo:** `omni-core-clean/docker-compose.yml` (`lines 187–223`) đã khai báo `omni-loki` (`grafana/loki:3.0.0`, `:3100`), `omni-promtail` (`grafana/promtail:3.0.0`), `omni-grafana` (`grafana/grafana:10.4.0`, `:3000`).
- **Có sẵn endpoint `/metrics` trong `omni-growth`:** `api` (`cmd/api/wire_growth.go:136`) và `worker` (`cmd/worker/wire_workers.go:86`) đã expose `GET /metrics` (Prometheus).
- **Có sẵn metrics cho `cloudflared`:** `cloudflared-standby.service` trên local đã bật `--metrics 127.0.0.1:20251` (Prometheus scrape được ngay).
- **Structured JSON logs:** `omni-growth/pkg/logger/logger.go` xuất JSON chuẩn Loki (`trace_id`, `tenant_id`, `bounded_context`, `submodule`, `action_taken`, `execution_duration_ms`, `error_classification`).

### 6.2. Ràng buộc hạ tầng đã phát hiện
- **Port conflict local:** `0.0.0.0:3000` đang bị `next-server` chiếm → **Grafana bắt buộc map `127.0.0.1:3300:3000`**.
- **Dung lượng đĩa local:** `/` còn `6.8G` (`89%`), `/mnt/data` còn `11G` (`93%`), `/var/lib/docker-mnt` còn `4.2G` (`85%`) — đủ kéo `loki + promtail + grafana` (~`820 MB`), cần giới hạn retention `72h`.
- **Truy cập `105` (`10.40.96.3`):** HTTP `:8095` (Laya) và `:8096` (Embedding) thông qua SSH tunnel local (`172.24.0.1`), nhưng `ssh root@10.40.96.3` từ `251` trả `Permission denied (publickey)` → khi triển khai Phase 4 (Promtail / `node_exporter` trên `105`) cần dùng đúng user/SSH key quản trị `105`.
- **Nginx trên `251`:** `/etc/nginx/sites-enabled/` có `new-frontend.posedius.vn` (rà thêm `/etc/nginx/conf.d/` khi bật tail log + SSL probe ở Phase 2/4).
- **Local user systemd & cron bổ sung:** `cloudflared-standby.service` (`:20251/metrics`), `cloudflared-watchdog.service`, `dsh.service`, `antigravity-cli-daemon.service`, `football-dev.service` (`:3001`), crontab `*/5 * * * * /home/hongta/.dsh/logs/dsh-safety-net.sh`.
- **NSQ DLQ thực tế đang tồn tại trên local (`:4151/stats`):** `meta.inbound.dlq`, `meta.outbound.dlq`, `social.crawler.dlq` — cần rule alert `depth > 0`.
- **NSQ channels `growth.action_plan.approved`:** `omni-core-growth-action-plan` (của `omni-core`) và `omni-growth-kpi` (của `omni-growth-worker`) tách biệt hoàn toàn.

### 6.3. Checklist hành động tiếp theo
1. [ ] **Phase 1 (Local):** Dựng compose observability riêng (`Loki` + `Promtail` JSON + regex fallback + `Grafana` trên `127.0.0.1:3300:3000`, retention `72h`, `mem_limit` chặt) — không sửa `omni-core-clean/docker-compose.yml` khi có session khác đang làm.
2. [ ] **Phase 2:** Thêm `Prometheus` + `Blackbox Exporter` (scrape `omni-core`, `omni-growth-api/worker`, `cloudflared :20251`, `nsqd :4151/stats` DLQ, probe `omni-goso`, `105:8095/8096`, `omni-optimizer:8097`, `growth.stonekitlabs.com`) + **Telegram Bot** cho 18 alert rules.
3. [ ] **Phase 3:** Gắn **GlitchTip / Sentry** cho `omni-web-next`, `omni-growth/web`, `omni-storefront` + SQL data-quality checks.
4. [ ] **Phase 4:** Deploy cross-node (`251` ↔ `105`), tail `nginx` + `journald` (`omni-webhook`, host `postgres`), dead-man ping cho `/root/mail-backup.sh` và chính `Grafana`.

