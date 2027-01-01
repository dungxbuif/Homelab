---
type: Plan
title: "Homelab credential inventory and 1Password standardization"
status: review
date: 2026-11-17
tags: [security, secrets, 1password, gitlab, swarm]
---

# Homelab credential inventory and 1Password standardization

Implementation order, file-level tasks and acceptance gates are defined in
[Homelab secrets and credential rollout](./2026-11-17-homelab-secrets-rollout.md).

## 1. Mục tiêu và phạm vi quét

1Password là nguồn sự thật duy nhất. GitLab variables, Swarm secrets và local
cache chỉ là bản phân phối có vòng đời; không phải nguồn gốc để khôi phục secret.

Audit source-only đã quét 12 repo production/ops, Git tracked files, ignored
dotenv paths, file mode, credential-like Git history paths và tài liệu Homelab.
Audit không đọc/in giá trị, không gọi 1Password/GitLab/registry/production và
không chạy target code. Vì vậy quyền vault/service-account, variable scope và
runtime attachment cần owner kiểm tra ở control plane trước khi đóng checklist.

## 2. Kết luận nhanh

| Phát hiện | Trạng thái |
|---|---|
| Nguồn sự thật được tài liệu hoá là 1Password | Có, nhưng layout cũ chưa thống nhất |
| Vault cố định | Chốt một vault `Homelab`; các vault cũ là nguồn migration cần retire an toàn |
| Local credential cache | Có ít nhất 8 dotenv ignored; tất cả quan sát được đang mode `0644` |
| Repo tracked | Chủ yếu `.env.example`; một số literal dài/ngắn phải xác nhận chỉ là dummy |
| Git history | Có credential-like changes trong Ops, Devtool, MyPocket, BDS, RelayHub, mac-ocr; chưa kết luận là secret thật |
| App CI | Nhiều alias registry; một số promotion clone đưa token vào URL/argv |
| Runtime | Trộn env, `env_file`, `/run/secrets` và `*_FILE`; chưa có contract chung |
| Migration | Một số one-shot job nhận rộng hơn credential cần thiết; MyPocket cần tách DB identity |
| Rotation | Có runbook nhưng chưa có metadata bắt buộc/expiry thống nhất cho mọi item |

## 3. Một vault cố định

| Vault | Nội dung được phép | Principal được đọc | Không được chứa |
|---|---|---|---|
| `Homelab` | Toàn bộ automation, runtime, infra, access và recovery secret; phân nhóm bằng class/tag/metadata | **Human owner only**; CI, runner và service account không có quyền vault | Secret cá nhân không thuộc Homelab; giá trị đã retire không còn lý do lưu hoạt động |

Quyết định ngày 2026-11-17: dùng một vault để giảm độ phức tạp vận hành.
`Homelab-Automation`, `Homelab-Runtime`, `Homelab-Recovery` và `Homelab Secret`
là nguồn migration legacy: chuyển từng item sang `Homelab`, xác nhận consumer,
rotate nếu cần, sau đó archive item cũ và retire vault. `Private`/`Nhà` không
được dùng cho Homelab production.

Đổi lại, tài khoản owner là một security boundary lớn: nếu bị chiếm quyền thì
mọi class secret đều chịu ảnh hưởng. Bù lại bằng MFA/passkey, recovery kit/offline
backup và nguyên tắc không cấp quyền vault cho CI. GitLab variables, Swarm
secrets và local cache chỉ nhận đúng giá trị cần dùng, không nhận quyền đọc vault.

## 4. Convention item

### 4.1 Title

```text
<class> - <app_id> - <purpose> - <environment>
```

- `class`: `automation`, `runtime`, `infra`, `backup`, `access`.
- `app_id`: ID ổn định trong ops catalog, không suy từ tên repo.
- `purpose`: `database-url`, `registry-push`, `registry-pull`, `ops-push`,
  `s3-access`, `jwt-signing`, `encryption-key`, `webhook`, `ssh-deploy`.
- `environment`: `prod`, `uat`, `dev`, `shared`, `recovery`.
- Lowercase; separator duy nhất ` - `; không ghi username, host, token prefix hay
  giá trị vào title.

Ví dụ:

```text
automation - gitlab - ops-push - prod
automation - registry - app-publish - prod
runtime - mypocket - database-url - prod
runtime - relayhub - secret-encryption-key - prod
backup - gitlab - age-private-key - recovery
```

### 4.2 Tags bắt buộc

```text
homelab
class-<automation|runtime|infra|backup|access>
app-<app_id|shared>
env-<prod|uat|dev|shared|recovery>
consumer-<gitlab|swarm|human|workstation>
lifecycle-<active|rotating|retired|breakglass>
rotation-<30d|90d|180d|365d|manual>
```

### 4.3 Template field bắt buộc

