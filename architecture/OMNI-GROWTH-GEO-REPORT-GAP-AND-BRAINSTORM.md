# Omni Growth & GEO OS — Báo cáo Phân tích Khoảng trống & Brainstorm (v1)

> **Cập nhật:** 2027-01-01 · **Repo liên quan:** `omni-growth` (`main @ e1d103c`, GitLab Project ID `90944614`)
> **Phạm vi tên miền:** Chỉ đo và tính **1 tên miền chính duy nhất** (`primary domain`, ví dụ `pinnamphuong.com`). Các tên miền phụ staging/test (như `*.stonekitlabs.com`) **không** được tính vào `brand_mentioned` / `AI Visibility SOV` của báo cáo khách hàng.

---

## 1. Trạng thái hiện tại (Đã chạy thật & verify live)

| Thành phần | Trạng thái | Chi tiết thực tế |
|---|---|---|
| **Crawler kỹ thuật** | Done | Quét tới 8 trang thực tế (`sitemap.xml`, internal links), `robots.txt`, `BlocksAIBots`, `llms.txt`, `JSON-LD`, `H1`, `canonical`, `meta description`, `word_count`, `Excerpt`, `SocialURLs`. |
| **SystemOne Gate 1 (Laya)** | Done | Phân loại loại trang (`homepage`, `product`, `category`, ...) gửi kèm snippet nội dung. |
| **RAG (`growth_kb_chunks`)** | Done (Write-side) | Embed snapshot đa trang + `SocialURLs` ở 512 chiều. Chưa dùng read-side để đối chiếu dữ liệu search/thị trường. |
| **AI Discovery + Phân loại đối thủ** | Done | `DiscoverAndBenchmarkLocalized` + tầng phân loại **`ClassifyCompetitors`** (không hardcode blocklist): tách `direct_competitor`, `marketplace_platform`, `general_retailer`, `manufacturer_brand`, loại `unrelated`. Chỉ `direct_competitor` vào `CompetitorWatchlist`. |
| **Báo cáo dễ hiểu + Ngân sách OR-Tools** | Done | `executive_summary`, `rationale_vi`, `implementation_steps`, `deliverable`, `content_angle`, `goal`, `estimated_cost`, `estimated_hours`, `expected_lift`, 3 gói ngân sách (`lean`, `recommended`, `growth`), từ điển thuật ngữ ngay trong báo cáo. |
| **Đa ngôn ngữ & Thị trường** | Done (P1) | Tách `report_locale` (`vi` / `en`, sẵn mở rộng `ja`, `ko`, `zh`, `es`) và `target_market` (`VN`, `GLOBAL`, `US`, `SG`, `JP`, `KR`). Kênh seeding tự đổi theo thị trường. |
| **Live AI Search Probe (`camoufox-probe`)** | Done (Google Search/AIO, 5 prompt) | Service headless-only (`127.0.0.1:8935`, `/v1/serp/aio`), đọc `<cite>` trực tiếp trong `#rso` (xử lý được redirect `/goto?url=...`). Chạy async nền **5 câu hỏi/audit** + retry 2 lần + queue lock `30s`, trả `citation_urls` và `winning_competitors` thật. Docker ổ mount đã mở rộng **`36G`** (`7.9G` trống). |
| **Report Completeness & Readiness Warnings** | Done (Heuristic) | Header hiện 2 trạng thái (`Website & ActionPlan: Hoàn tất` • `AI Search Probe: Đang quét / Đã đo N câu`). Có card `readiness_checks` cảnh báo thiếu Facebook, Zalo (VN), Video social, Seeding accounts, Storefront/CMS access, Omni-Core Workspace. |
| **SystemOne Gate 2 (Laya)** | Done (Crawl-side) | Chặn mâu thuẫn với HTML đã crawl và chặn placeholder (`UNSET`/`TBD`). Chưa kiểm định đối chiếu với kết quả tìm kiếm internet thật. |

---

## 2. Bằng chứng thực tế đối chiếu (Why we found gaps)

