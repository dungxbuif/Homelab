---
type: Deployment
title: "GitLab clean bootstrap repository map"
status: bootstrapped-project-skeleton
date: 2026-11-17
tags: [gitlab, bootstrap, repositories, ci-cd]
---

# GitLab clean bootstrap repository map

GitLab đã được reset về trạng thái mới. Owner account `dungxbuif` đã được tạo,
và skeleton namespace/project đã được bootstrap ngày 2026-11-18 bằng token
workstation lưu trong 1Password. Giá trị token không nằm trong tài liệu hay
log; biến tạm sử dụng là `GITLAB_BOOTSTRAP_TOKEN`.

## Canonical group

- Group: `homelab`
- Visibility: private
- Source of truth: GitHub/local source cho tới khi từng repo được mirror/push thành công
- Production app topic: `lab-runtime`
- Platform topic: `platform-delivery` hoặc `platform-toolchain`
- Không tạo project cho upstream, docs, retired hoặc reference-only repo.

## Wave 1 — platform and low-secret apps

| GitLab path | Local source | GitHub/source branch | Class | First action |
|---|---|---|---|---|
| `homelab/homelab-ops` | `/Users/dungxbuif/workspace/projects/homelab-ops` | `codex/rustfs-managed-backup` → promote reviewed `main` | `platform-delivery` | Create project, push reviewed default branch, restore ops CI |
| `homelab/homelab-automation` | `/Users/dungxbuif/workspace/projects/knowledge-hub-recovered` (source mapping needs owner confirmation) | GitLab reference currently stale | `platform-toolchain` | Confirm source mapping before create |
| `homelab/homepage` | `/Users/dungxbuif/workspace/projects/homepage` | GitLab remote existed before reset; GitHub source not listed | `lab-runtime` | Create project, push `main`, add CI variables |
| `homelab/k8s-syntax` | `/Users/dungxbuif/workspace/projects/k8s-syntax` | GitHub `dungxbuif/k8s-syntax` `main` | `lab-runtime` | Mirror `main`, then add protected release rules |
| `homelab/mezonhook` | `/Users/dungxbuif/workspace/projects/mezonhook` | GitHub `dungxbuif/mezonhook` `codex/mvp-webhook-builder` | `lab-runtime` | Review branch, merge/push `main`, then CI |

## Wave 2 — stateful/runtime apps

| GitLab path | Local source | GitHub/source branch | Class | Migration gate |
|---|---|---|---|---|
| `homelab/db-management` | `/Users/dungxbuif/workspace/projects/db-management` | GitLab source checkout; branch `codex/rustfs-managed-backup` | `lab-runtime` | Existing backup/migration contract |
| `homelab/my-family-tree` | `/Users/dungxbuif/workspace/projects/my_family_tree` | GitHub `dungxbuif/my_family_tree` `main` | `lab-runtime` | Existing DB/uploads baseline |
| `homelab/bds-ngoctinh` | `/Users/dungxbuif/workspace/projects/bds-ngoctinh` | GitHub `dungxbuif/bds-ngoctinh` `production` | `lab-runtime` | Production health and DB role |
| `homelab/mypocket` | `/Users/dungxbuif/workspace/projects/MyPocket` | GitHub `dungxbuif/MyPocket` `main` | `lab-runtime` | Owner must end development freeze before import |
| `homelab/finance-assistant` | Component of MyPocket | Same source lifecycle as MyPocket | `lab-runtime` | Separate DB principal and lifecycle decision |

## Wave 3 — multi-component/legacy delivery

| GitLab path | Local source | GitHub/source branch | Class | Blocker/gate |
|---|---|---|---|---|
| `homelab/relayhub` | `/Users/dungxbuif/workspace/projects/RelayHub` | GitHub `dungxbuif/RelayHub` `main` | `lab-runtime` | Establish GitLab CI delivery contract |
| `homelab/devtool` | `/Users/dungxbuif/workspace/projects/devtool` | GitHub `dungxbuif/whiteboard` `master` | `lab-runtime` | Resolve component/build order and runtime mapping |
| `homelab/couchloom` | `/Users/dungxbuif/workspace/projects/couchloom` | GitHub `dungxbuif/couchloom` `codex/multi-vault-rag-mvp` | `lab-runtime` | Confirm active lifecycle and stateful deploy |
| `homelab/mac-ocr` | `/Users/dungxbuif/workspace/projects/mac-ocr` | GitHub `dungxbuif/mac-ocr` `codex/macocr-ci-cd` | `lab-runtime` | Remove app-side SSH deploy before release |

