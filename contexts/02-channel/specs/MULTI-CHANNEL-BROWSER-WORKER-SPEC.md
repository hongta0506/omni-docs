# Multi-Channel Browser Worker — Resource, Networking & Identity Spec

> Scope: Camoufox worker containers for Facebook / Instagram / TikTok (crawler + customer login + auto-post).
> Status: **CORE GO ORCHESTRATOR IMPLEMENTED (`#2029`–`#2031`); Worker Image & End-to-End CRM Pipeline (Competitor Spy → AI Content → Auto-Post) specified in [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](../../06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md).**
> This document is the contract for `internal/docker`, `internal/mcp`, `internal/channel`, `internal/profile`.

---

## 1. Locked decisions

Six open questions were resolved before implementation. These are binding; changing one requires editing this file first.

| # | Question | Decision | Consequence |
|:--:|---|---|---|
| 1 | Pool size | **Dynamic**, derived from measured free memory | No fixed replica count anywhere in config |
| 2 | Crawler accounts | **2–3 accounts per platform** (not total) — seeding needs parallel personas | 3 platforms × 3 accounts = **9 static proxies**, 9 profiles |
| 3 | Login session TTL | **90 minutes**, extensible while active | Long enough for 2FA and onboarding |
| 4 | noVNC exposure | **Path-based reverse proxy** through `omni-core` | Never a raw `host:port` through the tunnel |
| 5 | Compute placement | **2 Vultr servers, reachable only over SSH** | `NodeTransport` = SSH; no docker TCP socket, no exposed daemon |
| 6 | Media storage | `/data/uploads/{user_id}/`, **separate from profile dir** | Profile reset never deletes user media |
| 7 | Proxy procurement | **Operator buys them manually**; `internal/channel/domain/proxy` owns binding only | No proxy-vendor API integration in scope |

### 1.0 Seeding is why 2–3 accounts *per platform*

A single account per platform cannot seed: the second persona commenting on the first persona's post, from the
same IP, same profile and same cookie jar, is one identity talking to itself. 2–3 independent accounts per
platform is the minimum for a believable interaction graph (author, commenter, reactor) — and it is also what
makes sharding meaningful, because a shard needs something to shard across.

Budget consequence, stated plainly: **9 crawler profiles, 9 static proxies, 9 permanent browser identities.**
That is the real cost of decision 2 and it should be confirmed against the proxy bill before implementation.

### 1.1 Why sharding replaces rotation

An earlier draft said "one profile = one static proxy" *and* "split load across the worker pool". Those two
requirements contradict each other: rotating a single competitor target across several residential IPs is the
single strongest bot signal IG and TikTok evaluate. With only 2–3 crawler accounts, rotation buys nothing and
costs detection risk.

Locked model: **target → account assignment is sticky.** `crawler_accounts` maps `(platform, target_key)` to one
account id. The same account, the same profile directory and the same static proxy crawl that target forever.
Load balancing happens at the *target* level (which account owns which target), never inside one target's
crawl history.

---

## 2. Memory budget — measured, not estimated

Measured on the primary host on 2026-12-03:

```text
RAM total     : 30 GB    (13 GB in use, 17 GB available)
CPU           : 6 cores
disk /mnt/data: 138 GB    (43 GB free, 70% used)
docker        : 6 CPU / 32.9 GB
```

Per-container measured decomposition:

```text
Xvfb + x11vnc + noVNC + websockify   ~120–180 MB
Camoufox (headless=False, Xvfb)       ~450–900 MB
camoufox-mcp-server (Playwright)      ~80–150 MB
------------------------------------------------
total per container                   ~750 MB – 1.2 GB
```

### 2.1 Per-container limits

```yaml
crawl:            # 24/7 system pool
  cpus: 1.0
  mem_limit: 1280m
  memswap_limit: 1280m      # no swap: swapping Firefox makes it unusable, not slower
  shm_size: 512m
  pids_limit: 512

login:            # customer remote login, ENABLE_NOVNC=true
  cpus: 1.0
  mem_limit: 1536m
  memswap_limit: 1536m
  shm_size: 1g
  pids_limit: 512

post:             # on-demand cross-posting, ENABLE_NOVNC=false
  cpus: 1.5
  mem_limit: 1536m
  memswap_limit: 1536m
  shm_size: 512m
  pids_limit: 512
```

`shm_size` is mandatory. Firefox crashes silently — no error, no log — with the default 64 MB `/dev/shm`.

