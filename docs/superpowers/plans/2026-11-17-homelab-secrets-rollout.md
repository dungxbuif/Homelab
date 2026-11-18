---
type: Plan
title: "Homelab secrets and credential rollout"
status: proposed
date: 2026-11-17
tags: [security, secrets, 1password, gitlab, registry, swarm, migration]
---

# Homelab Secrets and Credential Rollout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Chuẩn hoá toàn bộ credential của Homelab vào một vault `Homelab`, phân phối quyền tối thiểu tới GitLab và Swarm, loại secret khỏi repo/argv/log, và tạo được bằng chứng rotation/recovery không chứa giá trị bí mật.

**Architecture:** 1Password vault `Homelab` là source of truth và chỉ human owner đọc trực tiếp. Repo `homelab-ops` giữ catalog metadata/reference không có giá trị; operator materialize từng credential được duyệt sang masked/protected GitLab variable hoặc versioned Swarm secret. App CI, runner và service account không nhận token đọc vault.

**Tech Stack:** 1Password CLI, GitLab CI/API, Docker Registry, Docker Swarm secrets, Python/YAML/JSON Schema trong `homelab-ops`, shell/Ansible enrollment hiện có.

**Spec:** [Credential inventory and design](./2026-11-17-homelab-secrets-standardization.md), [1Password standard](../../standards/secrets-1password.md), [frozen CI/CD contract](../../standards/ci-cd-runner-contract.md), [build and delivery plan](./2026-11-17-lab-cicd-build-delivery.md).

## Global Constraints

- Chỉ dùng một 1Password vault tên `Homelab`; các vault Homelab khác là nguồn migration tạm thời.
- Vault `Homelab` chỉ human owner được đọc; không cấp `OP_SERVICE_ACCOUNT_TOKEN` cho GitLab, runner hoặc workload.
- Không đọc/in secret trong audit, receipt, log, issue, tài liệu hoặc output kiểm tra.
- GitLab variables chứa secret phải masked, protected và environment-scoped; config không bí mật mới được đặt ở group level rộng.
- Runtime/migration secret dùng versioned Swarm secret và file mount; không đặt secret trong service environment hoặc process argv.
- App runtime DB role và migration DB role là hai identity riêng; migration chỉ nhận secret và network cần thiết.
- Không thêm unit/integration/E2E test vào CI theo quyết định owner. Verification của plan chỉ gồm schema/lint/dry-run, metadata, auth smoke, release/deploy/health/recovery receipt.
- Không xoá vault/item/token/image/secret version cũ trước khi consumer mới được xác minh và rollback window kết thúc.
- Giữ nguyên frozen release contract: một source tag `prod-<semver>`, immutable digest, ops-only production delivery.

### Current bootstrap credential reference (metadata only)

| Variable | 1Password item | Field | Consumer | Scope | Status | Expiry |
|---|---|---|---|---|---|---|
| `GITLAB_BOOTSTRAP_TOKEN` | `automation - gitlab - bootstrap-api - shared` | `credential` | workstation / clean-instance bootstrap script | GitLab API bootstrap only; never a CI variable | active | 2027-11-18 (provider-enforced maximum) |

The value is stored only in 1Password and is intentionally absent from this
plan, Git, shell history, CI variables and receipts. The item is currently in
the human-only legacy vault `Homelab Secret` because that is the available
owner vault; migrate it to the target `Homelab` vault when that vault is
created, then verify the bootstrap consumer before retiring the legacy item.
The bootstrap token is not a long-term automation identity and must be revoked
after clean-instance setup and replacement credentials are verified.

## Review Focus

- Một app bị compromise không được dùng credential của app khác hoặc ghi tuỳ ý vào `homelab-ops`.
- Migration/backup/preflight không được clone toàn bộ env, mounts hoặc secret của API service.
- Credential đã rotate phải bị revoke tại issuer và bị xoá khỏi runner workspace, Docker auth, cache và Swarm attachment cũ.
- Mất VM100 vẫn phải restore được bằng recovery material nằm ngoài host; receipt không chứa key.
- Retry enrollment/release phải idempotent: không overwrite secret đang hoạt động, không mất rollback version và không in value khi lỗi.

---

## Thứ tự và gate triển khai

