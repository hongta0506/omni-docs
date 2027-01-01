# Omni Growth & GEO OS — Trạng thái Hoàn thiện, Đối chiếu Cột/Giải thích & Khoảng trống Visualize (v2)

> **Cập nhật:** 2027-01-01 · **Repo code:** `omni-growth` (`main @ 16679d2`, GitLab Project ID `90944614`)
> **Phạm vi tên miền:** Chỉ đo và tính **1 tên miền chính duy nhất** (`primary domain`, ví dụ `pinnamphuong.com`). Các tên miền phụ staging/test (`EXCLUDED_PROBE_DOMAINS`, mặc định `*.stonekitlabs.com`) **không** được tính vào `brand_mentioned`, `AI Visibility SOV`, `weighted_visibility_avg`, `sentiment`, `rank`, hoặc `top_cited_sources`.

---

## 1. Tổng hợp Trạng thái Thực tế (Đã xong / Dựng khung / Còn thiếu)

| Thành phần | Trạng thái | Chi tiết thực tế (`main @ 16679d2`) |
|---|---|---|
| **Crawler kỹ thuật (8 trang)** | ✅ Done | Quét `sitemap.xml`, internal links, `robots.txt`, `BlocksAIBots`, `llms.txt`, `JSON-LD`, `H1`, `canonical`, `meta description`, `word_count`, `Excerpt`, `SocialURLs`. |
| **SystemOne Gate 1 (Laya)** | ✅ Done | Phân loại loại trang kèm snippet nội dung. |
| **RAG (`growth_kb_chunks`)** | 🟡 Partial | Write-side snapshot đa trang 512 chiều đã chạy; chưa đưa dữ liệu citation/probe vào RAG read-side để kiểm chứng chéo (chống hallucination). |
| **AI Discovery + Phân loại đối thủ** | ✅ Done | `ClassifyCompetitors` tách `direct_competitor`, `marketplace_platform`, `general_retailer`, `manufacturer_brand` (không hardcode blocklist). Có thêm `inferCitationSourceType` dự phòng cho sàn/chuỗi lớn. |
| **Slice 1: Laya Sentiment, Visibility, SOV, Leaderboard** | ✅ Done | Nối `Laya AnalyzeResponse` (`weighted_visibility_avg`, `net_sentiment_score`, `mention_rank`, `rank_label`); standard competition ranking công bằng; `TopCitedSources`; `positioning_summary`. |
| **Slice 2: Đa engine + Lịch sử** | ✅ Done | `google_aio` (5 câu) + `bing_web` (3 câu — chỉ mục ChatGPT/Copilot) qua `camoufox-probe`; lưu `audit_probe_snapshots` (`migration 000009`) + API `GET /api/v1/growth/audits/{id}/snapshots`. |
| **Hướng A: Thu gọn sàn TMĐT & Ngữ cảnh trích dẫn** | ✅ Done | `sample_title`, `sample_snippet`, `matched_prompts` trên từng nguồn; bảng chính chỉ hiện tên miền chính / đối thủ trực tiếp / báo-web; sàn TMĐT & chuỗi bán lẻ thu gọn trong `<details>`. |
| **Slice 3A: Google OAuth 2.0 (GSC AI & GA4 AI Referrals)** | 🟡 Partial | Code, DB (`migration 000010`), mã hóa AES-256-GCM, routes `/api/v1/growth/integrations/google/*`, UI card & bơm tối đa 2 truy vấn thật vào `camoufox-probe` đã xong. **Chờ nạp 4 env OAuth App của `geolytis.com`.** |
| **Slice 3B: Social GEO Report (Công khai)** | ✅ Done (mức cơ bản) | Quét nhẹ (`timeout 6s`) các `SocialURLs`: trạng thái truy cập, `og:title`, link trỏ về domain chính, tín hiệu SĐT/NAP. Chưa có tần suất đăng/tương tác/bình luận hỏi mua (do nền tảng hay chặn bot). |
| **Readiness Check kết nối thật `omni-core`** | 🟡 Partial | Adapter phía `omni-growth` đã sẵn (`GET /api/v1/growth/readiness?market=...`), nhưng `omni-core-clean` chưa expose endpoint này nên vẫn fallback heuristic. |
| **ActionPlan + OR-Tools + Đa ngôn ngữ (`vi`/`en`)** | ✅ Done | 3 gói ngân sách (`lean`, `recommended`, `growth`), chi phí/giờ/lift ước tính, từ điển thuật ngữ trong báo cáo. |

