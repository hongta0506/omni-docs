# Đặc Tả Tích Hợp Camoufox — Competitor Spy, AI Content Studio & Multi-Channel Auto-Post

> **Mã tài liệu:** `SPEC-MKT-SPY-AUTOPOST-001`
> **Trạng thái:** DESIGN SPEC APPROVED — UI SPEC AT [`CAMOUFOX-CRM-UI-DESIGN-SPEC.md`](./CAMOUFOX-CRM-UI-DESIGN-SPEC.md)
> **Bounded Contexts liên quan:** `internal/channel` (BC 2: `browser`), `internal/marketing` (BC 6: `spy`, `contentstudio`, `socialpost`), `internal/aiagent` (BC 7), `internal/content` (BC 10), `internal/deal` (BC 5)
> **Tài liệu nền tảng:** [`MULTI-CHANNEL-BROWSER-WORKER-SPEC.md`](../../02-channel/specs/MULTI-CHANNEL-BROWSER-WORKER-SPEC.md) · [`NEXTGEN-GOLANG-DDD-SPEC.md`](../../../architecture/NEXTGEN-GOLANG-DDD-SPEC.md) · [`CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md`](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md) · [`GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md`](../../../architecture/GOLANG-DDD-PERFORMANCE-AND-PITFALLS.md)

---

## 1. Tổng Quan Kiến Trúc & Ranh Giới Bounded Context (CRM Integration)

Tài liệu này khép kín khoảng trống giữa hạ tầng worker Camoufox đã có (`browser_profiles`, `crawler_accounts`, `target_assignments`, `browser_jobs`, `CrawlRunner`, `PostRunner` từ `#2029`–`#2031`), module AI Agent (`BC 7`), hệ quản trị nội dung (`social_posts` ở `BC 6` + `internal/content` ở `BC 10`), và giao diện CRM trên `omni-web-next` để vận hành luồng khép kín:

**Theo dõi đối thủ (Spy) → Chuẩn hóa & Chấm điểm Viral → AI Viết lại thành Content đa kênh → Duyệt bài → Tự động đăng & Chụp ảnh hậu kiểm (`proof.png`) → Đo lại tương tác.**

```mermaid
flowchart LR
  W["Competitor Watchlist (BC 6 marketing)"] -->|"Sticky Target + CrawlJob"| CR["Camoufox CrawlRunner (BC 2 browser)"]
  CR -->|"Raw CapturedAPIResponse (FB/IG/TikTok)"| EXT["2-Stage Normalizer (Deterministic + BC 7 AI)"]
  EXT -->|"Normalized Posts + Delta Snapshots"| SPY["Viral Spy Vault (BC 6 spy_posts)"]
  SPY -->|"1-Click AI Rewrite / Brief"| AI["AI Content Studio (BC 7 aiagent + Brand Voice + BC 5 Deal)"]
  AI -->|"Draft Social Variants"| SP["Social Posts Queue (BC 6 social_posts)"]
  AI -->|"Draft SEO Articles"| BLOG["CMS Blog Drafts (BC 10 content)"]
  SP -->|"Human Approval (approved)"| PUB["Auto-Post Router (BC 6 Scheduler Worker)"]
  PUB -->|"Personal Profile (FB/IG/TikTok)"| PR["Camoufox PostRunner (BC 2) + /data/uploads RO"]
  PUB -->|"Official Page/OA API"| OA["Official Integrations (FB Page / Zalo OA / LINE OA)"]
  PR -->|"proof.png + external_post_url"| AUDIT["Proof Mirror R2/S3 + T+24h/72h Metrics"]
  OA -->|"external_post_id"| AUDIT
```

### 1.1 Bảng phân quyền sở hữu giữa các Bounded Context (Zero Cross-BC Coupling)

Tuân thủ nguyên tắc DDD của `omni-core`: **không tạo Foreign Key vật lý liên BC** (chỉ lưu `UUID` tham chiếu) và **không import package `domain`/`infrastructure` chéo giữa các BC**.

| Thành phần / BC | Package Go (`omni-core`) | Sở hữu & Trách nhiệm | Không được phép làm |
| :--- | :--- | :--- | :--- |
| **BC 2 — Channel (`browser`)** | `internal/channel/{domain,application,infrastructure,interfaces}/browser` & `integrations` | Quản lý `browser_profiles`, `crawler_accounts`, sticky `target_assignments`, điều phối container Camoufox (`CrawlRunner`, `PostRunner`), noVNC remote login, `50 fetches/h` rate limit, lưu `/data/proofs`, và kênh Official API (`FB Page`, `Zalo OA`, `LINE OA`). | Không chứa prompt AI viết bài, không chấm điểm viral marketing, không quyết định lịch duyệt/đăng của `social_posts`. |
| **BC 6 — Marketing (`spy`, `socialpost`)** | `internal/marketing/...` | Sở hữu `competitor_targets`, `spy_posts`, `spy_post_snapshots`, `content_briefs`, vòng đời duyệt/hẹn giờ của `social_posts`, scheduler worker `FOR UPDATE SKIP LOCKED`, và tính toán `viral_score`. | Không trực tiếp spawn Docker container hoặc gọi SSH sang `.251`/`.105`; phải gọi qua port sang `BC 2`. |
| **BC 7 — AI Agent** | `internal/aiagent/...` | Chạy Stage 2 AI Enrichment (bóc hook, pillar, CTA từ `spy_posts`) và sinh đa biến thể nội dung (`AI Content Studio`) kết hợp RAG Knowledge Base / Brand Voice. | Không tự publish bài ra mạng xã hội khi chưa qua trạng thái `approved`. |
| **BC 5 — Deal & E-commerce** | `internal/deal/...` | Cung cấp Read Projection DTO thông tin sản phẩm, lợi thế bán hàng, bảng giá công khai để AI chèn đúng CTA/USP khi viết lại từ bài đối thủ. | Không sở hữu lịch đăng social. |
| **BC 10 — Content (CMS)** | `internal/content/...` | Tiếp nhận bản nháp bài viết SEO/Blog dài khi người dùng chọn chuyển thể bài Spy sang Website Storefront (`status='draft'`). | Không chạy trình duyệt hay crawler. |
| **Frontend CRM** | `omni-web-next` | Watchlist đối thủ, Viral Spy Feed, Studio so sánh & AI Rewrite, Calendar/Queue duyệt `social_posts`, lightbox xem `proof.png`, và trang kỹ thuật `browser-workers`. | Không tạo mock array tĩnh; mọi list dùng server-side `?page=&page_size=`. |

