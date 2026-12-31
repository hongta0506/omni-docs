# Master Specification: `omni-growth` — GEO, Auto-Audit, KPI, Storefront Optimization, All-Channel Seeding & Competitor Listening

- **Status:** Accepted (Ready for SDLC Issue Execution)
- **Date:** 2026-12-31
- **Owner Service:** `omni-growth` (Go Microservice — `cmd/api`, `cmd/worker`, `cmd/migrate`)
- **Integrated Services:** `landing-page`, `omni-core`, `omni-web-next`, `omni-storefront`, `omni-ai-plane` (`Laya` ONNX `105:8095`, `Embedding` `105:8096`, `router9` `105:20128`), `camoufox-worker`, Cloudflare Edge Worker
- **Related ADR:** [`architecture/adr/ADR-OMNI-GROWTH-MICROSERVICES-K3S.md`](./adr/ADR-OMNI-GROWTH-MICROSERVICES-K3S.md)
- **Go DDD & Rules Blueprint:** [`architecture/OMNI-GROWTH-GO-DDD-ARCHITECTURE.md`](./OMNI-GROWTH-GO-DDD-ARCHITECTURE.md)

---

## 1. Tầm Nhìn & Vòng Khép Kín

Hệ thống xây dựng một **Growth & GEO Operating System** khép kín, vượt xa mô hình phân tích chỉ đọc kiểu SpyderBot:

```mermaid
flowchart LR
    LP["1. Landing Page\n(Nhập 1 Domain → Auto Audit:\nBrand + Keywords + Prompts + Đối thủ)\n→ Report & Action Plan"]
    KPI["2. omni-growth: KPI & Orchestrator\n(Leading + Lagging KPI,\nJobs & Weekly Review)"]
    WEB["3. Storefront GEO Optimizer\n(llms.txt, JSON-LD, FAQ/Content,\nCloudflare AI Traffic Worker)"]
    SEED["4. All-Channel Seeding\n(FB, Zalo, Threads, TikTok, Forum, Blog\nAPI + Camoufox + Assisted)"]
    SPY["5. Competitor Benchmark & Listening\n(So sánh SOV/giá + Listen liên tục\n→ System One lọc 90% nhiễu → Lead/Alert)"]
    CRM["6. omni-core CRM AI Sales\n(Hybrid RAG + System One + Inventory/Order\n+ Attribution ROI)"]

    LP -->|"1-click Push ActionPlan"| KPI
    KPI --> WEB
    KPI --> SEED
    KPI --> SPY
    WEB -->|"AI Crawlers + AI Referrals"| CRM
    SEED -->|"Social Mentions + Inbound"| CRM
    SPY -->|"Lead Pool + Counter-Action"| KPI
    CRM -->|"Leads + Orders Attribution"| KPI
```

---

## 2. Vai Trò Xuyên Suốt Của Hybrid RAG & System One (2 Cổng)

### 2.1. Growth Hybrid RAG (4 Kho Tri Thức Tách Theo `tenant_id` Trong `omni_growth_db`)
Dùng chung kiến trúc `pgvector` + `tsvector` RRF và Embedding sidecar (`105:8096`):
1. **`brand_storefront_kb`:** Snapshot sản phẩm, giá, USP, chính sách, cấu trúc trang của thương hiệu.
2. **`competitor_intel_kb`:** Lịch sử bài đăng, chương trình khuyến mãi, định vị giá, điểm yếu và bình luận khách hàng chê đối thủ (từ Continuous Listening).
3. **`geo_citation_history_kb`:** Lịch sử câu trả lời của các AI engines (ChatGPT, Gemini, Perplexity, Claude, AI Overviews) theo từng tuần, danh sách URL được trích dẫn, Prompt thắng/thua.
4. **`industry_playbook_kb`:** Kho tri thức dùng chung (global read-only) chứa mẫu KPI theo ngành, checklist GEO, mẫu kịch bản seeding tự nhiên.

