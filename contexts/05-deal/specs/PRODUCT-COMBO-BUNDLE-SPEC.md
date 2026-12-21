# Product Combo & Bundle Specification (BC5 Deal / BC9 Storefront)

- **Status:** Accepted — Ready for Implementation
- **Bounded Contexts:** `05-deal` (Source of Truth for combos, pricing & availability), `09-storefront` (Display, `/khuyen-mai`, `/combo/[slug]`, future cart/order allocation)
- **Migration:** `omni-core/pkg/migrate/migrations/000200_product_combos.{up,down}.sql`
- **Owner Docs:** `omni-docs/contexts/05-deal/specs/PRODUCT-COMBO-BUNDLE-SPEC.md`

---

## 1. Problem Statement & Goals

Before this spec, `omni-core` had zero persisted combo/bundle concept. `omni-storefront` used hardcoded slug heuristics (`combo-picker.tsx`) and regex filtering on product names (`khuyen-mai/page.tsx`: `/combo|hộp|vỉ/i`). This caused:
- No way for CRM staff to define, schedule, price, or pause real product combos.
- Risk of overselling because combo stock was not derived from component SKU inventory.
- No transparent savings calculation (`originalTotal`, `comboPrice`, `savingsMinor`, `savingsPercent`).
- No structured API for storefront `/khuyen-mai`, `/combo/[slug]`, or future AI/MCP tools.

### Goals
1. Persist **real product combos** inside BC5 (`deal`) with multi-tenant isolation.
2. Derive **live pricing** and **live sellable stock** from component SKUs (single source of truth; zero stale counters).
3. Support 3 pricing modes: `fixed`, `discount_percent`, `discount_amount`.
4. Expose **Admin HTTP API** (`/api/v1/catalog/combos`) and **Public HTTP API** (`/api/v1/public/catalog/combos`).
5. Provide **CRM Admin UI** (`/products/combos` in `omni-web-next`) with full CRUD and live pricing/stock preview.
6. Connect **Storefront UI** (`/khuyen-mai` + `/combo/[slug]` in `omni-storefront`) with graceful fallback when a tenant has not yet created combos.

---

## 2. Database Schema (`000200_product_combos`)

```sql
CREATE TABLE IF NOT EXISTS product_combos (
    id                     UUID PRIMARY KEY,
    tenant_id              UUID NOT NULL,
    code                   TEXT NOT NULL,
    name                   TEXT NOT NULL,
    name_en                TEXT NOT NULL DEFAULT '',
    slug                   TEXT NOT NULL,
    description            TEXT NOT NULL DEFAULT '',
    image_url              TEXT NOT NULL DEFAULT '',
    pricing_mode           TEXT NOT NULL DEFAULT 'fixed'
                           CHECK (pricing_mode IN ('fixed', 'discount_percent', 'discount_amount')),
    fixed_price_minor      BIGINT NOT NULL DEFAULT 0 CHECK (fixed_price_minor >= 0),
    discount_percent       NUMERIC(5,2) NOT NULL DEFAULT 0 CHECK (discount_percent >= 0 AND discount_percent <= 100),
    discount_amount_minor  BIGINT NOT NULL DEFAULT 0 CHECK (discount_amount_minor >= 0),
    currency               TEXT NOT NULL DEFAULT 'VND',
    status                 TEXT NOT NULL DEFAULT 'draft'
                           CHECK (status IN ('draft', 'active', 'archived')),
    starts_at              TIMESTAMPTZ,
    ends_at                TIMESTAMPTZ,
    sort_order             INT NOT NULL DEFAULT 0,
    seo_title              TEXT NOT NULL DEFAULT '',
    seo_description        TEXT NOT NULL DEFAULT '',
    created_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at             TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX IF NOT EXISTS uq_product_combos_tenant_slug
    ON product_combos (tenant_id, slug);
CREATE UNIQUE INDEX IF NOT EXISTS uq_product_combos_tenant_code
    ON product_combos (tenant_id, code);
CREATE INDEX IF NOT EXISTS idx_product_combos_active_order
    ON product_combos (tenant_id, status, sort_order, name);

CREATE TABLE IF NOT EXISTS product_combo_items (
    id                        UUID PRIMARY KEY,
    tenant_id                 UUID NOT NULL,
    combo_id                  UUID NOT NULL REFERENCES product_combos (id) ON DELETE CASCADE,
    product_id                UUID NOT NULL REFERENCES products (id) ON DELETE RESTRICT,
    variant_id                UUID REFERENCES product_variants (id) ON DELETE SET NULL,
    quantity                  INT NOT NULL CHECK (quantity > 0),
    unit_price_override_minor BIGINT CHECK (unit_price_override_minor IS NULL OR unit_price_override_minor >= 0),
    sort_order                INT NOT NULL DEFAULT 0,
    created_at                TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX IF NOT EXISTS uq_product_combo_items_unique_line
    ON product_combo_items (combo_id, product_id, COALESCE(variant_id, '00000000-0000-0000-0000-000000000000'::uuid));
CREATE INDEX IF NOT EXISTS idx_product_combo_items_tenant_combo
    ON product_combo_items (tenant_id, combo_id, sort_order);
CREATE INDEX IF NOT EXISTS idx_product_combo_items_product
    ON product_combo_items (tenant_id, product_id);
```