---

## 2. Đặc Tả Container `omni/camoufox-worker` & Giao Thức MCP (Chốt phần mở của Browser Spec)

Phần này chốt trực tiếp 4 hạng mục từng để mở tại §9 của [`MULTI-CHANNEL-BROWSER-WORKER-SPEC.md`](../../02-channel/specs/MULTI-CHANNEL-BROWSER-WORKER-SPEC.md), đồng bộ với code thật đã triển khai trong `internal/channel/infrastructure/browser/mcp_client.go`:

### 2.1 Khóa MCP Transport: HTTP JSON-RPC 2.0 qua SSH-Forwarded Loopback
- Code `CamoufoxMCPClient` (`mcp_client.go`) đã khóa sẵn giao thức: **`POST http://127.0.0.1:<ephemeral_port>/mcp`** (`application/json`, JSON-RPC 2.0 `method: "tools/call"`), kết nối tới node `.251` hoặc `.105` thông qua SSH local port-forwarding (kiểm tra strict loopback host, không bao giờ mở `0.0.0.0`).
- Vì vậy container `omni/camoufox-worker` **bắt buộc** chạy một lightweight MCP/Playwright HTTP server lắng nghe trên **`127.0.0.1:8931`** bên trong container (kết hợp với `--net` / `ssh -L` tunnel từ `omni-core`).

### 2.2 Bộ Tools chuẩn trên `omni/camoufox-worker`
1. **7 tool đã khóa trong `mcp_client.go` (Mandatory MVP):**
   - `navigate({ url })`
   - `capture_api_responses({ url_pattern: string[] })` *(gắn listener network response trước/sau điều hướng, trả `CapturedAPIResponse[]`)*
   - `query_selector_present({ selector })` *(kiểm tra `AuthenticatedSelectorFor(platform)` trước khi post để chống fake success trên trang login)*
   - `set_input_files({ selector, files: string[] })` *(truyền đường dẫn từ mount `/data/uploads` read-only)*
   - `click({ selector })`
   - `fill({ selector, value })`
   - `screenshot({ path })` *(trả base64 hoặc ghi ra `/data/proofs/{job_id}/proof.png`)*
2. **3 tool bổ sung ở bản worker `v1.1` (cần thiết cho scroll Spy & xác nhận URL sau đăng):**
   - `scroll_human({ steps, min_dwell_ms, max_dwell_ms })`: cuộn trang có nhịp nghỉ ngẫu nhiên để kích hoạt thêm API phân trang (`/api/graphql/`, `/api/post/item_list/`) trước khi gọi `capture_api_responses`.
   - `wait_for_selector({ selector, timeout_ms })`: chờ composer mở hoặc toast đăng thành công xuất hiện thay vì `sleep` cứng.
   - `extract_post_url({ platform })`: lấy canonical permalink của bài vừa đăng (nếu nền tảng chuyển hướng hoặc hiển thị link bài viết mới) để lưu `external_post_url`.

### 2.3 Giải phẫu Image `omni/camoufox-worker:latest`
- Base: Playwright + Camoufox binary (Firefox patched C++ fingerprinting) + Python/Node wrapper (`camoufox-mcp-server`).
- **Biến môi trường bắt buộc khi container start:**
  - `PROFILE_DIR=/data/profile` (`cookies`, `localstorage`, `browser.cache.disk.enable=false`)
  - `PROXY_URL` *(bắt buộc non-empty từ `browser_profiles.proxy_url`; nếu rỗng hoặc proxy fail-check thì container refuse start)*
  - `ENABLE_NOVNC=true|false` *(chỉ bật `Xvfb + x11vnc + noVNC` trên port `6080` khi `purpose=login` hoặc `debugNoVNC=true` để tiết kiệm 120–180 MB RAM mỗi worker crawl/post; mặc dù `ENABLE_NOVNC=false` vẫn chạy `Xvfb :99` nhẹ hoặc `headless=False` theo spec §7.3)*
  - `NOVNC_BASE_PATH=/api/v1/browser/{session_id}/web/` *(tránh lỗi HTML 200 nhưng WebSocket 404)*
  - Giới hạn tài nguyên khóa theo `ContainerSpec`: `shm_size >= 512m` (`1g` cho `login`), `memswap_limit == mem_limit` (`0` swap).

### 2.4 Playbook Crawl & Post theo từng nền tảng (3 nền tảng trọng tâm)

| Nền tảng | Patterns `capture_api_responses` (Crawl) | Auth Check (`AuthenticatedSelectorFor`) | Selector / Flow Auto-Post (`PostRunner`) | `proof.png` & Post URL |
| :--- | :--- | :--- | :--- | :--- |
| **Facebook** | `/api/graphql/` | `[role="navigation"] [aria-label*="Create"], [data-pagelet="ProfileComposer"]` | Mở Composer trên Profile/Group/Page được gán → `fill` nội dung → `set_input_files` trên `input[type="file"]` → chờ upload xong → `click` Post → `wait_for_selector` feed render bài mới | Chụp toàn viewport bài mới trên feed + `extract_post_url` |
| **Instagram** | `/api/v1/feed/`, `/graphql/query` | `nav [aria-label="New post"], svg[aria-label="New post"], a[href="/accounts/edit/"]` | Click nút Create → `set_input_files` ảnh/video → Next (tỉ lệ/filter) → Next → `fill` caption + hashtags → `click` Share → chờ toast "Your post/reel has been shared" | Chụp trang xác nhận + mở profile lấy permalink mới nhất |
| **TikTok** | `/api/post/item_list/`, `/api/comment/list/` | `[data-e2e="upload-icon"], a[href*="/upload"]` | Mở `/tiktokstudio/upload` (hoặc `/upload`) → `set_input_files` file video MP4 từ `/data/uploads` → chờ upload 100% → `fill` caption/hashtags → `click` Post → chờ màn hình Manage posts | Chụp modal thành công / dòng đầu Manage Posts + lưu URL video |

