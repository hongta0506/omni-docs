# Gia Minh Cosmetics Storefront — Approved Design & Implementation Spec (Option 1)

- **Status:** Approved by user (2026-12-30) — **Option 1: Minimal Luxury Rose-Gold & Ivory Editorial**
- **Domain:** `https://giaminhcosmetics.com/`
- **Repository:** `hong.taxuan/giaminhcosmetics-fe` (private, `main@ee12c05`, local `/mnt/data/Company/Admatrix/giaminhcosmetics-fe`)
- **Tracking Issue:** `omni-storefront #323` (`https://gitlab.com/hong.taxuan/omni-storefront/-/work_items/323`)
- **Architecture SSOT:** [`MULTI-PROJECT-MULTI-STOREFRONT-WIRING-SPEC.md`](./MULTI-PROJECT-MULTI-STOREFRONT-WIRING-SPEC.md)
- **Boundary Rule:** **Separate `tenant_id`** from Pin Nam Phương (`pinnamphuong.com` / `omni-storefront` stays 100% untouched). **Do NOT migrate production data yet** — build the UI shell & API wiring first; migrate real data, 301 redirects, and DNS at production launch.

---

## 1. Approved Visual Reference

![Gia Minh Cosmetics — Option 1 Minimal Luxury Rose-Gold & Ivory Editorial](./assets/giaminhcosmetics-option1-luxury-ivory.jpg)

---

## 2. Design Tokens (CSS Variables / Tailwind Theme)

Define tokens inside `src/app/globals.css` (isolated to `giaminhcosmetics-fe`):

| Token | Value | Usage |
|---|---|---|
| `--gm-charcoal` | `#2B2623` | Announcement bar, primary CTA button, main headings |
| `--gm-ivory` | `#FAF7F2` | Page background / hero soft canvas |
| `--gm-alabaster` | `#F3EDE4` | Product card background, subtle section tint |
| `--gm-blush` | `#EEDFD7` | Soft editorial accent backdrop |
| `--gm-rose-gold` | `#B88A72` | Discount badges, hover accents, active border, chat bubble accent |
| `--gm-rose-gold-deep` | `#9A6E58` | Hover state for accents / links |
| `--gm-text-primary` | `#2B2623` | Body headings, product names, prices |
| `--gm-text-muted` | `#6E655F` | Subtitles, meta copy, crossed-out original price |
| `--gm-border` | `#E5DDD3` | Subtle dividers, card hairlines, inputs |
| `--gm-white` | `#FFFFFF` | Sticky header, dropdown surfaces, buttons |

**Typography:**
- **Headings / Wordmark:** Refined editorial serif (e.g. `Playfair Display` or `Cormorant Garamond` via `next/font/google`, `subsets: ["vietnamese", "latin"]`, `display: "swap"`).
- **Body / UI / Prices:** Clean sans-serif (e.g. `Inter` or `Be Vietnam Pro` via `next/font/google`, `subsets: ["vietnamese", "latin"]`).
- **Rule:** Load fonts strictly via `next/font/google` for zero CLS and fast LCP.

**Shape & Elevation:**
- Border radius: `rounded-full` for category thumbnails & pills; `rounded-lg` (`10–12px`) for product cards & buttons.
- Shadows: Very restrained / flat editorial feel (`border border-[var(--gm-border)]` preferred over heavy drop shadows).

---

## 3. Section-by-Section Homepage & Layout Spec

1. **Top Announcement Bar** (`#2B2623`, white text, compact `32–36px`):
   - Copy driven from config/CMS (default fallback: `"Miễn phí vận chuyển đơn từ 499.000đ · Cam kết chính hãng 100%"`).
2. **Sticky Header** (`#FFFFFF` + bottom hairline `--gm-border`):
   - Left: Refined serif wordmark `"GIA MINH COSMETICS"` (logo image/SVG optional from `theme_config`).
   - Center: Clean single-line Vietnamese nav (`Chăm sóc da`, `Trang điểm`, `Chống nắng`, `Chăm sóc tóc`, `Thương hiệu`, `Cẩm nang làm đẹp`).
   - Right: Search toggle/drawer, Account icon, Cart icon with live count badge.
   - Mobile: Responsive menu drawer + sticky cart/search icons (no horizontal overflow).
