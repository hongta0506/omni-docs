# Architecture Specification: Hybrid Meta Gateway (`omni-gateway-meta` via `mautrix/meta` + Camoufox Social Pool) & Queue-Backed Message Pipeline

- **Spec ID**: `SPEC-ARCH-META-002`
- **Status**: Approved for Phased Implementation (Mid/Long-Term Target Architecture)
- **Date**: 2026-12-13
- **Supersedes**: Python `fb-gateway-daemon` (`fbchat-muqit`) for Facebook Personal messaging
- **Extends**:
  - `FACEBOOK-SOCIAL-CAMOUFOX-AND-SYNC-SPEC.md`
  - `SOCIAL-SEEDING-CRAWLER-AND-SYNC-QUEUE-SPEC.md` (`SPEC-ARCH-QUEUE-001`)
  - `CHANNEL-GATEWAYS-ARCHITECTURE.md`
- **Reference Implementation Cloned**: `/mnt/data/Company/Admatrix/mautrix-meta` (`go.mau.fi/mautrix-meta`, License: `AGPL-3.0`, compatible with Omni `AGPL-3.0-or-later`)

---

## 1. Strategic Goal & Problem Solved

Running 1 Camoufox browser container per Facebook/Instagram account consumes **~300–450 MB RAM/account**, which does not scale to 50–500+ concurrent accounts. Conversely, Python `fbchat-muqit` lacks Messenger E2EE (causing `"Couldn't send"` on new 1-to-1 threads), has fragile response parsing, and does not support Instagram Personal DM.

By adopting a **2-Tier Hybrid Architecture** powered by **`go.mau.fi/mautrix-meta`** + **NSQ Message Queues**:

| Tier | Component | Tech Stack | Footprint | Responsibilities |
|---|---|---|---|---|
| **Tier 1: Realtime Messaging Gateway** | **`omni-gateway-meta`** (standalone Go 1.26 service) | `pkg/messagix` (Messenger Plaintext + E2EE via `libsignal`/`whatsmeow` + `securehistory`) & `pkg/instameow` (Instagram DM) + `uTLS` + Sticky Proxy | **~3–5 MB RAM / account** (200 accounts ≈ 1 GB RAM) | 24/7 realtime send/receive for **Facebook Personal (E2EE + Plaintext)** & **Instagram Personal DM**: text, media, replies, mentions, reactions, unsend, edits, typing, receipts, E2EE PIN/Labyrinth recovery, history sync. |
| **Tier 2: Browser Automation Pool** | **`omni/camoufox-worker`** (on-demand Docker pool via `DockerOrchestrator` + NSQ) | Camoufox (Firefox) + noVNC + Sticky Egress Proxy | **3–8 pooled containers** shared across hundreds of accounts | Interactive Login/2FA/Checkpoint (noVNC) to capture cookies (`c_user`/`xs`/`datr` for FB, `sessionid`/`csrftoken`/`ds_user_id` for IG), **Social Post Publishing**, **Post/Comment Crawling**, **Group Join/Discovery**, and **Seeding**. |

### Why Standalone Microservice (`omni-gateway-meta`) Instead of Direct `omni-core` Import?
Inspection of `mautrix-meta/go.mod` shows:
- Requires `go 1.26.0` (`toolchain go1.27.4`) and a custom `replace github.com/imroc/req/v3 => github.com/beeper/req/v3`.
- Isolating it in **`omni-gateway-meta`** (same pattern as `omni-gateway-line` and `omni-goso`) avoids Go toolchain / dependency conflicts in `omni-core`, enables independent horizontal scaling & zero-downtime restarts, and allows clean **library-swap isolation** behind `MetaPersonalGatewayPort`.

---

## 2. End-to-End Architecture & Queue-Backed Message Pipeline

**Mandatory Rule**: Every inbound message, outbound message, and sync task between `omni-gateway-meta` and `omni-core` MUST flow through **NSQ Queues** so switching libraries (`fbchat-muqit` → `mautrix-meta`), restarting gateways, or replaying failed deliveries **never drops or duplicates messages**.