> **Lưu ý bảo trì selector:** Toàn bộ selector đăng bài cho FB/IG/TikTok được gom thành một **Platform Action Map** cấu hình tách biệt (không hardcode rải rác trong business logic), và phải được test đo thực tế trên container trước khi bật production.

---

## 3. Competitor Spy Engine: Watchlist, Two-Stage Normalizer & Viral Velocity

### 3.1 Quản lý Watchlist & Lịch quét an toàn
- **Watchlist (`competitor_targets`):** Operator nhập URL hoặc handle đối thủ trên Facebook, Instagram, TikTok kèm tần suất quét (`crawl_interval_minutes`, tối thiểu `60` phút; mặc định `240`–`360` phút) và nhóm ngành/nhãn phân loại.
- **Sticky Sharding bất biến:** Khi tạo target, gọi `BC 2` `AssignCrawlerTarget` (`target_assignments`) để gắn cố định 1 `crawler_account` + 1 proxy tĩnh cho `(platform, target_key)`.
- **Respect `50 fetches/hour/account` & RAM headroom:** Scheduler chỉ bắn `CrawlRunner` khi `rateLimiter.Allow(accountID)` hợp lệ và `PoolScheduler.Admit()` báo node `.251` / `.105` còn đủ headroom RAM/CPU.

### 3.2 Two-Stage Normalizer (Tối ưu chi phí LLM & chống vỡ khi UI web đổi)

1. **Stage 1 — Deterministic Platform Extractor (`Go` trong `internal/marketing/infrastructure/spynormalizer`):**
   - Đọc raw `[]CapturedAPIResponse` (JSON từ `/api/graphql/`, `/api/v1/feed/`, `/api/post/item_list/`) trả về từ `CrawlRunner`.
   - Trích xuất có kiểm soát thành cấu trúc chuẩn: `external_post_id`, `author_handle`, `post_url`, `post_type` (`text | image | carousel | reel_video`), `caption_raw`, `hashtags[]`, `published_at` (server time của nền tảng), và các chỉ số `likes_count`, `comments_count`, `shares_count`, `views_count`.
   - **Mirror Media về Omni R2/S3:** URL CDN của Facebook/Instagram/TikTok hết hạn rất nhanh (thường 24–72h). Worker tải thumbnail/ảnh/video mẫu về `pkg/storage` của Omni để lưu `mirrored_media_urls` (giới hạn dung lượng mỗi media để tránh phình disk).
   - Trích top comment nổi bật (từ `/api/comment/list/` hoặc GraphQL comments) thành `top_comments_json` để làm ngữ liệu tìm insight câu hỏi của khách hàng.

2. **Stage 2 — Selective AI Enrichment (`BC 7 aiagent`, chạy theo điều kiện):**
   - **Không chạy LLM mù quáng cho 100% bài rác** để tiết kiệm token: chỉ tự động chạy AI Enrichment khi bài đạt ngưỡng **`viral_score >= threshold`** (hoặc khi người dùng bấm nút **"Phân tích / Viết lại"** trên CRM).
   - Prompt trả JSON chặt về cho `spy_posts`:
     - `hook_line`: câu mở đầu/hook 3 giây đầu thu hút chú ý.
     - `content_pillar`: phân loại góc nội dung (`case_study | education | pain_point | offer | comparison | behind_the_scenes`).
     - `cta_type`: kiểu kêu gọi hành động (`comment_keyword | inbox | link_bio | checkout`).
     - `angle_summary`: tóm tắt 2–3 câu vì sao bài này tương tác cao & câu hỏi lặp lại ở phần bình luận.

### 3.3 Viral Velocity & Cảnh báo bài đang lên xu hướng
- Mỗi lần quét lại cùng `external_post_id`, hệ thống **append** 1 dòng mới vào bảng `spy_post_snapshots` (`captured_at`, `likes`, `comments`, `shares`, `views`) thay vì chỉ ghi đè số mới nhất.
- Tính toán các chỉ số ngay khi ingest:
  - `engagement_total = likes + comments*2 + shares*3` *(có thể cấu hình trọng số)*
  - `delta_24h`: tốc độ tăng tương tác trong 24 giờ gần nhất dựa trên snapshot trước đó.
  - `viral_score = engagement_total / MAX(competitor_30d_median_engagement, 10)`
- Khi `viral_score >= target.alert_threshold` (mặc định `2.5`), đánh dấu `is_viral = true` và đẩy thông báo Socket.IO / Notification CRM cho team Content/Marketing.

### 3.4 Thiết kế Schema PostgreSQL (`pkg/migrate/migrations/`)

Mỗi migration tuân thủ cặp `.up.sql` / `.down.sql` tuần tự, không FK chéo BC, mọi truy vấn lọc theo `tenant_id`:

1. **`competitor_targets`**:
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `name TEXT`, `platform TEXT CHECK IN ('facebook','instagram','tiktok')`, `target_key TEXT`, `target_url TEXT`, `crawler_account_id UUID NULL` *(UUID tham chiếu sang `BC 2 crawler_accounts`)*, `crawl_interval_minutes INT DEFAULT 240`, `viral_threshold NUMERIC(6,2) DEFAULT 2.50`, `median_engagement INT DEFAULT 0`, `status TEXT CHECK IN ('active','paused','error')`, `last_crawled_at TIMESTAMPTZ NULL`, `next_crawl_at TIMESTAMPTZ NULL`, `last_error TEXT`, `created_at`, `updated_at`.
   - `UNIQUE (tenant_id, platform, target_key)`.
