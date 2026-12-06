# Đặc Tả Giao Diện & Điều Hướng Camoufox — CRM Vue 3 + Vuetify 4 (`omni-web`)

> **Mã tài liệu:** `SPEC-FE-VUE-CAMOUFOX-001`  
> **Trạng thái:** DESIGN APPROVED — READY FOR VUE PHASES V1–V3 (`hongta0506/omni-web`)  
> **Ngôn ngữ giao diện:** Tiếng Việt (mã định danh, route, endpoint, tên component Vuetify giữ nguyên tiếng Anh).  
> **Tài liệu liên quan:**
> - [`COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](./COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md) (`SPEC-MKT-SPY-AUTOPOST-001` — Backend `omni-core` dùng chung)
> - [`CAMOUFOX-CRM-UI-DESIGN-SPEC.md`](./CAMOUFOX-CRM-UI-DESIGN-SPEC.md) (`SPEC-FE-CAMOUFOX-UI-001` — Bản tham chiếu `omni-web-next` & Visual Mockups)
> - [`MULTI-CHANNEL-BROWSER-WORKER-SPEC.md`](../../02-channel/specs/MULTI-CHANNEL-BROWSER-WORKER-SPEC.md)
> - [`STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](../../../architecture/STANDARD-GITHUB-ISSUE-SPECIFICATION.md) (§5 Frontend Template)
> - **Quyết định điều hướng Vue (`hongta0506/omni-web#251`):** Giữ nguyên `DefaultLayout.vue` (`240px` collapsible `smax-sidenav` + `48px` `smax-topnav`) và `SettingsLayout.vue` (`use-settings-nav.ts`), **không port Rail `72px` hay Workspace Switcher của `omni-web-next` sang Vue**.

---

## 1. Kiến Trúc Chung & Tái Sử Dụng Backend Golang `omni-core`

Frontend **Vue (`omni-web`)** và **Next.js (`omni-web-next`)** dùng chung **100% hợp đồng REST API & Socket.IO** từ `omni-core` (`BC 2 channel`, `BC 6 marketing`, `BC 7 aiagent`, `BC 5 deal`, `BC 10 content`) — không cần bất kỳ endpoint hoặc migration riêng nào cho Vue:
- **Browser Worker & noVNC (`BC 2`):** `/api/v1/channel/browser/*` + `/api/v1/browser/{session_id}/{vnc,web/}` (bao gồm 6 endpoint bổ sung tại `hongta0506/omni-core#2048`).
- **Competitor Spy (`BC 6`):** `/api/v1/marketing/spy/*` (`hongta0506/omni-core#2049`).
- **AI Content Studio & Social Posts (`BC 6` / `BC 7` / `BC 5` / `BC 10`):** `/api/v1/marketing/content-studio/*`, `/api/v1/social/posts/*` chuẩn `snake_case` `socialPostDTO` với vòng đời `draft | scheduled | publishing | published | failed | archived` (`hongta0506/omni-core#2050`, `#2051`).

```mermaid
flowchart LR
  subgraph VUE["Vue 3.5 + Vuetify 4 (omni-web / hsLight)"]
    DL["DefaultLayout.vue (smax-sidenav 240px)"] --> NAV["Social & Spy Group (/social/*)"]
    DL --> SL["SettingsLayout.vue (use-settings-nav.ts)"]
    SL --> S1["SocialChannelConnectView (noVNC)"]
    SL --> S2["BrowserWorkersAdminView (masterOnly)"]
    SL --> S4["BrowserContainersOpsView (masterOnly)"]
    NAV --> S3["BrowserCrawlerView (/social/crawler)"]
    NAV --> S5["SpyVaultView (/social/spy)"]
    NAV --> S6["SocialStudioView (/social/posts)"]
    API["src/api/* (Axios /api/v1 + X-Tenant-ID + Socket.IO)"]
    S1 --> API
    S2 --> API
    S3 --> API
    S4 --> API
    S5 --> API
    S6 --> API
  end
  API -->|"Shared REST + WS"| CORE["omni-core Go Backend (BC 2, BC 5, BC 6, BC 7, BC 10)"]
```

