# Đặc Tả Giao Diện & Điều Hướng Camoufox — Stonekitlabs CRM (`omni-web-next`)

> **Mã tài liệu:** `SPEC-FE-CAMOUFOX-UI-001`  
> **Trạng thái:** DESIGN APPROVED — READY FOR PHASE S5 & `#784`  
> **Ngôn ngữ giao diện:** Tiếng Việt (mã định danh, route, endpoint giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](./COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md) (`SPEC-MKT-SPY-AUTOPOST-001`)
> - [`CAMOUFOX-CRM-UI-VUE-DESIGN-SPEC.md`](./CAMOUFOX-CRM-UI-VUE-DESIGN-SPEC.md) (`SPEC-FE-VUE-CAMOUFOX-001` — bản parity Vue 3 + Vuetify 4 cho `omni-web`)
> - [`MULTI-CHANNEL-BROWSER-WORKER-SPEC.md`](../../02-channel/specs/MULTI-CHANNEL-BROWSER-WORKER-SPEC.md)
> - [`FRONTEND-NAV-LAYOUT-SPEC.md`](../../../architecture/FRONTEND-NAV-LAYOUT-SPEC.md)
> - [`FRONTEND-NEXTJS-ARCHITECTURE-SPEC.md`](../../../architecture/FRONTEND-NEXTJS-ARCHITECTURE-SPEC.md)

---

## 1. Tổng Quan & Nguyên Tắc Tích Hợp Stonekitlabs CRM

Hệ thống giao diện Camoufox trên `omni-web-next` được thiết kế tích hợp trực tiếp vào **Stonekitlabs CRM** (không tách ứng dụng rời), tuân thủ nghiêm các ràng buộc kiến trúc sau:

1. **Bố cục 2 tầng chuẩn (`FRONTEND-NAV-LAYOUT-SPEC.md`):**
   - **Rail trái `72px` (9 mục):** logo đen viền amber, icon xếp dọc kèm nhãn (`Tổng quan`, `Hội thoại`, `Khách hàng`, `Bán hàng`, `Sản phẩm`, `Marketing`, `Kênh`, `Báo cáo`, `Cấu hình`).
   - **Sub-panel `248px` (pin/peek `LÀM VIỆC`):** chứa các mục con theo từng phân hệ. **Tuyệt đối không thêm cột sidebar thứ 3.**
2. **Tách biệt rạch ròi Góc nhìn User/Marketing vs Admin Ops (`master_org`):**
   - Người dùng thông thường & team Marketing chỉ thấy kết nối kênh (`noVNC` remote login), **Kho Spy Đối Thủ**, **AI Content Studio**, và **Hàng đợi Duyệt / Auto-Post**.
   - Các thông số hạ tầng (Node `.251`/`.105`, RAM/Disk, Proxy IP tĩnh, 9 `crawler_accounts`, danh sách container `omni.managed=true`, nút `Force Reap`) bị cô lập sau quyền RBAC **`master_org` / Admin Ops**.
3. **Chuẩn Impeccable Craft (5 Trạng thái UI bắt buộc):**
   - **Loading:** `<Skeleton />` khớp đúng kích thước card/bảng (không dùng spinner trần).
   - **Empty:** Icon ngữ cảnh + tiêu đề + nút CTA trực tiếp (`+ Tạo Hồ sơ Sticky`, `+ Thêm đối thủ`, `+ Tạo bài viết`).
   - **Error:** Hiển thị mã HTTP thật (`401`, `403`, `429`, `502`, `507 Insufficient Storage` khi disk < 5 GB) kèm nút `Thử lại` (**Zero silent mock**).
   - **Populated:** Format số/thời gian qua `Intl`, phân trang server-side (`?page=&page_size=`).
   - **In-Action:** Disable nút + spinner khi gọi mutation; bắt buộc `AlertDialog` xác nhận cho thao tác hủy/xóa (`Force Reap`, `Đóng phiên`, `Xóa mục tiêu`, `Từ chối bài`).
