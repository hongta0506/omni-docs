# Đồng bộ GitHub ⇄ GitLab cho `omni-core`

> Đo ngày **2026-11-18**. Nguồn sự thật: GitHub `hongta0506/omni-core`. GitLab `hong.taxuan/omni-core` **không nhận
> merge** — chỉ là bản phản chiếu một chiều **GitHub → GitLab**.

## Kết quả đã thực hiện — 2026-11-18

Bước 0–2 đã chạy xong. **Không force push, không viết lại lịch sử**: cả hai nhánh GitLab đều được fast-forward từ chính
commit cũ của nó, nên 24 commit `staging` và 2 commit `main` vẫn là tổ tiên (ancestor) — không mất commit nào.

| Ref | Trước | Sau | Tree so với GitHub |
|---|---|---|---|
| GitLab `main` | `3483aa68` | `10878759` | **TRÙNG** `origin/main` `783d101c` |
| GitLab `staging` | `160ebf18` | `6b300087` | **TRÙNG** `origin/staging` `4d3148bc` |

- Route API hai bên staging: **1.148 = 1.148, lệch 0 route**.
- Cả hai lần push đều `-o ci.skip`; pipeline GitLab tương ứng ở trạng thái **skipped** → không deploy.
- Backup trước khi đụng: `/mnt/data/backups/omni-core/omni-core-gitlab-2026-11-18.bundle` (88 MB, 368 ref),
  `gitlab-refs-2026-11-18.txt`, `gitlab-only-commits.txt` (27 commit ghi lại trước khi sync).
- GitLab `staging` đã được một agent khác merge GitHub staging vào lúc 09:50 (`160ebf18`, 19 conflict resolve theo phía
  GitHub) nhưng còn lệch 8 file, trong đó **2 file production**: `internal/conversation/infrastructure/session/session_repository.go`
  và `internal/customer/interfaces/http/rfm_handler.go`. Commit `6b300087` đóng nốt khoảng đó.
- 6 commit trước đây chỉ có ở máy local đã đẩy lên **GitHub**: `fix/zalo-outbound-echo-dedupe` @ `3165bde3`.

### Vì sao không dùng force push

`--force-with-lease` sẽ **xoá** 24 + 2 commit khỏi nhánh (dù vẫn nằm trong backup). Cách đã dùng: `git read-tree -u
--reset <tree GitHub>` trên worktree đặt tại commit GitLab, rồi commit với parent là chính commit đó → cây code bằng
GitHub, lịch sử GitLab giữ nguyên, push là fast-forward nên **không cần mở khoá `main`** và `allow_force_push` vẫn `false`.

Lệnh thực tế đã chạy (thay cho §4 dưới đây):

```bash
git worktree add /tmp/gl-main --detach refs/remotes/gitlab/main
cd /tmp/gl-main && git read-tree -u --reset refs/remotes/origin/main
git commit -m "sync(main): make GitLab main byte-identical to GitHub main"
git push -o ci.skip gitlab HEAD:refs/heads/main      # fast-forward, không force
```

### Còn lại

1. **Một deployer duy nhất** — PR #1835 đặt `build-and-push` của GitLab thành `when: manual`. Cần xác nhận
   `/opt/omni/deploy-staging.sh` trên server kéo image từ đâu để chốt một đường.
2. **Một lần deploy** để runtime bằng code hiện tại — hai nhánh đã giống nhau nên chỉ cần chạy một lần.
3. **`origin/main` chậm 99 commit so với `origin/staging`** — muốn API của `main` cũng bằng staging thì promote
   `staging → main` bằng PR trên GitHub, không phải việc của mirror.

## 0. Hiện trạng đo được (trước khi đồng bộ)