### 2.2. System One (`Laya` ONNX — `105:8095`) Ở 4 Điểm Nóng (~40ms, 0đ token)

| Điểm nóng | System One — Cổng 1 (Pre-filter / Classifier / Router) | System One — Cổng 2 (Post-check / Grounding Judge) |
|---|---|---|
| **1. Landing Page Auto-Audit** | Phân loại trang crawl (`product` / `category` / `article` / `policy` / `thin_content`), phân loại ngành & độ ưu tiên trước khi gọi `System Two`. | Đối chiếu Report & Action Plan với raw crawl JSON — chặn bịa chỉ số hoặc khuyến nghị làm thứ site đã có. |
| **2. GEO / AI Visibility Scoring** | Chấm nhanh hàng trăm câu trả lời từ đa model (`router9`): *brand mentioned? rank? sentiment? competitors mentioned?* không tốn thêm lượt LLM. | Kiểm chứng citation URL & nội dung trích dẫn so với dữ liệu thật trên storefront. |
| **3. Continuous Competitor Listening** | Lọc nghìn bài đăng & comment từ listener/crawler: phân loại `spam | fake_seeding | buy_intent_lead | competitor_complaint | promo_price_change`. Chỉ đẩy **5–10% tín hiệu thật** lên `System Two` (**giảm ~90% chi phí token**). | Xác thực Alert trước khi báo chủ shop hoặc đẩy Lead vào `omni-core` `Lead Pool`. |
| **4. All-Channel Social Seeding** | Chọn format phù hợp từng kênh & kiểm tra trùng lặp ý tưởng với KB đã đăng. | Chấm độ tự nhiên (chống văn phong quảng cáo thô/spam) và đối chiếu giá/chính sách với `brand_storefront_kb`. |

---

## 3. Đặc Tả 4 Trụ Cột Chức Năng

### Trụ Cột 1: 1-Domain Auto-Audit & Discovery (`landing-page` → `omni-growth`)
- **Đầu vào tối thiểu:** `domain` (bắt buộc), tùy chọn `brand_name`, `industry_hint`, `seed_competitors[]`.
- **Pipeline 2 tốc độ (SSE Streaming tiến độ cho UX mượt):**
  1. **Fast Crawl & Technical GEO Check (0–15s):** Quét homepage, `robots.txt`, `sitemap.xml`, `/llms.txt`, JSON-LD (`Organization`, `Product`, `Offer`, `FAQPage`), kiểm tra SSR HTML & WAF block AI bots.
  2. **Brand, Keyword & Prompt Auto-Discovery (15–30s):** Rút trích Brand Profile → tự sinh **SEO Keywords** + **Conversational Buyer Prompts** (20–50 câu hỏi mua hàng thực tế).
  3. **Auto Competitor Discovery & AI Visibility Benchmark (30–60s):** Chạy song song (bounded Go worker pool) qua search + đa model trên `router9` → tự phát hiện **Top 3–5 đối thủ trực tiếp** → `System One` chấm **AI Share of Voice (SOV)**, Citation Map, Sentiment.
  4. **Report & ActionPlan Generation:** `System Two` tổng hợp báo cáo (có RAG đối chiếu) + `System One` Cổng 2 kiểm chứng → xuất **Audit Report** (web link share / export) + **JSON `ActionPlan`**.
- **Handoff 1-click sang `omni-core`:** Khi khách đăng ký/chấp nhận → `omni-growth` phát event `growth.action_plan.approved` (kèm `idempotency_key`) để tạo Workspace/Project KPI, kích hoạt Storefront tasks, Seeding plan và Competitor Watchlist.