4. **Ngưỡng chống phình file (`AGENTS.md` §4.4 & `rules-audit.mjs --gate`):**
   - Mọi file `.ts`/`.tsx` bắt buộc **`<= 500` dòng** và **`<= 10 useState`**.

---

## 2. Bản Đồ Điều Hướng (`src/config/navigation.ts`) & Phân Quyền RBAC

Mọi route Camoufox phải được khai báo trong `src/config/navigation.ts` để Rail `72px` highlight đúng phân hệ đang mở (khắc phục lỗi highlight nhầm `Tổng quan` của `#784`):

| # | Màn hình | Rail (`72px`) | Mục Sub-panel (`src/config/navigation.ts`) | Route (`omni-web-next`) | Quyền RBAC | Issue liên quan |
|:-:|:---|:---|:---|:---|:---|:---|
| **1** | **Kết nối Kênh & noVNC Login** | `Kênh` | `Instagram`, `TikTok` *(cạnh Zalo, Telegram, WhatsApp, Facebook)* | `/channels/instagram`, `/channels/tiktok` *(hoặc filter theo platform)* | User thường & Admin | `#784`, `#775` |
| **2** | **Trình duyệt Worker & Hồ sơ Sticky** | `Kênh` | `Trình duyệt Worker (Admin)` | `/channels/browser-workers` | `master_org` / Admin Ops | `#784`, `#775` |
| **3** | **Crawler Sharding & Auto-Post Jobs** | `Marketing` | `Crawler & Auto-Post (Camoufox)` | `/channels/browser-workers/crawler` | Marketing Lead & Admin | `#784`, `#776` |
| **4** | **Giám sát Container & Đối soát** | `Cấu hình` | `Hạ tầng Worker Camoufox (Admin)` *(cạnh `settings.egress`)* | `/settings/browser-workers` *(cùng `settings.browser_workers`)* | `master_org` | `#784`, `#2028` |
| **5** | **Kho Spy Đối Thủ (Watchlist & Viral Feed)** | `Marketing` | `Kho Spy Đối Thủ` | `/social/spy` *(alias `/marketing/spy`)* | Marketing & Admin | Phase S5A (`SPEC-MKT-SPY-AUTOPOST-001`) |
| **6** | **AI Content Studio, Duyệt Bài & Lịch Đăng** | `Marketing` | `AI Content Studio & Lịch Đăng` | `/social/posts` *(alias `/marketing/social-posts`, dùng API `/api/v1/social/posts`)* | Content / Marketing & Approver (`marketing:social_post:approve`) | Phase S5B (`SPEC-MKT-SPY-AUTOPOST-001`) |

> [!IMPORTANT] Ràng buộc Navigation Gate (`ci-local.sh` & `test/settings-layout.test.mjs`)
> - Khi thêm `/settings/browser-workers` vào nhóm `settings` trong `src/config/navigation.ts` (do GitLab `#784` sở hữu cho Màn hình 1–4), **bắt buộc** gắn `permission: 'master_org'`, tạo trang thật `src/app/.../settings/browser-workers/page.tsx`, và bổ sung key `settings.browser_workers` đầy đủ trong `src/messages/{vi,en,zh}.json`. Nhờ đó non-master-org user giữ nguyên bất biến **`measured.items === 37`** trong `ci-local.sh` và không làm fail `settings-layout.test.mjs`.
> - Toàn bộ sub-panel `Marketing` & `Kênh` phải giữ lại đầy đủ các mục hiện có trong `CRM_NAV` (`Marketing Overview`, `Campaigns`, `Affiliate`, v.v.); ảnh mockup chỉ minh họa vùng trọng tâm.

