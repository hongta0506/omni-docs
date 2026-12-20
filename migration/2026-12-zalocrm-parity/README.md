# Ke hoach parity ZaloCRM cho omni-core

Muc tieu: dua 205 route thieu va 75 route stub cua ZaloCRM sang omni-core bang Go, theo thu tu intent, spec, plan, implement.

- 00-intent.md: muc tieu, dinh nghia hoan thanh, khong lam, rang buoc, cau hoi mo.
- 01-spec.md: contract, tenant, quyen, domain model, acceptance criteria, test seam, ngan sach.
- 02-plan.md: 17 PR, do thi phu thuoc, checkbox unit/live/perf cho tung PR.
- 03-implement.md: runbook nhanh, gate local, gate VPS 2, preview lane, evidence, review, rollback.

Baseline 2026-12-08, staging 580d8505: 684 route ZaloCRM, 404 that, 75 stub, 205 thieu.

- Manifest route: docs/omni-gap-routes-2026-12-08.csv (trong repo Zalo CRM).
- Bao cao doi chieu: docs/so-sanh-zalocrm-va-omni-core-2026-12-08.md (trong repo Zalo CRM).

## Da kiem chung tren VPS 2 (2026-12-08)

- git archive staging 580d8505, chay trong docker tren VPS 2: go build va go vet dat.
- go test toan bo khong co DB thi do o internal/deal/infrastructure/postgres vi thieu DATABASE_URL.
- Dung postgres:16-alpine tam, chay go run ./cmd/migrate up: 6,3 giay, version 169.
- go test -race cho internal/deal/infrastructure/postgres voi golang:1.26-bookworm va DB tam: dat.
- golang:alpine khong chay duoc -race vi thieu cgo, nen lane dung bookworm.
- Full suite -race: 1 package do la channel/infrastructure/zalo vi lane chi set DATABASE_URL. Package nay doc OMNI_TEST_DATABASE_URL. Chay lai package voi ca hai bien: dat. PR-01 phai export ca hai.

## Quyet dinh da chot

- Contract theo ZaloCRM, khong theo omni-web.
- Manifest la nguon su that, parity tool chay trong CI.
- Route table va quyen lam truoc khi port hang loat.
- Khong tra 200 gia cho route trong pham vi.
- CI chay tren VPS 2 bang script cho toi khi co self-hosted runner.

## Cau hoi cho operator

1. Media: bo han thu vien, hay dung lai? Anh huong PR-09.
2. Co ai co quyen admin GitHub de dang ky runner VPS 2 khong?
3. gateway-zalo da co API friend find, online, block chua?
4. Uu tien nao truoc neu phai cat: Service API hay lead-intake?