| Task | Phạm vi | Phụ thuộc | Gate hoàn thành |
|---|---|---|---|
| 0 | Freeze, inventory, containment | Không | Có manifest metadata đầy đủ; P0 exposure được contain/rotate |
| 1 | Một vault `Homelab` | Task 0 | Mỗi credential có đúng một item active; vault cũ không còn consumer |
| 2 | Catalog và policy-as-code | Task 0 | Schema/linter chặn item/reference sai mà không đọc value |
| 3 | GitLab variables và token | Tasks 1–2 | Mỗi variable có owner/scope/protection/expiry; không còn token alias thừa |
| 4 | Registry, promotion và runner | Task 3 | Push/pull/ops/runner identities tách biệt; workspace cleanup có receipt |
| 5 | Swarm runtime và migration | Tasks 1–2 | Secret file/version/attachment đúng; migration authority tối thiểu |
| 6 | Local cache và scanner | Task 2 | Không prod secret trong repo tree; cache đúng `0700/0600` và TTL |
| 7 | Rotation, revocation, backup/recovery | Tasks 3–6 | Rotation và host-loss restore drill có receipt |
| 8 | Rollout từng app và đóng legacy | Tasks 3–7 | Mỗi app đạt checklist; đường deploy/secret cũ bị vô hiệu an toàn |

### Task 0: Freeze inventory và contain rủi ro P0

**Files:**
- Modify: `docs/superpowers/plans/2026-11-17-homelab-secrets-standardization.md`
- Modify: `docs/BACKLOG.md`
- Create: `docs/deployments/2026-11-17-secrets-inventory-baseline.md`

**Interfaces:**
- Consumes: audit source-only ngày 2026-11-17 và metadata từ 1Password/GitLab/Swarm do owner đọc.
- Produces: inventory không có value với `credential_id`, owner, consumer, issuer, location hiện tại, target location, expiry, rotation status.

- [ ] Chụp metadata-only inventory của mọi Homelab vault/item: vault, title, category, tags, created/updated; không export field value.
- [ ] Chụp GitLab metadata: group/project variable key, type, environment scope, masked/protected flag; token name/scope/expiry/revoked status; runner assignment/tag/protected/online.
- [ ] Chụp Swarm metadata: secret name/created time và service attachment; không chạy `docker secret inspect --format` nào làm lộ data vì Docker không trả data nhưng vẫn giữ output tối thiểu.
- [ ] Map mọi key trong bảng app của design spec tới một `credential_id`; đánh dấu `unknown`, `duplicate`, `orphan`, `expired`, `over-scoped`.
- [ ] Xác minh và revoke/rotate PAT đã từng lộ; receipt chỉ ghi issuer, token ID/name, scope, revoked/rotated timestamp.
- [ ] Với tám dotenv ignored đã thấy, xác định dev/dummy/prod mà không in value; prod phải được rotate và chuyển khỏi repo tree.
- [ ] Ghi riêng các blocker cần owner/control-plane evidence, không coi source scan sạch là bằng chứng secret đã revoke.

**Verification:** Inventory có số lượng theo location/class/status, tổng `unmapped=0` trước Task 8; `git diff --check` sạch và không có secret value trong receipt.

### Task 1: Consolidate vào một vault `Homelab`

**Files:**
- Modify: `docs/standards/secrets-1password.md`
- Modify: `docs/deployments/2026-11-17-secrets-inventory-baseline.md`
- Create in 1Password: vault `Homelab` và item `meta - vault - conventions - shared` (external state; owner action).

**Interfaces:**
- Consumes: inventory Task 0 và title/tag/field convention trong spec.
- Produces: một active item cho mỗi `credential_id`, với target reference `op://Homelab/<item>/<field>`.

- [ ] Tạo/xác nhận vault `Homelab`; bật MFA/passkey và xác minh recovery kit/offline access của owner.
- [ ] Không tạo service account/grant cho vault; ghi metadata evidence rằng chỉ owner đọc được.
- [ ] Tạo template `token`, `login`, `ssh-key/document`, `runtime-secret`, `recovery` với field bắt buộc trong spec.
- [ ] Migrate theo từng consumer: tạo item chuẩn → materialize consumer mới → auth/health smoke → revoke bản cũ → mark retired.
- [ ] Recovery items dùng `class-backup`/`class-access`, `consumer-human`, `env-recovery`; không copy sang GitLab/runner.
- [ ] Chỉ retire vault legacy khi không còn active item/consumer; không xoá bản duy nhất của backup key cũ còn giải mã archive lịch sử.

**Verification:** Metadata audit cho thấy đúng một vault đích, không service account, không duplicate active credential và mọi item đủ owner/consumer/scope/rotation/lifecycle.