### 1.1 Quy chuẩn Tech Stack & Bảo vệ Phân Hệ CE/EE trong `omni-web`
1. **Stack thực tế (`omni-web/package.json`):** `vue: ^3.5.30`, `vuetify: ^4.0.4` (theme `hsLight`, icon `mdi-*` kết hợp `lucide-vue-next`), `pinia: ^3.0.4`, `vue-router: ^4.6.4`, `vue-i18n: ^11.3.0`, `axios: ^1.13.6` (`src/api/index.ts`, baseURL `/api/v1`, JWT + single-flight token refresh + `shouldAttachTenantHeader`).
2. **Tránh xung đột `/marketing/*` giữa Community (`!isExtension`) & EE (`isExtension`):**
   - Trong `src/router/index.ts`, khi `!isExtension`, route `/marketing` gắn `CommunityMarketingShell.vue` kèm catch-all `{ path: ':eeRest(.*)', redirect: '/marketing/group-scan' }`; còn bản EE gắn `/marketing` qua `eeTopRoutes`.
   - Do đó các màn hình Spy / Studio / Crawler trong Vue **bắt buộc dùng top-level routes `/social/*`** (`/social/crawler`, `/social/spy`, `/social/posts`) để chạy đồng nhất trên cả bản Community lẫn Enterprise mà không gãy `eeTopRoutes` hay catch-all redirect.
3. **Bảo vệ quyền Master Org (`src/router/master-only-guard.ts`):**
   - Các màn hình hạ tầng (`Màn hình 2` & `Màn hình 4`) bắt buộc gắn `meta: { requiresAuth: true, masterOnly: true }` trong `src/router/index.ts` (kích hoạt `decideMasterOnly`) và `masterOnly: true` trong `src/composables/use-settings-nav.ts` (dùng chung cho cả `SettingsLayout.vue` lẫn popover `Cài đặt` ở đáy `DefaultLayout.vue`).
   - Backend vẫn chặn API bằng `403 Forbidden`; frontend phải giữ nguyên cơ chế không báo lỗi giả khi non-master click.
4. **Chuẩn 5 Trạng thái UI & Resource Cleanup:**
   - Mọi view/component áp dụng đủ 5 trạng thái với Vuetify 4: **Loading** (`<v-skeleton-loader />`), **Empty** (`v-icon` + tiêu đề + nút CTA), **Error** (`<v-alert type="error" variant="tonal">` + nút `Thử lại`, tuyệt đối **Zero silent mock**), **Populated** (`<v-data-table-server>` / `<v-card>` định dạng `Intl` + server pagination `?page=&page_size=`), và **In-Action** (`:loading` / `:disabled` + `<v-dialog>` xác nhận trước thao tác hủy/xóa/Reap/Từ chối).
   - Mọi `setInterval` polling (noVNC TTL/session, job status), event listener và Socket.IO listener bắt buộc hủy trong `onUnmounted()`.

---

## 2. Bản Đồ Điều Hướng & Route trong `omni-web`