`memswap_limit == mem_limit` is intentional: a swapped browser is a browser that misses timings and gets flagged.
OOM-kill is the right outcome; the scheduler retries on another node.

### 2.2 Dynamic pool sizing

The pool size is not a constant. It is recomputed every scheduling tick:

```text
reserve_host   = 4 GB      # core, postgres, nsq, frontend, supervision
reserve_node   = 2 GB      # OS + docker daemon on a worker node

free_for_crawl = max(0, (node_mem_available - reserve_node) / crawl_mem_limit)
```

Rules:

1. **Admission control reads real memory**, never a configured replica count. `docker info` on the target node
   (or the cgroup `memory.available` of the node) is the only input.
2. **Never scale to zero.** A newly started container takes 20–40 s before it is useful, so the pool has a
   `min_ready` floor of **1 per platform** that is kept warm even under memory pressure.
3. **Scale down last-in-first-out**, and only containers that are idle (no in-flight crawl) and older than
   `drain_grace = 5 min`.
4. **A crawl that would exceed the budget waits.** It does not get assigned to a node that cannot host it, and it
   does not start a container that will OOM-kill mid-crawl.
5. Numbers on the primary host, from the formula above: `(17 - 2) / 1.25 ≈ 12` crawler slots in theory, but
   **capped at 6** because CPU is the second constraint (6 cores, one core per container at `cpus=1.0`) and
   because dev + prod frontend + core share the box.

> **Pool cap on this host is CPU, not RAM.** 6 cores → 6 concurrent `cpus=1.0` containers is the honest ceiling
> even though memory would allow more.

### 2.3 Two nodes

Crawler capacity is split across `.251` and `.105`. The budget above applies **per node**; the scheduler's
`admit()` evaluates both and picks the node with more headroom for the job's class.

### 2.4 Disk

```text
profile dir (Firefox, with cache)   150–400 MB each
uploads (user media)                unbounded, user-driven
```

At 43 GB free on `/mnt/data` the profile budget is roughly 140 profiles before pressure. Required controls:

- profile size cap enforced at session end (`du -sm`, warn > 400 MB, hard-fail > 800 MB);
- `browser.cache.disk.enable=false` in the profile prefs — cache is the largest disposable part;
- uploads live on their own volume and are **never** inside the profile directory (§1 decision 6);
- GC job: orphaned profiles (no `profiles` row) deleted after 7 days.

---

## 3. Container lifecycle contract

### 3.1 Labels — the source of truth for reconciliation

Every container created by the orchestrator carries:

```text
omni.managed      = "true"
omni.owner        = "user_{id}"          # or "system" for the crawler pool
omni.purpose      = "login" | "post" | "crawl"
omni.profile      = "{profile_id}"
omni.node         = ".251" | ".105"
omni.started_at   = RFC3339
omni.deadline     = RFC3339              # hard TTL; supervisor enforces
omni.session_id   = UUID                 # links to the noVNC proxy session
```

### 3.2 Reconciliation on startup

`omni-core` must adopt or reap, never assume an empty docker world. On boot:

1. list containers with `omni.managed=true`;
2. past `omni.deadline` → stop and remove (log the reap);
3. not past deadline and `purpose=login` → re-attach the noVNC proxy route;
4. not past deadline and `purpose=crawl` → re-attach to the pool as ready;
5. container running with no matching `profiles` row → orphan, remove after `orphan_grace = 10 min`.

This is the same failure class already fixed in this repo for NSQ consumers (§6.2 of the frontend notes):
a worker that survives a core restart must be re-adopted, not silently abandoned.

### 3.3 TTLs

```text
login : 90 min   (decision 3), renewed on client activity, hard ceiling 3 h
post  : 20 min   hard
crawl : no per-container TTL, but max 50 link fetches/hour/account on IG/TikTok
```

A renewing login session still has a hard ceiling, so a browser cannot be pinned forever by an idle tab.

---

## 4. Networking

### 4.1 Why path-based proxy

The public hostname reaches the origin through a token-managed Cloudflare tunnel whose ingress lives in the
dashboard. A tunnel routes by hostname/path; it does not forward arbitrary ports. A noVNC iframe pointing at
`http://ip:32768` therefore cannot work in production even though it works on localhost.

Locked route shape:

```text
GET /api/v1/browser/{session_id}/vnc         → websocket upgrade  → 127.0.0.1:{host_port}
GET /api/v1/browser/{session_id}/web/        → noVNC static assets
```

