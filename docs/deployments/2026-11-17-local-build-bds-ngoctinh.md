---
type: Deployment
title: "BDS Ngọc Tình local release build"
status: passed
date: 2026-11-17
tags: [build, bds-ngoctinh, ci-cd]
---

# BDS Ngọc Tình local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/bds-ngoctinh` |
| Target platform | `linux/amd64` |
| Initial Docker build | FAIL: Next.js static generation required PostgreSQL at `localhost:5433` |
| Remediation | Dynamic root layout plus DB-tolerant static-param/sitemap generation |
| Final Docker build | PASS: `homelab-local/bds-ngoctinh:reset-check-20261117` |
| `/api/health` smoke | HTTP `200`, `{"status":"healthy"}` |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The production image no longer requires a live database during image build.
Database-backed pages remain dynamic and resolve their data at request time;
the local smoke used an unreachable database endpoint only to verify process and
health startup, never a production credential or database.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as `homelab-local/bds-ngoctinh:reset-check-current`.
- `/api/health` returned HTTP `200`.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.

## Production delivery verified on 2026-11-19

The GitOps release `prod-0.0.7` supersedes the local readiness status above.
The Mac runner built and smoked the DB-free Linux amd64 image, then created the
internal `bds-ngoctinh-prod-0.0.7` receipt through the app pipeline. The
protected VM100 ops runner passed validation, both Prisma migration paths and
production checks. `bds-app` and `bds-content-crawler` ran healthy at the
promoted digest, and the public homepage and database-backed health returned
HTTP 200. [App pipeline #93](https://gitlab.dungxbuif.com/homelab/bds-ngoctinh/-/pipelines/93), [ops pipeline #96](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/96), [deployment note](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/blob/main/docs/deployments/2026-11-19-bds-ops-enrollment.md).
