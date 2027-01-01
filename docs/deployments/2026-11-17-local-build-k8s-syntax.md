---
type: Deployment
title: "K8s Syntax local release build"
status: passed
date: 2026-11-17
tags: [build, k8s-syntax, ci-cd]
---

# K8s Syntax local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/k8s-syntax` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/k8s-syntax:reset-check-20261117` |
| Docker build | PASS |
| Image startup | PASS |
| `/readyz` smoke | HTTP `200`, `{"ok":true,"questions":1228}` |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The existing Dockerfile build invokes its own project build/test step; no new CI
test job was added by this check.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as `homelab-local/k8s-syntax:reset-check-current`.
- Dockerfile build, embedded project checks, and `/readyz` HTTP smoke passed.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
