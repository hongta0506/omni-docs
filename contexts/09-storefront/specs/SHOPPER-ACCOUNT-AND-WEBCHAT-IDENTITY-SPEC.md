# Shopper Account, Loyalty & Authenticated Webchat Identity Spec

> **Status:** Proposed / Phase 1 Storefront UX in progress
> **Date:** 2026-12-23
> **Spec ID:** `SPEC-BC9-SHOPPER-WEBCHAT-001`
> **Applies to:** `omni-core-clean` (BC9 Storefront, BC2 Channel/Webchat, BC3 Customer, Conversation), `omni-storefront`, `omni-web-next`, `omni-docs`
> **Supersedes / Extends:**
> - `contexts/09-storefront/specs/STOREFRONT-BC9-SPEC.md` (note: loyalty is now **in scope** via `000201_catalog_brands_and_loyalty`)
> - `contexts/02-channel/specs/STOREFRONT-WEBCHAT-CHANNEL-SPEC.md` §6 (`shopper_token` binding)
> - `contexts/03-customer/specs/IDENTITY-RESOLUTION-CROSS-CHANNEL-DEDUP-SPEC.md`

---

## 1. Current State (Verified 2026-12-23)

The system is **not empty** — foundational pieces already exist, but **all 4 identity domains are currently disconnected**.

| Domain | What Exists Today | What Is Missing / Broken |
|---|---|---|
| **Storefront Auth (`omni-core` + `omni-storefront`)** | `shopper_accounts` (`000100`, `phone` column added in `000124`), `user_sessions` (`device_type='storefront_shopper'`), Connect RPC `ShopperService/{Register,Login,Refresh,GetProfile}`, `pnp_session` HttpOnly HMAC cookie, `/login`, `/register`, `/tai-khoan`, `/tai-khoan/don-hang`. | `phone` & `display_name` not mapped in `shopper.Account` domain / `GetProfile`; no Logout/Revoke RPC, forgot/reset password, email verification, phone/OTP login, or saved addresses; `/tai-khoan/points` is a placeholder. |
| **Loyalty (`omni-core` + `omni-storefront`)** | `loyalty_accounts`, `loyalty_stamps`, `loyalty_transactions`, `lucky_draw_campaigns`, `lucky_draw_entries` (`000201`), `/api/v1/public/loyalty/*`. | Keyed purely by `(tenant_id, phone)` with **no** `shopper_id` or `contact_id`; not tied to `pnp_session` or `/tai-khoan/points`. |
| **Webchat (`omni-core` + `omni-storefront`)** | `webchat_visitors` (`000122`, profile cols in `000149`), `webchat_sessions`, `webchat_inbound_receipts`, SSE `/api/chat/stream`, BFF cookies `pnc_chat` / `pnc_visitor` / `pnc_lead`, self-reported `POST /api/v1/public/webchat/visitor/profile`. | **Completely disconnected from `pnp_session`**: webchat never reads shopper auth, never binds verified `shopper_id`, never hides/prefills lead card cleanly, shows no signed-in identity or conversation history, and logout leaves previous user's chat cookies intact on shared devices. |
| **CRM `/chat` (`omni-web-next`)** | `WebchatGuestChip` in `thread-identity.tsx`, `WEBCHAT_CHIP_CLASS` badge in conversation list, `/settings/channels/webchat`, `/orders/storefront`, `/storefront/content`. | **No** `/storefront/customers` UI; **no** verified shopper/order/loyalty panel inside `/chat` drawer; 3 bugs: `webchat-guest-chip.tsx:88` labels `visitor.phone` as `"Cart:"`, `webchat-identity.ts:125` conflates B2B `account_id`/`customer_id` with `shopper_id`, and `shopperAccountHref` links to B2B `/accounts`. |

---

## 2. Target Unified Identity Architecture

```mermaid
flowchart LR
  SA["shopper_accounts<br/>(id, tenant_id, email, phone, display_name, contact_id)"]
  CT["contacts<br/>(CRM SSOT person)"]
  LA["loyalty_accounts<br/>(tenant_id, phone, shopper_id, contact_id)"]
  WV["webchat_visitors<br/>(id, tenant_id, shopper_id, name, phone, email)"]
  CV["conversations<br/>(channel_type='webchat', contact_id, shopper_id, metadata.visitor)"]
  OR["storefront_orders<br/>(shopper_id, contact_id)"]

  SA -->|"verified link (1:1 per tenant)"| CT
  LA -->|"linked via shopper_id / verified phone"| SA
  LA -->|"linked"| CT
  WV -->|"bound via verified AudienceStorefront JWT"| SA
  CV -->|"ensured from visitorId"| WV
  CV -->|"auto-linked on verified JWT or lead match"| CT
  OR -->|"already has both"| SA
  OR -->|"already has both"| CT
```