> [!WARNING] Visual Reference Errata — Đính chính 6 Mockup (`01`–`06`) trước khi code Frontend
> 6 ảnh JPG trong `../assets/camoufox-ui/` là **visual reference** cho bố cục & luồng nghiệp vụ. Coding agents **không copy cứng** các chi tiết sinh nhầm bởi ảnh mẫu sau đây:
> 1. **`01-channel-instagram-tiktok-novnc.jpg`**: Không hiển thị raw proxy IP (ví dụ `14.161.22.88`) hoặc credential cho User thường — chỉ hiển thị nhãn/vị trí proxy đã mask; thay phần text QR bị méo bằng iframe/canvas noVNC thật + polling `GET /api/v1/channel/browser/login-sessions/{id}`.
> 2. **`02-channel-browser-workers-admin.jpg`**: Dung lượng RAM node (không hardcode `/ 30.0 GB`) và `containerLimit` phải đọc động từ `GET /api/v1/channel/browser/nodes`; ngưỡng tô cam/cảnh báo RAM Camoufox áp dụng ở mức **`> 400 MB`** (không tô cam mốc `380 MB`).
> 3. **`03-marketing-crawler-sharding-proof.jpg`**: Card hệ thống bên trái chỉ hiển thị `crawler_accounts` (`fb_crawl_*`, `ig_crawl_*`, `tk_crawl_*`), còn target đối thủ (`@doi_thu_*`) nằm ở bảng `target_assignments`; `ProofViewerModal` lấy đúng platform/account từ `GET /api/v1/channel/browser/jobs/{id}/proof` (không trộn label `crawler-ig-1` vào job Facebook/TikTok).
> 4. **`04-settings-containers-reconciliation.jpg`**: Giữ đúng thông số RAM theo `ContainerSpec` (`1g` cho `login`, theo cấu hình node/purpose cho `crawl`/`post`, không hoán đổi); tuyệt đối không đưa `zalo_oa_03`/`zalo_pro_02` hoặc nhãn `TTL 24/7` vào bảng container Camoufox (chỉ dùng `TTL 90m` / `20m` / idle reaper).
> 5. **`05-marketing-competitor-spy-feed.jpg`**: Giữ đủ các mục menu Marketing hiện hữu trong `navigation.ts`; bổ sung xử lý lỗi HTTP `429 Rate Limit` (countdown reset quota `50 fetches/h`), `403` (`master_org`/auth), và `507`/`503` (node hết RAM) cho nút **"Quét ngay"**.
> 6. **`06-marketing-ai-content-studio-approval.jpg`**: Topbar chỉ render **duy nhất 1 nút AI Copilot** theo `FRONTEND-NAV-LAYOUT-SPEC.md` (mockup bị vẽ đè 2 nút); đồng bộ endpoint về **`/api/v1/social/posts`** (snake_case + status `draft | scheduled | publishing | published | failed | archived`, bỏ `/api/v1/social-posts` và `queued`/`sent`).

---

## 3. Đặc Tả Chi Tiết & Mockup 6 Màn Hình

### Màn hình 1 — Kết nối Kênh Instagram / TikTok & Modal Đăng nhập từ xa (`noVNC`)

![Màn hình 1 — Kênh Instagram & TikTok + Modal Đăng nhập từ xa noVNC](../assets/camoufox-ui/01-channel-instagram-tiktok-novnc.jpg)

- **Route:** `/channels/instagram`, `/channels/tiktok` (Rail `Kênh` active).
- **Thành phần hiển thị (User View):**
  - 3 summary pills gọn: số tài khoản kết nối, trạng thái proxy ẩn danh (`Khỏe` / `Lỗi`), tỷ lệ kết nối (`Đã kết nối` / `Hết hạn`). **Không hiển thị** thông số Docker/RAM/Node `.251`/`.105` hay IP thô của `crawler_accounts`.
  - Bảng tài khoản khách hàng (`BrowserProfile`): tên shop/kênh, nền tảng, trạng thái cookie (`Đã kết nối` / `Hết hạn cookie`), nút **`Đăng nhập từ xa (noVNC)`**.