2. **`spy_posts`**:
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `target_id UUID NOT NULL REFERENCES competitor_targets(id) ON DELETE CASCADE`, `platform TEXT`, `external_post_id TEXT NOT NULL`, `post_url TEXT`, `author_handle TEXT`, `post_type TEXT`, `caption_raw TEXT`, `hashtags JSONB DEFAULT '[]'`, `mirrored_media JSONB DEFAULT '[]'`, `top_comments JSONB DEFAULT '[]'`, `published_at TIMESTAMPTZ NULL`, `likes_count INT`, `comments_count INT`, `shares_count INT`, `views_count BIGINT`, `viral_score NUMERIC(8,2)`, `is_viral BOOLEAN DEFAULT FALSE`, `ai_enriched BOOLEAN DEFAULT FALSE`, `hook_line TEXT`, `content_pillar TEXT`, `cta_type TEXT`, `angle_summary TEXT`, `last_seen_at TIMESTAMPTZ`, `created_at`, `updated_at`.
   - `UNIQUE (tenant_id, platform, external_post_id)`.
   - Index `(tenant_id, is_viral DESC, viral_score DESC, published_at DESC)`.
3. **`spy_post_snapshots`**:
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `spy_post_id UUID NOT NULL REFERENCES spy_posts(id) ON DELETE CASCADE`, `likes_count INT`, `comments_count INT`, `shares_count INT`, `views_count BIGINT`, `captured_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
   - Index `(spy_post_id, captured_at DESC)`.
4. **`content_briefs`** *(cầu nối giữa Spy và AI Content Studio)*:
   - `id UUID PK`, `tenant_id UUID NOT NULL`, `created_by UUID NOT NULL`, `source_spy_post_id UUID NULL`, `product_id UUID NULL` *(tham chiếu `BC 5`)*, `target_platforms JSONB`, `tone_voice TEXT`, `angle_instruction TEXT`, `ai_provider_id UUID NULL`, `ai_status TEXT CHECK IN ('queued','generating','ready','failed')`, `error_message TEXT`, `created_at`, `updated_at`.
5. **Mở rộng bảng `social_posts` hiện hữu (`internal/marketing`)**:
   - Thêm các cột tương thích ngược (default an toàn cho dữ liệu cũ):
     - `source_spy_post_id UUID NULL`, `source_brief_id UUID NULL`
     - `delivery_mode TEXT NOT NULL DEFAULT 'browser_profile' CHECK IN ('browser_profile', 'official_api')`
     - `browser_profile_id UUID NULL` *(profile Camoufox đăng bài cá nhân FB/IG/TikTok)*
     - `channel_account_id UUID NULL` *(dùng khi `delivery_mode = 'official_api'`)*
     - `browser_job_id UUID NULL` *(khớp `BC 2 browser_jobs.id`)*
     - `approval_status TEXT NOT NULL DEFAULT 'pending_review' CHECK IN ('pending_review', 'approved', 'rejected')`
     - `approved_by UUID NULL`, `approved_at TIMESTAMPTZ NULL`, `rejection_reason TEXT DEFAULT ''`
     - `external_post_url TEXT DEFAULT ''`, `proof_media_url TEXT DEFAULT ''`, `failure_reason TEXT DEFAULT ''`, `retry_count INT NOT NULL DEFAULT 0`.

---

## 4. AI Content Studio & Human-in-the-Loop Duyệt Bài

### 4.1 Luồng sinh Content đa nền tảng từ bài Spy (`POST /api/v1/marketing/content-studio/generate-from-spy`)
1. Người dùng chọn 1 bài `spy_post` (hoặc nhập topic tự do), chọn sản phẩm liên quan (từ `BC 5` `internal/deal`), chọn Brand Voice (lấy từ `BC 7 aiagent` knowledge base), và tích chọn các kênh muốn xuất bản:
   - `facebook` (bài kể chuyện / case study có cấu trúc xuống dòng)
   - `instagram` (caption gọn + carousel slide breakdown + cụm hashtag)
   - `tiktok` (kịch bản 3 phần: Hook 0–3s / Body 3–30s / CTA + caption)
   - `website_blog` (chuyển sang `BC 10 content` dưới dạng bài viết SEO có `title`, `slug`, `excerpt`, `body_html`, `status='draft'`)
   - `zalo_oa` / `line_oa` (tin nhắn ngắn broadcast / Flex brief)
2. Hệ thống tạo 1 bản ghi `content_briefs` (`ai_status='queued'`) và đẩy task bất đồng bộ (hoặc streaming) sang `BC 7 aiagent` qua interface trong consumer (`internal/marketing`).
3. **Output Guardrails (Chống đạo văn & sai sự thật):**
   - Kiểm tra độ trùng n-gram/cosine với `caption_raw` của đối thủ và lưu `similarity_score` (`0..100`, đơn vị `%`) trên draft: không cho phép copy nguyên văn (`similarity_score > 65%` bị gắn cờ cảnh báo yêu cầu AI viết lại góc mới trước khi duyệt).
   - Mọi bản nháp sinh ra mặc định mang `status='draft'` và **`approval_status='pending_review'`** — **tuyệt đối không tự ý đăng** khi chưa có hành động duyệt của con người (trừ trường hợp sau này tenant bật auto-approve có quy tắc rõ ràng).

### 4.2 Luồng Duyệt Bài & Lên Lịch (`social_posts`)
- **Route chuẩn (đã live ở `omni-core`):** **`/api/v1/social/posts`** *(không dùng route cũ `/api/v1/social-posts`; frontend `src/api/social-posts.ts` và test cũ `#739` phải đồng bộ sang `/api/v1/social/posts` và snake_case DTO)*.
- **DTO & Vòng đời chuẩn (`socialPostDTO`):** sử dụng snake_case khớp `social_posts_handler.go` (`platform`, `title`, `content`, `media_urls`, `scheduled_at`, `published_at`, kèm các trường mở rộng Phase S3: `source_spy_post_id`, `source_brief_id`, `delivery_mode`, `browser_profile_id`, `channel_account_id`, `browser_job_id`, `approval_status`, `approved_by`, `approved_at`, `rejection_reason`, `external_post_url`, `proof_media_url`, `similarity_score`, `failure_reason`, `retry_count`).
- **Enum `status` chuẩn:** `draft | scheduled | publishing | published | failed | archived` *(bổ sung trạng thái chuyển tiếp `publishing` qua migration + domain `social_post.go`; không dùng `queued` hay `sent`)*.
- `GET /api/v1/social/posts?page=&page_size=&status=&approval_status=&platform=`: liệt kê hàng đợi cần duyệt (`PageResult[SocialPostDTO]`).
- `POST /api/v1/social/posts/{id}/approve`: chỉ cho phép user có quyền RBAC `marketing:social_post:approve` (`403 Forbidden` nếu thiếu quyền); cập nhật `approval_status='approved'`, `approved_by`, `approved_at`. Nếu có `scheduled_at` hợp lệ và chọn `publish_immediately=false`, tự chuyển `status='scheduled'`; nếu chọn `publish_immediately=true`, đẩy chạy ngay (`status='publishing'`).
- `POST /api/v1/social/posts/{id}/reject`: lưu `rejection_reason`, chuyển `approval_status='rejected'`.
- **Invariants kiểm tra khi Schedule/Approve:**
  - Nếu `delivery_mode == 'browser_profile'`: bắt buộc `browser_profile_id != nil` và profile đang `active` + có session cookie nền tảng tương ứng (`ConnectedChannels`).
  - Nếu `delivery_mode == 'official_api'`: bắt buộc `channel_account_id != nil` và account đang `connected`.
  - Nếu `status == 'draft'` chưa có `approval_status='approved'`: chặn chuyển thẳng sang `scheduled`/`publishing` (`409 Conflict` / domain validation error).