### Task 2: Tạo credential catalog và policy-as-code

**Files:**
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/secrets/catalog.yml`
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/secrets/catalog.schema.json`
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/secrets/validate_catalog.py`
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/secrets/README.md`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/stacks/catalog.yml`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/.gitlab-ci.yml`

**Interfaces:**
- Consumes: `credential_id` và `op://Homelab/...` reference từ Tasks 0–1.
- Produces: catalog entry gồm `id`, `class`, `app_id`, `environment`, `item_ref`, `field`, `consumer`, `delivery.type`, `delivery.name`, `required`, `owner`, `scope`, `rotation_days`; tuyệt đối không có value.

- [ ] Định nghĩa JSON Schema với enum cho class/environment/delivery/lifecycle và pattern cho item reference, GitLab variable, Swarm secret version.
- [ ] Catalog khai báo từng credential một lần; app/component tham chiếu bằng `credential_id`, không duplicate item reference tuỳ ý.
- [ ] Validator fail khi thiếu owner/scope/rotation, duplicate active delivery name, recovery item có non-human consumer, hoặc CI delivery yêu cầu vault token.
- [ ] Liên kết `automation/stacks/catalog.yml` bằng danh sách `credential_ids` theo service/component; không nhét secret/value vào stack catalog.
- [ ] Thêm job validate metadata vào branch pipeline `homelab-ops`; job này không liên lạc 1Password và không chạy trên app receipt tag không liên quan.

**Verification:** `python3 automation/secrets/validate_catalog.py automation/secrets/catalog.yml` trả 0; fixture lỗi trả non-zero và chỉ in ID/path/rule.

### Task 3: Chuẩn hoá GitLab variables và token

**Files:**
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/gitlab/credential-policy.yml`
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/gitlab/audit_credentials.py`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/gitlab/enroll_db_management_release.py`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/ansible/playbooks/homepage-release-enroll.yml`
- Modify: `docs/standards/ci-cd-runner-contract.md`

**Interfaces:**
- Consumes: credential catalog; GitLab metadata API; human-authenticated enrollment session.
- Produces: metadata diff `missing`, `extra`, `wrong_scope`, `unmasked`, `unprotected`, `expiring`, không trả value.

- [ ] Chỉ đặt config không bí mật ở group: `LAB_REGISTRY_HOST`, `HOMELAB_OPS_PROJECT`; không đặt app runtime secret ở group.
- [ ] Chuẩn hoá secret keys: `LAB_REGISTRY_PUSH_*`, `LAB_REGISTRY_PULL_*`, `HOMELAB_OPS_PUSH_TOKEN`; bỏ alias chỉ sau khi consumer cũ bằng 0.
- [ ] Mọi release secret là masked + protected và environment-scoped; file variable chỉ dùng khi consumer cần file.
- [ ] `HOMELAB_OPS_PUSH_TOKEN` chỉ write repository ops, không `api`, không registry, không admin; protected-ref policy giới hạn bot.
- [ ] Enrollment không đặt secret trong argv, URL, Ansible output hoặc generated persistent file; dùng stdin, `no_log`, temp `0600` và cleanup.
- [ ] Audit runner/project assignments và protected `prod-*`, `*-prod-*`; không dùng variable tồn tại làm bằng chứng runner nhận job.

**Verification:** metadata audit trả `drift=0`; auth smoke dùng từng token đúng một operation read/write tối thiểu; token sai purpose phải fail.

### Task 4: Tách registry, promotion và runner identities

