# Implement: runbook cho owner tung PR

## 0. Truoc khi bat dau

Doc 00-intent.md, 01-spec.md, 02-plan.md. Chay lai baseline parity va ghi so. Chon mot PR trong plan, khong lam hai PR cung package cung luc.

## 1. Nhanh va worktree

- Base la staging tai commit dang chay tren VPS 2. Luc lap ke hoach la 580d8505.
- Khong branch tu main. Khong branch tu nhanh cua nguoi khac.
- Ten nhanh: feat/<PR>-<slug>, vi du feat/03-service-api-contacts.
- Moi PR mot worktree:

    git fetch origin staging
    git worktree add ../omni-pr-03 -b feat/03-service-api-contacts origin/staging

- Khong commit vao worktree cua PR khac. Khong force push nhanh khong phai cua minh.

## 2. Gate local

Chay truoc moi lan push:

    go mod verify
    go build ./...
    go vet ./...
    go test -race ./...
    bash scripts/ci/verify_agents_rules.sh origin/staging
    go run ./tools/parity

Tat ca phai xanh. Khong push khi con do.

## 3. Gate VPS 2

Day la gate bat buoc. Khong tin ket qua tren may Mac.

    bash scripts/ci/vps2.sh <branch>

Script lam bon viec:

1. git archive nhanh, scp sang VPS 2 vao /tmp/omni-ci/<sha>.
2. Dung container postgres:16-alpine ten omni-ci-pg, DB omni_ci, port 55432.
3. Chay docker golang:1.26-bookworm voi cache module /tmp/omni-ci/gomod, env CGO_ENABLED=1, DATABASE_URL va OMNI_TEST_DATABASE_URL cung tro ve omni-ci-pg. Dung bookworm vi -race can cgo; golang:alpine thieu gcc.
4. Chay go run ./cmd/migrate up, go build, go vet, go test -race, go run ./tools/parity.
5. Xoa container DB, ghi log ve docs/plans/2026-12-zalocrm-parity/evidence/PR-NN-<sha>.log va tra exit code.

Quy tac:

- PR khong duoc mo ready khi thieu log VPS 2.
- Root chay lai script tai head truoc khi merge. Log phai trung head.
- Hien tai GitHub khong co quyen admin nen chua dang ky duoc self-hosted runner. Gate la script, khong phai required check. Khi co runner, doi runs-on thanh [self-hosted, vps2].

## 4. Preview lane cho live box

Live box chay tren VPS 2, khong chay tren may Mac, khong dung DB staging.

    bash scripts/ci/preview.sh <branch> up
    bash scripts/ci/preview.sh <branch> seed
    bash scripts/ci/preview.sh <branch> curl <script>
    bash scripts/ci/preview.sh <branch> down

- Container ten omni-preview, port 18080, DB omni_parity.
- Bien moi truong: ZALO_GATEWAY_DRIVER=stub, AUTOMATION_STUB_MODE=true. Khong gui tin that ra Zalo.
- Seed tao tenant test, 2 user, 2 vai tro, 10.000 contact, 1.000 hoi thoai.
- Moi lan up phai down truoc. Khong de container chay qua dem.

## 5. Evidence

Moi PR mot file evidence/PR-NN-<sha>.log. Noi dung:

    PR: 03
    Head: <sha>
    Unit: go test -race ./internal/serviceapi/... -> PASS
    VPS2: scripts/ci/vps2.sh feat/03-... -> PASS (log attached)
    Live: <lenh curl, output tom tat, ket qua pass>
    Perf: p95 GET /api/service/v1/contacts = 120 ms (budget 150)
    Parity: missing 205 -> 190, stub 75 -> 75

Khong dan log dai vao PR body. Link file.

## 6. PR va review

- Tieu de: type(scope): subject. Vi du feat(serviceapi): add contacts service contract.
- Body 40 dong, heading theo thu tu: Why, What changed, Scope, Tradeoffs, Blast Radius, Verification. Bo heading rong.
- PR mo ready, khong draft.
- PR can operator review truoc merge: PR-02 (auth), PR-09 (media), PR-17 (du lieu).
- Merge squash vao staging, xoa nhanh.
- Sau merge, staging tu deploy. Kiem /healthz va route moi truoc khi dong issue.

## 7. Rollback

- Revert commit tren staging. Migration co down.
- Khong sua nong tren image prod. Cat nhanh moi tu revision dang chay theo CLAUDE.md.
- Neu route moi lam hong route cu, revert ca PR, khong hotfix chen giua.

## 8. Khong duoc cham

- Response cua route dang co. Khong doi field, khong doi status.
- Media vault ngoai pham vi PR-09.
- .env, secret, token tren VPS.
- Storefront, webchat, WhatsApp, Line.
- Du lieu staging. Moi thu nghiem tren omni_parity.

## 9. Dinh nghia xong cho mot PR

- [ ] Unit box xanh, co test moi.
- [ ] Live box tren preview lane, co output.
- [ ] Perf box co so p95 va budget.
- [ ] Parity khong tang missing, khong tang stub.
- [ ] Evidence file day du.
- [ ] PR body du 6 heading, duoi 40 dong.
- [ ] Review gate neu PR nam trong danh sach.

## 10. Lich thi hanh

- Tuan 1: PR-01, PR-02a, PR-02b.
- Tuan 2-4: PR-03, PR-04, PR-05.
- Tuan 4-6: PR-06, PR-07, PR-08.
- Tuan 6-8: PR-09, PR-10, PR-11, PR-12, PR-13.
- Tuan 8-10: PR-14, PR-15, PR-16.
- Tuan 10 tro di: PR-17 va dien tap cutover.

Moi tuan chay lai parity va cap nhat so vao README.