---

## 5. Multi-Channel Auto-Post Scheduler, Seeding & Hậu Kiểm

### 5.1 Scheduler Worker (`internal/marketing/application/socialpost/scheduler.go`)
1. Chạy chu kỳ mỗi `30s` (dùng transaction PostgreSQL `SELECT ... FOR UPDATE SKIP LOCKED` để an toàn khi scale nhiều instance `omni-core`):
   - Lấy tối đa N bài có `status = 'scheduled' AND approval_status = 'approved' AND scheduled_at <= NOW()`.
   - Đánh dấu trạng thái chuyển tiếp `publishing` (hoặc tạo `browser_job_id` liên kết) để không worker khác nhặt trùng.
2. **Định tuyến phát hành theo `delivery_mode`:**
   - **Nhánh A — `browser_profile` (Facebook cá nhân/nhóm, Instagram, TikTok via Camoufox):**
     1. **Luồng Media Upload & Staging (2 bước, an toàn đa node):** Frontend (`omni-web-next`) luôn upload ảnh/video qua R2/S3 storage endpoint/presigned URL của Omni và lưu đường dẫn/key vào `media_urls` (trình duyệt **không** ghi trực tiếp lên Docker host). Khi `Scheduler` điều phối `delivery_mode='browser_profile'`, worker của `omni-core` tải tệp từ R2/S3 về thư mục staging cục bộ `/data/uploads/{tenant_id}/{user_id}/{job_id}/` trên đúng Docker node chạy `PostRunner` (`.251` hoặc `.105`), mount vào container với `ReadOnly: true`, và tự động xóa tệp staging sau khi job hoàn tất hoặc hết TTL.
     2. Gọi cổng `BrowserPostPort` sang `BC 2` (`commands.CreatePostJobHandler` + `PostRunner.Run` chạy container `purpose=post`, `ENABLE_NOVNC=false`, hard TTL `20 min`, kiểm tra `AuthenticatedSelectorFor(platform)` trước khi gõ/upload).
     3. Khi `PostRunner` xong: nhận `ProofScreenshotPath` (`/data/proofs/{job_id}/proof.png`) + `external_post_url` → upload `proof.png` lên R2/S3 để lưu `proof_media_url` lâu dài → cập nhật `social_posts`: `status='published'`, `published_at=NOW()`, `proof_media_url`, `external_post_url`.
     4. Nếu lỗi **`Transient`** (OOM container, mạng chập chờn, timeout node): tăng `retry_count` (tối đa 3 lần với Exponential Backoff + Jitter); quá 3 lần đánh dấu `status='failed'` + ghi `failure_reason` + đẩy `system_outbound_dlq`.
     5. Nếu lỗi **`SecurityPolicy`** (session cookie hết hạn — phát hiện tại `AuthenticatedSelectorFor` hoặc checkpoint): dừng retry ngay, đánh dấu `status='failed'`, `failure_reason='SESSION_EXPIRED_RELOGIN_REQUIRED'`, đẩy thông báo realtime yêu cầu chủ profile vào `/channels/browser-workers` mở noVNC đăng nhập lại.
   - **Nhánh B — `official_api` (Facebook Page Graph API, Zalo OA, LINE OA):**
     - Gọi qua port chính thức của `BC 2` (`integrations`), không spawn container Firefox, lưu `external_post_id` & `external_post_url`.

### 5.2 Seeding Có Kiểm Soát (Phase S4 — Tùy chọn sau MVP)
Theo quyết định §1.0 của [`MULTI-CHANNEL-BROWSER-WORKER-SPEC.md`](../../02-channel/specs/MULTI-CHANNEL-BROWSER-WORKER-SPEC.md):
- Sử dụng `2–3` tài khoản `crawler_accounts` tách biệt (khác proxy tĩnh với profile đăng bài chính) để like/bình luận mồi theo kịch bản được duyệt sẵn. Tích hợp toggle **`Bật Seeding S4`** (opt-in, mặc định tắt) ngay trên card/hàng chờ bài `social_posts` đã duyệt.
- **Ràng buộc an toàn:** mỗi hành động seeding phải dãn cách ngẫu nhiên `5–45 phút`, giới hạn trần ngày theo tài khoản, chỉ dùng comment pool đã được con người duyệt (không tự bịa nội dung nhạy cảm).

