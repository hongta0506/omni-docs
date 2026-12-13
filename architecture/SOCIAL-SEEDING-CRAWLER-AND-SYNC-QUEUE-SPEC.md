# Architecture Specification: Queue-Backed Social Seeding, Post Publishing, Post Crawler & Channel Sync

- **Spec ID**: `SPEC-ARCH-QUEUE-001`
- **Status**: Approved for Implementation
- **Date**: 2026-12-13
- **Applies To**: `omni-core` (Go), `omni-web-next` (Next.js), `fb-gateway-daemon`, `omni-gateway-line`, `camoufox-worker`
- **Related Specs**:
  - `FACEBOOK-SOCIAL-CAMOUFOX-AND-SYNC-SPEC.md`
  - `CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`
  - `CHANNEL-GATEWAYS-ARCHITECTURE.md`

---

## 1. Executive Summary & Mandatory Queue Invariant

**Invariant**: Every long-running, browser-driven, external-API, or multi-step operation across **Social Posting, Seeding, Post/Comment Crawling, and Channel Sync (Messages, Friends, Groups, Group Members, E2EE History)** MUST execute asynchronously through a **durable queue (Postgres job record + NSQ topic + bounded worker pool + DLQ)**.

Synchronous execution inside HTTP handlers or fire-and-forget goroutines without persistence/retry/DLQ is **prohibited** because:
1. Cloudflare/Nginx reverse proxies terminate HTTP requests after 30–100s (`502` / `504` / `524`), silently losing work or leaving partial state.
2. Camoufox browser containers and unofficial channel gateways (Facebook, LINE, WhatsApp, Zalo, Telegram) require strict **per-account sequential locking**, **sticky egress proxy affinity**, and **anti-ban pacing** that cannot be enforced safely across concurrent HTTP handlers.
3. Transient upstream failures (proxy blip, rate limit, gateway restart) must retry with backoff instead of failing permanently, while `SecurityPolicy` / checkpoint errors must immediately pause the account and route the job to DLQ.

---

## 2. Current-State Audit Matrix (`omni-core`)

| Domain / Channel | Operation | Current Execution Path | Queue Status | Gap / Risk |
|---|---|---|---|---|
| **Zalo Personal** | Outbound, Sync, Phone Sync | `zalo.outbound.messages`, `zalo.sync.tasks`, `zalo.phonesync.ingest` (NSQ) | **Queued** | Compliant; ensure HTTP sync endpoints never fall back to blocking sync. |
| **Telegram Personal** | Outbound, Sync | `telegram.outbound.messages`, `telegram.sync.tasks` (NSQ) | **Queued** | Compliant. |
| **WhatsApp Personal** | Outbound, History Push | `whatsapp.outbound.messages`, `whatsapp.history.sync` (NSQ) | **Partial** | `SyncContacts`, `SyncGroups`, `SyncHistory` HTTP handlers (`whatsapp_handler.go`) still run **synchronously** even though `TopicWhatsAppSyncTasks` exists. |
| **LINE Personal** | Friends, Groups, Members, History Sync | Direct sync HTTP (`line/handler.go:639-737`) | **Not Queued** | Zero NSQ topic; blocks HTTP request, no retry/DLQ/job tracking. |
| **Facebook Personal** | Friends, Groups, History, Camoufox E2EE Sync | Direct sync HTTP (`personal_handler.go`, `personal_e2ee_handler.go`) | **Not Queued** | Zero NSQ topic; Camoufox E2EE + `fb-gateway-daemon` calls block HTTP and risk 504/524. |
| **Facebook Social (Camoufox)** | Target Discovery, Group/Page Post & Comment Crawl, Reply Comment | Direct sync HTTP (`fbsocial/handler.go:158-482`) | **Not Queued** | Launches Camoufox inside HTTP request; no durable retry or DLQ. |
| **Facebook Social (Camoufox)** | Publish Post (`fb_social_publish_jobs`) | Writes DB row `status='queued'` (`fbsocial/handler.go:484-543`) | **Broken (No Consumer)** | **No worker/consumer exists** to claim or execute `fb_social_publish_jobs`; jobs remain `queued` indefinitely. |
| **Marketing Seeding & Metrics** | Post Seeding & T+24h/T+72h Metrics | Single-goroutine 1-minute DB ticker (`seeding_and_metrics_worker.go`) | **Partial (No NSQ/DLQ)** | Sequential loop in one ticker; no NSQ fan-out, no real DLQ topic/replay, no backoff retry, no distributed per-account lock. |
| **Marketing Social Post** | Scheduled / Immediate Publish | DB ticker (`socialpost/scheduler.go`) | **Partial (No NSQ/DLQ)** | Needs unified dispatch into `social.publish.jobs` NSQ topic for horizontal workers, retry, and DLQ. |
| **Marketing Competitor Spy** | Competitor Post Crawl (`CrawlNow`) | Direct sync HTTP (`spy/commands/crawl_now.go`) | **Not Queued** | Blocks HTTP request while running Camoufox crawler; no queue/scheduler/DLQ. |