### Security Invariants (Non-Negotiable)
1. **Never trust raw `shopper_id` from browser:** `POST /api/v1/public/webchat/session` (or a dedicated `/bind-shopper` endpoint) MUST verify a signed JWT with `aud = storefront` (or internal BFF secret + verified claim) before binding `webchat_visitors.shopper_id`.
2. **Distinguish verified vs self-reported identity:**
   - Verified shopper identity lives in `conversations.metadata.shopper` (`{ verified: true, shopperId, email, displayName, phone }`) and `webchat_visitors.shopper_id`.
   - Self-reported guest lead data continues to live in `conversations.metadata.visitor` (`{ name, phone, email, gender }`).
   - Self-reported email/phone from an anonymous visitor MUST **never** hijack another shopper's `shopper_accounts` row or read their orders/points.
3. **Shared-device safety:** Calling `POST /api/session/logout` MUST revoke the refresh session (once RPC exists) AND clear `pnc_chat`, `pnc_visitor`, and `pnc_lead` cookies in the browser so the next person on that device cannot read the previous user's chat transcript.
4. **Tenant isolation:** Every lookup/bind/merge across `shopper_accounts`, `webchat_visitors`, `loyalty_accounts`, `contacts`, and `conversations` is strictly scoped by `tenant_id`.

---

## 3. Data Model Changes (Migration Plan — `omni-core`)

1. **`shopper_accounts`:**
   - Add `display_name VARCHAR(160) NOT NULL DEFAULT ''`
   - Add `contact_id UUID NULL REFERENCES contacts(id) ON DELETE SET NULL` (+ partial index `(tenant_id, contact_id) WHERE contact_id IS NOT NULL`)
   - Map existing `phone` column (`000124`) in Go domain & repository.
2. **`webchat_visitors`:**
   - Add `shopper_id UUID NULL` (+ partial index `(tenant_id, shopper_id) WHERE shopper_id IS NOT NULL`)
   - Add `shopper_verified_at TIMESTAMPTZ NULL`
3. **`conversations`:**
   - Add `shopper_id UUID NULL` (or populate `metadata.shopper` + indexed column for fast CRM & shopper-inbox queries)
4. **`loyalty_accounts`:**
   - Add `shopper_id UUID NULL` and `contact_id UUID NULL REFERENCES contacts(id) ON DELETE SET NULL` (+ partial indexes). Backfill when `(tenant_id, phone)` matches a verified `shopper_accounts.phone` or `contacts.primary_phone`.
5. **New table `shopper_addresses`** *(Phase 3)*:
   - `id`, `tenant_id`, `shopper_id`, `label`, `recipient_name`, `phone`, `province`, `district`, `ward`, `street_address`, `is_default`, `created_at`, `updated_at`.

---

## 4. API Contracts

### 4.1 `omni-core` — Shopper Auth & Account (Connect RPC + HTTP)
- Extend `storefront.v1.ShopperService/GetProfile` to return `{ shopperId, email, displayName, phone, emailVerifiedAt, status, contactId, createdAt }`.
- Add `UpdateProfile({ displayName, phone })`, `Logout({ refreshToken })`, `RequestPasswordReset({ email })`, `ConfirmPasswordReset({ token, newPassword })`, `VerifyEmail({ token })`.
- Add saved address endpoints under `/api/v1/storefront/account/addresses` (CRUD, scoped by `shopper_id`).
- Add `GET /api/v1/storefront/account/loyalty` (reads `loyalty_accounts` by `shopper_id` with fallback match on verified `phone`) and `GET /api/v1/storefront/account/conversations` (lists webchat threads bound to `shopper_id`).

### 4.2 `omni-core` — Authenticated Webchat Binding
- Update `POST /api/v1/public/webchat/session`:
  - Accept optional `Authorization: Bearer <shopper_access_token>` (JWT `aud = storefront`).
  - If valid: bind `webchat_visitors.shopper_id`, `shopper_verified_at = now()`, resolve/link `contacts.id` (by `shopper_accounts.contact_id` → verified `email` → verified `phone`), attach `conversations.metadata.shopper` (`verified: true`), and return `shopper: { id, email, displayName, verified: true }`.
  - If invalid/expired: do **not** crash anonymous chat; return `shopper: null` (or `401` only on explicit `/bind-shopper`).
- Expose `POST /api/v1/public/webchat/bind-shopper` for upgrading an existing anonymous `wc_token` session immediately after the user logs in on the storefront.
- Broadcast `webchat:conversation-updated` so CRM `/chat` updates the header chip live from **"Guest visitor"** to **"Signed-in shopper"**.

