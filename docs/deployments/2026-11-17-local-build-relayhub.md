---
type: Deployment
title: "RelayHub local release build"
status: built-config-gated
date: 2026-11-17
tags: [build, relayhub, ci-cd]
---

# RelayHub local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/RelayHub` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/relayhub:reset-check-20261117` |
| Docker build | PASS |
| Build contracts | PASS (`build-skill`, `build-llms`, static contract checks) |
| Runtime smoke | Config-gated; exits cleanly when `RELAYHUB_SIGNING_SECRET` is absent |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The image is production-shaped and intentionally refuses to start without its
required signing secret. A full `/readyz` smoke requires the approved runtime
secret plus PostgreSQL, Redis, and NATS dependencies; no placeholder secret was
created during this reset check.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as `homelab-local/relayhub:reset-check-current`.
- Embedded build contracts completed; startup correctly rejected the missing
  `RELAYHUB_SIGNING_SECRET` before serving traffic.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