| Field | Loại | Quy tắc |
|---|---|---|
| `credential` | concealed | Giá trị chính; không đặt trong notes/custom plaintext |
| `username` | text, optional | Service account/login ID, không dùng cho token không có user |
| `app_id` | text | Khớp ops catalog |
| `environment` | text | Một giá trị chuẩn |
| `purpose` | text | Khớp title |
| `owner` | text | Người/team chịu trách nhiệm |
| `consumer` | text | Job/service cụ thể, không ghi chung “homelab” |
| `delivery_target` | text | GitLab variable, Swarm secret, file mount hoặc human-only |
| `variable_names` | text | Danh sách tên key được item cung cấp |
| `scope` | text | Repo/app/bucket/schema/operation được phép |
| `created_at` | date | ISO date |
| `last_rotated_at` | date | ISO date |
| `expires_at` | date, optional | Bắt buộc cho token có expiry |
| `rotation_days` | number/text | Khớp rotation tag |
| `status` | text | `active`, `rotating`, `retired`, `breakglass` |
| `replaces` | reference/text | Item cũ khi rotate |
| `recovery_notes` | text | Cách rotate/rollback, tuyệt đối không chứa secret |

Item template JSON chỉ được tạo trong RAM/tmp an toàn với `umask 077`, mode
`0600`, truyền qua stdin/file template cho `op item create`, rồi xoá ngay.

## 5. Cơ chế phân phối chuẩn

| Consumer | Từ 1Password tới consumer | Quy tắc |
|---|---|---|
| App build/publish CI | Owner/provisioner đồng bộ item sang masked + protected GitLab variable | App job không có `OP_SERVICE_ACCOUNT_TOKEN`; environment scope đúng job release |
| Ops promotion | Project access token riêng của `homelab-ops` → masked/protected variable | Fixed repo URL + `GIT_ASKPASS`; không token trong URL/argv/config |
| Registry publish | Credential write riêng theo repo/group cần publish | Không dùng pull credential làm fallback cho push |
| Registry deploy/runtime | Read-only pull credential tại ops/runtime | Không dùng writer cho Trivy/deploy nếu read đủ |
| Runtime app | Provisioner tạo Swarm secret versioned `<app>_<purpose>_vN` | Mount `/run/secrets`; app hỗ trợ `*_FILE`; không đưa secret vào service Env |
| Migration | Secret DB role riêng cho schema/app | One-shot task chỉ nhận secret migration; không clone toàn bộ service env/mounts |
| Workstation | `op run`/`op inject` tới safe cache | Không export toàn shell; không `set -x`; TTL và cleanup bắt buộc |
| Recovery | Human đọc trực tiếp từ item class `backup`/`access` trong `Homelab` | Không đồng bộ sang GitLab, runner hoặc VM thường trực |

## 6. Local cache được phép

### 6.1 Vị trí

Ưu tiên ephemeral:

```text
${XDG_RUNTIME_DIR}/homelab-secrets/<app_id>/<env>/
```

Persistent cache chỉ khi tool không hỗ trợ stdin/`*_FILE`:

```text
~/.local/share/homelab/secrets/<app_id>/<env>/
```

Repo-local chỉ là ngoại lệ cho development:

```text
<repo>/.secrets.local/
<repo>/.env.local
```

Production secret không được cache trong repo, kể cả đã gitignore.

### 6.2 Permission và guard

- `umask 077`; directory `0700`; file `0600`.
- File phải nằm ngoài Docker build context. Repo-local exception phải có cả
  `.gitignore` và `.dockerignore`; CI secret scan kiểm `git ls-files` và history.
- File name không chứa secret/token prefix; nội dung không được backup/sync/index.
- TTL mặc định: ephemeral hết command/session; persistent tối đa 8 giờ cho
  operator workflow, 30 phút cho production break-glass.
- Render atomically vào temp `0600`, `fsync` khi cần, rename, cleanup bằng trap.
- Không truyền secret trong argv/URL. Dùng stdin, file descriptor, `*_FILE`,
  `GIT_ASKPASS`, Docker secret hoặc masked file variable.
- `.env.example` chỉ chứa empty/placeholder; không có credential có vẻ hợp lệ.

## 7. Inventory đã quét

### 7.1 Global CI/infra