### 4.3 `omni-storefront` — BFF & UX Behavior
- **`GET /api/chat/config`**: Read `pnp_session` server-side via `readSession()`. Return:
  - `shopper: { signedIn: true, email, displayName } | null`
  - `lead.captured` (cookie `pnc_lead` captured **or** caller chooses how to handle signed-in state without discarding existing cookie value)
- **`POST /api/chat/lead`**: When `pnp_session` exists, pass `session.email` into `syncVisitorProfile()`.
- **`POST /api/session/logout`**: Clear `pnc_chat`, `pnc_visitor`, and `pnc_lead` cookies alongside `pnp_session`.
- **Chat UI (`chat-panel.tsx`, `chat-session.tsx`, `chat-log.tsx`, `lead-form.tsx`):**
  - **Guest user:** Shop header + optional lead-capture card (prefilled from `payload.lead.value` if already entered earlier) + single anonymous transcript.
  - **Signed-in shopper:** Member badge in chat header (`displayName || email`, verified member indicator), **hide the redundant guest lead-capture nag** (since name/email are already known from the account), and show account-aware greeting.
  - **Phase 2+ (after Core API lands):** Thread list / "Lịch sử hỗ trợ" tab in both Webchat and `/tai-khoan/ho-tro` showing past conversations linked to `shopper_id`, plus quick-order context chip.

### 4.4 `omni-web-next` — CRM `/chat` & Storefront Customers
- Fix the 3 existing bugs immediately:
  1. `webchat-guest-chip.tsx:88`: stop prefixing `visitor.phone` with `"Cart:"` — show phone as phone.
  2. `src/utils/webchat-identity.ts:125`: stop treating B2B `account_id` / `customer_id` as storefront `shopper_id` (`signedIn: true`).
  3. `src/utils/webchat-identity.ts:176`: route signed-in shopper links to `/storefront/customers?q=<shopperId>` (not B2B `/accounts`).
- Add `/storefront/customers` list/detail screen (account info, linked CRM `contact`, storefront orders, loyalty points, webchat conversations).
- Enrich CRM `/chat` right context drawer with a **Storefront Member** card (status, recent orders, loyalty balance) when `metadata.shopper.verified === true`.

---

## 5. Phased Implementation Plan

| Phase | Scope | Repos | Status |
|---|---|---|---|
| **Phase 1 — Immediate Webchat Auth UX & Logout Safety** | Read `pnp_session` in `GET /api/chat/config`; pass `shopper` state to `ChatPanel`/`ChatSession`/`ChatLog`; show verified member badge & hide redundant guest lead form when signed in; prefill `ChatLeadCard` from `payload.lead.value`; pass `session.email` in `POST /api/chat/lead`; clear `pnc_chat`/`pnc_visitor`/`pnc_lead` on logout. | `omni-storefront` | **Doing now** |
| **Phase 2 — Verified Identity Binding & Conversation Linking** | Migration (`shopper_accounts.display_name/contact_id`, `webchat_visitors.shopper_id/shopper_verified_at`, `conversations.shopper_id`, `loyalty_accounts.shopper_id/contact_id`); JWT verification in `/public/webchat/session` & `/bind-shopper`; map `phone`/`display_name` in `GetProfile`; account conversations list API. | `omni-core`, `omni-storefront` | Queued (issues) |
| **Phase 3 — Full Ecom Account Surface** | `UpdateProfile`, `Logout/Revoke`, Forgot/Reset Password, Email Verification, Phone/OTP login, `shopper_addresses` CRUD, live `/tai-khoan/points`, `/tai-khoan/ho-tro` inbox. | `omni-core`, `omni-storefront` | Queued (issues) |
| **Phase 4 — CRM Shopper Management & Webchat Chip Fixes** | Fix 3 bugs in `webchat-guest-chip.tsx` & `webchat-identity.ts`; add `/storefront/customers` & Storefront Member card in CRM `/chat` context drawer. | `omni-web-next` | Queued (issues) |

---

## 6. Verification Checklist
- Guest opens webchat → sees guest header, quick replies, and optional lead-capture card.
- Signed-in shopper opens webchat → sees verified member badge (`displayName` or `email`), does **not** see redundant guest lead-capture nag, and `POST /api/chat/lead` forwards verified `session.email` if ever submitted.
- Logging out clears `pnp_session`, `pnc_chat`, `pnc_visitor`, and `pnc_lead` so a second user on the same browser starts fresh.
- After Phase 2: backend rejects spoofed `shopper_id` without valid `AudienceStorefront` JWT, links `conversations.metadata.shopper.verified = true`, and CRM `/chat` displays verified member details + order history + loyalty points.
