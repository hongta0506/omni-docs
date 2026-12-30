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

## 2. SEO & GEO Architecture
- Single-page SSR/SSG (`/` static prerendered for ultra-fast LCP).
- Full OpenGraph, Twitter Card, canonical URL, Vietnamese `lang="vi"`.
- JSON-LD: `Organization`, `Product` + `Offer`, `FAQPage`.
- Machine-readable endpoints: `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/llms-full.txt`.
- Expansion path: add `/san-pham/[slug]` and `/mon-ngon/[slug]` later if scaling long-tail SEO without refactoring.

## 3. Integration Roadmap (Next)
1. Confirm official SKU prices & replace preview product/label images with final photography.
2. Seed `products` & `kb_documents` (RAG) for `project_id = 6a8f2c40-5d91-4b3e-9a12-7c4e1f8d3b20`.
3. Wire checkout drawer to `omni-core` storefront orders/VietQR endpoint and chat widget to `omni-core` webchat.
4. Create private GitLab repo (`hong.taxuan/nhachamda-fe`), push, and configure Cloudflare tunnel/subdomain.
5. Re-assign to dedicated tenant once specified by operator.

![Desktop 1440px Preview](./assets/nhachamda-landing-desktop.png)
![Mobile 390px Preview](./assets/nhachamda-landing-mobile.png)
