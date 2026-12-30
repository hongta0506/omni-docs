# Nhà Chấm Đã — Lightweight Landing Page Spec (Option A)

- **Status:** Draft built locally & pending user review (2026-12-30)
- **Domain:** `https://nhachamda.com` (Cloudflare DNS ready; local test via `nhachamda.stonekitlabs.com` or tunnel)
- **Local Repo:** `/mnt/data/Company/Admatrix/nhachamda-fe` (Next.js 16.5.3, React 19, Tailwind v4, static prerender)
- **Local Project ID (temporarily in `Default Workspace` `00000000-0000-0000-0000-000000000001`):** `6a8f2c40-5d91-4b3e-9a12-7c4e1f8d3b20` (`code: nha-cham-da`, `template_key: landing-fnb-cart`)
- **Brand Owner:** Công ty TNHH Vương Ngọc Vegan (Số 338 Nguyễn Chí Thanh, KP Long Thành, P. Hòa Thành, Tây Ninh) · Hotline/Zalo: `0911.111.577`

## 1. Visual System
- **Primary:** Deep Forest Green (`#0B4A37` / `#063225`)
- **Accent:** Calamansi Gold & Orange (`#F5A623` / `#E8821E`)
- **Surface:** Warm Cream (`#FAF6EC`) & Paper White (`#FFFDF8`)
- **Concept Accent (Sốt Tắc Ớt):** Chili Red (`#8B1E1A`)
- **Typography:** `Baloo 2` (display headings) + `Be Vietnam Pro` (body)

## 2. Routes & SEO / GEO Architecture (18/18 Static/SSG Pages)
- `/` — Landing page (Hero, Trust strip, Products & Combos, Pairing guide, Brand story & label transparency, Wholesale banner, News preview, FAQ)
- `/gio-hang` — Dedicated Cart page synced with Cart Drawer & Header (`localStorage` persistence)
- `/thanh-toan` — Dedicated Checkout page (COD / VietQR)
- `/ban-si-dai-ly` — Wholesale / Agent / CTV tiers & inquiry form
- `/tin-tuc` & `/tin-tuc/[slug]` — News & Recipes SEO hub + Article detail with JSON-LD `Article`
- `/[slug]` — Static trust/legal pages: `/gioi-thieu`, `/chinh-sach-giao-hang`, `/chinh-sach-doi-tra`, `/chinh-sach-bao-mat`, `/lien-he`
- Machine-readable endpoints: `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/llms-full.txt`
- JSON-LD: `Organization`, `Product` + `Offer`, `FAQPage`, `Article`

## 3. Integration Roadmap (Next)
1. Confirm official SKU prices & replace preview product/label images with final photography.
2. Seed `products` & `kb_documents` (RAG) for `project_id = 6a8f2c40-5d91-4b3e-9a12-7c4e1f8d3b20`.
3. Wire checkout drawer to `omni-core` storefront orders/VietQR endpoint and chat widget to `omni-core` webchat.
4. Create private GitLab repo (`hong.taxuan/nhachamda-fe`), push, and configure Cloudflare tunnel/subdomain.
5. Re-assign to dedicated tenant once specified by operator.

![Desktop 1440px Preview](./assets/nhachamda-landing-desktop.png)
![Mobile 390px Preview](./assets/nhachamda-landing-mobile.png)
