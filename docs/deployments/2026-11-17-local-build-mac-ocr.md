---
type: Deployment
title: "Mac OCR local release build"
status: built-config-gated
date: 2026-11-17
tags: [build, mac-ocr, ci-cd]
---

# Mac OCR local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/mac-ocr` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/mac-ocr:reset-check-20261117` |
| Docker build | PASS (admin UI, docs, Go proxy/admin, pinned PDF inspector) |
| Runtime config guard | PASS; production rejects a dummy/default encryption key |
| HTTP smoke | Not run with real dependencies or secrets |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The image intentionally refuses production startup unless
`NOTIFICATION_ENCRYPTION_KEY` is a non-default value of at least 32 characters.
No placeholder credential was promoted during this reset check.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as `homelab-local/mac-ocr:reset-check-current`.
- Runtime rejects an incomplete environment before serving traffic, requiring
  the declared database, Redis, and S3 settings; no placeholder secret was
  promoted.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