| # | Màn hình | Vị trí Menu (`omni-web`) | Route (`src/router/index.ts`) | Component chính (`src/views/`) | RBAC / Gate | Phase |
|:-:|:---|:---|:---|:---|:---|:---|
| **1** | **Kết nối Kênh & noVNC Login** | `DefaultLayout.vue` (`Kênh liên lạc`) + `use-settings-nav.ts` (`channels`) | `/settings/channels/social-profiles` *(alias redirect từ `/settings/channels/instagram`, `/settings/channels/tiktok`)* | `views/settings/SocialChannelConnectView.vue` | `requiresAuth`, `resource: 'settings'` | Phase V1 |
| **2** | **Trình duyệt Worker & Hồ sơ Sticky** | `use-settings-nav.ts` (`channels`) | `/settings/channels/browser-workers` | `views/settings/BrowserWorkersAdminView.vue` | `masterOnly: true` (`decideMasterOnly`) | Phase V1 |
| **3** | **Crawler Sharding & Auto-Post Jobs** | `DefaultLayout.vue` (nhóm mới `Nội dung & Spy`) | `/social/crawler` *(alias redirect từ `/channels/browser-workers/crawler`)* | `views/social/BrowserCrawlerView.vue` | `requiresAuth`, `resource: 'settings'` *(hoặc quyền Marketing/Ops)* | Phase V1 |
| **4** | **Giám sát Container & Đối soát** | `use-settings-nav.ts` (`system`) | `/settings/system/browser-containers` *(alias redirect từ `/settings/browser-workers`)* | `views/settings/BrowserContainersOpsView.vue` | `masterOnly: true` (`decideMasterOnly`) | Phase V1 |
| **5** | **Kho Spy Đối Thủ (`Watchlist` & `Viral Feed`)** | `DefaultLayout.vue` (nhóm `Nội dung & Spy`) | `/social/spy` | `views/social/SpyVaultView.vue` | `requiresAuth` | Phase V2 |
| **6** | **AI Content Studio, Duyệt Bài & Lịch Đăng** | `DefaultLayout.vue` (nhóm `Nội dung & Spy`) | `/social/posts` | `views/social/SocialStudioView.vue` | `requiresAuth` + duyệt bài theo `marketing:social_post:approve` | Phase V3 |

> [!WARNING] Kế Thừa Đầy Đủ Visual Reference Errata (`01`–`06`) từ `SPEC-FE-CAMOUFOX-UI-001`
> 6 ảnh JPG trong `../assets/camoufox-ui/` là reference bố cục & nghiệp vụ (không copy layout 72px rail của bản Next sang Vue). Coding agents Vue **tuyệt đối không copy** các lỗi sinh ảnh sau:
> 1. `01-channel-instagram-tiktok-novnc.jpg`: Mask raw proxy IP (như `14.161.22.88`) trên UI User; thay phần QR text méo bằng iframe noVNC + polling `GET /api/v1/channel/browser/login-sessions/{id}`.
> 2. `02-channel-browser-workers-admin.jpg`: RAM tổng node & `containerLimit` đọc động từ `GET /api/v1/channel/browser/nodes` (cấm hardcode `/ 30.0 GB`); cảnh báo `v-chip` / `v-progress-linear` màu amber ở ngưỡng **`> 400 MB`** (không tô cam `380 MB`).
> 3. `03-marketing-crawler-sharding-proof.jpg`: Card `crawler_accounts` chỉ liệt kê tài khoản hệ thống (`fb_crawl_*`, `ig_crawl_*`, `tk_crawl_*`), còn target `@doi_thu_*` nằm ở bảng `target_assignments`; `ProofLightboxDialog` lấy đúng metadata từ `GET /api/v1/channel/browser/jobs/{id}/proof`.
> 4. `04-settings-containers-reconciliation.jpg`: Giữ đúng `ContainerSpec` (`1g` cho `login`), tuyệt đối không trộn `zalo_oa_03`/`zalo_pro_02` hay `TTL 24/7` vào bảng container Camoufox.
> 5. `05-marketing-competitor-spy-feed.jpg`: Giữ nguyên `smax-sidenav` & `topTabs` của Vue theo `#251`; xử lý đầy đủ `429 Rate Limit` (countdown quota `50 fetches/h`), `403`, và `507`/`503` (node hết RAM).
> 6. `06-marketing-ai-content-studio-approval.jpg`: Không nhân đôi nút AI Copilot; mọi call Social Posts chuẩn hóa về **`/api/v1/social/posts`** (`snake_case` + `draft | scheduled | publishing | published | failed | archived`).

