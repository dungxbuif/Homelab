---
type: Deployment
title: "Couchloom local release build"
status: built-config-gated
date: 2026-11-17
tags: [build, couchloom, ci-cd]
---

# Couchloom local release build

| Check | Result |
|---|---|
| Context | `/Users/dungxbuif/workspace/projects/couchloom` |
| Target platform | `linux/amd64` |
| Local image | `homelab-local/couchloom:reset-check-20261117` |
| Docker build | PASS (core, rag, server packages) |
| Runtime config guard | PASS; refuses startup without vault/CouchDB configuration |
| HTTP smoke | Not run with real vault credentials or CouchDB |
| Registry push/tag/deploy | Not run; GitLab account/group not recreated yet |

The image's startup guard correctly prevents an unconfigured state. No vault
path or database credential was invented for the local check.

## Re-verification after GitLab reset — 2026-11-18

- Rebuilt locally for `linux/amd64` as `homelab-local/couchloom:reset-check-current`.
- Startup guard rejected the intentionally unconfigured container with
  `Configure VAULTS_CONFIG_FILE, VAULTS_CONFIG, VAULT_PATH, or COUCHDB_URL`.
- This confirms the config gate; no vault/database secret was supplied locally.
- Registry push, release tag, and production delivery remain intentionally
  unconfigured until the owner selects the first CI/CD project.
