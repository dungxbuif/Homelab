---
type: Deployment receipt
title: Homepage CI/CD repair and release flow enforcement
status: verified
date: "2026-11-01"
---

# Homepage CI/CD repair — 2026-11-01

## Intended flow

One source tag `prod-<semver>` must build on the assigned Mac runner, push an
immutable digest, commit that digest directly to `homelab-ops/main`, create the
internal `homepage-prod-<semver>` tag, and let the protected VM100 runner deploy
and verify the service. No second manual delivery tag is part of the flow.

## Root causes found

1. Homepage's `homelab-mac` runner was registered but not assigned to the
   Homepage project, so the release build was pending.
2. The promotion job used `alpine/git` without clearing its default `git`
   entrypoint, so GitLab executed `git sh scripts/promote-homelab-ops.sh`.
3. `HOMELAB_OPS_PUSH_TOKEN` was configured as Protected while the source
   `prod-0.1.2` tag was not protected; GitLab correctly withheld the variable.
4. `homelab-ops` shared automation jobs used bare tag rules, so a Homepage
   delivery tag also instantiated unrelated toolchain jobs.
5. The VM100 deploy runner was Protected while `homepage-prod-0.1.2` was not in
   the protected ops-tag pattern. The runner was healthy but correctly rejected
   the unprotected delivery ref.

## Changes applied

- Assigned Mac runner `homelab-mac` to Homepage.
- Fixed Homepage commit `8117364` and released source tag `prod-0.1.2`.
- Added masked/protected `HOMELAB_OPS_PUSH_TOKEN` to Homepage.
- Protected `prod-*` on Homepage and `*-prod-*` on `homelab-ops`.
- Restarted and verified the VM100 runner registration.
- Changed shared `homelab-ops` validation/build rules to branch-only; app
  delivery tags now select only their matching app jobs.

## Evidence

- Homepage pipeline `#710`: Mac build passed; promotion retry job `#2313`
  passed.
- `homelab-ops/main` promotion commit:
- `38f365e06e0cc3c9296ab7bb2f62994a1b4f36e7`.
- Internal tag created: `homepage-prod-0.1.3`.
- The first ops pipeline `#712` is retained as failed diagnostic evidence; it
  was created before the final ops CI isolation/protected-ref fix and must not
  be used as the release receipt.

## Final verified release

- Homepage source tag: `prod-0.1.3` at `81173645f93ec8bc441efda6bc84e998f2364bcd`.
- Homepage pipeline: `#714`; Mac build `#2330` and promotion `#2331` passed.
- Ops pipeline: `#716`; validate `#2336`, deploy `#2337`, and verify `#2338`
  passed.
- VM100 service image:
  `registry-gitlab.dungxbuif.com/dungxbuif/homepage@sha256:8030a5b58ac20156f75702da05ab0d5c97a4a0a5cdc5a6aaf476519bc3c07a49`.
- VM100 `docker service ps` reported the task `Running`; the production verify
  job received successful HTTP responses from the public Homepage endpoints.