The proxy MUST:

- authenticate with the same JWT/tenant middleware as the rest of `/api/v1`;
- verify `session.auth` maps `session_id` to the requesting user, so one tenant cannot open another's browser;
- strip `Origin` mismatch by rewriting, because noVNC's websocket check rejects the proxied origin otherwise;
- set `X-Forwarded-*` so noVNC builds correct asset URLs.

The worker is started with noVNC's `--path` matching the suffix, otherwise the websocket 404s while the HTML
page itself returns 200 — a failure mode that looks like "app loads then sits on Connecting" with no error.

### 4.2 Published ports

Container ports are published to **loopback only**:

```text
-p 127.0.0.1::{ephemeral}:6080/tcp    # noVNC
-p 127.0.0.1::{ephemeral}:8931/tcp    # camoufox-mcp-server
```

Never `0.0.0.0`. Both Vultr nodes publish on their own loopback, and `omni-core` reaches a worker port only
through an SSH-forwarded local listener it created itself. The MCP and noVNC ports are never internet-reachable
and the docker daemon is never exposed on TCP.

### 4.3 Node transport — SSH only

Decision 5 locks the compute to two Vultr servers reachable **only over SSH**. There is no docker TCP socket and
no `DOCKER_HOST=tcp://` anywhere in this design; the remote daemon keeps its `-H unix:///var/run/docker.sock`.

`NodeTransport` therefore has exactly two implementations:

| Kind | Used for | Notes |
|---|---|---|
| `unix` | local development only | `unix:///var/run/docker.sock` |
| `ssh` | **production**, both Vultr nodes | runs `docker` over `ssh host -- docker …` |

Consequences the implementation must honour:

1. **No docker SDK against a TLS endpoint.** Either drive the CLI over SSH (`docker -H` is not used; the CLI runs
   remotely) or use an SSH connection that forwards the remote unix socket to a local temp socket and point a
   local client at it. The second is preferable — it keeps one code path (§ below) and avoids parsing CLI text.
2. **Ports are forwarded, not published.** A worker's noVNC/MCP port is reached with `ssh -L
   127.0.0.1:{ephemeral}:127.0.0.1:{container_port} host`. The mapping is owned by `NodeTransport` and closed with
   the session; there is no long-lived tunnel per container.
3. **Host key verification is mandatory and pinned.** `StrictHostKeyChecking=yes` with a known-hosts entry per
   node. Accepting an unknown key silently is how a worker node becomes somebody else's machine.
4. **Connection multiplexing.** Use a persistent `ControlMaster` socket per node so 9 crawler containers do not
   mean 9 SSH handshakes per reconciliation tick.
5. **Everything time-boxed.** Every remote operation carries a context deadline; a hung SSH must fail the job,
   not hang the scheduler goroutine.

### 4.4 Port allocation

Because ports are forwarded rather than published, allocation is a local concern on the control host:

```text
allocate()  → bind 127.0.0.1:0, record the returned port, close it, use it for ssh -L
guard       → re-check the port is still free immediately before starting the forward
```

The ephemeral `127.0.0.1:{port}:127.0.0.1:{port}` form in the container `-p` flag is *not* used: on a remote node
nothing needs to be published at all, which removes one class of accidental exposure entirely.

---

## 5. Identity model

```text
users 1 ── n profiles          (profile = one browser identity)
profiles 1 ── 1 proxy          (static residential / 4G, forever)
profiles 1 ── 1 user_data_dir  (/data/profiles/{profile_id}/)
profiles 1 ── n connections    (facebook | instagram | tiktok session inside that dir)
```

Rules:

1. **One profile holds all three platform sessions** — that is the point of the unified identity. A customer
   logs into FB, IG and TikTok in one remote window, and all three cookies stay in one `user_data_dir`.
2. **The proxy is bound at profile creation and is immutable.** Re-pointing a profile to another IP is exactly
   the signal the spec's anti-detection section is trying to avoid.
3. **`ConnectedChannels` is derived, not stored as truth.** Presence of valid session cookies is the evidence;
   a DB flag alone is a stale claim.
4. **Crawler accounts are profiles too**, with `owner = "system"`. They follow the same 1:1 proxy rule and are
   never reused as customer profiles.

### 5.1 Sharding table

```text
crawler_accounts
  id, label, profile_id, platform_scope, proxy_id, status

target_assignments
  target_key (platform + normalized handle/url), account_id   -- sticky
