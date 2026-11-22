# Project CI/CD Rollout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give every real Homelab application its own verified CI/CD pipeline, using MyPocket and mac-ocr as references, with production releases allowed only from a protected merged release branch.

**Architecture:** Keep one `.gitlab-ci.yml` per application repository. Pipelines share the Homelab contract—tests, image build, GitLab Registry digest, migration gate where applicable, protected deployment, rollback, and health verification—but retain app-specific commands and deploy targets. Repositories that are libraries, study material, docs, upstream mirrors, or not deployed receive validation CI only or remain explicitly out of scope; they do not get a fake production deploy.

**Tech Stack:** GitLab CI, shared `homelab-rootless` runner pool, GitLab Container Registry, Docker/Swarm where the app is deployed, Go/Node/Rust/Swift-native project toolchains already used by each repository.

**Spec:** `docs/standards/app-delivery-gates.md`, especially §6 Protected release-branch rule.

## Execution update — 2026-11-01

- `k8s-syntax` is the pilot and its AMD64 digest release is healthy in the
  current lab runtime.
- `homepage` is the first follow-on enrollment. Its local unit tests, AMD64
  image build, exact HTTP smoke test and nginx validation passed before CI/CD
  changes were made.
- `mezonhook` is the second follow-on enrollment. Its 49 local tests, workspace
  build, AMD64 image build and container HTTP smoke passed; the pipeline and
  VM100 delivery contract are pushed, but no production tag was created.
- `couchloom` now passes its full locked-dependency local gate (154 tests and
  build). CI/CD remains gated on the stateful backup receipt and Compose-host
  migration boundary; no delivery job is invented before that contract is
  explicit.
- The rollout is sequential: finish local verification for one lab-runtime app,
  add its smallest digest-based GitLab flow, validate the CI contract, then
  move to the next app. Native/external-client and source-only components stay
  outside deploy pipelines.
- The approved lab delivery boundary is app pipeline → direct promotion commit
  and tag in `homelab-ops` → protected VM100 deploy runner → health/rollback
  receipt. Do not SSH from app pipelines or grant them the production Docker
  socket.

## Global Constraints

- A `prod-*` tag is valid only when its commit is reachable from the repository's protected production branch.
- Production code must reach that branch through a reviewed merge request with required checks green.
- CI must verify branch ancestry before registry push, migration, or deployment; tag-name matching alone is insufficient.
- Images are pushed to the shared GitLab registry and deployed by immutable digest, never `latest`.
- Secrets remain masked/protected GitLab variables, Swarm secrets, or 1Password; no secret values enter Git, images, or logs.
- WebSocket services preserve their single-replica/runtime topology unless a project-specific design proves otherwise.
- Existing dirty worktrees and unrelated user changes are preserved.
- Each repository is changed on its own feature branch and pushed to both configured owner remotes where they exist; no force-push and no direct production-branch rewrite.

## Review Focus

- A production tag created on `codex/*` or another feature branch must fail before registry push; test the ancestry guard in every deployable pipeline.
- A repository with no protected production branch must be reported as blocked, not silently promoted; test the branch-discovery/protection precondition.
- An app with multiple images or services must publish and deploy the correct digest for each component; test the actual manifest/image mapping.
- A migration failure must prevent the service update and leave rollback available; test the migration gate for data-bearing apps.
- A failed health check or failed Swarm update must roll back or stop before success is reported; test the post-deploy gate and receipt.

---

### Task 1: Freeze the release policy and inventory the app set

**Files:**
- Modify: `docs/standards/app-delivery-gates.md`
- Create/modify: `docs/projects/<app>.md` only where the protected branch or CI status is missing
- Modify: `docs/BACKLOG.md` for blocked/non-deployed candidates

- [x] Record the protected release-branch rule in the Homelab standard.
- [ ] Build a matrix for every deployed project: canonical repository, protected branch, runtime components, registry path, deploy target, migration requirement, health URL, rollback evidence, and current CI status.
- [ ] Classify non-deployed repositories as validation-only, library/docs, upstream/reference, retired, or candidate app. Do not create deploy jobs for the last category until a target is approved.
- [ ] Mark the current mac-ocr `prod-0.1.9` tag as invalid because GitLab HEAD is `codex/workspace-sync-20261023` and the tag points to `codex/macocr-ci-cd`, not a protected production branch.
- [ ] Verify the matrix with `git ls-remote`, project docs, and live health endpoints without changing runtime state.