---

## 3. Đặc Tả Chi Tiết 6 Màn Hình (Vuetify 4 Components & API Contract)

### Màn hình 1 — Kết nối Kênh Social Cá Nhân & Modal `noVNC` (`/settings/channels/social-profiles`)
- **Visual Reference:** [`01-channel-instagram-tiktok-novnc.jpg`](../assets/camoufox-ui/01-channel-instagram-tiktok-novnc.jpg)
- **Layout:** Nằm trong `SettingsLayout.vue` (cùng pattern thẻ của `FacebookAccountsView.vue`). Có thanh `<v-tabs>` lọc nhanh `Tất cả | Facebook | Instagram | TikTok` (hoặc đồng bộ với tab query `?platform=`).
- **Thành phần User-Facing (Ẩn hoàn toàn Node `.251`/`.105`, RAM, IP thô):**
  - **3 KPI chips gọn:** Tổng hồ sơ, Trạng thái Proxy ẩn danh (`Khỏe` / `Lỗi` — tuyệt đối không lộ raw IP/password proxy), Tỷ lệ kết nối (`active` vs `Hết hạn cookie`).
  - **Danh sách `BrowserProfile` (`<v-data-table-server>` hoặc card list có phân trang `?page=&page_size=`):** `Tên shop / kênh`, `Nền tảng`, `Trạng thái cookie`, nút **`Đăng nhập từ xa (noVNC)`**.
- **Dialog `RemoteLoginDialog.vue` (`<v-dialog fullscreen-on-mobile max-width="1120">`):**
  - Gọi `POST /api/v1/channel/browser/login-sessions` → xử lý lỗi `507` (disk < 5 GB), `502` (proxy chết) bằng `<v-alert type="error">`.
  - Pre-check WebSocket `GET /api/v1/browser/{session_id}/vnc` trước khi gắn `<iframe src="/api/v1/browser/{session_id}/web/">`.
  - Poll `GET /api/v1/channel/browser/login-sessions/{id}` theo chu kỳ (dọn bằng `clearInterval` trong `onUnmounted()`), đếm ngược **`TTL 90:00`** (trần 3 giờ), có nút **`Gia hạn +30p`** (`POST .../extend`), **`Kiểm tra phiên`** (`POST /api/v1/channel/browser/profiles/{id}/verify`), và **`Đóng phiên`** (`DELETE /api/v1/channel/browser/login-sessions/{id}` kèm `<v-dialog>` xác nhận).

### Màn hình 2 — Trình duyệt Worker & Hồ sơ Sticky (`/settings/channels/browser-workers`, `masterOnly`)
- **Visual Reference:** [`02-channel-browser-workers-admin.jpg`](../assets/camoufox-ui/02-channel-browser-workers-admin.jpg)
- **API:** `GET /api/v1/channel/browser/nodes`, `GET /api/v1/channel/browser/profiles?page=&page_size=`, `POST /api/v1/channel/browser/profiles`, `POST /api/v1/channel/browser/profiles/{id}/verify`.
- **Thành phần Vuetify:**
  - **Node Capacity Row:** 2 `<v-card>` song song (`Node .251`, `Node .105`) dùng `<v-progress-linear>` hiển thị RAM trống / tổng RAM động từ `/nodes`, ước lượng `crawl slots`, Disk `/mnt/data` (amber khi `>= 70%`), và count container theo `crawl | login | post`.
  - **Bảng `Hồ sơ Sticky & Proxy Tĩnh 1:1` (`<v-data-table-server>`):** lọc `platform` & `owner_scope` (`system | tenant`), Proxy tĩnh read-only, kích thước profile `MB / 800 MB` (màu warning khi `> 400 MB`, error khi `> 800 MB`), cookie badges (`ConnectedChannels`), nút `Verify` & `noVNC Login`.

