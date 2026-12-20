# Spec: contract va hanh vi cho 280 route

## 1. Nguon contract

Thu tu uu tien khi hai nguon lech nhau:

1. backend/openapi/service-v1.openapi.json cua ZaloCRM, cho /api/service/v1.
2. Handler TypeScript cua ZaloCRM o commit 82bec106, cho /api/v1.
3. Frontend ZaloCRM goi endpoint nao va doc field nao, de doi chieu shape.
4. Ban ghi trong docs/omni-gap-routes-2026-12-08.csv, cho danh sach route.

Moi PR phai ghi ro no lay contract tu file:dòng nao. Khong suy doan shape.

## 2. Quy tac tuong thich

- Path va method giu nguyen nhu ZaloCRM. Khong doi ten, khong gop route.
- JSON dung camelCase, dung ten field nhu ZaloCRM. Khong doi sang snake_case.
- Thoi gian tra ISO 8601 UTC. Tien tra int64 VND. ID tra string UUID.
- Danh sach tra envelope: items, total, page, pageSize, totalPages, hasNext. Neu ZaloCRM tra mang tran thi tra mang tran.
- Loi tra object co error va message. Them code khi ZaloCRM co.
- Status code theo ZaloCRM: 400, 401, 403, 404, 409, 422, 500. Khong dung 501 cho route trong pham vi.
- Route chua lam duoc vi thieu du lieu ben thu ba tra 503 va ghi log, khong tra 200 gia.
- Auth nguoi dung: Bearer JWT, claims co tenantId, userId, role, permissions.
- Auth he thong: /api/service/v1 dung service credential. Header Authorization: Bearer <key>, key luu hash, co scope, co kill switch.
- CORS va cookie giu nhu hien tai. Khong mo them origin.

## 3. Tenant va quyen

- Tenant lay tu claims, khong lay tu body hay query.
- Moi repository them dieu kien tenant_id. Khong co duong doc khong loc tenant.
- Quyen theo route nam trong mot bang sinh ra tu ZaloCRM: cap (method, path pattern) sang (resource, action).
- Middleware kiem quyen sau auth, truoc handler. Mac dinh tu choi voi route co trong bang ma thieu quyen.
- Route he thong bo qua kiem quyen nguoi dung, nhung phai co scope credential.
- Audit log cho moi command: actor, tenant, action, resource, ket qua.

## 4. Domain model can them

### 4.1 Service API

- ServiceCredential: id, tenantId, name, keyHash, scopes, lastUsedAt, revokedAt. Da co mot phan trong internal/serviceapi/domain/credential.
- WebhookSubscription: id, tenantId, url, events, secret, status, createdAt.
- WebhookDelivery: id, subscriptionId, event, payload, status, attempts, lastError, nextRetryAt.
- AgentBinding: id, tenantId, agentId, channel, config.

### 4.2 Lead-pool

Trang thai mot entry la may trang thai, khong phai tap boolean:

    available -> requested -> assigned -> in_care -> returned -> available
    assigned -> expired -> available

- Request: chi tu available sang requested, ghi requestedBy va requestedAt.
- Approve hay auto-assign: requested sang assigned.
- Return: assigned sang returned, roi available.
- Moi buoc ghi distribution log.
- Khong tra 200 khi transition khong hop le. Tra 409.

### 4.3 Lead-intake

- LeadSource: id, tenantId, name, type (google_sheet), spreadsheetId, tab, secretHash, columnMap JSONB, state (draft, ready, running, paused, disabled, error), lastRunAt, lastError.
- Submission: id, sourceId, rowKey, payload JSONB, status (new, processing, lead_created, duplicate, failed), leadId, attempts.
- Campaign: id, tenantId, sourceId, name, saleAssignments JSONB, active.
- Ingest key: keyPrefix tro ve source, xac thuc bang secret, idempotent theo (sourceId, rowKey).

### 4.4 Zalo friend operations

Khong them bang. Handler goi gateway-zalo. Can mot interface FriendGateway voi cac method find, online, recommendations, aliasGet, aliasSet, aliasDelete, block, blockFeed, requestsSent. Neu gateway thieu method, PR-06 dung lai va bao blocker, khong gia lap.

### 4.5 Media