1. **Google Search Console (`Tính năng AI tạo sinh`, `pinnamphuong.com`):**
   - `128` lượt hiển thị, `3` lượt nhấp, CTR **`2.3%`** (riêng trang chủ `https://pinnamphuong.com/`: `38` lượt hiển thị, `2` click).
2. **Google Analytics 4 (`pinnamphuong.com`, 28 ngày):**
   - Có phiên truy cập thật từ **`chatgpt.com / ai-assistant`** (`1` phiên), `google / organic` (`70`), `zalo / zalo` (`9`), `m.facebook.com` + `facebook.com` (`5`), `bing / organic` (`2`).
3. **Kết quả `camoufox-probe` 5 prompt gần nhất (`01a2d122-6916-7551-9131-41e242698547`):**
   - Lấy được 3–6 domain dẫn chứng thật mỗi câu (`shopee.vn`, `pin.net.vn`, `pinbaohung.com`, `pinnuoinguon.vn`, `pinmaxell.com.vn`, `pinthanhnam.com`, `chiaki.vn`...).
   - `pinnamphuong.com` (domain chính) trả `0/5` trên 5 câu generic tại thời điểm quét, **không** vì nó không xuất hiện trên AI mà vì:
     - 128 impressions trong GSC đến từ **truy vấn long-tail / ngách** khác.
     - `camoufox-probe` mới quét **1 engine (`google_aio` / Google Search)**, chưa quét Gemini web / ChatGPT web / Perplexity web.
     - Lưu ý phạm vi: **không** tính domain test/staging (`*.stonekitlabs.com`) vào chỉ số của domain chính `pinnamphuong.com`.
4. **Chuẩn thị trường tham chiếu:**
   - **SpyderBot (`spyderbot.net`):** Brand Insights (*AI Visibility Score*, *Net Sentiment Score*, *Share of Voice / Category Ranking*), Prompt Intelligence (*cross-model discrepancies*, *change attribution*), AI Traffic & Discovery (*Citations & References*, *Crawler Activity*, *LLM Referral Traffic*).
   - **Semrush:** chế độ public chỉ dùng dữ liệu quét công khai; muốn số chính chủ GSC/GA4 dùng Google OAuth read-only (1 OAuth app của nền tảng, brand chỉ bấm Allow).

---

## 3. Ma trận khoảng trống chi tiết (`omni-growth` vs SpyderBot / Semrush)