### Màn hình 3 — Crawler Sharding & Hàng đợi Auto-Post Proof (`/social/crawler`)
- **Visual Reference:** [`03-marketing-crawler-sharding-proof.jpg`](../assets/camoufox-ui/03-marketing-crawler-sharding-proof.jpg)
- **API:** `GET /api/v1/channel/browser/crawler-accounts?page=&page_size=`, `GET /api/v1/channel/browser/crawler-targets?page=&page_size=`, `POST .../crawler-targets`, `DELETE /api/v1/channel/browser/crawler-targets/{id}`, `GET /api/v1/channel/browser/jobs?page=&page_size=`, `POST .../post-jobs`, `GET /api/v1/channel/browser/jobs/{id}/proof`.
- **Thành phần Vuetify:**
  - **Grid 9 `crawler_accounts` (`fb_crawl_*`, `ig_crawl_*`, `tk_crawl_*`):** `<v-progress-linear>` cho quota **`x / 50 lượt/giờ`** (`>= 45/50` warning, `Checkpointed` error).
  - **Bảng Sticky `target_assignments`:** Gán/gỡ (`DELETE` có `<v-dialog>` xác nhận) ánh xạ `(platform, target_key) -> crawler_account`.
  - **Bảng Tác vụ Auto-Post (`TTL 20p`) & `ProofLightboxDialog.vue`:** Xem `proof.png` qua `GET /api/v1/channel/browser/jobs/{id}/proof` (chỉ render `<v-img>` khi có signed URL hợp lệ), kèm `external_post_url` và đường dẫn `/data/uploads/` (read-only).

### Màn hình 4 — Giám sát Container & Force Reap (`/settings/system/browser-containers`, `masterOnly`)
- **Visual Reference:** [`04-settings-containers-reconciliation.jpg`](../assets/camoufox-ui/04-settings-containers-reconciliation.jpg)
- **API:** `GET /api/v1/channel/browser/nodes`, `GET /api/v1/channel/browser/jobs?page=&page_size=`, `POST /api/v1/channel/browser/containers/{id}/reap` (`master_org` only), `GET /api/v1/channel/browser/jobs/{id}/proof`.
- **Thành phần Vuetify:**
  - 4 KPI cards (`Containers omni.managed=true`, `Orphan / Expired`, `shm_size >= 512m` compliance, `SSH Transport` `.251` & `.105`).
  - `<v-data-table-server>` container Camoufox (`Container ID`, `Node`, `Mục đích: crawl | login | post`, `Profile`, `RAM Peak / ContainerSpec Limit`, `TTL còn lại`, `Trạng thái`).
  - Nút **`[Force Reap]`** mở `<v-dialog>` xác nhận rõ tác động trước khi gọi `POST .../containers/{id}/reap`, xử lý `403` bằng `<v-alert>`.

