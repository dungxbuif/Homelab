# Demo Registry Build Delivery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Prove one isolated demo app can build on the role-based CI runner, push an immutable image to the LAN GitLab registry, and hand delivery to `homelab-ops` without deploying `homelab-ops` itself.

**Architecture:** The demo app pipeline owns source validation, image build, registry push, digest capture, and an optional receipt hand-off. `homelab-ops` is the control-plane/config repository; its pipeline validates the receipt and, only when explicitly released, deploys the target app on the protected production runner.

**Tech Stack:** GitLab CI, Docker BuildKit, GitLab Container Registry, Swarm deployment, shell smoke checks.

## Global Constraints

- Build runner tag: `ci-build`; production runner tag: `cd-production`.
- Registry is LAN-only and images are referenced by immutable digest.
- No SSH/Portainer deployment from the app pipeline.
- No production `prod-*` tag or production deploy is created during the demo without explicit confirmation.
- `homelab-ops` is not itself a runtime deployment target.

## Review Focus

- Registry authentication must use masked/protected variables and never print credentials.
- A build must publish a digest, not only a mutable tag.
- Delivery must be traceable to the source commit and receipt tag.
- A failed health check must not be reported as success.
- Demo artifacts must not alter existing production app repositories.

### Task 1: Select and scaffold isolated demo project

**Files:**
- Create or modify only the dedicated sandbox/demo project identified by the worker.
- Update this plan with the exact project path after discovery.

- [ ] Confirm project is not a production app and has no production release tag.
- [ ] Add the smallest HTTP health endpoint and Dockerfile if absent.
- [ ] Run a local build and health smoke check.

### Task 2: Add registry build pipeline

**Files:**
- Modify the demo project's `.gitlab-ci.yml`.

- [ ] Use `ci-build` runner and `LAB_REGISTRY_HOST` plus masked push credentials.
- [ ] Build and push an immutable commit tag.
- [ ] Capture and publish the image digest as an artifact.
- [ ] Fail closed on missing registry variables or failed smoke check.

### Task 3: Add delivery hand-off contract

**Files:**
- Modify the demo project's delivery script/config if present.
- Update `homelab-ops` only for the demo receipt validation path.

- [ ] Ensure hand-off writes the digest to the intended ops manifest or receipt without deploying from the app runner.
- [ ] Ensure ops jobs use `cd-production` and are scoped to the matching receipt.
- [ ] Keep production release and deploy manual/approval-gated for the first run.

### Task 4: Verify end-to-end and document evidence

- [ ] Run local build and CI lint/config checks.
- [ ] Run a non-production pipeline or dry-run.
- [ ] Record pipeline/job IDs, digest, runner tags, and outcome in the deployment receipt.
- [ ] Stop before production release unless the user explicitly confirms.