| Nhóm | Key/name quan sát | Đích chuẩn |
|---|---|---|
| Ops promotion | `HOMELAB_OPS_PUSH_TOKEN`, `HOMELAB_OPS_READ_TOKEN` đề xuất | `Homelab`, class `automation`; GitLab protected release scope |
| Registry | `CI_REGISTRY_*`, `LAB_REGISTRY_PUSH_*`, `LAB_REGISTRY_PULL_*`, `REGISTRY_USERNAME/PASSWORD`, `TRIVY_*` | `Homelab`, class `automation`; tách writer/reader/scanner |
| Runner | runner authentication token | `Homelab`, class `automation`; runner host config only |
| Deploy SSH legacy | `MACOCR_SWARM_SSH_PRIVATE_KEY`, known-hosts | Loại khỏi app CI; nếu break-glass thì class `access` |
| Infra/provider | `PVE_TOKEN_ID/SECRET`, `CF_DNS_API_TOKEN`, `PI_BACKUP_SSH_KEY` | `Homelab`, class `infra`, `automation` hoặc `backup` theo consumer |
| Backup | `RESTIC_PASSWORD_FILE`, rclone config, GitLab age private key | `Homelab`, class `backup`; human-only với age key |

### 7.2 App/runtime

| App | Credential names quan sát | Hành động chuẩn hoá |
|---|---|---|
| Homepage | Registry publish; ops push | Hai item class `automation`, không runtime secret |
| K8s Syntax | Registry publish; ops push | Bỏ credential aliases/fallback; fixed canonical registry |
| MezonHook | Registry publish; ops push | Không đưa writer vào dev/staging nếu không publish release |
| Family Tree | `DATABASE_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`; registry/ops | Item class `runtime` cho DB + S3; bỏ pull→push fallback |
| Couchloom | `POSTGRES_PASSWORD`, `MCP_AUTH_TOKEN`, `EMBEDDING_API_KEY`, CouchDB credentials | Item class `runtime` riêng; chuyển Compose env sang secret files |
| Devtool | DB, JWT/collab/authority/mutation/SSO secrets, TURN auth, AI key, S3 credentials | Tách theo component; áp dụng rotation pairs trong runbook |
| MyPocket | DB, JWT/CSRF/cookie/audit/hash, OAuth, OCR/AI, APNS, S3; registry/ops | Item class `runtime` theo component; Finance Assistant riêng |
| Finance Assistant | DB URL, assertion secret, credential encryption key, model API key | Bốn item class `runtime`; DB identity/schema grant riêng MyPocket |
| DB Management | Session/provider secret files, Drive/RustFS/Mezon files; registry/ops | Giữ `*_FILE`; một item/secret/version cho mỗi purpose |
| BDS | DB/auth/OAuth, R2, crawler DB roles, GA service account, webhook/SSH enrollment | Tách app/migration/reader/writer/crawler; SSH chỉ provisioning |
| RelayHub | Postgres, Redis, NATS, signing, encryption, APNS/FCM, object storage | Item class `runtime` theo component/provider; không Compose plaintext env |
| mac-ocr | DB/Redis/S3, native auth, notification encryption, admin/OCR/LLM/Mezon; registry/SSH | Chuyển delivery vào ops; runtime qua Swarm secret files |

### 7.3 Local files quan sát

| Path | Git | Mode quan sát | Kết luận |
|---|---|---|---|
| `bds-ngoctinh/.env` | ignored | `0644` | Di chuyển/regen từ safe cache; production không ở repo |
| `devtool/src/.env` | ignored | `0644` | Có một key trùng example; xác minh dummy trước rotate |
| `devtool/references/devtool/.env.local` | ignored | `0644` | Reference tree vẫn là leak surface |
| `devtool/references/server/.env` | ignored | `0644` | Reference tree vẫn là leak surface |
| `MyPocket/backend/.env.local` | ignored | `0644` | Di chuyển sang safe cache hoặc chmod `0600` |
| `mac-ocr/.env` | ignored | `0644` | Root dotenv cần phân loại/retire |
| `mac-ocr/omniscan/.env` | ignored | `0644` | Render từ item class `runtime` khi dùng |
| `mac-ocr/proxy/.env` | ignored | `0644` | Có một key trùng example; xác minh dummy trước rotate |

## 8. Các vấn đề ưu tiên

| ID | Vấn đề | Ưu tiên | Cách đóng |
|---|---|---|---|
| SEC-01 | Token ops nằm trong HTTPS clone URL/argv ở nhiều app | P0 | Chuyển sang fixed URL + `GIT_ASKPASS`, xoá remote/checkout sau job, kiểm log/cache |
| SEC-02 | Ops push token có write_repository rộng; app-side path guard không phải ACL | P0 | Xác minh bot/protected rules; tách bot hoặc promotion API có allowlist server-side |
| SEC-03 | Local dotenv mode `0644` và nằm trong repo trees | P0 | Inventory owner/purpose, rotate nếu thật, chuyển cache và mode `0600` |
| SEC-04 | Pull/write registry identities bị dùng chéo/fallback | P0 | Tách writer/puller/scanner, repo scope và expiry rõ |
| SEC-05 | mac-ocr app CI giữ SSH/DB/deploy authority | P0 | Chuyển promotion vào ops-only delivery contract |
| SEC-06 | MyPocket one-shot services clone rộng env/mounts; backup DSN trong argv | P0 | Secret tối thiểu per job; `_FILE`/Swarm secret; DB role riêng |
| SEC-07 | 1Password layout legacy và metadata chưa kiểm mới | P1 | Consolidate vào `Homelab`, retire vault cũ, metadata-only audit |
| SEC-08 | `.env.example`/history có literal credential-like | P1 | Xác minh dummy; rotate+purge chỉ khi thật; scanner current+history |
| SEC-09 | Runtime secret delivery không đồng nhất | P1 | App contract `*_FILE`, versioned Swarm secrets, no service Env |
| SEC-10 | Recovery items và quyền vault còn unverified | P0 | Human kiểm `restic`, rclone, age recipients và xác nhận chỉ owner đọc vault `Homelab` |