### Màn hình 5 — Kho Spy Đối Thủ (`/social/spy`)
- **Visual Reference:** [`05-marketing-competitor-spy-feed.jpg`](../assets/camoufox-ui/05-marketing-competitor-spy-feed.jpg)
- **API:** `GET /api/v1/marketing/spy/targets?page=&page_size=&platform=&status=`, `POST/PATCH/DELETE .../targets`, `POST .../targets/{id}/crawl-now`, `GET /api/v1/marketing/spy/posts?page=&page_size=&platform=&target_id=&is_viral=&pillar=&q=`, `GET .../posts/{id}/snapshots?page=&page_size=`, `POST .../posts/{id}/enrich`.
- **Thành phần Vuetify:**
  - **`<v-tabs>` 2 tab:** `Bảng tin Viral (Spy Feed)` & `Danh sách Đối thủ (Watchlist)` + nút `[+ Thêm đối thủ]` & `[Quét ngay]`.
  - **Bộ lọc Feed:** `<v-select>` `Platform`, `<v-switch>` `Chỉ bài Viral`, `<v-select>` `Content Pillar`, `<v-text-field>` search `q`.
  - **Card bài Spy (`SpyPostCard.vue`):** Header tách riêng `@author_handle · Platform`, media preview từ R2/S3 mirror, `<v-chip>` **`Viral Score`** + `% delta_24h`, SVG sparkline từ `spy_post_snapshots`, AI Stage 2 tags (`Hook`, `Pillar`, `CTA`) kèm nút `[Phân tích AI]` nếu chưa enrich, và CTA chính **`[AI Viết lại thành Content]`** (`router.push({ path: '/social/posts', query: { spyPostId: post.id } })`).
  - **Error UX bắt buộc khi bấm `Quét ngay` / load:**
    - `429 Too Many Requests`: hiển thị `<v-alert type="warning">` kèm đếm ngược `Retry-After` cho trần `50 fetches/h`.
    - `507 Insufficient Storage` / `503 POOL_CAPACITY_EXHAUSTED`: cảnh báo node hết RAM & khóa nút trong thời gian chờ.
    - `403 Forbidden`: hiển thị banner thiếu quyền.

### Màn hình 6 — AI Content Studio Side-by-Side, Duyệt Bài & Lịch Đăng (`/social/posts`)
- **Visual Reference:** [`06-marketing-ai-content-studio-approval.jpg`](../assets/camoufox-ui/06-marketing-ai-content-studio-approval.jpg)
- **API (chuẩn `snake_case` `socialPostDTO`):** `POST /api/v1/marketing/content-studio/generate-from-spy`, `GET /api/v1/marketing/content-studio/briefs?page=&page_size=`, `GET /api/v1/social/posts?page=&page_size=&status=&approval_status=&platform=`, `POST/PATCH/DELETE /api/v1/social/posts`, `POST /api/v1/social/posts/{id}/approve`, `POST .../reject`, `POST .../publish-now`, `GET .../proof`, `POST/GET .../seeding`, `GET .../metrics?page=&page_size=`.
- **Thành phần Vuetify (`<v-tabs>` 3 tab):**
  1. **`Studio Side-by-Side`:** Grid 2 cột responsive (`cols="12" md="5"` trái ~38% / `md="7"` phải ~62%):
     - **Cột trái (Ngữ liệu):** Ghim **Bài Spy Gốc** (metrics, hook trích xuất; tự nạp nếu có `?spyPostId=`) + chọn **Sản phẩm CRM (`BC 5`)** (`src/api/products.ts` / `deals.ts`) + chọn **Brand Voice (`BC 7`)**.
     - **Cột phải (Biên tập đa kênh):**
       - `<v-tabs>` 4 biến thể độc lập: `Facebook` | `Instagram` | `TikTok` | **`Blog Website`** (`BC 10 content` với đủ 4 trường SEO: `title`, `slug`, `excerpt`, `body_html`, `status='draft'`).
       - **Badge chống đạo văn (`similarity_score`):** `<v-chip>` hiển thị `%` trùng lặp; nếu **`> 65%`** tô màu đỏ `error` cảnh báo yêu cầu AI viết lại trước khi duyệt.
       - **Media Uploader:** upload trực tiếp qua Storage R2/S3 (`src/api/media.ts`), lưu URL/key vào `media_urls` (trình duyệt không ghi `/data/uploads`; backend tự stage cho `PostRunner`).
       - **Bộ chọn `delivery_mode` bắt buộc (`<v-radio-group>`):** **`Tài khoản cá nhân — Camoufox Profile`** (chọn `browser_profile_id` active) vs **`Page/OA chính chủ — Official API`** (chọn `channel_account_id`), kèm bộ chọn **Lịch đăng (`scheduled_at`) / Đăng ngay** và `<v-switch>` opt-in **`Bật Seeding S4`** (mặc định tắt, mở rộng pool comment đã duyệt khi kích hoạt ở Phase S4).
  2. **`Hàng đợi Duyệt (Pending Review)`:** `<v-data-table-server>` lọc `approval_status`, `status`, `platform`; khóa nút `[Duyệt]` / `[Từ chối]` nếu user không có quyền `marketing:social_post:approve` (`authStore.canAccess`), mở `<v-dialog>` nhập `rejection_reason` bắt buộc khi từ chối (`409` thông báo rõ nếu thiếu `approved` hoặc binding `delivery_mode`).
  3. **`Lịch đăng & Hậu kiểm (Calendar / Tracking)`:** Danh sách & lịch hiển thị trạng thái realtime (`draft` → `scheduled` → `publishing` → `published` / `failed`, cập nhật qua Socket.IO + `onUnmounted` cleanup), nút mở **`ProofLightboxDialog`** (`GET /api/v1/social/posts/{id}/proof`), link **`external_post_url`**, thẻ đối chiếu hiệu quả **`T+24h` & `T+72h`** so với bài Spy gốc (`GET .../metrics`), và nút **`[Thử lại]`** / **`[Đăng nhập lại noVNC]`** (mở `RemoteLoginDialog` đúng `browser_profile_id` khi gặp `SESSION_EXPIRED_RELOGIN_REQUIRED` / `403`, `429` hoặc `507`).

