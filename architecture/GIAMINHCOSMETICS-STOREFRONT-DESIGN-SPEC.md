# Gia Minh Cosmetics Storefront — Approved Design & Implementation Spec (Hybrid Layout + Option 2 Sage Green Palette)

- **Status:** Approved by user (2026-12-30) — **Hybrid Layout (Option 1 Editorial Luxury Structure + Option 2 Clinical Botanical Sage & Forest Green Primary Palette)**
- **Domain:** `https://giaminhcosmetics.com/`
- **Repository:** `hong.taxuan/giaminhcosmetics-fe` (private, local `/mnt/data/Company/Admatrix/giaminhcosmetics-fe`)
- **Tracking Issue:** `omni-storefront #323` (`https://gitlab.com/hong.taxuan/omni-storefront/-/work_items/323`)
- **Architecture SSOT:** [`MULTI-PROJECT-MULTI-STOREFRONT-WIRING-SPEC.md`](./MULTI-PROJECT-MULTI-STOREFRONT-WIRING-SPEC.md)
- **Boundary Rule:** **Separate `tenant_id`** from Pin Nam Phương (`pinnamphuong.com` / `omni-storefront` stays 100% untouched). **Do NOT migrate production data yet.**

---

## 1. Approved Visual Direction

- **Primary Color System (Option 2):** Clinical Clean White (`#FFFFFF` / `#FAFBFA`), Soft Linen (`#F5F6F2`), Muted Botanical Sage (`#6B8F79`), Soft Sage Surface (`#EDF2EE`), Deep Botanical Forest Green CTAs (`#244B38` / hover `#1B3B2B`), Champagne Gold subtle accent (`#C5A86E`).
- **Combined Layout Structure (Option 1 + Option 2):**
  1. **Tier 1 Utility Bar (Option 2):** Muted sage (`#6B8F79`) with 3 trust promises (`Hàng chính hãng có tem phụ`, `Đổi trả trong 7 ngày`, `Tư vấn da liễu miễn phí`).
  2. **Tier 2 Main Header (Option 2):** Botanical logo + wide pill search bar (`Tìm tên sản phẩm, hoạt chất: B5, Retinol, SPF50+...`) + Hotline pill + Account + Cart.
  3. **Tier 3 Desktop Editorial Nav (Option 1):** Clean horizontal category/brand navigation + Mega Menu on white with sage hairline.
  4. **Split Editorial Hero (Hybrid):** Cormorant Garamond serif display `<h1>` + 3 Option 2 trust pills (`100% Authentic`, `Hóa đơn VAT`, `Giao nhanh 2H`) + dual CTA (`Mua sắm ngay` forest green + `Tư vấn da miễn phí` outline) + sunlit botanical studio skincare photography (`/brand/hero-skincare.jpg`).
  5. **Circular Category Showcase (Option 1, Sage-tinted):** 6 rounded-full botanical category cards (`Chăm sóc da mặt`, `Làm sạch & Chống nắng`, `Combo chăm sóc da`, `Chăm sóc cơ thể`, `Nước hoa Pháp`, `Bộ đôi nước hoa`).
  6. **Quick Filter Pill Band (Option 2):** Horizontal skin-concern & category pills on `#EDF2EE`.
  7. **Best Sellers / Today's Picks Grid (Hybrid):** Editorial serif heading + 4-column white bordered product cards with sage `-X%` badge, emerald `"Còn hàng"` pill, forest-green price & `"Thêm vào giỏ"` CTA.
  8. **Brand Promises Band + Beauty Journal (`HomeNewsSection`):** 4 botanical trust pillars before the editorial news grid.

![Approved Live Build — Hybrid Desktop 1440px](./assets/giaminhcosmetics-hybrid-desktop.png)
![Approved Live Build — Hybrid Mobile 390px](./assets/giaminhcosmetics-hybrid-mobile.png)
![Primary Palette Reference — Option 2 Botanical Sage](./assets/giaminhcosmetics-option2-sage-clinical.jpg)
![Editorial Structure Reference — Option 1 Luxury Layout](./assets/giaminhcosmetics-option1-luxury-ivory.jpg)