## 9. Checklist thực hiện

### T0 — inventory và containment

- [ ] Metadata-only export: vault, item title/category/tags, created/updated; không export fields.
- [ ] Map mỗi key trong §7 tới một item/owner/consumer/current location.
- [ ] Với 8 local files: xác định dummy/dev/prod mà không in giá trị.
- [ ] `chmod 0600` file còn dùng, parent directory `0700`; di chuyển production secret khỏi repo.
- [ ] Rotate ngay secret thật từng xuất hiện trong Git/log/transcript/argv; ghi event không có value.
- [ ] Không purge Git history trước khi mọi consumer đã dùng credential mới.

### T1 — tạo một vault và template

- [ ] Tạo hoặc xác nhận vault duy nhất `Homelab`; lập danh sách mọi vault legacy.
- [ ] Tạo item `meta - vault - conventions - shared` trong `Homelab`.
- [ ] Tạo custom templates cho token, login, key/document và app runtime bundle.
- [ ] Enforce title/tags/fields bằng metadata linter; item thiếu owner/expiry không được activate.
- [ ] Không cấp quyền `Homelab` cho service account; app CI/runner không có 1Password service token.
- [ ] Migrate từng item, xác minh consumer và rotate nếu cần trước khi retire bản/vault cũ.

### T2 — CI credentials

- [ ] Tách registry writer, puller và scanner; bỏ aliases/fallback cũ.
- [ ] Chuyển mọi ops promotion clone sang `GIT_ASKPASS` và fixed repo URL.
- [ ] Xác minh masked/protected/file type/environment scope của GitLab variables.
- [ ] Xác minh protected source `prod-*`, receipt `*-prod-*`, runner/project assignment.
- [ ] Chuyển mac-ocr direct SSH deploy sang `homelab-ops`.

### T3 — runtime và migration

- [ ] Mỗi app có manifest `secrets` khai `item_ref`, variable, Swarm name, consumer và rotation.
- [ ] Chuyển env secret sang `/run/secrets` + `*_FILE`; giữ config không nhạy cảm ở env.
- [ ] Tách runtime DB role và migration DB role; migration chỉ nhận schema cần thiết.
- [ ] MyPocket/Finance Assistant có DB identities riêng; không chỉ đổi `search_path`.
- [ ] Backup/migration không truyền DSN/token trong argv/log.

### T4 — local cache và guardrails

- [ ] Tạo helper render cache với `umask 077`, atomic write, TTL, trap cleanup.
- [ ] Thêm `.secrets.local/`, `.env.local`, credential extensions vào `.gitignore` và `.dockerignore` mọi repo.
- [ ] Secret scan current tracked files + ignored-file inventory + Git history metadata.
- [ ] CI fail nếu credential-like value nằm trong tracked example/docs/image context.
- [ ] Pre-commit chỉ báo rule/path/line; không in matched value.

### T5 — rotation và verification

- [ ] Rotation drill: new item/version → new GitLab/Swarm consumer → health → revoke old.
- [ ] Kiểm revoked token không còn dùng trong runner cache/worktree/Docker auth config.
- [ ] Recovery drill đọc được backup bằng human-only vault, không đưa key vào CI.
- [ ] Quarterly review: active/retired items, expiry, GitLab tokens, service accounts, SSH keys.
- [ ] Đóng item và vault legacy chỉ sau khi consumer inventory bằng 0.

## 10. Definition of done

- Mọi credential có đúng một item active trong vault `Homelab`.
- Mọi item có owner, consumer, scope, environment, rotation và lifecycle metadata.
- Không production secret trong repo tree, service Env, argv, URL, logs hoặc artifacts.
- CI chỉ nhận credential tối thiểu cho job; deploy authority chỉ tồn tại ở ops runner.
- Runtime/migration dùng versioned Swarm secret files và identity riêng.
- Local cache nằm đúng safe path, `0700/0600`, TTL và không Git/Docker context.
- Metadata audit, rotation drill và recovery drill đều có receipt không chứa value.
