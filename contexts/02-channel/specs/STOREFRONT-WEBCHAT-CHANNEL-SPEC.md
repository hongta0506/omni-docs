# STOREFRONT WEBCHAT CHANNEL SPEC — Chat từ website vào Conversation BC

> **Document Code:** `SPEC-STOREFRONT-WEBCHAT-001`
> **Status:** ACTIVE — Cập nhật 2026-12: chuẩn hoá định tuyến **1 Origin = 1 Tenant** (`webchat_allowed_origins`), chống split-brain `chat-config` ↔ `session`, bổ sung Admin API & Host Resolver; historical v1 issues [#1786](https://github.com/hongta0506/omni-core/issues/1786), [omni-web#257](https://github.com/hongta0506/omni-web/issues/257); tracking Phase W issues: [`omni-core#2143`](https://github.com/hongta0506/omni-core/issues/2143) (`W1`), [`omni-core#2144`](https://github.com/hongta0506/omni-core/issues/2144) (`W2`), [`omni-web-next#801`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/801) (`W3`), [`omni-storefront#274`](https://gitlab.com/hong.taxuan/omni-storefront/-/work_items/274) (`W4`)
> **Liên quan:** [STOREFRONT-BC9-SPEC.md](../../09-storefront/specs/STOREFRONT-BC9-SPEC.md), [CHANNEL-GATEWAYS-ARCHITECTURE.md](../../../architecture/CHANNEL-GATEWAYS-ARCHITECTURE.md), [CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md](../../../architecture/CROSS-BC-RESILIENCE-AND-ERROR-HANDLING-SPEC.md)

---

## 1. Mục tiêu & phạm vi

Khách đang xem site ecom bấm nút chat, nhắn cho shop, và tin nhắn **chảy vào Conversation BC** — hiện trong CRM inbox y như hội thoại Zalo/WhatsApp: cùng danh sách, cùng cửa sổ chat, cùng phân công, cùng SLA. Agent trả lời ngay tại inbox, khách nhận realtime trên site. **Không** làm hộp thư thứ hai, không lưu hội thoại ở repo khác.

### 1.1 Chủ sở hữu theo repo (chốt)

| Thành phần | Repo | Ghi chú |
|---|---|---|
| Channel adapter, visitor session, origin registry, forward vào Conversation BC, SSE | `omni-core` (Go) | `internal/channel/{domain,application,infrastructure,interfaces}` |
| CRM inbox hiển thị hội thoại `webchat` + màn cấu hình `/settings/channels/webchat` | `omni-web-next` (Next.js) / `omni-web` (Vue 3) | Admin UI theo workspace JWT; **không** chứa widget |
| **Widget chat + trang public của site** | `omni-storefront` (Next.js, repo riêng) | Chỉ gọi BFF `/api/chat/*` → public/internal API, resolve tenant theo host |

Ranh giới cứng: widget **không** được gọi API nội bộ/Connect RPC; chỉ 5 endpoint public ở §5. Storefront site **không** lưu tin nhắn lâu dài — nguồn sự thật là `omni-core`.

---

## 2. Hiện trạng & các vấn đề đã kiểm toán (2026-12-07)

| Thành phần | Hiện trạng đã kiểm trong code (trước Phase W1–W4) | Hành động Phase W1–W4 |
|---|---|---|
| Lookup `ByOrigin` (`omni-core`) | `SettingsDirectory.ByOrigin` quét toàn bộ `channel_accounts` (`channel_type='webchat'`), `ORDER BY tenant_id` và lấy tenant đầu tiên khớp `allowed_origins` trong JSON `credentials` — **không có `UNIQUE(origin)`**, dễ bị tenant UUID nhỏ nhất (`00000000-...-0001`) cướp session nếu trùng domain hoặc wildcard | **W1 (`#2143`):** Bảng `webchat_allowed_origins` (`UNIQUE(origin)`), tra cứu O(1) tất định |
| Split-brain `chat-config` ↔ `session` | `chat-config` đọc `?tenant=` (`ByTenant` qua `OMNI_WEBCHAT_TENANT_ID ?? OMNI_TENANT_ID`), còn `POST /session` chỉ tra `Origin` (`ByOrigin`) | **W1 (`#2143`):** `chat-config` hỗ trợ `Origin`-first & đối chiếu `?tenant=`, lệch trả `409 TENANT_ORIGIN_MISMATCH` |
| Admin API webchat (`omni-core`) | Chỉ có `POST /api/v1/channel-accounts`; thiếu `GET`/`PUT`/`PATCH /api/v1/channel-accounts/webchat` → CRM gọi bị **404** | **W2 (`#2144`):** Bổ sung `GET`/`PUT`/`PATCH /api/v1/channel-accounts/webchat` transactional + guard `409 ORIGIN_ALREADY_CLAIMED` |
| CRM UI `/settings/channels/webchat` (`omni-web-next`) | Bắt gõ tay `tenantSlug`, gọi route `PATCH` bị 404, chưa có trình quản lý `allowed_origins[]` | **W3 (`#801`):** Gắn JWT workspace hiện tại + manager `allowed_origins[]` + UX báo xung đột `409` |
| Storefront resolver (`omni-storefront`) | `src/lib/tenant.ts` mới là stub `resolveHostHint()`; tách đôi `OMNI_TENANT_ID` & `OMNI_WEBCHAT_TENANT_ID` | **W4 (`#274`):** Thống nhất `resolveTenantForRequest()` qua `GET /api/v1/internal/storefront/resolve-host` |

---

## 3. Kiến trúc luồng

```
[Site ecom (repo riêng)]                    [omni-core]                         [omni-web admin]
  ChatWidget.vue
     │ POST /public/webchat/session
     │───────────────────────────────────►  channel/application/webchat
     │◄──────── visitor_token (cookie) ────  + webchat_sessions
     │
     │ POST /public/webchat/messages  {client_message_id, body}
     │───────────────────────────────────►  validate → rate limit → InboundEventForwarder (outbox)
     │◄──────── 202 {message_id} ──────────
     │
     │                                        outbox consumer
     │                                        └─► Conversation BC: conversations/messages
     │                                              (channel_type='webchat')
     │                                                   │
     │                                                   ├─► CRM inbox (list + detail)
     │                                                   │      agent trả lời
     │                                                   │
     │ GET /public/webchat/stream (SSE) ◄────────────────┘ outbox 'conversation.message.created'
     │◄──────── event: message ──────────────
```

Nguyên tắc: **một** đường ghi (`InboundEventForwarder` → outbox → Conversation BC), **một** đường đọc realtime (SSE từ outbox). Handler không ghi thẳng bảng `messages`.

---

## 4. Data model

```sql
-- khách vãng lai của kênh webchat
CREATE TABLE webchat_visitors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    channel_account_id UUID NOT NULL,
    shopper_id UUID,                       -- NULL = khách vãng lai
    first_seen_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_seen_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    user_agent_hash VARCHAR(64),
    ip_hash      VARCHAR(64),
    country_code VARCHAR(2)
);

-- phiên giữ token, hash-at-rest
CREATE TABLE webchat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    visitor_id UUID NOT NULL REFERENCES webchat_visitors (id) ON DELETE CASCADE,
    token_hash VARCHAR(128) NOT NULL UNIQUE,
    expires_at TIMESTAMPTZ NOT NULL,
    revoked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- idempotency inbound
CREATE TABLE webchat_inbound_receipts (
    tenant_id UUID NOT NULL,
    client_message_id VARCHAR(64) NOT NULL,
    message_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (tenant_id, client_message_id)
);
-- bảng ánh xạ độc quyền 1 Origin = 1 Tenant (chống cướp session giữa các tenant)
CREATE TABLE webchat_allowed_origins (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    origin             TEXT NOT NULL UNIQUE,      -- chuẩn hóa lowercase scheme://host[:port], không path
    tenant_id          VARCHAR(64) NOT NULL,      -- khớp kiểu VARCHAR của channel_accounts.tenant_id
    channel_account_id UUID NOT NULL REFERENCES channel_accounts (id) ON DELETE CASCADE,
    is_primary         BOOLEAN NOT NULL DEFAULT false,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_webchat_allowed_origins_tenant ON webchat_allowed_origins (tenant_id);
CREATE INDEX idx_webchat_allowed_origins_account ON webchat_allowed_origins (channel_account_id);
```

- `channel_accounts`: **đúng 1** row `channel_type='webchat'` mỗi tenant, giữ cấu hình widget trong `credentials.webchat` (`enabled`, `title`, `greeting`, `accentColor`, `allowed_origins[]`) và `external_id` làm `siteKey`. Mọi ghi cập nhật `allowed_origins[]` phải đồng bộ transaction sang bảng `webchat_allowed_origins` (`UNIQUE(origin)`), cấm wildcard chồng lấn chéo tenant (`409 ORIGIN_ALREADY_CLAIMED`).
- `SettingsDirectory.ByOrigin(origin)` tra trực tiếp bảng `webchat_allowed_origins JOIN channel_accounts` (`status = 'active'`), bỏ hoàn toàn vòng lặp quét bảng `ORDER BY tenant_id`.
- Hội thoại/tin nhắn **dùng lại** `conversations`/`messages` với `channel_type='webchat'`; `external_thread_id = webchat_visitors.id` để agent thấy đúng người.
- Không tạo bảng đơn hàng/hội thoại riêng cho webchat.

---

## 5. Public, Internal & Admin API Contract

### 5.1 Public Widget API (`/api/v1/public/webchat/*` & `/api/v1/public/storefront/chat-config`)

Tất cả endpoint visitor dùng **Origin** đã xác thực qua bảng `webchat_allowed_origins` (`UNIQUE(origin)`) + optional `X-Webchat-Site` (`channel_accounts.external_id`) — **tuyệt đối không** nhận `tenant_id` từ body client.

| Method | Path | Auth | Body / Query / Header | Trả |
|---|---|---|---|---|
| POST | `/api/v1/public/webchat/session` | origin allowlist + optional `X-Webchat-Site` | `{shopper_token?}` | `201/200 {visitorId, expiresAt, reused}` + `Set-Cookie: wc_token=<opaque>; HttpOnly; Secure; SameSite=None; Path=/` (lệch `X-Webchat-Site` → `409 TENANT_ORIGIN_MISMATCH`) |
| POST | `/api/v1/public/webchat/visitor/profile` | visitor token | `{name?, phone?, email?}` | `200` cập nhật định danh lead |
| POST | `/api/v1/public/webchat/messages` | visitor token | `{clientMessageId, body, context?}` | `202 {messageId}` |
| GET | `/api/v1/public/webchat/messages?after=<id>&limit=` | visitor token | `limit ≤ 50` | `{items:[{messageId, direction, body, createdAt}]}` |
| GET | `/api/v1/public/webchat/stream` | visitor token | `Last-Event-ID` | `text/event-stream`, event `message`, heartbeat 15s |
| GET | `/api/v1/public/storefront/chat-config` | public (`Origin` header ưu tiên; `?tenant=` tùy chọn fallback) | Header `Origin` / `?tenant=<id\|slug\|siteKey>` | `200 {enabled, title, greeting, accentColor}`. Nếu có cả `Origin` và `?tenant=` mà trỏ khác tenant → `409 {code: "TENANT_ORIGIN_MISMATCH", message}` |

### 5.2 Internal Host-to-Tenant Resolver (`/api/v1/internal/storefront/*`)

| Method | Path | Auth | Query | Trả |
|---|---|---|---|---|
| GET | `/api/v1/internal/storefront/resolve-host` | `X-Omni-Internal-Secret` | `?origin=` hoặc `?host=` | `200 {tenantId, siteKey, webchatEnabled, primaryOrigin}` (tra từ `webchat_allowed_origins` JOIN `channel_accounts`), hoặc `404` khi domain chưa gắn tenant |

### 5.3 Admin Webchat Config API (`/api/v1/channel-accounts/webchat`)

Scope 100% theo `TenantID` từ JWT staff (`auth.UserClaimsFromContext`); **bỏ qua/từ chối** mọi `tenantSlug`/`tenantId` gửi từ body. Dùng DTO struct typed (tuân thủ CI DTO ratchet, không dùng `map[string]any`).

| Method | Path | Auth | Payload / Behavior | Trả |
|---|---|---|---|---|
| GET | `/api/v1/channel-accounts/webchat` | Staff JWT | Đọc cấu hình widget + `allowedOrigins[]` của workspace hiện tại | `200 {configured, accountId, externalId, enabled, title, greeting, accentColor, allowedOrigins, primaryOrigin, updatedAt}` |
| PUT / PATCH | `/api/v1/channel-accounts/webchat` | Staff JWT | Validate `accentColor`, normalize `allowedOrigins[]` (`Dom.NormalizeOrigin`), upsert `channel_accounts` + đồng bộ `webchat_allowed_origins` trong 1 transaction | `200` DTO như trên; origin thuộc tenant khác → `409 {code: "ORIGIN_ALREADY_CLAIMED", origin, message}` (tuyệt đối không lộ `tenant_id`/tên workspace sở hữu); origin sai cú pháp → `422` |

Bất biến:

1. `clientMessageId` là **idempotency key** (`webchat_inbound_receipts`): gửi lại → cùng `messageId`, **1** row `messages`.
2. Body tối đa **4 KB** ký tự, strip toàn bộ HTML server-side; rỗng sau strip → `422`.
3. Rate limit: **20 msg/phút/visitor**, **60 msg/phút/IP**, burst 5 → `429` + `Retry-After`.
4. Token: ≥128 bit, hash ở DB, TTL 30 ngày trượt; token của visitor A không đọc/ghi được hội thoại của visitor B (`403`).
5. SSE chỉ phát event thuộc **chính** hội thoại của visitor đó; không broadcast chéo.
6. Origin ngoài allowlist → `403`, **không** tạo row nào.
7. Cookie phải do **site ecom** set qua route handler server-side của nó (không để JS đọc token); SPA thuần thì giữ token trong memory, **cấm** `localStorage`.
8. `context` (tuỳ chọn) chỉ gồm `{productSku, pageUrl, pageTitle}`, tổng ≤ **512 byte**, `pageUrl` phải **cùng origin** đã allowlist (khác → `422`), strip HTML như `body`. Lưu vào `messages.metadata` (jsonb) — **không** thêm cột vào `conversations`. Idempotency giữ nguyên: `clientMessageId` trùng → cùng `messageId`, metadata theo lần ghi đầu.
9. Mọi field trong `context` là dữ liệu **không tin cậy**: chỉ dùng để hiển thị cho agent (link ra PDP), **không** dùng để resolve tenant/quyền, không render HTML.

---

## 6. Bảo mật & dữ liệu cá nhân

- Origin allowlist theo tenant, so khớp scheme+host+port chính xác; hỗ trợ nhiều origin (domain chính + staging).
- Không log nội dung tin nhắn ở mức `info`; chỉ log `message_id`, `visitor_id`, độ dài.
- Lưu `ip_hash`/`user_agent_hash` (không lưu raw) để chống spam mà vẫn tối thiểu PII.
- Widget **không** được gửi `shopper_id` do client tự khai; nếu khách đã đăng nhập site, site gửi `shopper_token` **đã ký** (JWT `aud=storefront`) và backend verify rồi gắn `shopper_id`.
- Retention: `webchat_sessions` hết hạn xoá theo job; `webchat_inbound_receipts` giữ 7 ngày; hội thoại theo chính sách lưu trữ chung của Conversation BC.
- Cấm render HTML: widget hiển thị `textContent`, không `v-html`/`innerHTML`.

---

## 7. Widget contract (repo storefront — site ecom)

Widget là **thành phần của site**, không phải của CRM. Hợp đồng tối thiểu:

1. **Vị trí & kích thước:** bong bóng cố định góc phải-dưới, chạm ≥ 44px; panel desktop 380×560, mobile full-screen sheet. Không che CTA/nút mua.
2. **5 trạng thái bắt buộc:** loading (3 skeleton bubble), empty (greeting + 2–3 gợi ý chip), error (bubble "Gửi thất bại — Thử lại"), active (phân biệt visitor/agent, timestamp), in-action (đang gửi, disable).
3. **Optimistic send:** hiện bubble ngay, đổi "sent" khi có `messageId`, "failed" + retry dùng **cùng** `clientMessageId`.
4. **Realtime:** `EventSource` tới `/stream`; mất kết nối → reconnect backoff (1s→2s→4s… max 30s) + banner "Đang kết nối lại…"; fallback polling `/messages?after=` mỗi 5s khi SSE fail 3 lần liên tiếp.
5. **Persistence:** giữ hội thoại qua điều hướng trang (sessionStorage giữ `after` id, token trong cookie/memory), không tạo session mới mỗi lần chuyển trang.
6. **A11y:** `role="log"`, `aria-live="polite"`, focus trap khi mở, `Esc` đóng, đọc được bằng screen reader.
7. **Không phụ thuộc thư viện nặng:** bundle widget ≤ 60 KB gzip; nếu nhúng site ngoài domain thì đóng gói Web Component để CSS không xung đột.
8. **Config-driven:** lấy `title/greeting/accentColor/locale/quickReplies/fallback` từ `/chat-config`; `quickReplies` ≤ 4 item, `fallback` (`zaloUrl`, `hotline`) có thể null → ẩn dòng đó; config sai → fallback token theme, không vỡ layout. **Cấm** hard-code chip/lời chào trong widget.
9. **Không** dùng `localStorage` cho token; **không** gọi endpoint nội bộ; **không** gửi dữ liệu đơn hàng/thanh toán trong chat.
10. **Không tự sinh tin nhắn phía client.** Cấm mọi `setTimeout(...)` chèn câu trả lời giả để "trông như đang chat"; tin của shop chỉ đến từ SSE, tin của khách chỉ đổi trạng thái theo response thật.
11. **Entry point theo ngữ cảnh:** nút "Đặt nhanh"/"Báo giá sỉ" trên product card mở widget và prefill theo sản phẩm, gửi kèm `context` (§5 bất biến 8) để agent thấy SKU/trang khách đang xem.

---

## 8. Phía CRM Admin (`omni-web-next` & `omni-web`)

- Inbox: giữ luồng Conversation BC đa kênh dùng lại toàn bộ phân công, takeover, unread, filter, trả lời nhanh, AI suggest/GoSO MCP.
- Màn cấu hình `/settings/channels/webchat` (`omni-web-next` Phase W3 `#801`):
  - **Không** cho gõ tay `tenantSlug`; hiển thị Workspace & Tenant ID hiện tại từ JWT session, tự reload khi đổi workspace.
  - Gọi `GET` / `PUT /api/v1/channel-accounts/webchat`.
  - Bật/tắt widget, chỉnh `title`, `greeting`, `accentColor` (có live preview) và hiển thị `externalId` (`siteKey`).
  - **Trình quản lý `allowed_origins[]`:** thêm/xóa origin (`http(s)://host[:port]`, chặn path), chọn `primaryOrigin`, hiện cảnh báo khi danh sách rỗng (`403` trên site), và báo lỗi rõ khi `409 ORIGIN_ALREADY_CLAIMED` ("Domain này đã được gắn cho một workspace khác trong hệ thống").

---

## 9. Failure modes

| Tình huống | Phát hiện | Hành vi |
|---|---|---|
| Tenant chưa có `channel_accounts` webchat | lookup rỗng | `409` `webchat_not_configured`; widget ẩn nút thay vì hiện chat chết |
| Token hết hạn | `expires_at < now` | `401`; widget tự gọi `/session` lại **một** lần rồi retry |
| Trùng `clientMessageId` (client retry) | `webchat_inbound_receipts` | Trả `202` cùng `messageId`, không tạo tin thứ hai |
| Outbox chậm | độ trễ consumer | Tin đã `202`, hiện trong inbox trễ; metric `webchat_forward_lag_ms` |
| SSE chết giữa phiên | `onerror` | Reconnect backoff; sau 3 lần → polling fallback |
| Spam | rate limit | `429` + `Retry-After`; widget đếm ngược, không tạo bubble |
| Agent trả lời khi khách đã đóng tab | không có subscriber | Tin vẫn lưu; khách mở lại thấy qua `/messages?after=` |
| Origin bị đổi (domain mới) | allowlist miss | `403`; admin phải thêm origin — log `SECURITY_WEBCHAT_ORIGIN_DENIED` |

---

## 10. Non-goals

1. Không gửi file/ảnh trong chat (sprint sau; cần upload + quét virus).
2. Không video/voice call.
3. Không chatbot tự động trả lời trong kênh này ở sprint đầu (AI agent có thể bật sau qua BC7).
4. Không typing indicator, không read-receipt cho khách.
5. Không multi-tenant trên cùng 1 domain (mỗi site 1 tenant).

---

## 11. Test bắt buộc

- Idempotency: gửi 3 lần cùng `clientMessageId` → 1 row `messages`, 3 lần trả cùng `messageId`.
- Rate limit dùng clock inject, **không** `time.Sleep`.
- Origin allowlist: 4 case (đúng, sai scheme, sai port, subdomain lạ).
- SSE: 1 visitor nhận, visitor khác **không** nhận (2 client song song).
- XSS: `<script>alert(1)</script>xin chào` → lưu `xin chào`.
- Contract test cho widget (repo storefront): dùng fake server, assert optimistic send + retry cùng id + reconnect.
- Tải: 500 visitor đồng thời, 1 msg/visitor → p95 `POST /messages` < 150ms, không rơi tin.
- `context`: `pageUrl` khác origin → `422`; `context` > 512 byte → `422`; context hợp lệ → có trong `messages.metadata` và hiện cho agent.
- Idempotency + `context`: gửi lại cùng `clientMessageId` với `context` khác → cùng `messageId`, metadata không bị ghi đè.
- `chat-config`: `quickReplies` > 4 → bị cắt/`422`; `fallback` null → widget ẩn dòng liên hệ, không vỡ layout.

---

## 12. Rollout

1. Feature flag theo tenant (`credentials.webchat.enabled`), mặc định **tắt**.
2. Bật cho 1 tenant nội bộ → kiểm inbox + SSE → mở rộng.
3. Widget chỉ render khi `/chat-config` trả `enabled: true` — site không cần deploy lại để tắt.

---

## 13. Tracking Issues & Chính Sách Tenant Pin Nam Phương (Hướng A, 2026-12-07)

| Phase | Repo | Issue | Phạm vi |
|---|---|---|---|
| **W1** | `omni-core` | [`#2143`](https://github.com/hongta0506/omni-core/issues/2143) | Migration `webchat_allowed_origins` (`UNIQUE(origin)`), refactor `ByOrigin`, anti-split-brain `chat-config` + `session`, `GET /api/v1/internal/storefront/resolve-host` |
| **W2** | `omni-core` | [`#2144`](https://github.com/hongta0506/omni-core/issues/2144) | Staff `GET` / `PUT` / `PATCH /api/v1/channel-accounts/webchat` transactional + guard `409 ORIGIN_ALREADY_CLAIMED` |
| **W3** | `omni-web-next` | [`#801`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/801) | Rebuild `/settings/channels/webchat` theo JWT workspace + manager `allowed_origins[]` + UX conflict `409` |
| **W4** | `omni-storefront` | [`#274`](https://gitlab.com/hong.taxuan/omni-storefront/-/work_items/274) | `resolveTenantForRequest()` dùng `resolve-host` (TTL cache 60s + fallback `OMNI_TENANT_ID`), bỏ `OMNI_WEBCHAT_TENANT_ID` |

### Quy ước vận hành Pin Nam Phương (Hướng A)
- **Tenant chính thức của Pin Nam Phương:**
  - **Local CRM (`crmlocal.stonekitlabs.com`):** `Default Workspace` (`00000000-0000-0000-0000-000000000001`, đang chứa 81 sản phẩm Pin Maxell, 479 hội thoại webchat và cấu hình `"Chat với Pin Nam Phương"`).
  - **Staging:** `StoneKitLabs` (`5905a7aa-b66a-4904-a467-81365e19e99a`, đối chiếu `omni-storefront#269`).
- Origin `https://pinnamphuong.stonekitlabs.com` chỉ được đăng ký duy nhất ở `Default Workspace` (`00000000-0000-0000-0000-000000000001`) trong bảng `webchat_allowed_origins`.
- **Dọn workspace trùng tên ở local:** Tenant `pinnamphuong` (`c42323ad-eb1b-42f7-af5b-195451cd8030`) đang rỗng hoàn toàn (`0` sản phẩm, `0` webchat, `0` content) chỉ được archive/xóa sau khi chạy kiểm tra đếm 0 dòng trên `products`, `orders`, `conversations`, `channel_accounts`, `content_pages`, `content_posts` (theo runbook ở `omni-core#2145`).