### Task 2: Establish mac-ocr as the first reference pipeline

**Files:**
- Modify: `/home/dungxbuif/workspace/projects/mac-ocr/.gitlab-ci.yml`
- Modify: `/home/dungxbuif/workspace/projects/mac-ocr/docs/deployment/ci-cd.md`
- Modify: `docs/projects/mac-ocr.md`

- [ ] Create or identify the protected GitLab production branch; merge the reviewed CI branch into it instead of releasing from `codex/macocr-ci-cd`.
- [ ] Inspect the actual proxy, native worker, docs, registry, migration, and Swarm definitions before changing the jobs.
- [ ] Add validation jobs for the real Go/Node components and lockfile-driven builds.
- [ ] Add registry smoke, immutable image build/push, migration gate, protected deploy, rollback policy, and `/healthz`/`/readyz` verification for the deployed proxy only.
- [ ] Add the ancestry guard before registry smoke/build/migration/deploy jobs.
- [ ] Keep the existing migration-before-deploy order, immutable digest deployment, one-replica WebSocket contract, and health checks.
- [ ] Do not treat the existing `prod-0.1.9` tag as valid; create a new corrected tag only after the protected-branch merge and pipeline approval.
- [ ] Verify the live endpoint and record the exact deployed digest and rollback digest.

### Task 3: Add GitLab CI/CD to deployed applications, one repository per change

**Files:**
- Modify each repository's `.gitlab-ci.yml` and CI/CD/release docs as needed
- Modify the corresponding `docs/projects/<app>.md`

Process each app independently in this order, stopping at a blocked target rather than inventing infrastructure:

1. `homelab-ops` — infrastructure/automation validation and protected apply gates; no application image deploy job.
2. `db-management` — existing GitLab CI audit, API/worker/web image mapping, migration and VM110 protected deploy.
3. `homepage` — retain static nginx build/smoke and convert release evidence to the protected digest contract.
4. `couchloom` — validate image and data migration/restore gate before any VM100 update.
5. `devtool` — validate the Go/React/collaboration services and current VM100 deployment contract.
6. `k8s-syntax` — static image build, smoke, digest release and route verification.
7. `mezonhook` — static Vite image build, smoke, digest release and route verification.
8. `my_family_tree` — verify bind-mounted deployment constraints before deciding whether CI can safely deploy it.
9. `RelayHub` — preserve existing GitHub CI, add/verify GitLab delivery only for the managed production runtime and protected release branch.

- [ ] For each repository: create a feature branch, inspect callers/manifests, add the smallest pipeline, run tests/build/lint, lint the CI YAML, push the branch, and record the pipeline URL/result.
- [ ] For each production-capable repository: require merge to its protected branch before creating `prod-*`.
- [ ] For each blocked repository: write the exact blocker and required infrastructure into its project doc/backlog; do not mark CI/CD complete.

### Task 4: GitLab validation CI for every active non-deployed repository

**Files:**
- Modify only the repository CI files for approved candidates
- Modify: corresponding vault project docs/backlog

- [ ] Audit `BrowserBridge`, `Flotsam`, `Cortex`, `bds-ngoctinh`, `datcom-clone`, `doino`, `donation`, `llm-flashcard`, `My CV`, `QN Office`, and `RuntimeRoasters` for current runtime and release intent.
- [ ] Add a GitLab validation pipeline to every active repository with a stable build contract and an owner remote, even when it is not deployed.
- [ ] Do not add production deploy, migration, registry push, or public route jobs until a real target is approved.

`MyPocket` is explicitly excluded from this rollout while its current development work is in progress. Do not modify its files, branches, tags, or GitLab pipeline.

### Task 5: Verify, document, and release the rollout

**Files:**
- Modify: each affected repository and its matching vault project doc
- Modify: `docs/BACKLOG.md`

- [ ] Run `git diff --check`, project tests/builds, CI lint, registry smoke, deployment smoke, and rollback checks proportional to each app.
- [ ] Confirm no feature branch or invalid tag can reach a production job.
- [ ] Commit each repository's pipeline independently with a release-specific message; push feature branches to GitHub/GitLab as configured.
- [ ] Merge only reviewed branches into the protected production branch; tag only the merged commit.
- [ ] Update Homelab docs with pipeline status, exact commit/tag/digest, health checks, rollback evidence, and remaining blockers.