| Hạng mục | GitHub | GitLab |
|---|---|---|
| `main` | `783d101c` — 1.283 commit, 2026-11-16 | `3483aa68` — 9 commit, 2026-11-05 |
| Quan hệ | merge-base `e6ae2d81`; GitHub hơn **1.276** | GitLab hơn **2** (`9c1efe41` fix #506 + merge) |
| `staging` | `1569d2e5` — hơn **113** | `11f08fd1` — hơn **24** (CI + security fixes) |
| Số nhánh | **787** | **327** |
| Nhánh chỉ có một bên | 657 | 197 |
| Cùng tên cùng SHA | — | 125 |
| Cùng tên **lệch** SHA | 5: `main`, `staging`, 3 nhánh feature |
| Pull mirror | — | **không có** (`/mirror/pull` → 403; không phải Premium) |
| `main` bảo vệ | PR bắt buộc | push/merge = Maintainers, **`allow_force_push: false`** |
| Push vào `main`/`staging` | — | **chạy `.gitlab-ci.yml` → build image → POST `workplace.stonekitlabs.com/deploy`** |

### Commit có nội dung chưa nằm trên GitHub `main`

So bằng `git patch-id` (không phải so SHA — nên bắt được cả trường hợp đã squash):

- 230 commit (no-merge) bên GitLab không có trong lịch sử GitHub `main`
- trong đó **99** commit có patch **không tồn tại** trên GitHub `main`
- phân bố: 2026-09: 12 · 2026-10: 62 · 2026-11: 25

99 là **cận trên**, không phải "99 commit bị mất": một số đã được làm lại trên GitHub theo cách khác (ví dụ nhóm
recall có #537/#541/#1381/#1357 trên GitHub). Phải soi từng cái, không được đoán.

Nhóm **mới nhất và chắc chắn đáng cứu** (đều nằm trên GitLab `staging`):

| Commit | Nội dung |
|---|---|
| `eebe5e2b` | `fix(ci)`: chạy 30 database test thay vì skip |
| `e31aa1d6` | `fix(seeds)`: guard từng row seed, không trả 200 khi wiring lỗi |
| `ca33f7c3` | `fix(conversation)`: chuẩn hoá reaction emoji theo channel (#1654) |
| `fff4887d` | `fix(ws)`: nhận object-form auth payload ở Socket.IO handshake (#1655) |
| `0117c866` | `fix(ci)`: staging deploy webhook gửi JSON hỏng và nuốt lỗi (#12) |
| `7f062382` | `fix(release)`: mang 6 security fix còn thiếu sang GitLab staging (#11) |
| `9ab55470` | `fix(ci)`: route deploy webhook qua Nginx (#5) |
| `9c1efe41` | `fix(conversation)`: tách delete local khỏi thu hồi tin qua gateway (#506) |

## 1. Thứ tự bắt buộc

```
0. Đóng băng + sao lưu      (không ai push GitLab)
1. Cứu việc chỉ có trên GitLab  → port sang GitHub (PR)
2. Căn một lần: GitHub → GitLab (force, có lease)
3. Tự động hoá đồng bộ một chiều + khoá GitLab
```

Không được đảo thứ tự: bước 2 mà chạy trước bước 1 là **xoá mất** 2 commit `main` và 24 commit `staging` của GitLab.

## 2. Bước 0 — Đóng băng và sao lưu

```bash
# Sao lưu toàn bộ ref của GitLab trước khi làm bất cứ điều gì
git clone --mirror https://gitlab.com/hong.taxuan/omni-core.git /backup/omni-core-gitlab.git
git -C /backup/omni-core-gitlab bundle create /backup/omni-core-gitlab-$(date +%F).bundle --all
ls -lh /backup/omni-core-gitlab-*.bundle
```

Ghi lại danh sách nhánh để đối chiếu sau:

```bash
git -C /backup/omni-core-gitlab for-each-ref --format='%(refname:short) %(objectname)' > /backup/gitlab-refs.txt
wc -l /backup/gitlab-refs.txt
```

## 3. Bước 1 — Cứu việc chỉ có trên GitLab

Không cherry-pick hàng loạt: đã thử, **conflict ngay** (ví dụ `9c1efe41` lên GitHub `main` conflict ở `.air.toml`,
`.env.example`, `AGENTS.md`, `cmd/server/main.go`; `eebe5e2b` lên GitHub `staging` conflict ở
`.github/workflows/verify-pr.yml`). Lý do: GitLab nhánh cũ dựa trên base từ 05/11.

Quy trình cho từng commit:

```bash
cd /mnt/data/Company/Admatrix/omni-core-clean
git fetch origin && git fetch gitlab

# 1) xem nội dung thật của commit
git show 9c1efe41 --stat
git show 9c1efe41

# 2) kiểm tra nội dung đó đã có trên GitHub chưa (theo patch, không theo SHA)
git log -p --no-merges origin/main | git patch-id --stable | grep "$(git show 9c1efe41 | git patch-id --stable | cut -d' ' -f1)"

# 3) nếu chưa có → làm lại trên GitHub, đúng nhánh mới
git worktree add ../core-fix -b fix/506-recall-vs-delete origin/main
#    sửa tay theo nội dung commit gốc, rồi:
cd ../core-fix && go build ./... && go test ./internal/conversation/...
git commit -am "fix(conversation): isolate local delete from gateway message revocation (#506)"
git push -u origin fix/506-recall-vs-delete      # PR trên GitHub
```

Với 8 commit CI/security ở bảng trên: **port hết**, vì chúng là hạ tầng kiểm thử và bảo mật, không phải refactor.
Với 62 commit tháng 10 và 12 commit tháng 9: soi theo nhóm, phần lớn đã được làm lại trên GitHub; chỉ port cái còn thiếu.

Điều kiện thoát bước 1: mọi commit trong bảng trên **không còn** nằm trong danh sách `patch-id` thiếu.

## 4. Bước 2 — Căn một lần (GitHub → GitLab)

`main` đang bảo vệ và **cấm force push**, nên phải mở khoá tạm thời. Làm bằng API (owner level 50):

```bash
GL="https://gitlab.com/api/v4/projects/hong.taxuan%2Fomni-core"
TOK="$GITLAB_TOKEN"

# 1) mở khoá main
curl -sS --request DELETE --header "PRIVATE-TOKEN: $TOK" "$GL/protected_branches/main"

# 2) đẩy GitHub main lên GitLab main, KHÔNG chạy CI (nếu không sẽ deploy staging)
git fetch origin && git fetch gitlab
git push --force-with-lease=main:$(git rev-parse gitlab/main) \
        -o ci.skip gitlab origin/main:refs/heads/main

# 3) khoá lại, giữ nguyên chính sách cũ
curl -sS --request POST --header "PRIVATE-TOKEN: $TOK" \
  --data "name=main&push_access_level=40&merge_access_level=40&allow_force_push=false" \
  "$GL/protected_branches"
```

`staging` **không** bảo vệ, nhưng cũng phải `-o ci.skip`:

```bash
git push --force-with-lease=staging:$(git rev-parse gitlab/staging) \
        -o ci.skip gitlab origin/staging:refs/heads/staging
```

Kiểm tra sau khi đẩy:

```bash
git ls-remote --heads gitlab main staging   # phải trùng SHA với origin
```

### Vì sao `-o ci.skip` là bắt buộc

`.gitlab-ci.yml` chạy `build-and-push` khi `CI_COMMIT_BRANCH` là `main` hoặc `staging`, và job đó **POST tới
`https://workplace.stonekitlabs.com/deploy`**. Đồng bộ mà không skip là vô tình deploy lại server staging.

> Kèm một phát hiện: token `omni-staging-deploy-secret` đang nằm thẳng trong `.gitlab-ci.yml`. Nên chuyển thành CI
> variable (masked) và đổi giá trị, vì file này nằm trong lịch sử cả hai remote.

## 5. Bước 3 — Đồng bộ về sau (một chiều, tự động)

Script đặt trong repo GitHub, chạy tay hoặc theo lịch:

```bash
#!/usr/bin/env bash
# scripts/sync-gitlab.sh — đẩy main + staging từ GitHub sang GitLab, không chạy CI.
set -euo pipefail

REMOTE="${REMOTE:-gitlab}"
for BR in main staging; do
  git fetch -q origin "$BR"
  WANT=$(git rev-parse "origin/$BR")
  HAVE=$(git ls-remote --heads "$REMOTE" "refs/heads/$BR" | cut -f1)
  if [ "$WANT" = "$HAVE" ]; then
    echo "$BR: đã đồng bộ ($WANT)"
    continue
  fi
  echo "$BR: $HAVE -> $WANT"
  git push --force-with-lease="$BR:$HAVE" -o ci.skip "$REMOTE" "origin/$BR:refs/heads/$BR"
done
```

Luật của script: chỉ `main` và `staging`, chỉ một chiều, luôn `--force-with-lease` (không bao giờ `--force` trần), luôn
`-o ci.skip`.

### Tự động bằng GitHub Actions

```yaml
# .github/workflows/sync-gitlab.yml
name: sync-gitlab
on:
  push:
    branches: [main, staging]
  workflow_dispatch:
jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: push to GitLab
        env:
          GITLAB_TOKEN: ${{ secrets.GITLAB_SYNC_TOKEN }}
        run: |
          git remote add gitlab "https://oauth2:${GITLAB_TOKEN}@gitlab.com/hong.taxuan/omni-core.git"
          bash scripts/sync-gitlab.sh
```

Cần thêm secret `GITLAB_SYNC_TOKEN` (project access token, scope `write_repository`) vào GitHub repo.

## 6. Bước 4 — Khoá GitLab lại để không tái phát

| Việc | Cách |
|---|---|
| `staging` cũng phải bảo vệ | `POST /protected_branches` với `name=staging&push_access_level=0&merge_access_level=0` (0 = No one) |
| Không ai merge trên GitLab | tắt MR: project setting `merge_requests_access_level=disabled`, hoặc archive project |
| Dọn 197 nhánh chỉ có trên GitLab | xoá **sau** khi bước 1 xong: `git push gitlab --delete <branch>` cho từng cái; giữ lại `main`, `staging` |
| Nhánh lạc của agent | `git push gitlab --delete docs/storefront-catalog-audit` (nhánh audit của tao lỡ đẩy lên GitLab; chỉ nên có trên GitHub) |

Archive là cách chắc nhất: `POST /projects/:id/archive` — GitLab thành read-only tuyệt đối, muốn mở lại phải unarchive.
Đổi lại: không xem/merge MR trên GitLab được nữa. Nếu vẫn muốn GitLab dùng để mirror + xem code thì dùng protected
branch `push_access_level=0`, đừng archive.

## 7. Việc còn treo ở máy local

Worktree `/mnt/data/Company/Admatrix/omni-core-clean` đang ở nhánh `fix/zalo-outbound-echo-dedupe`, **6 commit không
tồn tại trên bất kỳ remote nào**:

```
3165bde3 fix(channel): reconcile history writes against the legacy sender vocabulary
191acbb5 chore(compose): load .env and cache Go modules across container recreates
5b2ce050 feat(channel/zalo): page old-message backfill instead of only the newest batch
7954bb75 test(channel): stop the save integration test from truncating a shared database
341dc35f fix(channel/zalo): reconcile outbound echo instead of inserting a second message row
bf27e5b3 feat(customer): archive and unarchive customer-lists, plus PATCH
```

Cộng thêm file chưa commit (`cmd/server/adapters/channel_conversation_adapter.go`, test của nó, `go.mod`,
`internal/channel/infrastructure/postgres/*.go`). Phải push lên **GitHub** trước khi làm bước 2, nếu không 6 commit này
sẽ nằm ngoài lịch sử và dễ mất khi dọn máy.

## 8. Checklist

- [ ] Bước 0: có bundle backup + `gitlab-refs.txt`
- [ ] Bước 1: 8 commit CI/security đã port và merge trên GitHub; 74 commit cũ đã phân loại (port hoặc xác nhận superseded)
- [ ] 6 commit local của worktree đã lên GitHub
- [ ] Bước 2: `git ls-remote --heads gitlab main staging` trùng `origin/main`, `origin/staging`
- [ ] Không pipeline GitLab nào chạy trong lúc đồng bộ (`-o ci.skip`)
- [ ] Bước 3: secret `GITLAB_SYNC_TOKEN` + workflow sync chạy xanh một lần
- [ ] Bước 4: `staging` bảo vệ `push_access_level=0`; nhánh lạc đã xoá; GitLab không còn MR
- [ ] Token `omni-staging-deploy-secret` đã chuyển thành CI variable và đổi giá trị

## Tự động hoá — `scripts/sync-gitlab.sh` (2026-11-19)

Đồng bộ tay mỗi lần một kiểu nên lịch sử GitLab trôi: cứ mỗi lượt sync lại sinh một merge commit
mới, hai bên **cùng cây code nhưng khác SHA**, và mỗi lần như vậy GitLab lại chạy một pipeline
thất bại (đo được: 4 pipeline `failed` liên tiếp trên `staging`).

Script thay việc làm tay đó, và chỉ làm đúng một việc: **GitHub → GitLab, chỉ `main` và `staging`**.

```bash
scripts/sync-gitlab.sh                 # đồng bộ main + staging
scripts/sync-gitlab.sh staging         # chỉ nhánh được nêu
scripts/sync-gitlab.sh --dry-run       # in kế hoạch, không push
scripts/sync-gitlab.sh --allow-rewind  # cho phép bỏ commit chỉ có trên GitLab
```

### Ba thứ nó không được phép làm

| Điều | Vì sao |
|---|---|
| `--force` trần | chỉ `--force-with-lease=<branch>:<sha>` — lease nêu đúng object mà ta tin remote đang giữ, nên push chen ngang giữa lúc fetch và lúc push sẽ **thất bại** thay vì ghi đè |
| push khi lịch sử phân kỳ | GitLab có commit mà GitHub không có ⇒ dừng, exit 1. Muốn bỏ thì phải nói rõ `--allow-rewind` |
| push mà không có `-o ci.skip` | `.gitlab-ci.yml` deploy khi có push; mirror push mà thiếu cờ này là deploy hai lần cho cùng một commit |

### Đo được hôm nay

```
$ ./scripts/sync-gitlab.sh staging --allow-rewind
staging  rewind af0aaf6c -> 7e37aaae (--allow-rewind), dropping up to 45 commit(s)
staging  pushed 7e37aaae with lease staging:af0aaf6c7033de0026cc4ff8ae4ac630b58a023e
summary: 0 in sync, 1 pushed, 0 refused          exit=0

$ ./scripts/sync-gitlab.sh staging
staging  already in sync at 7e37aaae
summary: 1 in sync, 0 pushed, 0 refused           exit=0
```

- Hai bên giờ **cùng SHA**, không chỉ cùng cây: `github=7e37aaae gitlab=7e37aaae`.
- 45 commit bị bỏ là các merge commit do sync tay sinh ra; cây code hai bên đã trùng **trước khi**
  rewind (`git diff origin/staging gitlab/staging` rỗng), nên không mất nội dung nào.
- Push đó tạo pipeline `3085880704` ở trạng thái **skipped** ⇒ `-o ci.skip` có tác dụng thật.
- `main` vẫn bị **từ chối**: `gitlab/main` có 3 commit không có trên GitHub, và `main` đang đặt
  `allow_force_push=false`. Đó là việc của bước rescue, không phải của mirror.
- Test cục bộ trên một bare repo đóng vai GitLab: lần đầu tạo nhánh, lần hai "already in sync",
  chèn commit lạ vào mirror ⇒ từ chối và **không đổi ref**, `--allow-rewind` mới đẩy, và
  `pre-receive` của remote ghi lại đúng `GIT_PUSH_OPTION_0=ci.skip`.

### Trong CI

`.github/workflows/sync-gitlab.yml` chạy script khi push lên `main`/`staging` và qua
`workflow_dispatch`, dùng secret `GITLAB_SYNC_TOKEN` (project access token, scope
`write_repository`). Bước cuối so `git ls-remote --heads gitlab` với `origin` cho từng nhánh —
workflow xanh nghĩa là **SHA hai bên bằng nhau**, không phải "script chạy không lỗi".

Job này **opt-in** bằng biến `GITLAB_SYNC_ENABLED=true`, không phải bật sẵn bằng secret. Lý do
đo được: khi token chưa tồn tại, mỗi lần push lên `staging` là một job đỏ, và hai lần liên tiếp
(`ebaffe6c`, `eb2ca907`) đã đỏ đúng như vậy với thông báo `GITLAB_SYNC_TOKEN is not set`. Một
job đỏ vì lý do không ai định sửa là một job người ta học cách bỏ qua. Chưa bật thì nó **skipped**
(trung tính, không giả xanh); bật rồi mà thiếu token thì vẫn **fail**, vì mirror im lặng thành
công chính là kiểu hỏng mà cả script này được viết ra để chặn.
