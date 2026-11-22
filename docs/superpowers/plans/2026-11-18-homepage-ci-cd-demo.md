# Homepage CI/CD Demo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Prove one deterministic production release from the rebuilt GitLab app project through the LAN registry and protected `homelab-ops` deployment path.

**Architecture:** The app pipeline runs only build/smoke/push on the shared CI build role. It writes an immutable digest to `homelab-ops/main` and creates the internal receipt tag. The ops pipeline alone validates, deploys, health-checks, and rolls back on the protected production delivery role.

**Tech Stack:** GitLab CI, Docker BuildKit, GitLab Container Registry, Docker Swarm, shell validation, protected CI variables.

**Spec:** `workspace/vaults/homelab/docs/standards/ci-cd-runner-contract.md`

## Global Constraints

- One owner-created source tag: `prod-<semver>` from the app `main` branch.
- Registry image references use `LAB_REGISTRY_HOST` and immutable digests.
- App build jobs use role tag `ci-build`; production delivery uses `cd-production`.
- `HOMELAB_OPS_PUSH_TOKEN` is masked/protected and writes only to `homelab-ops`.
- No app-pipeline SSH deployment, Portainer delivery, second manual delivery tag, or bare `CI_COMMIT_TAG` ops rule.
- Homepage has no app-specific runtime secret; its production route is static HTTP health.

## Review Focus

- Release tag not descended from `main` — pipeline must fail before push.
- Registry login/push uses the LAN registry, never the GitLab API registry alias.
- Promotion writes only the Homepage manifest/catalog digest and creates one internal receipt tag.
- Ops tag runs only Homepage validation/deploy/verify jobs.
- Deploy failure must leave the previous Swarm image available for rollback.

### Task 1: Normalize runner role names

**Files:**
- Modify: GitLab runner descriptions/tags through the GitLab API.
- Modify: `/Users/dungxbuif/dev-env/config.toml` and VM runner config metadata.
- Modify: `workspace/vaults/homelab/docs/deployments/2026-11-18-gitlab-runners-ready.md`

- [ ] Rename the build role to `homelab-ci-build`, tag `ci-build`.
- [ ] Rename the production role to `homelab-cd-production`, tag `cd-production`.
- [ ] Keep build concurrency at 3 and production concurrency at 1.
- [ ] Verify both runners with redacted output.

### Task 2: Replace Homepage app pipeline

**Files:**
- Modify: `/Users/dungxbuif/workspace/projects/homepage/.gitlab-ci.yml`
- Test: `/Users/dungxbuif/workspace/projects/homepage/scripts/smoke-image.sh`

- [ ] Build on `ci-build` for `linux/amd64`.
- [ ] Login using masked `LAB_REGISTRY_PUSH_USER/PASSWORD` and push to
  `${LAB_REGISTRY_HOST}/homelab/homepage:${CI_COMMIT_SHA}`.
- [ ] Run isolated HTTP smoke before push.
- [ ] On `prod-*`, verify ancestry from `main`, then call the existing promotion script.
- [ ] Remove any use of `CI_REGISTRY` and any deploy job from the app project.

### Task 3: Normalize Homepage promotion inputs

**Files:**
- Modify: `/Users/dungxbuif/workspace/projects/homepage/scripts/promote-homelab-ops.sh`
- Modify: `workspace/vaults/homelab/docs/deployments/2026-11-18-homepage-ci-readiness-audit.md`

- [ ] Use the LAN GitLab host and `HOMELAB_OPS_PUSH_TOKEN` without printing it.
- [ ] Confirm the ops manifest and catalog entries exist before changing them.
- [ ] Commit only the Homepage digest/source/release metadata to `homelab-ops/main`.
- [ ] Create exactly `homepage-prod-<semver>` as the internal receipt tag.

### Task 4: Scope ops pipeline to Homepage receipt tags

**Files:**
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/.gitlab-ci.yml`
- Modify: `/Users/dungxbuif/workspace/projects/homelab-ops/environments/prod/homepage.yaml`

- [ ] Ensure Homepage validation, deploy and verify jobs use `cd-production`.
- [ ] Ensure unrelated app jobs do not run for `homepage-prod-*`.
- [ ] Validate immutable digest, route, health path and rollback settings.
- [ ] Keep migration disabled for Homepage.

### Task 5: Dry-run and release proof

- [ ] Run local pipeline syntax/contract checks without creating a production tag.
- [ ] Run a branch pipeline that builds and pushes a disposable SHA image.
- [ ] Verify registry digest and no secret leakage.
- [ ] Owner creates one `prod-<semver>` tag only after dry-run is green.
- [ ] Verify internal receipt tag, VM100 deployment, public health, and rollback evidence.

## Completion Evidence

- App pipeline job log shows `ci-build`, LAN registry digest, and smoke PASS.
- Ops pipeline shows only Homepage jobs on `cd-production`.
- GitLab app and ops projects contain no unintended tags.
- Deployment receipt records source SHA, image digest, health result, and rollback policy.