### 5.3 Hậu kiểm sau đăng (`T+24h` & `T+72h`)
- Nếu bài `published` có `external_post_url` (hoặc `external_post_id`), tự xếp 2 mốc crawl nhẹ lúc `+24h` và `+72h` để kéo `likes`, `comments`, `shares`, `views` của **chính bài mình** về lưu và **đối chiếu trực tiếp** với baseline bài đối thủ gốc (`source_spy_post_id`), hiển thị tỷ lệ đạt/vượt tương tác ngay trên thẻ lịch sử bài đăng.

---

## 6. Hợp Đồng REST API (Chuẩn `pkg/pagination` & Typed DTOs)

Tuân thủ [`AGENTS.md`](../../../AGENTS.md) §2.1 & Gate Check 21 (không trả `map[string]any`, mọi list dùng `?page=&page_size=` trả `PageResult[T]` `{ items, total, page, limit, totalPages, hasNext }`).

> **Mã lỗi HTTP chuẩn cho Camoufox & Marketing API:**
> - `403 Forbidden`: thiếu quyền RBAC (`master_org`, `marketing:social_post:approve`) hoặc lỗi `SecurityPolicy` (`SESSION_EXPIRED_RELOGIN_REQUIRED` khi kiểm tra auth).
> - `429 Too Many Requests`: vượt giới hạn `50 fetches/hour` của `crawler_account` (trả header `Retry-After` / thời điểm reset quota).
> - `507 Insufficient Storage` *(hoặc `503 Service Unavailable` kèm code `POOL_CAPACITY_EXHAUSTED`)*: `PoolScheduler.Admit()` từ chối cấp container vì node `.251`/`.105` hết headroom RAM khả dụng.

### 6.1 Endpoint Marketing (`BC 6` Spy, Content Studio & Social Posts)

| Nhóm | Method & Route | Ghi chú hợp đồng |
| :--- | :--- | :--- |
| **Spy Targets** | `GET /api/v1/marketing/spy/targets?page=&page_size=&platform=&status=` | List danh sách đối thủ đang theo dõi + crawler/proxy gắn kèm |
| | `POST /api/v1/marketing/spy/targets` | Tạo đối thủ mới → tự động gán sticky `crawler_account` (`BC 2`) |
| | `PATCH /api/v1/marketing/spy/targets/{id}` · `DELETE .../targets/{id}` | Tạm dừng/đổi tần suất/xoá |
| | `POST /api/v1/marketing/spy/targets/{id}/crawl-now` | Kích hoạt chạy ngay `CrawlRunner` (trả `202 Accepted` + `browser_job_id`, trả `429` nếu hết quota 50/h, `507`/`503` nếu hết RAM) |
| **Viral Spy Feed** | `GET /api/v1/marketing/spy/posts?page=&page_size=&platform=&target_id=&is_viral=&pillar=&q=` | Feed bài viết đối thủ có `viral_score`, `delta_24h`, `mirrored_media`, AI insights |
| | `GET /api/v1/marketing/spy/posts/{id}/snapshots?page=&page_size=` | Biểu đồ tăng trưởng tương tác theo thời gian |
| | `POST /api/v1/marketing/spy/posts/{id}/enrich` | Chạy AI Stage 2 phân tích hook/pillar/CTA cho bài cụ thể |
| **Content Studio** | `POST /api/v1/marketing/content-studio/generate-from-spy` | Tạo `content_briefs` + sinh đa biến thể `social_posts` (kèm `similarity_score`, hoặc draft `BC 10 content` với `title`, `slug`, `excerpt`, `body_html`) |
| | `GET /api/v1/marketing/content-studio/briefs?page=&page_size=` | Lịch sử các lần sinh nội dung & trạng thái AI |
| **Social Posts & Approval** | `GET /api/v1/social/posts?page=&page_size=&status=&approval_status=&platform=` | Route chuẩn snake_case (`socialPostDTO`); hỗ trợ filter `approval_status`, `status` (`draft\|scheduled\|publishing\|published\|failed\|archived`), trả thêm `proof_media_url`, `external_post_url`, `delivery_mode`, `similarity_score`, `metrics_t24h`, `metrics_t72h` |
| | `POST /api/v1/social/posts` · `PATCH /api/v1/social/posts/{id}` · `DELETE .../posts/{id}` | Tạo/sửa/xóa nháp đa kênh theo snake_case DTO chuẩn |
| | `POST /api/v1/social/posts/{id}/approve` · `POST .../reject` | Duyệt / từ chối bài viết (RBAC `marketing:social_post:approve`) |
| | `POST /api/v1/social/posts/{id}/publish-now` | Đẩy xuất bản ngay qua Scheduler/PostRunner hoặc Official API |
| | `GET /api/v1/social/posts/{id}/proof` | Trả URL signed R2/S3 của `proof.png`, `browser_job_id`, log lỗi / DLQ |
| | `POST /api/v1/social/posts/{id}/seeding` *(Phase S4)* | Bật/tắt & xếp lịch seeding có kiểm soát bằng `crawler_accounts` |

### 6.2 Endpoint `BC 2` Camoufox Browser Worker còn thiếu (Bắt buộc bổ sung ở Phase S1)

Đối chiếu handler hiện có trong `internal/channel/interfaces/http/` (`browser_profiles_handler.go`, `browser_novnc_handler.go`, `browser_nodes_handler.go`, `browser_jobs_handler.go`), các endpoint dưới đây đã có trong spec UI Màn hình 1–4 nhưng chưa đăng ký router nên phải bổ sung ngay ở Phase S1:

| Method & Route (`BC 2`) | Mục đích & Màn hình sử dụng | Quyền & Hợp đồng |
| :--- | :--- | :--- |
| `GET /api/v1/channel/browser/crawler-accounts?page=&page_size=` | Liệt kê 2–3 `crawler_accounts` / nền tảng kèm proxy, TTL, `fetches_last_hour` (Màn hình 3) | `master_org` / Marketing Ops, `PageResult[CrawlerAccountDTO]` |
| `DELETE /api/v1/channel/browser/crawler-targets/{id}` | Gỡ bỏ sticky `target_assignment` khỏi crawler sharding (Màn hình 3) | Marketing Lead / `master_org` |
| `POST /api/v1/channel/browser/profiles/{id}/verify` | Kiểm tra nhanh trạng thái session/cookie của profile (Màn hình 2 nút `Verify`) | Owner profile hoặc `master_org` |
| `GET /api/v1/channel/browser/login-sessions/{id}` | Polling trạng thái phiên noVNC 90p & kết quả auth selector (Màn hình 1 Drawer) | Owner session |
| `POST /api/v1/channel/browser/containers/{id}/reap` | Force Reap / dọn container Camoufox treo quá TTL (Màn hình 4 Ops) | `master_org` only (`403` nếu không phải) |
| `GET /api/v1/channel/browser/jobs/{id}/proof` | Trả signed R2/S3 `proof_media_url`, `external_post_url`, container logs (Màn hình 3 & 4 `ProofViewerModal`) | Tenant member / `master_org` |

---

## 7. Hợp Đồng Giao Diện CRM (`omni-web-next` & `omni-web`) & Checklist Đối Chiếu Design

> **Đặc tả giao diện đã chốt (6 màn hình + mockup Stonekitlabs CRM):**
> - **Next.js (`omni-web-next`):** [`CAMOUFOX-CRM-UI-DESIGN-SPEC.md`](./CAMOUFOX-CRM-UI-DESIGN-SPEC.md) (`SPEC-FE-CAMOUFOX-UI-001`)
> - **Vue 3 + Vuetify 4 (`omni-web`):** [`CAMOUFOX-CRM-UI-VUE-DESIGN-SPEC.md`](./CAMOUFOX-CRM-UI-VUE-DESIGN-SPEC.md) (`SPEC-FE-VUE-CAMOUFOX-001` — dùng chung 100% API `omni-core`, giữ sidebar `DefaultLayout.vue` / `use-settings-nav.ts` theo `#251` và dùng top-level `/social/*` để không đụng `/marketing` CE/EE)
> - Ảnh tham chiếu tại [`../assets/camoufox-ui/`](../assets/camoufox-ui/).

### 7.1 Bản đồ màn hình cần có trong `omni-web-next`
1. **Hạ tầng Worker & Profile (đang hoàn thiện ở GitLab `#784` cho Màn hình 1–4):**
   - `/channels/browser-workers`: Quản trị `browser_profiles`, chọn Proxy tĩnh bất biến, mở noVNC (`GET /api/v1/browser/{session_id}/vnc`) để khách hàng/nhân viên đăng nhập FB/IG/TikTok + status cookie 3 nền tảng + nút Gia hạn 90 phút + nút Verify.
   - `/channels/browser-workers/crawler`: Quản trị 2–3 `crawler_accounts` mỗi nền tảng (`GET .../crawler-accounts?page=&page_size=`), bảng `target_assignments` sticky sharding (`DELETE .../crawler-targets/{id}`), bộ đếm quota `xx / 50 fetches/h`, và sức khỏe node `.251` / `.105`.
   - `/settings/browser-workers`: Trang giám sát container & Force Reap (`master_org`). **Ràng buộc CI navigation bắt buộc:** item `settings.browser_workers` trong `src/config/navigation.ts` **bắt buộc** khai báo `permission: 'master_org'` và đủ key i18n trong `src/messages/{vi,en,zh}.json` để giữ nguyên bất biến `measured.items === 37` cho user thường trong `ci-local.sh` và qua bài kiểm tra `test/settings-layout.test.mjs`.
2. **Kho Spy Đối Thủ (`/social/spy`, Rail `Marketing`):**
   - Tab **Đối thủ (Watchlist)**: thêm URL/Handle FB/IG/TikTok, xem crawler đang phụ trách + trạng thái proxy + nút **"Quét ngay"** (hiển thị rõ banner/countdown khi nhận `429` hoặc `507`).
   - Tab **Bảng tin Viral (Spy Feed)**: thẻ/bảng bài đối thủ lọc theo `Platform`, `Chỉ bài Viral`, `Content Pillar`; hiển thị `viral_score`, biểu đồ sparkline từ `spy_post_snapshots`, media preview (từ R2/S3), phân tích Hook/Angle, và nút CTA nổi bật **"AI Viết lại thành Content"**.
3. **AI Content Studio & Lịch Đăng Đa Kênh (`/social/posts`, Rail `Marketing`):**
   - **Đồng bộ Client & Test cũ:** nâng cấp `src/api/social-posts.ts` sang `/api/v1/social/posts` + snake_case DTO + status `draft | scheduled | publishing | published | failed | archived` (dọn debt `#739`).
   - Chế độ **Side-by-Side Workspace**: Bên trái ghim bài Spy gốc của đối thủ + thông tin sản phẩm (`BC 5`) + Brand Voice (`BC 7`); bên phải là các tab biến thể theo kênh (**Facebook**, **Instagram**, **TikTok**, và **Blog Website (`BC 10`)** với các trường SEO `title`, `slug`, `excerpt`, `body_html`), badge cảnh báo **`similarity_score` (%)** chống đạo văn (`> 65%` cảnh báo đỏ), và uploader ảnh/video lên R2/S3.
   - Bộ chọn kênh phát hành rõ ràng: **Tài khoản cá nhân (Camoufox Browser Profile)** vs **Page/OA chính chủ (Official API)** + **Lịch đăng / Đăng ngay** + toggle tùy chọn **Seeding S4** (sau MVP).
   - **Hàng đợi Duyệt (`Pending Review`) & Lịch (Calendar)**: nút Duyệt / Từ chối (nhập lý do), trạng thái realtime (`publishing` → `published` / `failed`), nút xem **Ảnh hậu kiểm (`proof.png`)** trong Lightbox (`GET .../proof`), link bài đã đăng (`external_post_url`), và đối chiếu hiệu quả **`T+24h` / `T+72h`** với bài Spy gốc.

