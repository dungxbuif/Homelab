---
type: Deployment
title: "Family Tree local release build"
status: passed
date: 2026-11-17
tags: [build, family-tree, ci-cd]
---

# Family Tree local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/my_family_tree` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/family-tree:reset-check-20261117` |
| Docker build | PASS |
| Image startup | PASS |
| `/readyz` smoke | HTTP `200`, `{"status":"ready"}` |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The production image completed the Bun/Next.js build and served its readiness
endpoint without production credentials because the endpoint is process-level.
Database, object-storage, and application secret checks remain deployment-stage
checks and were not bypassed by this local smoke.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as `homelab-local/family-tree:reset-check-current`.
- `/readyz` HTTP smoke passed.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