```

Assignment is `(platform, target_key) -> account_id`, chosen once at first sight (least-loaded of the active
accounts for that platform) and never rebalanced while the account is healthy.

---

## 6. Storage layout

```text
/data/profiles/{profile_id}/          browser identity (cookies, localstorage)
/data/uploads/{user_id}/              user media for auto-post, own volume
/data/proofs/{job_id}/               screenshots proving a post succeeded
```

Separating uploads from the profile directory is a hard requirement: resetting a browser identity must not
delete media the customer uploaded, and media GC must not touch profile state.

Uploads are mounted **read-only into the container** for post jobs. The browser only needs to `set_input_files`
from that path; it never writes back.

---

## 7. MCP and interception constraints

1. **`capture_api_responses(url_pattern)` is mandatory** for Instagram and TikTok. IG class names are
   randomized per build; TikTok's DOM is generated. Reading `/api/v1/feed/`, `/graphql/query`,
   `/api/post/item_list/` and `/api/comment/list/` is the only extractor that survives a redesign.
2. **Uploads use `set_input_files` on the hidden `<input type="file">`**, never synthesized drag-and-drop.
3. **`headless=False` always**, rendered inside `Xvfb` at `DISPLAY=:99`. Note for the record: Xvfb is not an
   anti-detection measure — Camoufox handles fingerprinting in C++. Xvfb exists so noVNC can show the browser
   and so Firefox runs in a normal windowed mode. Crawl containers therefore do **not** start Xvfb/VNC unless
   `ENABLE_NOVNC=true`, saving 120–180 MB each.
4. **Rate limits are per account, not per container**: max 50 fetches/hour/account on IG and TikTok, with
   randomized dwell time between scrolls. Exceeding it is a scheduler error that must surface, not a silent
   throttle.

---

## 8. Failure modes to handle explicitly

| Failure | Symptom without handling | Required behaviour |
|---|---|---|
| OOM-kill mid-crawl | Job described as "failed: unknown" | Mark job retryable, requeue on the other node, log the killed container's memory peak |
| Container survives core restart | Ghost containers accumulate until RAM is gone | Reconciliation (§3.2) adopts or reaps on boot |
| noVNC path mismatch | HTML 200, websocket 404, stuck "Connecting" | Assert path config at start; health-check the websocket, not the HTML |
| Proxy dead / rotating | Silent shadowban, reduced reach | Health-check proxy before every session; refuse to start on a dead proxy |
| `shm` default 64 MB | Firefox dies with no log | `shm_size` set per §2.1, asserted in container create |
| Session cookie expired | Post job "succeeds" with a login page screenshot | Verify a known authenticated element before posting; abort with a clear error |
| Disk full at 70% | Profile write fails mid-login, customer loses 2FA attempt | Probe free space before login; require > 5 GB headroom |

---

## 9. What this document does not decide yet

*(Đã chốt tiếp phần tích hợp CRM & Worker MCP contract trong [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](../../06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md):)*

- **MCP transport:** Đã khóa **HTTP JSON-RPC 2.0 trên loopback qua SSH tunnel** (`POST http://127.0.0.1:<port>/mcp` tại `internal/channel/infrastructure/browser/mcp_client.go`, 7 tool MVP + 3 tool v1.1).
- **Normalizer & CRM Pipeline (Competitor Spy → AI Content Studio → `social_posts` Auto-Post + Proof):** Xem toàn bộ schema DB, 2-Stage Normalizer, API contract & Design checklist tại [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](../../06-marketing/specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md).
- Các điểm còn kiểm đo khi build container `omni/camoufox-worker`: packaging `camoufox-mcp-server` và verify live selectors cho composer FB / IG / TikTok trên từng phiên bản web mục tiêu.

---

## 10. Open items to confirm before coding

1. **Proxy inventory.** Decision 2 implies **9 static residential proxies** (2–3 per platform × 3 platforms).
   Confirm that count is purchased before the pool is seeded, because a profile without its proxy cannot be
   created — the binding is immutable by design.
2. **SSH key topology.** One key per node, or one deploy key trusted by both? Affects `NodeTransport` config
   shape and rotation story; host keys must be pinned either way.
3. **Where the SSH control host lives** — does `omni-core` run on the control host, or does a small proxy agent
   relay? A hung SSH must never block the API server's goroutines.
4. Who owns proxy procurement/renewal — is there an existing proxy-manager service, or does `internal/profile`
   own it?
