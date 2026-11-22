---
type: Deployment
title: "MyPocket API local release build"
status: built
date: 2026-11-17
tags: [build, mypocket, ci-cd]
---

# MyPocket API local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/MyPocket` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/mypocket-api:reset-check-20261117` |
| Docker build | PASS (API, migrate, worker binaries) |
| Runtime smoke | Requires PostgreSQL, Redis, and seed configuration; no production credentials used |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The image includes the dedicated migration binary and worker binary required by
the shared delivery contract. Runtime verification is deferred until disposable
PostgreSQL/Redis fixtures are available.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as
  `homelab-local/mypocket-api:reset-check-current`.
- API, migration, and worker binaries were produced successfully.
- Runtime integration remains gated on disposable PostgreSQL/Redis fixtures;
  no production credentials were used.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