---

## 3. Target Queue Architecture: Seeding, Social Post Publishing & Post Crawler

### 3.1 Canonical NSQ Topics & Channels (`pkg/nsq/topics.go`)

| Topic Constant | NSQ Topic Name | Consumer Channel | DLQ Topic | Purpose |
|---|---|---|---|---|
| `TopicSocialPublishJobs` | `social.publish.jobs` | `social-publish-worker` | `social.publish.dlq` | Publish posts to Facebook Personal Groups/Pages (`fb_social_publish_jobs`) and Official Social / Marketing (`social_posts`). |
| `TopicSocialSeedingTasks` | `social.seeding.tasks` | `social-seeding-worker` | `social.seeding.dlq` | Execute seeding actions (comment, reply, react/like, share) & post-publish T+24h/T+72h metrics collection. |
| `TopicSocialCrawlerTasks` | `social.crawler.tasks` | `social-crawler-worker` | `social.crawler.dlq` | Crawl Facebook Groups/Pages posts & comments (`fbsocial`), discover targets (`SyncTargets`), and crawl competitor targets (`marketing/spy`). |
| `TopicFacebookSyncTasks` | `facebook.sync.tasks` | `facebook-sync-worker` | `facebook.sync.dlq` | Sync Facebook Personal friends, groups, message history (`fb-gateway-daemon`), and E2EE history (`camoufox-worker`). |
| `TopicLineSyncTasks` | `line.sync.tasks` | `line-sync-worker` | `line.sync.dlq` | Sync LINE Personal friends, groups, group members, and message history (`omni-gateway-line`). |
| `TopicWhatsAppSyncTasks` | `whatsapp.sync.tasks` | `whatsapp-sync-worker` | `whatsapp.sync.dlq` | Sync WhatsApp Personal contacts, groups, and history (wire existing topic constant). |

### 3.2 End-to-End Execution Flow (Outbox + Scheduler + NSQ Workers)

```mermaid
flowchart LR
    API["HTTP API / Cron Scheduler"] -->|"1. Persist job row (status=queued)"| PG[("PostgreSQL Job Tables")]
    API -->|"2a. Immediate job: Publish envelope"| NSQ[["NSQ Topics\n(publish / seeding / crawler / sync)"]]
    SCHED["Due-Job Dispatcher\n(FOR UPDATE SKIP LOCKED)"] -->|"2b. Scheduled job due: status=dispatched"| NSQ
    NSQ --> W["Bounded Worker Pool"]
    W -->|"3. Acquire per-account Redis lock"| REDIS[("Redis Lock + Daily Cap")]
    W -->|"4. Execute with Sticky Proxy"| EXEC["Camoufox Worker / Channel Gateway / Official API"]
    EXEC -->|"Success"| PG_OK["Update DB: status=completed\nEmit Socket.IO org:{orgId}"]
    EXEC -->|"Transient Error (retry < max)"| NSQ_RETRY["NSQ Requeue with Exponential Backoff"]
    EXEC -->|"Terminal / Max Retries"| DLQ[["NSQ DLQ Topic"]]
    EXEC -->|"Checkpoint / SESSION_EXPIRED"| PAUSE["Pause Account + All Queued Jobs\nEmit Alert + Route to DLQ"]
```