### Integrity Rules
- Every query filters strictly by `tenant_id`.
- `product_id` uses `ON DELETE RESTRICT` so products used inside a combo cannot be accidentally orphaned.
- `code` and `slug` are unique per tenant.
- Activating a combo (`status = 'active'`) requires **at least 1 component item**.
- If both `starts_at` and `ends_at` are set, `ends_at > starts_at` is enforced in domain validation.

---

## 3. Domain Rules: Pricing, Availability & Visibility

### 3.1 Component Unit Price & Stock Resolution
For each row in `product_combo_items`:
- **Unit price (`unitPriceMinor`):**
  1. `unit_price_override_minor` if non-null;
  2. else `product_variants.price_minor` if `variant_id` is set and variant has positive price;
  3. else `round(products.price)` (base product price in minor unit — VND).
- **Component stock (`stockQuantity`):**
  - Read from `products.stock_quantity` (or future warehouse aggregation when `warehouse_id` filter is passed).

### 3.2 Combo Pricing Formula
Let `originalTotalMinor = sum(unitPriceMinor * quantity)` across all items.

- `fixed`: `comboPriceMinor = fixed_price_minor`
- `discount_percent`: `comboPriceMinor = round(originalTotalMinor * (100 - discount_percent) / 100)`
- `discount_amount`: `comboPriceMinor = max(0, originalTotalMinor - discount_amount_minor)`

Derived fields:
- `savingsMinor = max(0, originalTotalMinor - comboPriceMinor)`
- `savingsPercent`: if `originalTotalMinor > 0`, `round(savingsMinor * 10000 / originalTotalMinor) / 100` (2 decimal places), else `0`.

### 3.3 Sellable Stock Formula
- If `len(items) == 0`: `availableStock = 0`, `inStock = false`.
- Otherwise:
  $$\text{availableStock} = \min_{i \in \text{items}} \left\lfloor \frac{\max(0, \text{stockQuantity}_i)}{\text{quantity}_i} \right\rfloor$$
- `inStock = availableStock > 0`.

### 3.4 Visibility Window (Public Catalog)
A combo is visible on public endpoints iff:
- `status = 'active'`
- `starts_at IS NULL OR starts_at <= now()`
- `ends_at IS NULL OR ends_at > now()`

---

## 4. Revenue Allocation & Inventory Deduction (Checkout / Orders Flow)

When a combo is purchased in a cart/order (Phase 2 integration with BC9 `cart` / `storefront_orders`):
1. Validate combo is still `active` and in time window.
2. Expand the combo into its component `(product_id, variant_id, quantity * comboQty)` lines for `stock_reservations` / `warehouse_stocks` deduction — **never** maintain a separate combo stock counter.
3. Allocate `comboPriceMinor` proportionally across component lines using each component's retail subtotal (`unitPriceMinor * quantity`).
   - Assign any rounding remainder (in VND minor units) to the **last component line** so:
     $$\sum_i \text{allocatedTotal}_i = \text{comboPriceMinor}$$
4. Store snapshot metadata (`combo_id`, `combo_code`, `combo_name`, `combo_savings_minor`) on order items for accounting, invoice, and PnL auditability.

---

## 5. HTTP API Contract (`omni-core`)

