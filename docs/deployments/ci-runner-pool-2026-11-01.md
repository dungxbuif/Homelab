---
type: Deployment
title: CI runner pool standardization
description: Standardize the shared Mac and VM100 GitLab runner capacity
date: "2026-11-01"
status: in-progress
---

# CI runner pool standardization

## Decision

The Homelab uses two concurrent container runners on the Mac workstation for
heavy CI work, one rootless container runner on VM100 for fallback/smoke, and
one separate protected deploy runner on the VM100 Swarm manager. No native Mac
build is part of this CI/CD flow. Portainer is not in the production deploy
path.

## Target state

| Host | Tag | Concurrency | Use |
|---|---|---:|---|
| Mac | `homelab-mac` | 2 | build/test/package/image build |
| VM100 rootless | `homelab-vm100` | 1 | fallback/delivery smoke |
| VM100 manager | `homelab-vm100-deploy` | 1 | migration/deploy/rollback/verification |

Tags are intentionally separate because GitLab has no runner-priority field.
Using one shared tag would make scheduling non-deterministic.

The release control-plane mapping is now fixed as:

```text
k8s-syntax prod-* tag
  -> Mac runner (homelab-mac, concurrency 2)
  -> immutable image digest
  -> direct commit + k8s-syntax-prod-* tag in homelab-ops
  -> VM100 protected deploy runner (homelab-vm100-deploy)
```

Portainer remains an inspection/manual-management surface only. It is not
called by the production pipeline.

## Current evidence

- Mac `/Users/dungxbuif/dev-env/config.toml` already has `concurrent = 2`
  and two online Docker runner registrations.
- VM100 has the rootless runner service with `limit = 1`.
- VM100 is a Swarm manager and hosts the protected deploy runner container
  `homelab-gitlab-runner-deploy` with access to the rootful Docker socket; this
  runner is never eligible for unprotected jobs.
- The container has two project registrations, #10 for `k8s-syntax` and #11
  for `homelab-ops`, both tagged `homelab-vm100-deploy`; the container keeps
  global `concurrent = 1`.
- The release bot token is stored in 1Password and injected only as the
  protected/masked GitLab variable `HOMELAB_OPS_PUSH_TOKEN` in `k8s-syntax`.
- The registry pull/push credential is stored in 1Password as `GitLab registry
  - homelab full` and injected into `homelab-ops` only as the protected/masked
  variables `LAB_REGISTRY_PULL_USER` and `LAB_REGISTRY_PULL_PASSWORD`.
- GitLab protected tag rules are configured for `prod-*` in `k8s-syntax` and
  `k8s-syntax-prod-*` in `homelab-ops`, with `Developers + Maintainers` allowed
  to create.

## Verification receipt

This record is complete only after both tags are visible in GitLab and a
containerized build plus a VM100 delivery smoke job have passed. The code and
configuration are prepared; the remaining receipt is the first end-to-end
`prod-*` release and its resulting health/rollback evidence.