### 3.3 Job Lifecycle State Machine

Every queued job (publish, seeding, crawler, sync) follows a unified state machine stored in PostgreSQL:

| Status | Meaning | Transitions |
|---|---|---|
| `queued` | Accepted and persisted, waiting for immediate dispatch or `scheduled_at <= NOW()` | → `dispatched`, `paused`, `cancelled` |
| `dispatched` | Published to NSQ topic, awaiting worker pickup | → `running`, `queued` (stale lease recovery) |
| `running` | Worker acquired per-account Redis lock and is executing | → `completed`, `retry_scheduled`, `paused`, `failed`, `dead_letter` |
| `retry_scheduled` | Transient failure; requeued in NSQ with backoff (`30s`, `2m`, `10m`) | → `running`, `dead_letter` |
| `paused` | Halted automatically due to account checkpoint / 2FA / `SESSION_EXPIRED` or manual pause | → `queued` (after user resolves checkpoint & clicks Resume) |
| `completed` | Terminal success (stores result summary: `publishedUrl`, `postsSynced`, `commentsSynced`, `itemsSynced`) | — |
| `dead_letter` | Exhausted retries or terminal validation/policy error; published to `*.dlq` for inspection/replay | → `queued` (via admin/user Replay API) |
| `cancelled` | Cancelled by user before execution | — |

### 3.4 Envelope Contract (JSON)

All NSQ payloads across `social.*` and `*.sync.tasks` share a canonical envelope:

```json
{
  "jobId": "uuid",
  "tenantId": "uuid",
  "accountId": "uuid",
  "channelType": "facebook_personal | facebook_page | zalo_personal | line_personal | whatsapp_personal | telegram_personal",
  "taskType": "publish_post | seeding_comment | seeding_react | crawl_target | sync_targets | reply_comment | spy_crawl | sync_friends | sync_groups | sync_group_members | sync_history | sync_e2ee",
  "idempotencyKey": "sha256-or-deterministic-key",
  "attempt": 1,
  "maxAttempts": 3,
  "priority": 5,
  "payload": {},
  "enqueuedAt": "2026-12-13T03:45:00Z"
}
```

### 3.5 Anti-Ban, Concurrency & Safety Controls (Mandatory for Seeding / Posting / Crawler)

1. **Per-Account Sequential Lock (Redis)**:
   - Key: `lock:social:account:{accountId}` (TTL = job timeout + 30s, refreshed via heartbeat).
   - If another job for the same `accountId` holds the lock, the worker calls NSQ `RequeueWithoutBackoff(15s)` — guaranteeing **never two Camoufox sessions or parallel actions on the same account**.
2. **Global Camoufox Pool Capacity Guard**:
   - Worker respects `MAX_CONCURRENT_CAMOUFOX_JOBS` (default: `2` on local/small VPS, configurable per node).
   - Exceeding capacity requeues smoothly in NSQ instead of OOM-killing Docker.
3. **Humanized Pacing & Daily Quotas**:
   - Randomized jitter (`15s–90s`) between consecutive seeding/posting/crawl actions on the same account.
   - Daily caps enforced atomically via DB + Redis counter before launching browser (`publish_post`: default 10/day, `seeding`: default 30/day, `crawl`: default 50/day).
4. **Sticky Egress Proxy Affinity**:
   - Every Camoufox job MUST resolve the account's bound `egress_proxy_id` (fail-closed if proxy is unhealthy/missing for accounts requiring proxy).
5. **Checkpoint / Session-Expired Circuit Breaker**:
   - Any `CHECKPOINT_DETECTED`, `2FA_REQUIRED`, or `SESSION_EXPIRED` error immediately:
     - Marks account `checkpoint_required` / `disconnected`.
     - Transitions all `queued` jobs for that `accountId` to `paused`.
     - Routes the failing job to DLQ with `error_classification = SECURITY_POLICY` (zero retries).
     - Emits Socket.IO notification to `org:{tenantId}`.