- Quyet dinh A: chi mo lai POST /api/v1/media/upload cho logo to chuc. Luu file qua storage.StoragePort, tra URL. Cac route vault khac giu 410.
- Quyet dinh B: khoi phuc vault day du. Can bang assets, folders, favorites, tags, trash. Khong lam trong chuong trinh nay tru khi operator chon B.

### 4.6 Ops-Radar content

- ContentSource (group Zalo hoac nguon), ContentItem (message id, text, author, sentAt), Mention (keyword, itemId), ReaderAgent (config doc va tom tat), ContentDigest (period, summary).
- Digest chay theo cron, idempotent theo (groupId, period).

### 4.7 Object-scoring

- Insight (contactId, score, reasons JSONB, model, createdAt), LabRun (questionSet, objectSet, result JSONB, status), CostCap (tenantId, monthlyCap, spent).

### 4.8 Order-platform

- Connection (provider, baseUrl, credentials ma hoa, status, lastTestAt), Promotion (code, name, type, value, startsAt, endsAt, active), CustomerLookup va OrderFind la read-only qua adapter.

### 4.9 Tro-ly

- TroLySession (id, tenantId, userId, title, status, createdAt), TroLyMessage (sessionId, role, content, createdAt).
- Contract cua ZaloCRM la /api/v1/tro-ly/*. omni da co /api/v1/ai/copilot/*. Cach lam: adapter chuyen tiep, khong viet lai engine.

## 5. Acceptance criteria

### P0

- AC1 Service API: 51 route con thieu hoac stub tra dung contract. whoami tra tenant, scopes, expiresAt. openapi.json tra dung file. Moi route co test handler va test tenant isolation.
- AC2 Lead-pool: 8 route chay that. Request tren entry available tra 200 va tao assignment. Request tren entry da assigned tra 409. Return tra entry ve available. Khong con 200 gia.
- AC3 Lead-intake: 31 route chay that. Tao source tu Sheet, check link, map cot, start, pause, resume, submission table/board/export, retry, call. Ingest idempotent.
- AC4 Zalo friend: 15 route chay that hoac tra 503 co ly do neu gateway thieu. Khong route nao tra 200 rong.
- AC5 RBAC: 337 guard cua ZaloCRM duoc anh xa. Route co trong bang ma thieu quyen tra 403. Test cho 5 resource: contact, deal, zalo-account, lead-pool, settings.
- AC6 Media: POST media/upload tra 200 va file doc duoc qua URL. Cac route vault tra 410 voi code on dinh.
- AC7 Realtime: 17 su kien thieu duoc phat. Test bang client socket.io nhan duoc su kien trong 2 giay.

### P1

- AC8 Ops-Radar content: 7 route content, 2 route staff, 2 route zalo test.
- AC9 Object-scoring: 9 route va 2 route admin cost/cap.
- AC10 Order-platform: 9 route connection, promotion, lookup.
- AC11 Notifications va automation: 7 route notification, 5 route care-session, 3 route trigger/quota, 3 route privacy OTP, 4 route pancake.
- AC12 Tro-ly va MCP: 6 route tro-ly, 5 route MCP credential, 4 route .well-known.
- AC13 Telegram, public API, webhook: 20 route.

## 6. Test seam

- Handler test: httptest.NewRequest, claims gia lap, repository fake co mutex. Khong can DB.
- Repository test: Postgres that qua DATABASE_URL, schema rieng cho test, skip khi thieu bien.
- Parity test: tools/parity doc manifest va quet route Go. Chay trong CI.
- Live test: preview lane tren VPS 2, port 18080, DB omni_parity. Script curl theo kich ban trong evidence.
- Perf test: 50 request tuan tu, do p95. Baseline lay o staging truoc khi doi.

## 7. Ngan sach phi chuc nang

- p95 cua route doc don gian duoi 150 ms, route ghi duoi 300 ms tren preview lane voi 10.000 contact.
- Khong query trong vong lap. Dung bun.In hoac JOIN.
- Khong giu ket noi hay goroutine sau khi response xong.
- Log JSON co trace_id, tenant_id, bounded_context, submodule.

## 8. Ngoai pham vi

- Storefront, webchat, WhatsApp, Line.
- Day du media vault.
- Push mobile FCM neu operator khong co app.
- ETL du lieu thuoc PR-17, khong nam trong spec route.
