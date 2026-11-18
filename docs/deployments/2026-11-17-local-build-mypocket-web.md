---
type: Deployment
title: "MyPocket web local release build"
status: passed
date: 2026-11-17
tags: [build, mypocket, web, ci-cd]
---

# MyPocket web local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/MyPocket` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/mypocket-web:reset-check-20261117` |
| Docker build | PASS (design guardrail, typecheck, Vite build) |
| HTTP smoke | HTTP `200` from `/` with the API hostname stubbed for isolated static serving |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The nginx image expects the Compose service name `mypocket-api` to exist. The
smoke used a local hostname stub only to verify static serving; API proxying was
not claimed as tested.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as
  `homelab-local/mypocket-web:reset-check-current`.
- Static HTTP smoke passed with `mypocket-api` stubbed; API proxying remains an
  integration-stage check.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
