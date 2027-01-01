---
type: Deployment
title: "Homepage CI/CD readiness audit"
status: prepared-awaiting-owner-confirmation
date: 2026-11-18
tags: [audit, homepage, ci-cd]
---

# Homepage CI/CD readiness audit

## Current evidence

- Local `linux/amd64` image build and isolated HTTP smoke pass.
- GitLab project exists under `homelab/homepage` with no remote release tags.
- Mac build runner and protected VM100 deploy runner are online and verified.
- Registry is LAN-only and empty after the GitLab reset.

## Current pipeline deviations to fix before first release

The repository's current `.gitlab-ci.yml` is an old pipeline and is not yet
safe to run as the new production contract:

1. It pushes through `CI_REGISTRY`; the lab contract requires
   `LAB_REGISTRY_HOST` plus masked registry credentials.
2. Its promotion job is tagged `homelab-mac`; promotion must be an ops-repo
   handoff and the actual delivery must run on protected
   `homelab-vm100-deploy`.
3. It has no explicit ancestry/protected-branch release gate.
4. It prints the generated dotenv file; the new pipeline must keep release
   metadata non-secret and must never echo credential values.

## Planned change (not applied)

After owner confirmation, replace the Homepage pipeline with the frozen flow:

`main` → owner creates one `prod-<semver>` tag → Mac builds and pushes an
immutable digest to the LAN GitLab registry → CI writes the digest to
`homelab-ops/main` and creates the internal `homepage-prod-<semver>` receipt tag
→ `homelab-ops` validates, deploys and health-checks on VM100.

Required secret variable: protected/masked `HOMELAB_OPS_PUSH_TOKEN` with write
access only to `homelab-ops`. Shared registry credentials remain global;
Homepage has no additional app secret for its static image.

No CI/CD files, GitLab variables, release tags, registry pushes, or production
deployments were changed by this audit.