---

## 4. Phân Tách File & Kiểm Thử Bắt Buộc (`omni-web`)

```text
src/
├── api/
│   ├── browser-workers.ts           # Nodes, Profiles, Verify, LoginSessions noVNC, Containers Reap, Crawler, Proof
│   ├── spy.ts                       # Watchlist Targets, CrawlNow, Viral Feed Posts, Snapshots, Enrich
│   ├── content-studio.ts            # GenerateFromSpy, ListBriefs
│   └── social-posts.ts              # Canonical /api/v1/social/posts CRUD, Approve/Reject, PublishNow, Proof, Seeding, Metrics
├── types/
│   ├── browser-workers.ts
│   ├── spy.ts
│   └── social-posts.ts              # Snake_case DTOs & PageResult<T>
├── views/
│   ├── settings/
│   │   ├── SocialChannelConnectView.vue
│   │   ├── BrowserWorkersAdminView.vue    # masterOnly
│   │   └── BrowserContainersOpsView.vue   # masterOnly
│   └── social/
│       ├── BrowserCrawlerView.vue
│       ├── SpyVaultView.vue
│       └── SocialStudioView.vue
└── components/
    ├── channels/browser-workers/    # NodeCapacityGrid.vue, StickyProfilesTable.vue, RemoteLoginDialog.vue, ContainersOpsTable.vue, CrawlerAccountsGrid.vue, ProofLightboxDialog.vue
    └── social/
        ├── spy/                     # SpyWatchlistTab.vue, SpyViralFeedTab.vue, SpyPostCard.vue, SpySnapshotSparkline.vue
        └── studio/                  # StudioSideBySide.vue, ApprovalQueueTab.vue, SocialCalendarTab.vue, PostMetricsComparisonCard.vue
```

- **Quy tắc chất lượng & Verification (`pnpm run build` & `pnpm test`):**
  - Mỗi `.vue` SFC **`< 500` dòng** (`<script setup lang="ts">`), Zero `any` không type guard, tách logic gọi API + state lớn ra composable nếu cần.
  - Viết Vitest unit/DOM specs kiểm tra: `masterOnly` guard (`master-only-guard.spec.ts` pattern), mapping `snake_case` `/api/v1/social/posts`, lỗi `429`/`507`/`403`/`SESSION_EXPIRED_RELOGIN_REQUIRED`, cảnh báo `similarity_score > 65%`, và cleanup `onUnmounted()`.
  - Trước khi mở PR vào `staging`: chạy bắt buộc `pnpm run build` (`vue-tsc -b && vite build`) và `pnpm test` (`vitest run`).