```mermaid
flowchart TB
    subgraph Client["CRM AI (omni-web-next)"]
        UI["Chat / Friends / IG DM / Social UI"]
    end

    subgraph Core["omni-core (Go Modular Monolith)"]
        API["HTTP + Socket.IO Hub"]
        ADAPTER["MetaPersonalGatewayPort\n(Library-Agnostic Adapter)"]
        IN_CONS["Meta Inbound Consumer\n(Idempotent Dedupe + Media Mirror + WS Broadcast)"]
        OUT_DISP["Meta Outbound Dispatcher\n(Per-Account Lock + Retry + DLQ)"]
        SYNC_W["Meta Sync Worker\n(Friends / Threads / History / E2EE)"]
        PG[("PostgreSQL\nconversations / messages / meta_e2ee_state")]
    end

    subgraph NSQ["NSQ Queue Layer"]
        Q_IN[["meta.inbound.events\n(+ meta.inbound.dlq)"]]
        Q_OUT[["meta.outbound.messages\n(+ meta.outbound.dlq)"]]
        Q_SYNC[["meta.sync.tasks\n(+ meta.sync.dlq)"]]
    end

    subgraph Tier1["Tier 1: omni-gateway-meta (Go 1.26, ~4MB/acc)"]
        MSX["pkg/messagix\nFB Messenger (Plaintext + E2EE/Labyrinth)"]
        IGM["pkg/instameow\nInstagram Direct DM"]
        STATE[("Encrypted E2EE Device\n& Signal Key Store")]
    end

    subgraph Tier2["Tier 2: Camoufox Pool (On-Demand via NSQ)"]
        CFX["omni/camoufox-worker\nLogin/noVNC + Post + Crawl + Seeding"]
    end

    UI <--> API
    API --> Q_OUT
    API --> Q_SYNC
    Q_OUT --> OUT_DISP --> ADAPTER --> Tier1
    Q_SYNC --> SYNC_W --> ADAPTER --> Tier1
    Tier1 -->|"StreamEvents / Webhook"| Q_IN --> IN_CONS --> PG
    IN_CONS -->|"Socket.IO org:{orgId}"| API
    CFX -->|"Captured Cookies + Sticky Proxy"| PG
    Tier1 <--> STATE
```

---

## 3. Canonical NSQ Topics & Contracts (`pkg/nsq/topics.go`)

| Topic Constant | NSQ Topic | Channel | DLQ Topic | Purpose |
|---|---|---|---|---|
| `TopicMetaInboundEvents` | `meta.inbound.events` | `meta-inbound-consumer` | `meta.inbound.dlq` | Buffers all inbound FB Messenger (E2EE + Plaintext) and Instagram DM messages, reactions, unsends, edits, receipts before persisting into Conversation BC. |
| `TopicMetaOutboundMessages` | `meta.outbound.messages` | `meta-outbound-dispatcher` | `meta.outbound.dlq` | Outbound text/media/reaction/unsend for `facebook_personal` and `instagram_personal` with per-account pacing, retry backoff, and fail-closed error reporting. |
| `TopicMetaSyncTasks` | `meta.sync.tasks` | `meta-sync-worker` | `meta.sync.dlq` | Async `sync_friends`, `sync_threads`, `sync_groups`, `sync_history`, `sync_e2ee_backup` for FB Personal & IG Personal (`202 Accepted` + Socket.IO `sync:job-updated`). |