#### `ActionPlan` JSON Contract (Chuẩn Giao Tiếp `landing-page` ↔ `omni-growth` ↔ `omni-core`)
```json
{
  "schema_version": "1.0",
  "audit_id": "uuid",
  "tenant_id": "uuid-or-null-if-pre-onboarding",
  "brand": { "name": "Pin Nam Phương", "domain": "pinnamphuong.com", "industry": "battery_retail" },
  "scores": { "geo_technical": 62, "ai_visibility_sov": 18.5, "content_readiness": 55, "social_signals": 30 },
  "discovered_keywords": [{ "keyword": "pin remote điều hòa", "intent": "commercial", "priority": "p0" }],
  "discovered_prompts": [{ "prompt": "remote máy lạnh dùng pin gì bền không chảy nước?", "brand_mentioned": false, "winning_competitors": ["comp-a.vn"] }],
  "discovered_competitors": [{ "name": "Competitor A", "domain": "comp-a.vn", "social_urls": [], "sov_pct": 42.0 }],
  "kpi_targets": [
    { "code": "geo_technical_score", "tier": "leading", "baseline": 62, "target": 90, "horizon_days": 30 },
    { "code": "ai_visibility_sov", "tier": "leading", "baseline": 18.5, "target": 40.0, "horizon_days": 60 },
    { "code": "ai_referred_orders", "tier": "lagging", "baseline": 0, "target": 30, "horizon_days": 90 }
  ],
  "website_tasks": [{ "type": "enable_llms_txt", "priority": "p0", "target_url": "/llms.txt", "rationale": "..." }],
  "seeding_plan": [{ "topic": "So sánh pin alkaline không chảy nước cho remote", "channels": ["facebook_group", "zalo", "threads", "blog"], "weekly_cadence": 3 }],
  "competitor_watchlist": [{ "domain": "comp-a.vn", "monitor_types": ["website_price", "social_posts", "comments_leads", "ai_citations"] }]
}
```

### Trụ Cột 2: KPI & Growth Execution Engine (`growth/kpi`)
- Quản trị **KPI 2 tầng** đồng bộ chuẩn [`PROJECT-KPI-PNL-SPEC.md`](./PROJECT-KPI-PNL-SPEC.md):
  - **Leading KPI (hàng tuần):** Điểm Technical GEO, tỷ lệ trang có JSON-LD chuẩn, lượt **AI Bot Crawl**, **AI Share of Voice**, số bài Seeding đạt chuẩn, số tín hiệu đối thủ xử lý.
  - **Lagging KPI (tiền thật từ `omni-core`):** Lượt truy cập từ AI Referral, số Lead vào `Lead Pool`, số hội thoại AI Sales tư vấn, **số đơn hàng & doanh thu quy đổi** theo nguồn (`ai_referral`, `social_seeding`, `competitor_listen`).
- **Weekly Closed-Loop Review:** Cron hàng tuần tự so sánh thực tế vs target, ghi bài học thắng/thua vào Growth RAG và đề xuất điều chỉnh Action Plan chu kỳ tiếp theo.

### Trụ Cột 3: Website / Storefront GEO Optimization & Cloudflare AI Traffic (`growth/storefront_geo`)
- **Cloudflare Edge AI Traffic Worker (1 Worker dùng chung cho mọi domain storefront):**
  - Bắt `User-Agent` AI crawlers (`GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `Bytespider`) và `Referer` từ AI (`chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `claude.ai`).
  - Dùng `ctx.waitUntil(...)` bắn batch telemetry bất đồng bộ về `POST /api/v1/growth/telemetry/ai-traffic` (0ms ảnh hưởng TTFB người dùng).
- **Dynamic GEO Endpoints cho `omni-storefront` (đa tenant, pilot `pinnamphuong.com`):**
  - `/llms.txt` & `/llms-full.txt` sinh động từ catalog + categories + news + CSKH policies.
  - SSR JSON-LD chuẩn (`Organization`, `Product` + `Offer` giá & `availability`, `FAQPage`, `Article`).
  - Kiểm tra tự động `robots.txt` & Cloudflare WAF không chặn nhầm AI search bots.
- **Prompt-Gap → Content & RAG Sync:** Mỗi Prompt Gap tạo được **1-click Content Draft** đẩy sang `omni-core` (`/storefront/content`) **và** đồng bộ vào `/ai/knowledge` (Hybrid RAG).