---

## 2. Đối chiếu Chi tiết Từng Bảng / Cột & Độ Rõ Ràng (vs SpyderBot & Semrush)

| Khu vực báo cáo hiện tại | Cột đang có | Cột / Giải thích còn thiếu | Đã rõ như SpyderBot / Semrush? |
|---|---|---|---|
| **1. Tổng quan KPI (Scorecards)** | `Technical GEO`, `AI Visibility SOV`, `Weighted Visibility`, `Net Sentiment`, `Category Rank` | Chưa có **`Δ` tăng/giảm so với kỳ trước** (`+4.2% vs last scan`), **`Confidence / Sample Size`** (*"đo trên 5/5 câu"*), và **tooltip/giải thích công thức** tính điểm trực tiếp cạnh từng số. | 🟡 Trung bình (đủ số, thiếu ngữ cảnh so sánh & tooltip) |
| **2. Cross-Model Breakdown** | `Engine`, `Prompts scanned`, `Mentions`, `SOV %`, `Top cited domains` | Thiếu cột **`Weighted Vis`**, **`Net Sentiment` theo từng engine**, **`Gap / Discrepancy`** (*"xuất hiện trên Bing nhưng vắng trên Google"*), và **`Last Checked`**; chưa có **Perplexity / ChatGPT web / Gemini web**. | 🟡 Trung bình (bảng chữ, chưa thấy nhanh engine nào yếu) |
| **3. Lịch sử đo lường (Trend)** | `Timestamp`, `Engine`, `Prompts`, `SOV %`, `Weighted Vis`, `Category Rank` | Thiếu cột **`Delta (Δ)`**, **`Change Attribution / Nguyên nhân`** (*"do thêm FAQ Schema / sửa trang chủ"*), và **chưa có biểu đồ đường (line chart)**. | ❌ Chưa (mới là bảng raw, khó đọc xu hướng) |
| **4. Top Cited Sources Leaderboard (Hướng A)** | `Rank`, `Source`, `Type`, `Context & Prompt`, `Citations`, `Prompt Share %`, `Avg Rank` | Thiếu cột **`Authority / Trust Tier`** (*báo lớn vs blog nhỏ vs diễn đàn*), **`Brand Mentioned?`** (*nguồn này có nhắc tới bạn không?*), **`Delta`**, và **Action Hint** (*"cần xin guest post / đăng review ở nguồn này"*). | 🟢 Khá rõ (đã có title + prompt kích hoạt + thu gọn sàn) |
| **5. Top đối thủ trực tiếp** | `Competitor`, `Website`, `SOV % (+ #rank • citations)`, `Note` | Thiếu cột **`Avg Rank`**, **`Sentiment của đối thủ`**, **`Delta vs kỳ trước`**, **`Prompt Overlap`** (*"đối thủ thắng bạn ở X câu cụ thể"*), và **`So sánh nhanh với bạn`** (`+/- pts`). | 🟡 Trung bình (chưa thấy rõ thua ở câu hỏi nào) |
| **6. Danh sách Prompt khách hỏi AI** | `Prompt`, `Mentioned/Gap`, `Rank badge`, `Sentiment badge`, `Winning competitors` | Thiếu cột **`Intent`** (`so sánh` / `mua ngay` / `thông tin`), **`Engine Breakdown per Prompt`** (`Google ❌ / Bing ✅`), **`Answer Excerpt`** (trích ngắn đoạn AI trả lời để khách tự kiểm chứng), và **`Difficulty / Priority`**. | 🟡 Trung bình (mới hiện badge, chưa cho xem trích đoạn thật) |
| **7. Social GEO Profile** | `Platform`, `Status`, `Link web / NAP`, `Note` | Thiếu **`Last Post Date` / tần suất đăng**, **`Followers / Engagement` công khai**, và **`So sánh với đối thủ`** (cần Social Listener của `omni-core`). | 🟡 Cơ bản (đủ cảnh báo thiếu link/NAP) |
| **8. Google First-Party (GSC/GA4)** | `Impressions`, `Clicks`, `CTR`, `GA4 AI Sessions` (`ChatGPT`/`Perplexity`/`Gemini`), `Top queries` | Thiếu **biểu đồ theo ngày**, **`Top Landing Pages`** được AI dẫn khách về, **`Conversion / Revenue`** (khi nối GA4 key events), và **`Δ 28 ngày`**. | 🟡 Đủ khung (chờ bật OAuth App) |
| **9. AI Bot Crawler Activity** | *(Chưa có card riêng)* | Thiếu hoàn toàn bảng lượt bot thật (`GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `Google-Extended`): `Bot`, `Lượt ghé 7d/28d`, `Status 200/403`, `Top URLs crawled`. | ❌ Chưa có |
| **10. ActionPlan & OR-Tools** | `Task`, `Priority`, `Cost`, `Hours`, `Expected Lift`, `Steps`, `Deliverable` | Thiếu **nhãn giải thích "Vì sao ưu tiên làm việc này trước?" gắn trực tiếp với bằng chứng prompt thua**, và **chưa có thanh trượt re-optimize trực tiếp** trên UI. | 🟢 Rõ về nội dung, thiếu trực quan |

---

## 3. Khoảng trống Visualization (Điểm khác biệt rõ nhất so với SpyderBot & Semrush)

Hiện tại `AuditReportView.tsx` đang trình bày **100% bằng thẻ số + bảng HTML** (chưa có bất kỳ biểu đồ nào). Người dùng cuối/chủ brand đọc sẽ thấy "nặng chữ" và khó nắm bức tranh tổng thể trong 5 giây.

Các biểu đồ cần bổ sung ngay (gọn, dùng `recharts` — tương thích React 18/19 & Next.js):

1. **Historical Trend Line Chart** *(SpyderBot core)*: Đường biểu diễn `SOV %` & `Weighted Visibility` theo thời gian, tách màu theo engine (`All`, `Google AIO`, `Bing`).
2. **SOV Comparison Horizontal Bar / Donut Chart** *(SpyderBot & Semrush core)*: So sánh trực quan `% độ phủ AI` giữa **Tên miền chính** vs **Top đối thủ trực tiếp** (đứng cạnh bảng đối thủ).
3. **Sentiment Breakdown Stacked Bar** *(SpyderBot Brand Insights)*: Thanh ngang Tích cực (xanh) / Trung lập (xám) / Cần chú ý (đỏ) kèm số `Net Sentiment` nổi bật.
4. **Cross-Model Matrix / Heatmap** *(SpyderBot Prompt Intelligence)*: Lưới màu `Prompt × Engine` (`Google AIO`, `Bing`, sau này `Perplexity`) — nhìn 1 giây biết ngay câu nào xanh/đỏ ở từng AI.
5. **Citation Distribution Bar Chart**: Phân bố top 8 nguồn dẫn chứng theo loại (`primary_brand`, `direct_competitor`, `reference_source`, `marketplace_platform` thu gọn).
6. **Budget vs Expected Lift Visual Comparison**: Biểu đồ cột nhóm so sánh 3 gói `lean` / `recommended` / `growth` (Chi phí vs Điểm lift kỳ vọng vs Giờ/tuần).
7. **Export / Share Client-Ready View**: Nút **Print / Export PDF** sạch (CSS `@media print`) và toggle **"Chế độ Khách hàng"** (ẩn chi tiết kỹ thuật nội bộ như solver status, ms, ID run).

---

## 4. Hạng mục Chức năng Còn Thiếu (Ưu tiên hóa)

| # | Hạng mục | So với | Mức độ ưu tiên | Ghi chú |
|---|---|---|---|---|
| 1 | **Bật Google OAuth App (`geolytis.com`)** | Semrush / SpyderBot | **P0 (Ops)** | Nạp 4 env `GOOGLE_OAUTH_*` + `PUBLIC_WEB_URL` là chạy thật ngay (code đã xong). |
| 2 | **Visualization Pack (6 biểu đồ `recharts` + Chế độ Khách hàng + Print PDF)** | SpyderBot & Semrush | **P0 (UX)** | Giải quyết đúng điểm khách thấy "chưa trực quan như SpyderBot/Semrush". |
| 3 | **Bổ sung cột còn thiếu + tooltip công thức + Prompt Answer Excerpt** | SpyderBot | **P1** | Giúp chủ brand tự kiểm chứng từng câu AI trả lời & biết vì sao điểm cao/thấp. |
| 4 | **Engine thứ 3 (`perplexity` công khai)** trên `camoufox-probe` | SpyderBot | **P1** | Nâng từ 2 engine (`google_aio`, `bing_web`) lên 3 engine độc lập. |
| 5 | **AI Bot Crawler Activity** (đọc log Cloudflare/Worker hoặc middleware) | SpyderBot | **P1** | Đếm thật `GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `Google-Extended`. |
| 6 | **Hallucination Check (RAG read-side + Laya Gate 2 vs probe thật)** | SpyderBot | **P1** | Phát hiện AI nói sai giá/địa chỉ/dịch vụ so với web chính chủ. |
| 7 | **Expose `GET /api/v1/growth/readiness?market=...` trên `omni-core-clean`** | Nội bộ Omni | **P1** | Chuyển cảnh báo thiếu kênh FB/Zalo/Seeding từ heuristic sang trạng thái thật. |
| 8 | **Change Attribution tự động giữa 2 snapshot** | SpyderBot | **P2** | Giải thích bằng ngôn ngữ dễ hiểu *"vì sao tuần này tăng/giảm"*. |
| 9 | **Live Budget Slider gọi lại OR-Tools trên UI** | Nâng cao | **P2** | Kéo ngân sách/giờ → cập nhật danh sách task & lift tức thời. |
| 10 | **Global Multi-Market (`target_markets[]`)** | Semrush | **P2** | Nhiều quốc gia (`hreflang`) trong 1 brand, mỗi thị trường 1 tab báo cáo. |
| 11 | **Backlink / Authority Score / Clickstream Keyword Volume** | Semrush | **P3 (Deferred)** | Cần mua API dữ liệu ngoài chi phí cao — tạm bù bằng GSC OAuth chính chủ. |

---

## 5. Lộ trình Slice tiếp theo (đề xuất)

- **Slice 4 — Visualization & Client-Ready Polish (làm được ngay, 0 tốn API ngoài):**
  - Cài `recharts`, vẽ **SOV Bar Chart**, **Sentiment Stacked Bar**, **Trend Line Chart**, **Cross-Model Matrix (`Prompt × Engine`)**, **Budget vs Lift Chart**.
  - Bổ sung tooltip giải thích công thức cạnh mỗi KPI, cột `Δ` so với snapshot trước, `Answer Excerpt` ngắn trên từng prompt, `Action Hint` trên Citation Leaderboard.
  - Thêm nút **Chế độ Khách hàng** (ẩn log/mã kỹ thuật) + **Export PDF** (`@media print`).
- **Slice 5 — Engine thứ 3 + Anti-Hallucination + Crawler Logs:**
  - Thêm adapter `perplexity` công khai (hoặc `duckduckgo` nếu Perplexity siết bot).
  - Nối dữ liệu probe thật vào RAG & Laya Gate 2 để cảnh báo AI nói sai về brand.
  - Module đọc lượt bot AI (`GPTBot`/`PerplexityBot`/`OAI-SearchBot`) qua Cloudflare Analytics.
- **Song song (Ops / `omni-core`):**
  - Tạo Google OAuth Client cho `geolytis.com` và nạp env vào `omni-growth-api`.
  - Expose `GET /api/v1/growth/readiness?market=...` bên `omni-core-clean`.