### Library-Swap & Zero-Loss Migration Guarantees
1. **Unified Deduplication Key**: Every message carries provider `channel_message_id` (`mid.$...` / Instagram `item_id`) persisted under `UNIQUE (conversation_id, channel_message_id)`. Switching an account from `fbchat-muqit` to `mautrix-meta` will never duplicate existing messages.
2. **Cookie Reuse (Zero Re-Login)**: `messagix` accepts the exact Facebook cookies (`c_user`, `xs`, `datr`, `sb`, `fr`) already encrypted in `channel_accounts.credentials`; `instameow` accepts Instagram cookies (`sessionid`, `csrftoken`, `ds_user_id`, `mid`, `ig_did`) captured via Camoufox Login Bridge.
3. **Encrypted E2EE Device & Signal Store**: `omni-gateway-meta` persists Signal/Armadillo device keys and Labyrinth backup state encrypted at rest (AES-256-GCM via `META_SESSION_MASTER_KEY`, never plaintext on disk) keyed by `account_id`, so container restarts preserve E2EE sessions without re-entering the 6-digit PIN.
4. **Sticky Proxy & uTLS Fingerprint**: Every `messagix.Client` and `instameow.Client` binds to the account's `egress_proxy_id` (`HTTP`/`SOCKS5`) and uses `refraction-networking/utls` to match the browser TLS fingerprint.
5. **Feature Flag Cutover (`META_GATEWAY_ENGINE`)**:
   - Per-account / global routing switch: `legacy_fbchat` | `mautrix_meta` (default `mautrix_meta` after verification), enabling safe canary migration account-by-account before decommissioning `services/fb-gateway-daemon`.

---

## 4. Feature Coverage Matrix (`mautrix/meta` Verified)

| Capability | Facebook Personal (`messagix`) | Instagram Personal (`instameow`) | Camoufox Tier 2 |
|---|---|---|---|
| **Login / 2FA / Checkpoint** | Cookie handoff from Camoufox | Cookie handoff from Camoufox | **Primary (noVNC)** |
| **Plaintext 1-1 & Group Chat** | Full send/receive + media | Full send/receive + media | Fallback only |
| **E2EE 1-1 & Group Chat** | **Full native (`e2ee-client.go`, `libsignal`)** | N/A (IG DM native) | Fallback only |
| **E2EE History Recovery (PIN/Code)** | **Full native (`pkg/messagix/securehistory`)** | Full history (`mdCoreSync`) | Fallback only |
| **Reactions / Unsend / Edit / Replies / Receipts** | Full native | Full native | — |
| **Posts / Comments / Group Join / Seeding / Spy** | Not applicable | Not applicable | **Primary (NSQ Queue)** |

---

## 5. Phased Implementation Roadmap (Tracked via GitHub & GitLab Issues)

- **Phase 1 — `omni-gateway-meta` Core Service (Facebook Messenger Plaintext + E2EE)**:
  - Scaffold standalone Go 1.26 service (`services/meta-gateway` or `omni-gateway-meta` repo) wrapping `go.mau.fi/mautrix-meta/pkg/messagix` with ConnectRPC/gRPC + internal HTTP control plane, encrypted E2EE Signal/Labyrinth state store, sticky proxy + uTLS, and Docker Compose integration.
- **Phase 2 — Queue-Backed Meta Adapter & Zero-Downtime Cutover in `omni-core`**:
  - Add `meta.inbound.events`, `meta.outbound.messages`, `meta.sync.tasks` (+ DLQs) in `pkg/nsq/topics.go`.
  - Implement library-agnostic `MetaPersonalGatewayPort`, NSQ inbound consumer, outbound dispatcher, and sync worker with canary flag (`META_GATEWAY_ENGINE`) to migrate `facebook_personal` off `fbchat-muqit` without losing messages.
- **Phase 3 — Instagram Personal DM (`instagram_personal`) via `pkg/instameow` + Camoufox Login**:
  - Enable `instagram_personal` channel end-to-end: Camoufox login cookie capture (`sessionid`/`ds_user_id`), `instameow` realtime DM send/receive/media/reactions/history sync through the same `omni-gateway-meta` & NSQ queues.
- **Phase 4 — Frontend (`omni-web-next`) Support & Decommission `fbchat-muqit`**:
  - Add Instagram Personal connection wizard (Camoufox + Sticky Proxy), channel filter/badges, E2EE PIN unlock flow for `omni-gateway-meta`, and retire Python `fb-gateway-daemon`.