- **Luồng Modal `RemoteLoginDrawer` / `Dialog`:**
  - Gọi `POST /api/v1/channel/browser/login-sessions` → xử lý lỗi `507` (disk < 5 GB), `502` (proxy chết) rõ ràng.
  - Pre-check WebSocket `GET /api/v1/browser/{session_id}/vnc` trước khi nhúng `<iframe>` tới `/api/v1/browser/{session_id}/web/` để không treo trạng thái `"Connecting..."`.
  - Thanh công cụ hiển thị đếm ngược `TTL 90:00` (trần 3 giờ), nút **`Gia hạn +30p`** (`POST .../extend`), **`Xác nhận kết nối`** (verify cookie/DOM), và **`Đóng phiên`** (`DELETE ...` kèm `AlertDialog`).
  - **Xử lý `SESSION_EXPIRED_RELOGIN_REQUIRED`:** Nếu bài đăng bị fail do hết hạn cookie, nút *"Đăng nhập lại qua noVNC"* trên thông báo lỗi mở trực tiếp modal này cho đúng `browser_profile_id` đó.

---

### Màn hình 2 — Trình duyệt Worker & Hồ sơ Sticky (Admin Ops)

![Màn hình 2 — Trình duyệt Worker & Hồ sơ Sticky trên Rail Kênh](../assets/camoufox-ui/02-channel-browser-workers-admin.jpg)

- **Route:** `/channels/browser-workers` (Rail `Kênh` active, Sub-panel `Trình duyệt Worker (Admin)` active, RBAC `master_org`).
- **API:** `GET /api/v1/channel/browser/nodes`, `GET /api/v1/channel/browser/profiles?page=&page_size=`, `POST /api/v1/channel/browser/profiles`, `POST /api/v1/channel/browser/profiles/{id}/verify`, `GET /api/v1/channel/browser/login-sessions/{id}` *(cho Drawer noVNC Màn hình 1)*.
- **Lưu ý dữ liệu:** Tổng RAM node & giới hạn container lấy động từ `/nodes`; cảnh báo RAM container vượt ngưỡng `> 400 MB`.
- **Thành phần:**
  - **Node Capacity Bar:** 2 card song song cho `Node Vultr .251` và `Node Vultr .105` hiển thị RAM trống / 30 GB, ước lượng `crawl slots` động, thanh tiến trình Disk `/mnt/data` (cảnh báo amber khi `>= 70%`), và số container đang chạy (`crawl`, `login`, `post`).
  - **Bảng `Hồ sơ Sticky & Proxy Tĩnh 1:1`:** Bộ lọc `Nền tảng` & `Chủ sở hữu` (`Hệ thống` vs `Khách hàng`), hiển thị Proxy tĩnh gắn chết lúc khởi tạo (read-only), dung lượng thư mục profile (`MB / 800 MB`, cảnh báo amber `> 400 MB`, đỏ `> 800 MB`), trạng thái cookie dẫn xuất (`ConnectedChannels`), và nút thao tác nhanh.

---

### Màn hình 3 — Crawler Sharding & Auto-Post Proof (`Marketing`)

![Màn hình 3 — Crawler Sharding 9 tài khoản & Auto-Post Proof Modal](../assets/camoufox-ui/03-marketing-crawler-sharding-proof.jpg)

- **Route:** `/channels/browser-workers/crawler` (Rail `Marketing` active, Sub-panel `Crawler & Auto-Post (Camoufox)` active).
- **API:** `GET /api/v1/channel/browser/crawler-accounts?page=&page_size=`, `GET /api/v1/channel/browser/crawler-targets?page=&page_size=`, `POST .../crawler-targets`, `DELETE /api/v1/channel/browser/crawler-targets/{id}`, `GET /api/v1/channel/browser/jobs?page=&page_size=`, `POST .../post-jobs`, `GET /api/v1/channel/browser/jobs/{id}/proof`.
- **Thành phần:**
  - **Grid 9 `crawler_accounts` (3 FB, 3 IG, 3 TikTok):** Hiển thị thanh hạn mức **`x / 50 lượt/giờ`** (vàng khi gần trần `>= 45/50`, đỏ `Checkpointed` khi bị khóa/checkpoint).
  - **Bảng gắn mục tiêu Sticky (`target_assignments`):** Ánh xạ `(platform, target_key) -> crawler_account` bất biến, trạng thái đồng bộ dữ liệu sang AI Knowledge / Spy Vault.
  - **Hàng đợi Tác vụ Đăng bài (`TTL 20p`) & `ProofViewerModal`:** Mở modal xem ảnh chụp xác nhận `/data/proofs/{job_id}/proof.png` (chỉ render `<img>` khi URL hợp lệ, chống `src=""`), kèm timestamp, profile thực hiện và đường dẫn media `/data/uploads/` (mounted read-only).