| # | Hạng mục / Chỉ số | Hiện tại | Còn thiếu gì | Mức độ ưu tiên |
|---|---|---|---|---|
| 1 | **AI Visibility Score** | Đếm `mentioned / 5` trên 1 engine (`google_aio`) | Chỉ tính 1 **primary domain** chính xác (tách hoàn toàn subdomain test); cần thêm trọng số vị trí xuất hiện (mention rank #1 vs #5) và quét đa engine. | P0 |
| 2 | **Net Sentiment Score (Tích cực / Trung lập / Tiêu cực)** | Chưa có | Tận dụng **Laya `AnalyzeResponse`** (`polarity`, `mention_rank_ordinal`, `weighted_visibility_score` đã có trong `internal/geoprobe/infrastructure/adapters/laya_geo_client.go`) chấm trực tiếp trên text câu trả lời thật. | P0 |
| 3 | **Share of Voice & Category Ranking thật** | `sov_pct` đang để `0` khi chưa đo; chưa cộng lại từ kết quả probe | Tính **100% từ dữ liệu probe thật** cho cả primary domain lẫn từng `direct_competitor` (số lần xuất hiện / tổng citations / thứ hạng trung bình). | P0 |
| 4 | **Citations & References Leaderboard** | Có `citation_urls` lẻ trên từng prompt | Tổng hợp thành bảng **Top nguồn / domain được AI trích dẫn nhiều nhất** (phân loại: website đối thủ, sàn TMĐT, blog/báo chí, diễn đàn như Reddit/Quora). | P0 |
| 5 | **Brand Narrative / Positioning** | Chưa có | Tóm tắt *"AI đang mô tả thương hiệu của bạn như thế nào?"* từ text thật của AI Search (điểm mạnh được nhắc, điểm yếu/nhầm lẫn). | P1 |
| 6 | **Cross-Model Breakdown (Đa engine AI)** | Chỉ có Google Search/AIO (`camoufox-probe`) | Mở rộng adapter công khai cho **Perplexity**, **Bing/Copilot**, **Gemini web**, **ChatGPT web**; bảng so sánh riêng từng engine (`cross-model discrepancy`). | P1 |
| 7 | **Prompt Trend & Change Attribution** | Chỉ lưu snapshot mới nhất | Lưu lịch sử từng lần probe (`audit_probe_snapshots`) theo ngày/tuần để vẽ biểu đồ tăng/giảm và chỉ ra thay đổi nào giúp tăng điểm. | P1 |
| 8 | **Crawler Activity & Server Log Insights** | Chỉ kiểm tra tĩnh `robots.txt` / `sitemap.xml` / `llms.txt` | Đếm lượt bot AI thật (`GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `Google-Extended`) ghé site qua Cloudflare/Nginx logs hoặc pixel nhẹ. | P2 |
| 9 | **First-Party GSC AI & GA4 AI Referrals (Dynamic)** | Chưa có | Kết nối **tùy chọn** bằng **1 Google OAuth App của nền tảng (`geolytis.com`)** với scope read-only (`webmasters.readonly`, `analytics.readonly`), tự sync định kỳ `AI Impressions`, `AI Clicks`, `CTR`, `chatgpt.com`/`perplexity.ai`/`gemini.google.com` sessions. | P2 |
| 10 | **Social GEO Report sâu (Noted Bước 3)** | Chỉ đếm số link `SocialURLs` trên web | Quét thật hồ sơ công khai **Facebook Fanpage / TikTok / YouTube**: kiểm tra độ nhất quán NAP (Tên, SĐT, Địa chỉ), tần suất đăng gần nhất, tương tác & bình luận hỏi mua. | P2 |
| 11 | **Readiness Check kết nối thật Omni-Core** | Đang đoán theo link `SocialURLs` trên web | Khi báo cáo có `tenant_id`, gọi API `omni-core` để kiểm tra **thật** tenant đã kết nối FB Page, Zalo OA, TikTok, tài khoản seeding, Storefront hay chưa. | P1 |
| 12 | **Global Multi-Market (`target_markets[]`)** | Mới có 1 `target_market` / audit | Cho phép 1 thương hiệu quét nhiều quốc gia (`hreflang`, subfolder `/en`, `/vi`, `/jp`), mỗi nước 1 tab báo cáo riêng (keywords, đối thủ, kênh seeding, chi phí theo mặt bằng địa phương). | P2 |
| 13 | **AI Search / Web Grounding trong RAG & Laya Gate 2** | RAG mới ghi snapshot web; Gate 2 mới check HTML crawl | Đưa kết quả probe thật + nguồn citation vào RAG (`source_type = ai_probe_citation`) và cho Laya Gate 2 kiểm tra độ chính xác giữa AI trả lời vs dữ liệu thật trên site (**chống hallucination về brand**). | P1 |
| 14 | **Live Budget Re-Optimization trên UI** | 3 gói ngân sách cố định (`$100 / $200 / all`) | Cho người dùng kéo/nhập trần **ngân sách & giờ/tuần** rồi gọi lại **OR-Tools** ngay trên báo cáo; hỗ trợ quy đổi tiền tệ thật (`USD` / `VND`). | P2 |

---

## 4. Các chủ đề cần Brainstorm trước khi code tiếp

### A. Định nghĩa chuẩn `AI Visibility Score` (để minh bạch với Brand)
- **Câu hỏi cần chốt:** Công thức tổng hợp điểm nên gồm những trọng số nào?
  - Gợi ý: `Citation Presence (40%)` + `Mention Rank #1–#5 (25%)` + `Net Sentiment Polarity (20%)` + `Multi-Engine Coverage (15%)`.
- **Nguyên tắc cứng:** Chỉ tính **1 tên miền chính (`primary_domain`)**. Tuyệt đối không cộng domain test/staging; nếu có domain khác của cùng công ty thì phải do chủ brand tự khai báo rõ trong Project Settings (không tự đoán).

### B. Chiến lược Multi-Engine Probe (Chi phí vs Độ ổn định vs Tốc độ)
- Google Search/AIO qua `camoufox-probe` đang chạy ổn (`~15–17s/prompt`, 5 prompt = `~1m23s`).
- **Cần chốt:**
  1. Engine nào ưu tiên làm tiếp ngay sau Google Search/AIO? (**Đề xuất:** `Perplexity` công khai → `Bing/Copilot` → `Gemini`/`ChatGPT` web nếu không bị cổng đăng nhập/chống bot).
  2. Chạy **theo lịch nền** (daily/weekly cho tenant trả phí) khác với **1-shot audit** (5 prompt nhanh cho khách mới)?
  3. Giới hạn pool trình duyệt (1 browser lock vs 2 worker trên node rộng RAM/disk — không dồn vào local `4G`–`8G` trống).

### C. Phân tách 2 tầng dữ liệu (Public vs First-Party)
- **Tầng 1 (Không đăng nhập — chuẩn Semrush/SpyderBot free audit):** Crawl kỹ thuật + Phân loại đối thủ + `camoufox-probe` đa engine + Laya Sentiment/Rank + Citation Leaderboard.
- **Tầng 2 (Optional Google Connect — cho khách dùng dài hạn):** **1 OAuth App duy nhất của `geolytis.com`** (scope read-only) kéo số động GSC (`AI tạo sinh`) & GA4 (`chatgpt.com`, `gemini.google.com`, `perplexity.ai`).
- **Cần chốt:** Có muốn bắt đầu đăng ký OAuth Client trên Google Cloud Console & xác minh màn hình consent (`geolytis.com`) ngay chưa, vì Google cần thời gian duyệt `sensitive scopes` (`webmasters.readonly`, `analytics.readonly`).

### D. Độ sâu `Social GEO Report` (Noted Bước 3)
- **Cần chốt:** Chỉ kiểm tra tín hiệu công khai trên **Fanpage / TikTok / YouTube** (NAP, link về web, bài gần nhất) hay tích hợp sâu sang **`omni-core` Social Listener** (thu thập bình luận hỏi mua, so sánh hoạt động đăng bài với đối thủ trực tiếp)?
- Chốt rõ ranh giới: `omni-growth` phân tích & lập kế hoạch; `omni-core` giữ token kênh, chạy đăng bài & seeding.

### E. B2B / Global & Kiến trúc triển khai
- **Cần chốt:**
  - Bộ ngôn ngữ kế tiếp sau `VI` + `EN` là gì (`JA`, `KO`, `ZH`, `ES`)?
  - Giai đoạn tới vẫn ưu tiên **Cloud SaaS** (multi-tenant, cách ly `tenant_id` + `project_id`), chỉ đóng gói **VPC / BYOC** (Docker/K8s) khi có khách Enterprise ký hợp đồng yêu cầu.

---

## 5. Lộ trình đề xuất (sau khi chốt Brainstorm)

1. **Slice 1 (Nhanh, 0 cần OAuth, nâng tầm báo cáo sát SpyderBot ngay):**
   - Nối **Laya `AnalyzeResponse`** vào kết quả `camoufox-probe` → có thật **`Net Sentiment Score`**, **`Mention Rank`**, **`Weighted Visibility`**.
   - Tính **SOV & Category Ranking thật** từ kết quả probe cho primary domain (strict match) và `direct_competitor`.
   - Thêm bảng **Top Cited Domains / Sources Leaderboard** & **Brand Positioning Summary**.
2. **Slice 2 (Đa engine & Lịch sử):**
   - Lưu `audit_probe_snapshots` theo thời gian.
   - Bổ sung probe engine công khai thứ 2–3 trên `camoufox-probe` (cross-model breakdown).
   - Nối `readiness_checks` sang API thật của `omni-core` khi có `tenant_id`.
3. **Slice 3 (Dynamic First-Party & Social GEO sâu):**
   - Optional Google OAuth 2.0 (`geolytis.com`) tự sync GSC AI & GA4 AI Referrals + lấy top GSC queries bơm ngược vào `camoufox-probe`.
   - Social GEO Report sâu (NAP + cadence + engagement công khai trên Fanpage/TikTok/YouTube).