### 5.1 Admin Endpoints (`/api/v1/catalog/combos`)
Auth: `catalogAdminTenant(w, r)` (standard staff JWT + tenant scoping).

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/catalog/combos` | List combos (`?status=draft|active|archived&q=`) |
| `POST` | `/api/v1/catalog/combos` | Create combo + items atomically |
| `GET` | `/api/v1/catalog/combos/{id}` | Get combo details with items & live metrics |
| `PUT` | `/api/v1/catalog/combos/{id}` | Update combo metadata, pricing, status, schedule, and replace items (when `items` field is provided) |
| `POST` | `/api/v1/catalog/combos/{id}/activate` | Transition to `active` (validates ≥ 1 item) |
| `POST` | `/api/v1/catalog/combos/{id}/archive` | Transition to `archived` |
| `DELETE` | `/api/v1/catalog/combos/{id}` | Delete combo (cascades items) |

### 5.2 Public Endpoints (`/api/v1/public/catalog/combos`)
Auth: Public tenant resolution (`h.tenant(w, r)`), cached JSON response matching `/public/catalog/tags`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/public/catalog/combos` | List active, in-window combos (`?inStockOnly=true`) |
| `GET` | `/api/v1/public/catalog/combos/{slug}` | Get single active, in-window combo by slug with component breakdown |

### 5.3 Response Shape
```json
{
  "id": "uuid",
  "code": "CB-CR2032-10",
  "name": "Combo 2 vỉ Pin Maxell CR2032H (10 viên)",
  "nameEn": "Maxell CR2032H Twin Pack Combo (10 cells)",
  "slug": "combo-2-vi-pin-maxell-cr2032h-10-vien",
  "description": "Tiết kiệm 15% cho nhu cầu thay smartkey ô tô và mainboard.",
  "imageUrl": "",
  "pricingMode": "discount_percent",
  "fixedPriceMinor": 0,
  "discountPercent": 15,
  "discountAmountMinor": 0,
  "currency": "VND",
  "status": "active",
  "startsAt": null,
  "endsAt": null,
  "sortOrder": 0,
  "seoTitle": "",
  "seoDescription": "",
  "originalTotalMinor": 120000,
  "comboPriceMinor": 102000,
  "savingsMinor": 18000,
  "savingsPercent": 15,
  "availableStock": 24,
  "inStock": true,
  "itemCount": 1,
  "items": [
    {
      "id": "uuid",
      "productId": "uuid",
      "variantId": null,
      "productSku": "MAX-CR2032H-5",
      "productName": "Vỉ 5 viên Pin Maxell CR2032H",
      "productSlug": "vi-5-vien-pin-maxell-cr2032h",
      "productImageUrl": "",
      "quantity": 2,
      "unitPriceMinor": 60000,
      "unitPriceOverrideMinor": null,
      "lineSubtotalMinor": 120000,
      "stockQuantity": 48,
      "sortOrder": 0
    }
  ],
  "url": "/combo/combo-2-vi-pin-maxell-cr2032h-10-vien",
  "updatedAt": "2026-12-21T12:00:00Z"
}
```

---

## 6. UI Plan

### 6.1 CRM Admin (`omni-web-next`)
- Route: `/products/combos`
- Proxy: existing `/api/bff/catalog/[...path]` forwards `/api/v1/catalog/combos*` directly.
- Features:
  - List table: code, name, pricing mode, original price, combo price, savings, available stock, status badge, active window, actions (Edit, Activate/Archive, Delete).
  - Create/Edit dialog: metadata, pricing mode selector (`fixed` / `discount_percent` / `discount_amount`), component product picker (search from `/api/bff/catalog/products`), quantity stepper, live pricing & stock summary box.
  - Full i18n keys (`vi.json`, `en.json`, `zh.json`).

### 6.2 Storefront (`omni-storefront`)
- API client: `src/lib/api/combos.ts` calling `/api/v1/public/catalog/combos` and `/api/v1/public/catalog/combos/{slug}`.
- `/khuyen-mai`: render live backend combos section (with savings badge, component count, stock badge, link to `/combo/{slug}`). Keep existing heuristic product list as fallback section when no active backend combos exist.
- `/combo/[slug]`: dedicated SEO landing page displaying combo hero image, savings summary, component product breakdown with links, stock availability, and CTA.

---

## 7. Phased Rollout

- **Phase 1 (This delivery):**
  - `omni-core`: migration `000200`, domain + app + postgres repo + admin/public HTTP handlers + unit tests.
  - `omni-web-next`: `/products/combos` management UI + nav + i18n.
  - `omni-storefront`: `src/lib/api/combos.ts`, live combos on `/khuyen-mai`, dedicated `/combo/[slug]` page.
- **Phase 2 (Follow-up):**
  - Cart & checkout `combo_id` expansion + proportional revenue allocation + `stock_reservations` integration.
  - Coupon stacking rules (`allow_combo_stacking`).
  - MCP tools (`crm_deal_list_combos`, `crm_deal_create_combo`, `crm_deal_update_combo`).