### 7.2 Design Cross-Check Checklist (8/8 đã đối chiếu theo `SPEC-FE-CAMOUFOX-UI-001`)
- [x] **1. Tách biệt rạch ròi Account Cá nhân (`BrowserProfile` + noVNC + Proxy tĩnh) vs Crawler System Account (`crawler_accounts`)** — tách thành Màn hình 1 (User/Channel Connect) vs Màn hình 2 & 3 (Admin Ops / Marketing `master_org`).
- [x] **2. Luồng đăng nhập 2FA trên noVNC xử lý được cả trạng thái Timeout 90p / `SESSION_EXPIRED` khi đang chạy Auto-Post** — nút *"Đăng nhập lại noVNC"* tại cảnh báo lỗi mở trực tiếp `RemoteLoginDrawer` cho đúng `browser_profile_id` (`CAMOUFOX-CRM-UI-DESIGN-SPEC.md` §3 Màn hình 1 & 6).
- [x] **3. Trong Spy Feed có hiển thị rõ `viral_score` / delta tương tác & nguồn gốc đối thủ** — thẻ Viral Spy Card tách riêng nguồn `@handle · Platform`, badge `Viral Score`, `% delta` và mini sparkline (`05-marketing-competitor-spy-feed.jpg`).
- [x] **4. Studio AI Rewrite thể hiện được 1 bài Spy → sinh ra nhiều biến thể khác nhau theo từng kênh** — workspace Side-by-Side ghim Spy gốc + Sản phẩm `BC 5` + Brand Voice bên trái, 4 tab biến thể bên phải lưu về `pending_review` (`06-marketing-ai-content-studio-approval.jpg`).
- [x] **5. Hàng đợi `social_posts` có đầy đủ luồng Duyệt (`Approve / Reject`), Lên lịch, và Chọn `delivery_mode` (`Camoufox Profile` vs `Official API`)** — radio `delivery_mode`, schedule picker, dialog `Từ chối` & tab `Hàng đợi Duyệt` + `Lịch đăng` (`CAMOUFOX-CRM-UI-DESIGN-SPEC.md` §3 Màn hình 6).
- [x] **6. UI hiển thị được `proof.png` sau đăng + `external_post_url` + nút Retry / xem lỗi chi tiết khi `PostRunner` fail** — `ProofViewerModal` / Lightbox (`03-marketing-crawler-sharding-proof.jpg`) + nút Retry / relogin noVNC.
- [x] **7. Đáp ứng 5 trạng thái UI bắt buộc (`Loading skeleton`, `Empty + CTA`, `Error + Retry`, `Active`, `In-Action`)**, mọi danh sách phân trang server-side (`?page=&page_size=`) — khóa tại `CAMOUFOX-CRM-UI-DESIGN-SPEC.md` §1.
- [x] **8. Tuân thủ layout CRM mới (`FRONTEND-NAV-LAYOUT-SPEC.md`):** không đẻ thêm cột sidebar thứ 3, file component giữ sạch dưới `500` dòng và `<= 10 useState` (`CAMOUFOX-CRM-UI-DESIGN-SPEC.md` §1, §2 & §4).

---

## 8. Lộ Trình Triển Khai Đề Xuất (Sẽ Chia Issue Sau Khi Chốt Design)

| Phase | Phạm vi chính | Nền tảng / Repo |
| :--- | :--- | :--- |
| **Phase S1** | Đóng gói `omni/camoufox-worker` image (`HTTP MCP /mcp`, 7+3 tools, `Xvfb/noVNC` có điều kiện, proxy check fail-closed, playbooks FB/IG/TikTok `proof.png`), bổ sung 6 endpoint `BC 2` còn thiếu (`/crawler-accounts`, `/crawler-targets/{id}`, `/profiles/{id}/verify`, `/login-sessions/{id}`, `/containers/{id}/reap`, `/jobs/{id}/proof`) & helper stage media R2/S3 → `/data/uploads` | `omni-core` / worker image |
| **Phase S2** | Competitor Spy (`<next_version>` migration cho `competitor_targets`, `spy_posts`, `spy_post_snapshots` sau khi kiểm tra `origin/staging`; Stage 1 Deterministic Parser cho FB/IG/TikTok, mirror media R2/S3, `viral_score`, API CRUD/Crawl) | `omni-core` (`BC 6` + `BC 2` bridge) |
| **Phase S3** | AI Content Studio & Approval (`<next_version>` migration cho `content_briefs` + mở rộng `social_posts`, Stage 2 AI Enrichment + Multi-Platform Rewrite từ `BC 7` & `BC 5` kèm `similarity_score`, API `/api/v1/social/posts` duyệt/đăng/proof, Scheduler `FOR UPDATE SKIP LOCKED` → `PostRunner` + `proof_media_url`) | `omni-core` (`BC 6` + `BC 7` + `BC 10`) |
| **Phase S4** | Seeding có kiểm soát (`crawler_accounts` comment/reaction có delay `5–45m` & daily cap) + Post-publish `T+24h`/`T+72h` tracking & đối chiếu bài Spy gốc | `omni-core` (`BC 6` + `BC 2`) |
| **Phase S5** | Frontend CRM hoàn chỉnh trên `omni-web-next` (`#784` cho Màn hình 1–4 & Phase S5A/S5B `#785`/`#786`) và bản parity Vue 3 + Vuetify 4 trên `omni-web` (Phases V1–V3 theo `SPEC-FE-VUE-CAMOUFOX-001`, dùng chung 100% API `/api/v1/channel/browser/*`, `/api/v1/marketing/spy/*`, `/api/v1/social/posts`) | `omni-web-next` + `omni-web` |