### Trụ Cột 4: All-Channel Social Seeding & Continuous Competitor Listening
- **All-Channel Adapter Architecture (`growth/seeding`):**
  - Interface thống nhất `ChannelExecutor` hỗ trợ mọi kênh theo **3 chế độ thực thi**:
    1. **Native API / Gateway:** Facebook Pages/Groups, Zalo, Telegram, Threads, WordPress/Blog/Storefront (kết nối qua `omni-core` channel gateways).
    2. **Browser Worker Pool:** Các nền tảng chống bot (Facebook Groups nâng cao, TikTok, Reddit, Forum/Review sites) chạy qua **`camoufox-worker`** với sticky proxy & rate-limit an toàn.
    3. **Human-Assisted Mode:** AI soạn kịch bản tự nhiên theo ngữ cảnh kênh → duyệt 1-click → gắn tracking link/UTM/mã ưu đãi để đo ngược conversion dù đăng thủ công.
  - Mọi nội dung seeding bắt buộc qua **`System One` Cổng 2** kiểm tra chống spam & đúng giá/chính sách trước khi xuất bản.
- **Continuous Competitor Benchmark & Listening (`growth/competitor`):**
  - **Benchmark định kỳ:** So sánh SOV trên AI, bộ từ khóa, giá/danh mục, tốc độ ra nội dung mới.
  - **Continuous Listening:** Nhận stream bài đăng, khuyến mãi, thay đổi giá, comment khách hỏi mua/chê đối thủ → `System One` Cổng 1 lọc 90% nhiễu → lưu vào `competitor_intel_kb` → phát event:
    - Khách có nhu cầu mua / phàn nàn đối thủ → đẩy thẳng vào `omni-core` **`Lead Pool`** (`growth.competitor.lead_detected`).
    - Đối thủ tung khuyến mãi / đổi giá → bắn Alert + sinh **Counter-Action Draft** (bài phản công / seeding / điều chỉnh FAQ).

---

## 4. Lộ Trình Triển Khai 4 Phase (SDLC)

| Phase | Mục tiêu | Deliverables chính |
|---|---|---|
| **Phase 1 — Foundation & 1-Domain Auto-Audit** | Dựng repo `omni-growth` (Go DDD + K8s/K3s manifests + CI Gates) và chạy được Auto-Audit từ `landing-page` | Repo skeleton + `omni_growth_db` migrations; `growth/audit` + `growth/discovery` (Brand, Keywords, Prompts, Competitors); SSE Audit API + `landing-page` Audit Report & `ActionPlan` JSON. |
| **Phase 2 — KPI Engine & Storefront GEO + Cloudflare AI Traffic** | Đẩy ActionPlan sang `omni-core`, chạy KPI Scorecard & tối ưu GEO cho `omni-storefront` (pilot `pinnamphuong.com`) | `growth/kpi` + `growth.action_plan.approved` bridge; Cloudflare AI Traffic Worker + ingest API; `/llms.txt`, `/llms-full.txt`, JSON-LD trên `omni-storefront`; CRM Growth & KPI UI trên `omni-web-next`. |
| **Phase 3 — Competitor Benchmark & Continuous Listening** | So sánh đối thủ định kỳ & nghe đối thủ 24/7 qua `System One` lọc nhiễu | `growth/competitor` + Go crawler/listener workers; nâng cấp `Laya` System One thêm classifier cho GEO/Listening; `competitor_intel_kb` RAG + bridge đẩy Lead vào `omni-core` `Lead Pool`. |
| **Phase 4 — All-Channel Seeding & Closed-Loop Attribution** | Chạy seeding đa kênh có guardrail + đo ngược đơn hàng thật về KPI | `growth/seeding` (Adapter 3 chế độ: Gateway / Camoufox / Assisted) + `System One` Cổng 2 anti-spam/grounding; `omni-core` attribution (`ai_referral` / `social_seeding` / `competitor_listen`) → Weekly Closed-Loop Review. |