---

### Màn hình 4 — Giám sát Container & Đối soát Hạ tầng (`Cấu hình › master_org`)

![Màn hình 4 — Cấu hình Hạ tầng Worker Camoufox: Container & Force Reap](../assets/camoufox-ui/04-settings-containers-reconciliation.jpg)

- **Route:** `/settings/browser-workers` (Rail `Cấu hình` active, Sub-panel `Hạ tầng Worker Camoufox (Admin)` cạnh `settings.egress`, RBAC `master_org` — thuộc phạm vi GitLab `#784`).
- **API:** `GET /api/v1/channel/browser/nodes`, `GET /api/v1/channel/browser/jobs?page=&page_size=`, `POST /api/v1/channel/browser/containers/{id}/reap` (`master_org` only, `403` nếu không đủ quyền), `GET /api/v1/channel/browser/jobs/{id}/proof`.
- **Thành phần:**
  - **4 Metric Cards:** Tổng container `omni.managed=true`, số container quá hạn / orphan, tỷ lệ `shm_size >= 512m` (`100%`), trạng thái `SSH Transport` tới `.251` & `.105`.
  - **Bảng Container đang chạy:** `Container ID`, `Node`, `Mục đích` (`crawl | login | post`), `Hồ sơ`, `RAM Peak / Limit` (`no-swap`), `TTL còn lại`, `Trạng thái` (`Running` / `Adopted`).
  - **Force Reap Safety:** Bấm `[Force Reap]` bắt buộc mở `AlertDialog` xác nhận rõ ràng trước khi hủy container & đóng phiên noVNC của khách.

---

### Màn hình 5 — Kho Spy Đối Thủ (`/social/spy`)

![Màn hình 5 — Kho Spy Đối Thủ: Watchlist & Viral Spy Feed](../assets/camoufox-ui/05-marketing-competitor-spy-feed.jpg)

- **Route:** `/social/spy` (Rail `Marketing` active, Sub-panel `Kho Spy Đối Thủ` active).
- **API:** `GET/POST/PATCH/DELETE /api/v1/marketing/spy/targets`, `POST .../crawl-now`, `GET /api/v1/marketing/spy/posts`, `GET .../snapshots`, `POST .../enrich`.
- **Thành phần:**
  - **2 Tab chính:** `Bảng tin Viral (Spy Feed)` và `Danh sách Đối thủ (Watchlist)` + nút `[Quét ngay]` (`202 Accepted`) & `[+ Thêm đối thủ]`.
  - **Bộ lọc:** `Nền tảng` (`FB / IG / TikTok`), toggle **`Chỉ bài Viral`**, `Content Pillar` (`case_study | education | pain_point | offer | comparison | behind_the_scenes`).
  - **Thẻ bài Spy (`Viral Spy Card`):**
    - Tách biệt rõ nguồn đối thủ (`@handle · Platform`), preview media được mirror về R2/S3 (tránh link CDN hết hạn).
    - Badge **`Viral Score`** kèm delta tăng trưởng (`+340% / 6h`) và **mini sparkline** vẽ từ `spy_post_snapshots`.
    - Các tag AI trích xuất (`Hook`, `Content Pillar`, `CTA Type`) và nút CTA **`AI Viết lại thành Content`** dẫn thẳng sang Màn hình 6 kèm `source_spy_post_id`.

---

### Màn hình 6 — AI Content Studio Side-by-Side, Hàng Đợi Duyệt & Lịch Đăng (`/social/posts`)

![Màn hình 6 — AI Content Studio Side-by-Side & Duyệt Bài](../assets/camoufox-ui/06-marketing-ai-content-studio-approval.jpg)