## Do not import automatically

`BrowserBridge`, `Flotsam`, `Cortex`, `datcom-clone`, `doino`, `donation`,
`llm-flashcard`, `my-cv`, `QnOffice`, `RuntimeRoasters`, `goclaw`, upstream
`mezon`, SDKs, study/reference repos and retired services require explicit
owner classification first. They do not receive production deploy projects or
shared release tokens by default.

## Bootstrap gates after account creation

- [x] Owner creates `dungxbuif` manually and confirms login/password works.
- [x] Create private group `homelab` and confirm namespace path.
- [x] Create approved project skeletons and protect `prod-*` plus `<app>-prod-*` tag patterns.
- [x] Create Wave 1 source pushes only after source mapping is verified.
- [x] Push source `main`/reviewed branch without copying old GitLab tags or registry images.
- [x] Protect default/release branches and tag patterns before adding CI variables.
- [x] Create one project access token per purpose; store metadata/value in `Homelab Secret` vault and GitLab masked/protected scope for homepage, k8s-syntax and mezonhook.
- [x] Add role-based `ci-build` and `cd-production` runner assignments for the first release wave.
- [ ] Create `prod-<semver>` only after the project pipeline and ops receipt path are verified.

## Reset safety note

The existing `homelab-ops/automation/gitlab/enroll_db_management_release.py`
is not safe to run against this fresh instance yet: it contains legacy numeric
project and runner IDs from the pre-reset GitLab. Re-enrollment must resolve
projects by namespace/path and verify runner IDs from the live instance; no
pre-reset numeric ID may be reused as an assumption.

`homelab-ops/automation/gitlab/bootstrap_clean_instance.py` now provides the
safe namespace/path-based skeleton bootstrap. It is dry-run by default, needs
an explicitly supplied `GITLAB_BOOTSTRAP_TOKEN`, and does not create tokens or
push source. The 2026-11-18 run used the explicit `--insecure` switch because
the local Python trust store did not contain the GitLab certificate chain; this
is a bootstrap-only exception and must be removed after the CA chain is fixed.

## Credential reference

| Variable | 1Password item | Location | Use |
|---|---|---|---|
| `GITLAB_BOOTSTRAP_TOKEN` | `automation - gitlab - bootstrap-api - shared` | human-only `Homelab Secret` (legacy source pending migration to `Homelab`) | one-time clean-instance bootstrap; never CI |

## Local release-tag cleanup — 2026-11-18

The reset left historical local release refs in source checkouts even though
the rebuilt GitLab projects had no remote tags. Removed 165 local tags from the
app repositories listed above; no commits, branches, or working-tree files were
deleted. `homelab-ops` was intentionally excluded because it is the deployment
receipt repository.

## Live ref inventory and BDS source import — 2026-11-18

Checked all 14 mapped projects over authenticated Git HTTPS on the LAN with
TLS verification. The nine projects with source exposed no tags and their
default branch tips matched the mapped local refs. The five projects below
exposed no default branch, branch refs, or tags before import.

| Project | Source import decision |
| --- | --- |
| `homelab/bds-ngoctinh` | Import the mapped local `production` commit `59ab5d461d7d3a44c24e769d0ca5eeb5183fc808` as GitLab `main`. This commit has no `.gitlab-ci.yml`. Four uncommitted local SEO changes are outside the import. |
| `homelab/homelab-ops` | Pending reviewed baseline with the current release gate changes. |
| `homelab/homelab-automation` | Pending confirmed source mapping. |
| `homelab/mypocket` | Pending resolution of the documented development freeze and release/migration contract. |
| `homelab/finance-assistant` | Pending decision on independent repo versus component of MyPocket. |

The BDS destination had zero advertised refs immediately before the push.
After import, GitLab reported `main` as the default branch and returned the
expected commit for `HEAD` and `refs/heads/main`. It advertised zero tags.
Source import alone does not establish CI/CD readiness.

