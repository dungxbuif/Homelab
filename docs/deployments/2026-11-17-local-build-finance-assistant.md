---
type: Deployment
title: "Finance Assistant local release build"
status: built-config-gated
date: 2026-11-17
tags: [build, finance-assistant, mypocket, ci-cd]
---

# Finance Assistant local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/MyPocket/finance-assistant` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/finance-assistant:reset-check-20261117` |
| Docker build | PASS |
| Configuration guard | PASS; rejects missing/short assertion secret |
| Runtime smoke | Dependency-gated; with a safe dummy secret it correctly waits for PostgreSQL checkpoint storage |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The smoke did not use production credentials. The service requires its
PostgreSQL-backed checkpoint store before `/healthz` can be accepted.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as
  `homelab-local/finance-assistant:reset-check-current`.
- The 32+ character assertion-secret guard accepts the configured dummy value;
  startup then correctly stops on the unavailable PostgreSQL checkpoint store.
- No production secret or database credential was supplied.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