**Files:**
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/.gitlab-ci.yml`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/ansible/playbooks/ci-runner-install.yml`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/ansible/templates/ci-runner-config.toml.j2`
- Modify per app: `.gitlab-ci.yml` và `scripts/promote-homelab-ops.sh` hoặc adapter tương ứng.
- Modify: `docs/standards/ci-runner-pool.md`

**Interfaces:**
- Consumes: GitLab credentials đã chuẩn hoá ở Task 3.
- Produces: ba boundary riêng: registry writer trên Mac build, registry reader trên ops deploy, ops promotion writer trên app promotion.

- [ ] Xác minh hai Mac build agents/slots và một protected VM100 deploy agent; ghi rõ registration, concurrency, project assignment và tag.
- [ ] Mac builder không có Docker manager production, DB credential, runtime secret hoặc registry pull credential của deploy.
- [ ] VM100 deploy chỉ có registry reader và Swarm manager authority; không có registry writer hoặc vault access.
- [ ] Promotion dùng fixed ops URL + `GIT_ASKPASS`; không đưa token vào remote URL, argv hoặc Git config còn lưu trong workspace.
- [ ] Docker login dùng `--password-stdin`; logout và xoá task-scoped `DOCKER_CONFIG` trong `after_script` cả khi fail/timeout.
- [ ] Runner workspace/cache/artifact allowlist không chứa `.docker/config.json`, askpass helper, SSH key, rendered env hoặc ops checkout có authenticated remote.
- [ ] App receipt tag chỉ chạy job của app tương ứng; shared jobs không có bare `$CI_COMMIT_TAG` rule.

**Verification:** metadata runner đúng topology; dry-run pipeline chọn đúng job; workspace post-job scan chỉ báo filename/rule và không thấy credential artifact.

### Task 5: Chuẩn hoá Swarm runtime và migration secrets

**Files:**
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/secrets/render_swarm_plan.py`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/docs/standards/gitlab-swarm-gitops.md`
- Modify per app: `/Users/dungxbuif/workspace/projects/homelab-ops/swarm/apps/<app>/prod/*`
- Modify migration adapters under: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/swarm/`

**Interfaces:**
- Consumes: catalog entries có `delivery.type=swarm`; app descriptor migration từ CI/CD plan.
- Produces: desired plan cho secret version `<app>_<purpose>_vN`, component attachment, migration attachment và retired version.

- [ ] Runtime/app/migration/backup identities là credential riêng khi quyền khác nhau; không chỉ đổi schema/search path trên cùng DB login.
- [ ] App đọc `/run/secrets` qua `*_FILE` hoặc wrapper nhỏ; secret không nằm trong service Env.
- [ ] Migration one-shot chỉ nhận migration DB secret, network/config bắt buộc và exact image digest; không clone API env/secrets/configs.
- [ ] Mỗi delivery gọi `apply-pending` khi `migration.mode=pending`; app không có migration khai `none`.
- [ ] Không truyền DSN/token trong Docker/pg_dump argv; dùng file/FD/PGPASSFILE hoặc tool-native secret file.
- [ ] Swarm secret rotation: create vN+1 → attach/update → health → detach vN → remove vN sau rollback window.
- [ ] Fix audit P0/P1: Finance Assistant không reuse MyPocket DB principal; MyPocket maintenance không clone full API authority; BDS preflight chỉ mount exact evidence file, không cả recovery directory.
- [ ] Tách BDS customer/admin signing consumers thành key và rotation boundary riêng nếu source/deployment audit xác nhận đang dùng chung `AUTH_SECRET`.

**Verification:** render plan cho mỗi app chỉ ra exact attachment; live metadata diff không có unexpected secret; migration no-change/pending/failure được xác nhận bằng disposable fixture, không fault-inject production.

### Task 6: Chuẩn hoá local cache và secret scanning

**Files:**
- Create: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/secrets/render_local.py`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/scripts/secret_scan.py`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/scripts/check-secrets.sh`
- Modify per repo: `.gitignore`, `.dockerignore`, `.env.example`.

**Interfaces:**
- Consumes: human `op` session và catalog entry có `delivery.type=local`.
- Produces: ephemeral cache dưới `${XDG_RUNTIME_DIR}/homelab-secrets/...` hoặc approved persistent cache ngoài repo.

- [ ] Helper dùng `umask 077`, directory `0700`, file `0600`, atomic rename, TTL và trap cleanup; không export toàn shell.
- [ ] Production secret không được render trong repo; development exception `.env.local`/`.secrets.local` phải ignored bởi Git và Docker.
- [ ] Scanner giữ current tracked scan, thêm ignored-file inventory, risky mode/path check và Git-history path metadata; không in matched value.
- [ ] Audit thêm finance runtime, OpenClaw và Whiteboard workspace files hoặc ghi rõ ngoài scope có owner chấp thuận.
- [ ] Example chỉ chứa empty/placeholder; literal giống credential phải được xác minh dummy hoặc rotate.

**Verification:** fixture temp chứng minh mode/TTL/cleanup; scanner output chỉ có rule/path/line và fail khi secret-like fixture nằm trong tracked/build context.

### Task 7: Rotation, revocation và disaster recovery

**Files:**
- Modify: `docs/runbooks/secret-rotation-and-history-purge.md`
- Modify: `docs/runbooks/gitlab-backup-restore.md`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/automation/gitlab-backup/gitlab-restore.py`
- Modify backup enrollment and staging paths under: `/Users/dungxbuif/workspace/projects/homelab-ops/backup/` and `automation/backup-runner/`.

**Interfaces:**
- Consumes: active/retired metadata, issuer state, GitLab/Swarm consumer map.
- Produces: rotation receipt với old/new IDs, timestamps, consumer verification và issuer revocation; không có value.

- [ ] Chuẩn hoá rotation: create → distribute → auth/health verify → revoke issuer → clear caches/workspaces → retire item/version.
- [ ] Enroll `restic-password`, rclone/Drive recovery config và backup age identities vào `Homelab`; giữ bản ngoài VM100.
- [ ] Restore helper hỗ trợ nhiều retained age identities theo runbook; không làm mất khả năng đọc backup cũ sau rotation.
- [ ] Tách backup writer, metadata reader và restore identities; kiểm temp rclone/config/restore staging được cleanup cả khi lỗi.
- [ ] Chạy host-loss restore drill bằng human-only material; không dùng credential còn nằm duy nhất trên host bị giả định mất.
- [ ] Quarterly metadata review: orphan/expired/retired items, GitLab tokens, runner tokens, SSH keys, Swarm versions và local caches.

**Verification:** một rotation drill và một restore drill hoàn thành; revoked credential không auth được; current credential hoạt động; receipt không chứa value.

### Task 8: Rollout từng app và đóng legacy

**Files:**
- Modify per app: `.gitlab-ci.yml`, Dockerfile chỉ khi cần bỏ secret/test khỏi release build, local ignore files và release docs.
- Modify per app in ops: `environments/prod/<app>.yaml`, `swarm/apps/<app>/prod/*`, migration/deploy adapter.
- Modify: matching `docs/projects/<app>.md` and deployment receipt.

**Interfaces:**
- Consumes: Tasks 1–7 và per-app build/delivery audit.
- Produces: app đạt chuẩn secret + frozen release contract, sau đó loại bỏ đường legacy.

Rollout theo wave để blast radius nhỏ:

| Wave | App | Lý do |
|---|---|---|
| 1 | Homepage, K8s Syntax, Mezonhook | Ít/không runtime secret; kiểm registry/promotion/runner boundary |
| 2 | DB Management, Family Tree | Secret file pattern và data-bearing workload |
| 3 | MyPocket + Finance Assistant, BDS | Có migration/DB identity và các finding authority P0/P1 |
| 4 | RelayHub, Devtool, Couchloom, Mac OCR proxy | Nhiều component, baseline/lifecycle hoặc legacy delivery cần chốt |

Checklist bắt buộc cho từng app:

- [ ] `app_id`, repo/project ID, main, components, image repositories, health và lifecycle đúng catalog.
- [ ] Build chỉ nhận registry writer + ops promotion credential; không runtime/migration/deploy secret.
- [ ] Runtime và migration secret có item/reference/consumer/version riêng; không unexpected attachment.
- [ ] Source `prod-<semver>` → immutable digest → ops receipt → declared migration → deploy → health/rollback receipt.
- [ ] GitLab variable/Swarm/local metadata drift bằng 0; không có secret trong log/artifact/workspace.
- [ ] Đường SSH/Portainer/app-direct deploy và credential alias cũ bị disable sau khi ops flow có bằng chứng.
- [ ] Docs/runbook/AI-readable Markdown khớp flow thật; nếu không đổi API công khai, receipt ghi rõ chỉ operations docs thay đổi.

## Definition of Done

- [ ] Chỉ có một vault đích `Homelab`, human-only; vault legacy không còn consumer.
- [ ] Mọi credential có một active catalog entry và một active 1Password item; `unmapped`, `duplicate`, `orphan` đều bằng 0.
- [ ] GitLab variable/token đúng scope/protection/expiry; registry writer, puller, ops writer và runner identity tách biệt.
- [ ] Không production secret trong Git, repo-local cache, build context, service Env, argv, URL, log hoặc artifact.
- [ ] Runtime/migration/backup dùng secret file/version và least-privilege identity; finding MyPocket/BDS/Finance Assistant được đóng bằng evidence.
- [ ] Rotation, issuer revocation, runner cleanup và host-loss recovery đều có receipt không chứa value.
- [ ] Mọi app active hoàn thành checklist; app retired/out-of-scope có lifecycle và owner rõ ràng.