- **Route:** `/social/posts` (Rail `Marketing` active, Sub-panel `AI Content Studio & Lịch Đăng` active).
- **API (chuẩn snake_case `socialPostDTO`):** `POST /api/v1/marketing/content-studio/generate-from-spy`, `GET /api/v1/marketing/content-studio/briefs?page=&page_size=`, `GET /api/v1/social/posts?page=&page_size=`, `POST/PATCH/DELETE /api/v1/social/posts`, `POST /api/v1/social/posts/{id}/approve`, `POST .../reject`, `POST .../publish-now`, `GET .../proof`, `POST .../seeding` *(Phase S4)*.
- **Thành phần:**
  - **3 Tab điều phối:** `Studio Side-by-Side` | `Hàng đợi Duyệt (Pending Review)` | `Lịch đăng (Calendar)`.
  - **Cột trái (38% — Ngữ liệu):** Ghim **Bài Spy Gốc** (metrics, hook trích xuất) + chọn **Sản phẩm CRM (`BC 5`)** để AI lấy giá/USP chính xác + chọn **Brand Voice (`BC 7`)**.
  - **Cột phải (62% — Biên tập đa kênh):**
    - Tab biến thể độc lập theo từng kênh: `Facebook` | `Instagram` | `TikTok` | `Blog Website` (`BC 10 content` với đầy đủ các trường SEO: `title`, `slug`, `excerpt`, `body_html`, `status='draft'`).
    - **Chỉ số chống đạo văn (`similarity_score`):** badge hiển thị `%` trùng lặp so với bài Spy gốc; nếu **`> 65%`** đổi màu đỏ cảnh báo và yêu cầu AI viết lại góc mới trước khi duyệt.
    - Khu vực đính kèm media: trình duyệt upload thẳng lên **R2/S3** (lưu URL/key vào `media_urls`); backend tự stage về `/data/uploads/{tenant_id}/{user_id}/{job_id}/` trên node chạy `PostRunner` và dọn sạch sau job.
    - **Bộ chọn `delivery_mode` bắt buộc:** Radio chọn rõ **`Tài khoản cá nhân — Camoufox Profile`** (chọn từ `BrowserProfile` đã kết nối) vs **`Page/OA chính chủ — Official API`** (chọn từ `ChannelAccount`), kèm bộ chọn **Lịch đăng / Đăng ngay** và toggle opt-in **Bật Seeding S4** (mặc định tắt, chỉ khả dụng sau Phase S4).
    - Thanh action cuối form: badge trạng thái (`Chờ duyệt` / `Đã duyệt` / `Từ chối`), nút `[Lưu nháp]`, `[Từ chối]` (mở dialog nhập `rejection_reason`), `[Gửi duyệt / Duyệt đăng]` (chỉ bật cho user có quyền `marketing:social_post:approve`; `403` khóa nếu thiếu quyền).
    - Trên tab `Hàng đợi Duyệt` & `Lịch đăng`: hiển thị trạng thái realtime (`draft` → `scheduled` → `publishing` → `published` / `failed`), nút mở **Lightbox `proof.png`** (`GET .../proof`), link **`external_post_url`**, thẻ đối chiếu hiệu quả **`T+24h` & `T+72h`** với bài Spy gốc, và nút **`Thử lại`** / **`Đăng nhập lại noVNC`** khi gặp lỗi `PostRunner`, `429 Rate Limit` hoặc `507 InsufficientCapacity`.

---

## 4. Hợp Đồng Component & Phân Tách File (`omni-web-next`)

Mỗi màn hình phải chia nhỏ thành các component con trong `src/components/` để giữ mọi file `<= 500` dòng và `<= 10 useState`:

```text
src/
├── config/navigation.ts                       # Khai báo các mục dưới Kênh, Marketing, Cấu hình
├── api/
│   ├── browser-workers.ts                     # Nodes, Profiles, Login noVNC (đã có — mở rộng RBAC/routes)
│   ├── browser-crawler.ts                     # Crawler targets, Auto-Post jobs (đã có)
│   ├── social-spy.ts                          # Watchlist & Spy Feed API
│   └── social-posts.ts                        # Content Studio, Approval, Schedule, Proof API
├── hooks/
│   ├── use-browser-workers.ts
│   ├── use-browser-crawler.ts
│   ├── use-social-spy.ts
│   └── use-social-posts-studio.ts
├── app/(dashboard)/
│   ├── channels/browser-workers/page.tsx
│   ├── channels/browser-workers/crawler/page.tsx
│   ├── channels/[platform]/page.tsx           # Instagram / TikTok user-facing channel connect
│   ├── settings/browser-workers/page.tsx      # Master Org Container Reconciliation Ops
│   └── social/
│       ├── spy/page.tsx
│       └── posts/page.tsx
└── components/
    ├── channels/browser-workers/              # NodeCapacityBar, ProfilesTable, RemoteLoginDrawer, ContainersOpsTable
    └── marketing/social/                      # SpyWatchlistTab, SpyViralFeedGrid, SpySparkline, StudioSideBySide, ApprovalQueueTable, SocialCalendarView, ProofLightboxModal
```

---

## 5. Bảng Đối Chiếu 8/8 Tiêu Chí Design (`SPEC-MKT-SPY-AUTOPOST-001` §7.2)

| # | Tiêu chí kiểm tra (`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md` §7.2) | Đáp ứng trong bản Design (`SPEC-FE-CAMOUFOX-UI-001`) |
|:-:|:---|:---|
| **1** | Tách biệt Account Cá nhân (`BrowserProfile` + noVNC) vs Crawler System Account (`crawler_accounts`) | Màn hình 1 (`/channels/instagram`, `/channels/tiktok`) chỉ hiện tài khoản cá nhân + noVNC; `crawler_accounts` & proxy hệ thống nằm riêng ở Màn hình 2 & 3 (Admin/Marketing). |
| **2** | Xử lý Timeout 90p / `SESSION_EXPIRED` khi đang chạy Auto-Post | Màn hình 1 hiển thị TTL 90p + `Gia hạn +30p`; khi `PostRunner` báo `SESSION_EXPIRED_RELOGIN_REQUIRED` tại Màn hình 6/3, nút action mở thẳng `RemoteLoginDrawer` cho đúng profile đó. |
| **3** | Spy Feed hiển thị `viral_score`, delta tương tác & nguồn đối thủ | Màn hình 5 render card riêng cho đối thủ kèm `Viral Score`, `% delta`, sparkline từ `spy_post_snapshots` và handle nguồn. |
| **4** | Studio AI Rewrite sinh nhiều biến thể theo kênh từ 1 bài Spy + sản phẩm `BC 5` | Màn hình 6 bố trí Side-by-Side: trái ghim bài Spy + Sản phẩm `BC 5` + Brand Voice; phải có 4 tab biến thể (`Facebook`, `Instagram`, `TikTok`, `Blog Website`), lưu về `pending_review`. |
| **5** | Hàng đợi `social_posts` đủ `Approve / Reject`, Lên lịch & `delivery_mode` | Màn hình 6 có radio `Camoufox Profile` vs `Official API`, chọn lịch đăng, dialog `Từ chối` nhập lý do, và tab `Hàng đợi Duyệt` + `Lịch đăng`. |
| **6** | Hiển thị `proof.png`, `external_post_url` & nút Retry / chi tiết lỗi | Màn hình 3 & 6 có `ProofViewerModal` / Lightbox xem `proof.png`, link bài đã đăng và nút Retry / xử lý lỗi theo phân loại `Transient` vs `SecurityPolicy`. |
| **7** | Đáp ứng 5 trạng thái UI & phân trang server-side `?page=&page_size=` | Bắt buộc Skeleton, Empty+CTA, Error+Retry, Populated (`Intl`), In-Action+`AlertDialog` ở §1 & tất cả API list dùng `PageResult[T]`. |
| **8** | Tuân thủ layout CRM mới (`FRONTEND-NAV-LAYOUT-SPEC.md`), `<= 500` dòng & `<= 10 useState` | Dùng đúng Rail `72px` + Sub-panel `248px` (không cột thứ 3), chia nhỏ component trong §4 để pass `rules-audit.mjs --gate`. |
