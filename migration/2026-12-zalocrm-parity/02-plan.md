# Plan: 17 PR dua parity ZaloCRM vao omni-core

## Dieu thay doi

Tu 404 route co that tren 684 route cua ZaloCRM len 100% pham vi P0 va P1. 205 route thieu va 75 route stub duoc port hoac tra loi trung thuc. CI chay tren VPS 2.

Baseline do ngay 2026-12-08, tai commit staging 580d8505:

- 684 route ZaloCRM: 404 that, 75 stub, 205 thieu.
- 1.142 route omni.
- Manifest: docs/omni-gap-routes-2026-12-08.csv (280 dong).

## Thu tu land va phu thuoc

    PR-01 (gate)  ->  PR-02a (quyen vao claims) -> PR-02b (route table)
    PR-01         ->  PR-06, PR-07, PR-08, PR-09, PR-10, PR-13, PR-15
    PR-02b        ->  PR-03
    PR-03         ->  PR-04, PR-05, PR-12
    PR-05         ->  PR-14
    PR-06, PR-15  ->  PR-16
    tat ca        ->  PR-17

- Nhanh doc lap, branch tu staging sau khi PR-01, PR-02a va PR-02b land: PR-06, PR-07, PR-08, PR-09, PR-10, PR-13, PR-15.
- Nhanh cho: PR-04, PR-05.
- PR thuoc cung package aiagent: PR-10 truoc PR-11.
- PR-02b la PR duy nhat sua cmd/server/main.go o dien rong. Moi PR sau chi them mot dong wire.
- File bi nhieu PR cham: cmd/server/main.go, internal/serviceapi/interfaces/http/*. PR sau rebase, khong stack.

## PR-01 Gate parity va CI VPS 2

- [ ] Phu thuoc: khong.
- [ ] File: tools/parity/main.go, tools/parity/manifest.json, tools/parity/README.md, scripts/ci/vps2.sh, scripts/ci/preview.sh, Makefile.
- [ ] Mot thay doi: mot tool doc manifest 684 route, quet route Go, in bang missing/stub/covered, thoat 1 khi so missing tang. Mot script chay build, vet, test tren VPS 2 bang docker, kem Postgres 16 tam va migration.
- [ ] Ket qua thay duoc: go run ./tools/parity in ra dung 205 missing va 75 stub o baseline. Script vps2.sh in log build, vet, test va parity.
- [ ] Unit: tool co test voi manifest nho, 3 truong hop: giam, bang, tang.
- [ ] Live: chay scripts/ci/vps2.sh tai 580d8505 tren VPS 2. Log co go build OK, go vet OK, go test -race OK voi Postgres tam, parity 205/75.
- [ ] Du lieu cho lane: container postgres:16-alpine, DB omni_ci, chay go run ./cmd/migrate up truoc test (do duoc 6,3 giay, version 169). Khong dung DB staging.
- [ ] Bien moi truong: DATABASE_URL va OMNI_TEST_DATABASE_URL cung tro ve omni_ci. Thieu bien thu hai thi package channel/infrastructure/zalo do.
- [ ] Anh dung: golang:1.26-bookworm vi -race can cgo. golang:alpine thieu gcc va bao loi -race requires cgo.
- [ ] Perf: thoi gian lane duoi 12 phut voi cache module. Lan dau duoc phep 20 phut.
- [ ] Review: khong.

## PR-02 Quyen theo route, chia 2a va 2b

Phat hien khi khao sat: token hien tai khong mang permissions. LoginHandler, RefreshTokenHandler va SwitchTenant tao claims chi co UserID, TenantID, Role, Email. Claims.Permissions luon rong, nen HasPermission chi dung cho owner va admin. Guard se tra 403 cho moi user thuong neu lam ma khong sua cho nay truoc.

### PR-02a Dua quyen vao claims

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/identity/domain/permission/flatten.go, internal/identity/application/common/interfaces.go, internal/identity/application/user/commands.go, internal/identity/infrastructure/postgres/grant_resolver.go, cmd/server/main.go.
- [ ] Mot thay doi: them PermissionResolver doc grants cua nhom quyen theo user va tenant, flatten thanh cac chuoi resource:action, va gan vao claims khi login, refresh, switch tenant.
- [ ] Ket qua thay duoc: token sau login co permissions nhu contact:access. User thuong goi route can quyen do nhan 200. User khong co quyen nhan 403.
- [ ] Unit: test flatten voi grants long nhau va dang mang; test login gan permissions; test refresh giu permissions; test tenant khac khong lay nham grants.
- [ ] Live: dang nhap 2 tai khoan khac nhom quyen tren preview, doc claims, thay danh sach quyen khac nhau.
- [ ] Perf: login them 1 query, p95 duoi 200 ms.
- [ ] Review: co. Day la thay doi auth.

### PR-02b Bang route va middleware

- [ ] Phu thuoc: PR-02a.
- [ ] File: pkg/httpserver/permission_guard.go, pkg/httpserver/route_permissions_gen.go, tools/parity/extract_guards.py, cmd/server/main.go.
- [ ] Mot thay doi: sinh bang (method, pattern) -> resource:action tu 337 guard cua ZaloCRM, va middleware kiem quyen sau auth. Route khong co trong bang giu hanh vi cu.
- [ ] Ket qua thay duoc: user thieu contact:access goi GET /api/v1/contacts nhan 403. Owner nhan 200. Bang co 337 dong.
- [ ] Unit: 5 resource x 3 vai tro; test pattern khop :id va {id}; test route khong co trong bang duoc di qua.
- [ ] Live: tren preview, 2 tai khoan, cung route, nhan 200 va 403.
- [ ] Perf: middleware them duoi 1 ms p95 voi 1.000 request.
- [ ] Review: co.

## PR-03 Service API nen tang, contacts, deals, quotes, products

- [ ] Phu thuoc: PR-02.
- [ ] File: internal/serviceapi/interfaces/http/*, internal/serviceapi/domain/credential/*, internal/customer/interfaces/http/contacts_handler.go, internal/deal/interfaces/http/*, cmd/server/main.go.
- [ ] Mot thay doi: xac thuc service credential co scope, whoami, openapi.json, tutorial, va 15 route contacts, deals, notes, lines, quotes, products, pricebook.
- [ ] Ket qua thay duoc: POST /api/service/v1/contacts voi key dung tra 201. Key sai tra 401. Key het scope tra 403. Contact doc duoc o /api/v1/contacts cung tenant.
- [ ] Unit: 15 handler test, 3 test tenant isolation, 3 test credential scope.
- [ ] Live: tao contact qua service API, doc lai qua JWT, xoa; tenant khac khong thay.
- [ ] Perf: GET contacts 50 dong p95 duoi 150 ms voi 10.000 contact.
- [ ] Review: khong.

## PR-04 Service API conversations, messages, leads, scoring, appointments, birthdays, zalo-accounts

- [ ] Phu thuoc: PR-03.
- [ ] File: internal/serviceapi/interfaces/http/*, internal/conversation/*, internal/customer/application/scoring/*, internal/customer/interfaces/http/appointment_handler.go, internal/channel/*.
- [ ] Mot thay doi: 15 route doc va ghi con lai cua Service API.
- [ ] Ket qua thay duoc: GET conversations tra trang; POST messages/send tra 202 va tin duoc luu; friend-lookups tra dung contact.
- [ ] Unit: 15 handler test, test pagination, test send voi gateway fake.
- [ ] Live: gui tin vao hoi thoai test, doc lai thay tin; goi appointments va birthdays.
- [ ] Perf: messages/send p95 duoi 300 ms.
- [ ] Review: khong.

## PR-05 Service API friend-requests, agents, webhooks, operations, events, metric-advice

- [ ] Phu thuoc: PR-03.
- [ ] File: internal/serviceapi/*, internal/marketing/interfaces/http/*, internal/identity/*.
- [ ] Mot thay doi: 22 route con lai, gom webhook subscription, delivery, replay va metric-advice.
- [ ] Ket qua thay duoc: tao subscription, tao delivery gia, replay tra 200 va delivery tang attempts; friend-request preview tra dung so luong.
- [ ] Unit: 22 handler test, test chu ky webhook, test retry.
- [ ] Live: tao subscription tren preview, gui su kien, nhan delivery, replay.
- [ ] Perf: replay 100 delivery duoi 5 giay.
- [ ] Review: khong.

## PR-06 Thao tac ban be theo nick Zalo

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/channel/interfaces/http/zalo/friends_handler.go, internal/channel/application/zalo/friend_service.go, internal/channel/infrastructure/zalo/gateway_client*.go, internal/identity/*.
- [ ] Mot thay doi: 15 route find, online, recommendations, alias, requests sent, block, block-feed, access theo nick, channel access.
- [ ] Ket qua thay duoc: find tra danh sach tu gateway; alias dat va xoa; block tra 200; nick khong thuoc tenant tra 404.
- [ ] Unit: 15 handler test voi gateway fake.
- [ ] Live: tren preview voi gateway stub, goi tung route, kiem status va shape.
- [ ] Perf: find p95 duoi 400 ms vi phu thuoc gateway.
- [ ] Review: khong. Blocker: gateway-zalo phai co method tuong ung, neu khong thi tra 503.

## PR-07 Lead-pool, chia 07a va 07b

07a lam request, return, payload, note. 07b lam available-nicks, sale-noted-leads, open-chat, find-zalo.

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/customer/interfaces/http/lead_pool_handler.go, internal/customer/application/leadpool/*, internal/customer/infrastructure/postgres/lead_pool_repository.go.
- [ ] Mot thay doi: 8 route request, note, return, open-chat, payload, available-nicks, sale-noted-leads, find-zalo, dung state machine.
- [ ] Ket qua thay duoc: request lan 1 tra 200 va tao assignment; request lan 2 tra 409; return tra entry ve available.
- [ ] Unit: test transition hop le va khong hop le, test tenant.
- [ ] Live: tren preview voi 2 user, xin lead, nhan, tra, kiem distribution log.
- [ ] Perf: request p95 duoi 250 ms.
- [ ] Review: khong.

## PR-08 Lead-intake Google Sheets

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/customer/interfaces/http/lead_intake_*_handler.go, internal/customer/application/leadintake/*, internal/customer/infrastructure/postgres/lead_intake_repository.go, migration moi.
- [ ] Mot thay doi: 31 route, chia 2 commit: 8a source, sheet, settings, onboarding; 8b submission, campaign, notify.
- [ ] Ket qua thay duoc: tao source tu Sheet mau, check link, map cot, start, 1 submission thanh lead; chay lai cung row khong tao lead thu hai.
- [ ] Unit: test idempotency, test map cot, test trang thai source.
- [ ] Live: tren preview voi Sheet mau, chay het luong, doi chieu so lead.
- [ ] Perf: 100 row duoi 5 giay.
- [ ] Review: khong.

## PR-09 Media upload cho logo

- [ ] Phu thuoc: PR-01. Can quyet dinh media cua operator.
- [ ] File: internal/conversation/interfaces/http/media_handler.go, pkg/storage/*, migration neu can.
- [ ] Mot thay doi: POST /api/v1/media/upload va GET file hoat dong lai cho logo to chuc. Cac route vault giu 410 voi code on dinh.
- [ ] Ket qua thay duoc: upload anh tra 200 va URL; mo URL tra 200 image/png; route vault tra 410.
- [ ] Unit: test upload, test gioi han kich thuoc, test mime.
- [ ] Live: upload logo tren omni-web, thay logo doi.
- [ ] Perf: upload 2 MB duoi 1 giay.
- [ ] Review: co. Day la quyet dinh san pham.

## PR-10 Ops-Radar content

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/aiagent/interfaces/http/opsradar_handler.go, internal/aiagent/domain/opsradar/*, migration.
- [ ] Mot thay doi: 15 route content, staff, zalo test, sweep.
- [ ] Ket qua thay duoc: content items, groups, mentions, overview tra du lieu; digest run idempotent theo period.
- [ ] Unit: test digest idempotent, test tenant.
- [ ] Live: tren preview, nap 3 item, chay digest 2 lan, so digest khong doi.
- [ ] Perf: digest 1.000 item duoi 10 giay.
- [ ] Review: khong.

## PR-11 Object-scoring

- [ ] Phu thuoc: PR-10 (cung package).
- [ ] File: internal/aiagent/interfaces/http/objectscoring_handler.go, internal/aiagent/domain/scoring/*, migration.
- [ ] Mot thay doi: 9 route insight, report, summary, brief, lab; 2 route admin cost va cap.
- [ ] Ket qua thay duoc: insight theo contact tra score va reasons; lab run tra ket qua; vuot cap tra 409.
- [ ] Unit: test cap, test report-wrong.
- [ ] Live: chay lab voi 5 object, kiem ket qua va cost.
- [ ] Perf: lab 5 object duoi 5 giay.
- [ ] Review: khong.

## PR-12 Order-platform connections va promotions

- [ ] Phu thuoc: PR-03.
- [ ] File: internal/deal/interfaces/http/order_platform_handler.go, internal/deal/application/orderplatform/*, migration.
- [ ] Mot thay doi: 10 route connection CRUD, test, promotion, customers lookup, orders find, products/{id}.
- [ ] Ket qua thay duoc: tao connection, test tra 200 hoac 502 co ly do; promotion active tra dung.
- [ ] Unit: test connection test voi HTTP fake, test promotion window.
- [ ] Live: tao connection toi mock server, test, tao promotion, doc lai.
- [ ] Perf: test connection duoi 2 giay.
- [ ] Review: khong.

## PR-13 Notifications, automation, privacy, pancake

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/marketing/interfaces/http/notification_handler.go, campaign_ext.go, internal/identity/interfaces/http/privacy*, internal/deal/interfaces/http/orders_handler.go.
- [ ] Mot thay doi: 7 route notification, 5 route care-session, 3 route trigger/nicks quota, 3 route privacy OTP, 4 route pancake.
- [ ] Ket qua thay duoc: recipients tra danh sach that; care-session listen bat va tat; OTP gui va xac thuc.
- [ ] Unit: 22 handler test, test OTP het han.
- [ ] Live: tren preview, bat listen, gui tin, thay phien; OTP dung va sai.
- [ ] Perf: recipients p95 duoi 150 ms.
- [ ] Review: khong.

## PR-14 Tro-ly adapter va MCP

- [ ] Phu thuoc: PR-05.
- [ ] File: internal/serviceapi/interfaces/http/troly_handler.go, internal/serviceapi/interfaces/http/mcp_oauth_handler.go, internal/identity/interfaces/http/mcp_credentials.go, internal/serviceapi/domain/credential/*.
- [ ] Mot thay doi: 6 route tro-ly chuyen tiep copilot; 5 route MCP credential; 4 route .well-known.
- [ ] Ket qua thay duoc: tao session tro-ly, gui message, abort; tao credential MCP, dung no goi /mcp/v1; .well-known tra metadata dung issuer.
- [ ] Unit: test adapter map, test credential revoke, test OAuth metadata.
- [ ] Live: tao credential, goi MCP tool that, thu hoi, goi lai nhan 401.
- [ ] Perf: tro-ly message p95 duoi 2 giay vi goi LLM.
- [ ] Review: khong.

## PR-15 Telegram, public API, webhook, route le

- [ ] Phu thuoc: PR-01.
- [ ] File: internal/channel/interfaces/http/integrations/*, internal/customer/interfaces/http/public*.go, internal/deal/interfaces/http/webhook*.go.
- [ ] Mot thay doi: 27 route, chia 2 commit: (a) telegram 6, public API 6, webhook 2; (b) 13 route le gom health, status, messages/{id}, rfm preview, resend credential, egress proxy, integration logs, ai-agents sync, content session, knowledge ingest, tutorial, business-profile, order-platform products.
- [ ] Ket qua thay duoc: link-code tra ma; public contact tao duoc voi API key; webhook co chu ky tra 401 khi sai.
- [ ] Unit: test chu ky, test public auth.
- [ ] Live: tao public contact, doc lai; gui webhook sai chu ky.
- [ ] Perf: public contact tao p95 duoi 200 ms.
- [ ] Review: khong.

## PR-16 Realtime 17 su kien

- [ ] Phu thuoc: PR-06, PR-15.
- [ ] File: internal/channel/interfaces/ws/socketio_hub.go, internal/conversation/*, internal/aiagent/*.
- [ ] Mot thay doi: phat 17 su kien con thieu, giu ten va payload nhu ZaloCRM.
- [ ] Ket qua thay duoc: client socket.io nhan typing, pinned, forwarded, presence, contact:updated, external:message, message.persisted, privacy:mode-changed, zalo:duplicate, qr-expired, qr-session-dead, group-info-updated, ai-suggestion, ai-quota, appointment:reminder.
- [ ] Unit: test hub emit, test room theo tenant.
- [ ] Live: client that tren preview nhan su kien trong 2 giay.
- [ ] Perf: 100 su kien/s khong mat, p95 duoi 500 ms.
- [ ] Review: khong.

## PR-17 ETL, phien nick va dien tap cutover

- [ ] Phu thuoc: tat ca PR truoc.
- [ ] File: scripts/migration/zalocrm/*, docs/plans/2026-12-zalocrm-parity/cutover.md.
- [ ] Mot thay doi: script pg sang pg cho org, user, contact, conversation, message, tag, deal; map session zca-js sang channel_accounts.credentials; doi soat so luong.
- [ ] Ket qua thay duoc: bang doi soat in chenh lech contact, conversation, message; 3 luong E2E chay tren du lieu that.
- [ ] Unit: test map ID, test idempotent theo khoa nguon.
- [ ] Live: chay tren staging copy, doi soat, chay 3 luong E2E.
- [ ] Perf: 325.000 message duoi 30 phut.
- [ ] Review: co. Day la thay doi du lieu, operator review va chu dong chay.

## Bang evidence

Moi PR ghi mot file evidence/PR-NN-<sha>.log gom: lenh da chay, output unit, output live, so p95, va ket qua parity truoc va sau.

## Cai chua chung minh duoc

- GitHub hien tai khong co quyen admin, nen PR-01 chi co the lam gate script tren VPS 2. Chua co required check tren GitHub.
- Gateway-zalo co the thieu API friend find, online, block. PR-06 se dung lai neu thieu.
- Media la quyet dinh san pham, chua chot.
- So route ZaloCRM la dem tinh, co the lech vai route do route dung dong.
- Lane VPS 2 da chung minh duoc go build va go vet. Test tich hop can Postgres, nen PR-01 phai dung DB tam. GitHub Actions hien khong set DATABASE_URL, nen job test o do se do voi cac package integration; day la ly do phai co lane VPS 2.