3. **Editorial Hero Banner** (`--gm-ivory` / `--gm-blush` gradient, full width):
   - Exactly **one `<h1>`** on the homepage (e.g., `"Vẻ Đẹp Thuần Khiết, Chính Hãng Mỗi Ngày"`).
   - Supporting subtext + primary CTA button (`#2B2623`, `"Khám phá ngay"`) + secondary link (`"Tư vấn da miễn phí"` opening webchat).
   - Hero image MUST have explicit `width`/`height` or `aspect-*` and `priority` (LCP element).
4. **Category Strip (6 Circular Thumbnails)**:
   - 6 rounded-full category thumbnails (`Sữa rửa mặt`, `Serum & Tinh chất`, `Kem dưỡng`, `Chống nắng`, `Trang điểm`, `Mặt nạ`), loaded dynamically from `omni-core` categories API.
5. **Best Sellers Grid (`"Sản phẩm bán chạy"`)**:
   - 4-column desktop / 2-column mobile grid on `--gm-alabaster` cards.
   - Each card: studio product image (`aspect-square`, `object-contain`), subtle discount badge (`-20%`, `--gm-rose-gold`), star rating (when real reviews exist), brand/name, live VND price + crossed-out compare price, compact `"Thêm vào giỏ"` button.
   - **Never fabricate fake stock counts, reviews, or hardcoded products.** When DB has 0 products before prod migration, render a clean empty/loading state.
6. **Footer & Trust Band**:
   - Store policies (shipping, return/authentic guarantee, contact, social links) from `seo_config` / `storefront_content_pages`.
7. **Floating Webchat Bubble (Bottom-Right)**:
   - Styled in `#2B2623` / `--gm-rose-gold` matching the storefront palette; connects strictly to Gia Minh Cosmetics' `siteKey` resolved from `omni-core`.

---

## 4. Cleanup Checklist (Mandatory Before First Release)

Remove all inherited Pin Nam Phương artifacts from `giaminhcosmetics-fe`:
- [ ] Replace Pin Nam Phương logos, favicons, brand names, hotlines, emails, addresses, and `public/` brand images.
- [ ] Replace hardcoded domains (`pinnamphuong.com`, `pinnamphuong.com.vn`, `npbattery.vn`) and hardcoded WordPress PDF URL (`src/app/[locale]/(shop)/e-catalog/page.tsx:55`).
- [ ] Remove the 8 static `.json` corpus fallback readers in `src/lib/content/` (`products.ts`, `posts.ts`, `static-pages.ts`, `product-category-terms.ts`, `media.ts`, `corpus.ts`, `media-manifest.ts`, `body-images.ts`) and remove `content/` static Pin Nam Phương corpus.
- [ ] Update `AGENTS.md`, `CLAUDE.md`, `.gitlab-ci.yml`, `Dockerfile`, and `.env.example` for `giaminhcosmetics-fe` (`https://giaminhcosmetics.com`).

---

## 5. Multi-Tenant `omni-core`, SEO & GEO Requirements

- **Domain Resolution:** `src/lib/tenant-resolver.ts` calls `GET /api/v1/internal/storefront/resolve-host` → `{ tenantId, projectId, templateKey, siteKey, primaryOrigin }`.
- **Cache Partitioning:** All Next.js fetch cache tags & ISR keys MUST include `tenantId` / `projectId` / normalized `origin`.
- **SEO & GEO (Per-Host Dynamic):**
  - `generateMetadata` with `alternates.canonical` strictly from `https://giaminhcosmetics.com` (`resolution.primaryOrigin`).
  - JSON-LD: `Organization`, `WebSite`, `Product` (live VND price + `InStock`/`OutOfStock`), `BreadcrumbList`, `Article`, optional `FAQPage`.
  - Dynamic `/robots.txt`, `/sitemap.xml`, `/llms.txt`, and `/llms-full.txt` scoped strictly to Gia Minh Cosmetics' `tenantId` (+ `projectId`).
- **No Production Data Migration Yet:** Do NOT touch prod DB `.105` or migrate Pin Nam Phương data. Leave real catalog/content migration + 301 redirect map + DNS cutover for launch phase.

---

## 6. Verification Gates

- [ ] `pnpm typecheck` / `tsc --noEmit` PASS
- [ ] `pnpm lint` PASS
- [ ] `pnpm build` PASS
- [ ] Zero references to `pinnamphuong` / `Maxell` / `PNP-` remaining in `src/`, `public/`, or configs
- [ ] Desktop (1440px) & mobile (390px) screenshots verified against Option 1 mockup
- [ ] Push clean commits to `hong.taxuan/giaminhcosmetics-fe` (`main`)