### 3.6 Error Classification & Retry Policy

| `ErrorClassification` | Examples | Retry Behavior |
|---|---|---|
| `TRANSIENT` | Network timeout, proxy 502/503, Camoufox container start timeout, rate limit 429 | Requeue in NSQ with exponential backoff (`30s` → `2m` → `10m`), max 3 attempts; then route to `*.dlq`. |
| `SECURITY_POLICY` | Facebook Checkpoint, 2FA, `SESSION_EXPIRED`, account banned | **0 retries**. Pause account + pause queued jobs + route to `*.dlq` + emit UI alert. |
| `TERMINAL` | Target URL deleted/404, invalid payload, account deleted, missing permissions | **0 retries**. Mark `failed` / `dead_letter` + route to `*.dlq`. |

### 3.7 HTTP API Contract & Realtime Progress

- **All trigger endpoints return `202 Accepted` immediately** (never block waiting for Camoufox or external gateway):
  - `POST /api/v1/facebook-social/targets/{targetId}/crawl` → `202 { jobId, status: "queued" }`
  - `POST /api/v1/facebook-social/publish-jobs` → `202 { jobId, status: "queued" }`
  - `POST /api/v1/facebook-social/posts/{postId}/comments/{commentId}/reply` → `202 { jobId, status: "queued" }`
  - `POST /api/v1/social/posts/{id}/seeding` → `202 { jobs: [...] }`
  - `POST /api/v1/marketing/spy/targets/{id}/crawl` → `202 { jobId, status: "queued" }`
  - `POST /api/v1/channels/{channel}/accounts/{id}/sync-{friends|groups|group-members|history|e2ee}` → `202 { jobId, status: "queued" }`
- **Job Inspection & Replay Endpoints**:
  - `GET /api/v1/queue/jobs` (filter by `domain`, `channel`, `accountId`, `status`, paginated)
  - `POST /api/v1/queue/jobs/{id}/retry` (re-enqueue `failed` / `dead_letter` / `paused` job)
  - `POST /api/v1/queue/jobs/{id}/cancel`
- **Socket.IO Realtime Events** (scoped to `org:{tenantId}`):
  - `social:job-updated` `{ jobId, taskType, accountId, status, progress, result, error }`
  - `sync:job-updated` `{ jobId, channelType, taskType, accountId, status, syncedCount, error }`

---

## 4. Implementation Rollout Plan (Tracked via GitHub Issues)

1. **Issue A (P0 — Core Queue Foundation & Social Publish/Crawler/Seeding Workers)**:
   - Add NSQ topics (`social.publish.jobs`, `social.seeding.tasks`, `social.crawler.tasks` + DLQs) in `pkg/nsq/topics.go`.
   - Implement `fb_social_publish_jobs` consumer worker + move `fbsocial` (`SyncTargets`, `CrawlTarget`, `ReplyComment`) and `marketing/spy` (`CrawlNow`) off sync HTTP onto `social.crawler.tasks` / `social.publish.jobs`.
   - Refactor `SeedingAndMetricsWorker` and `SocialPostScheduler` to act as thin DB-to-NSQ dispatchers with per-account Redis lock, retry backoff, and real DLQ topics.
2. **Issue B (P0 — Channel Sync Queue for Facebook Personal, LINE Personal & WhatsApp Personal)**:
   - Add `facebook.sync.tasks` + `line.sync.tasks` (+ DLQs) and wire `whatsapp.sync.tasks`.
   - Convert all blocking HTTP sync endpoints (`sync-friends`, `sync-groups`, `sync-group-members`, `sync-history`, `sync-e2ee`) across Facebook Personal, LINE Personal, and WhatsApp Personal to enqueue durable sync jobs and return `202 Accepted` with Socket.IO progress updates.
3. **Issue C (P1 — Queue Monitor & DLQ Replay UI in `omni-web-next`)**:
   - Handle `202 Accepted` + `social:job-updated` / `sync:job-updated` Socket.IO events in Friends/Groups/Social/Seeding/Crawler screens, plus a Queue & DLQ status drawer with Retry/Pause/Cancel controls.
