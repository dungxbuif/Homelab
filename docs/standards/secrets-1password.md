---
type: Standard
title: "Secrets in 1Password"
description: "How the single Homelab 1Password vault separates secret classes by naming, tags and metadata; who may read it; safe distribution, caching and rotation rules"
status: review
generated:
  by: claude-code/sonnet-5.5
  at: 2026-10-31T21:00:00+07:00
stale_after: 2027-01-29T21:00:00+07:00
tags: [secrets, 1password, recovery, standards]
sources:
  - id: op-metadata-2026-10-31
    resource: "op vault list and op item list (titles, categories, tags only), 2026-10-31"
    title: Existing 1Password layout observed on 2026-10-31
---

# Secrets in 1Password

1Password is the single source of truth for lab secrets ([decision](/docs/decisions.md)). This page records how the single Homelab vault is organised so that every new item follows the same pattern. **No secret value is ever written in the vault docs, in Git or in a ticket.** Only item titles and 1Password references (`op://…`) appear.

## 1. Vault

| Vault | Holds | Who may read it |
|---|---|---|
| `Homelab` | All Homelab automation, runtime, infrastructure, access and recovery secrets, separated logically by item class, tags and metadata | **Human owner only. No CI, runner or service account receives access to this vault** |
| `Private`, `Nhà` | Personal items, not part of the lab | Never store Homelab production credentials here |

`Homelab-Automation`, `Homelab-Runtime`, `Homelab-Recovery` and `Homelab Secret`
are legacy/migration sources only. Move each item into `Homelab`, verify its
consumer, rotate when required, then archive the old item and retire the old
vault. Never delete the only working copy during migration.

One vault is accepted for this owner-operated lab to reduce operational
complexity. Its security boundary is the human 1Password account: CI cannot
query 1Password. Only explicitly approved values are materialized into
masked/protected GitLab variables or versioned Swarm secrets. Recovery items
remain human-only and are never copied to CI or kept permanently on a runner.

## 2. Item naming pattern

```text
<class> - <app_id> - <purpose> - <environment>
```

Lower case, separator ` - `. `app_id` is the stable ID in the ops catalog, not a
name inferred from the repository path. `environment` is one of `prod`, `uat`,
`dev`, `shared`, or `recovery`. Titles never contain a username, host, token
prefix or secret value.

| Class | Meaning | Examples |
|---|---|---|
| `backup` | Keys and passwords that protect backups | `backup - gitlab - age-private-key - recovery` |
| `infra` | Hypervisor, network and host access | `infra - proxmox - plan-token - shared` |
| `automation` | CI and automation identities | `automation - gitlab - ops-push - prod` |
| `runtime` | One app/environment runtime purpose | `runtime - mypocket - database-url - prod` |
| `access` | Human/device or break-glass access | `access - vm100 - ssh-breakglass - recovery` |
| `meta` | Notes about the vault itself | `meta - vault - conventions - shared` |

Existing items that do not follow the convention are migrated one consumer at a
time. Keep the legacy item active only until the replacement has been delivered,
verified and the old credential revoked; then mark it retired and archive it.

## 3. Tags

Every item carries these tags:

| Kind | Values |
|---|---|
| Always | `homelab` |
| Class | `class-automation`, `class-runtime`, `class-infra`, `class-backup`, `class-access` |
| Application | `app-<app_id>` or `app-shared` |
| Consumer | `consumer-gitlab`, `consumer-swarm`, `consumer-workstation`, `consumer-human` |
| Lifecycle | `lifecycle-active`, `lifecycle-rotating`, `lifecycle-retired`, `lifecycle-breakglass` |
| Environment | `env-prod`, `env-uat`, `env-dev`, `env-shared`, `env-recovery` |
| Rotation | `rotation-30d`, `rotation-90d`, `rotation-180d`, `rotation-365d`, `rotation-manual` |

Example: `backup - gitlab - age-private-key - recovery` has `homelab,
class-backup, app-shared, consumer-human, lifecycle-active, env-recovery,
rotation-365d`.

## 4. Fields

| Field | Rule |
|---|---|
| `credential` | Concealed primary value; use SSH key/document body only for the matching category |
| `username` | Optional service-account/login ID; omit for bearer tokens |
| `app_id`, `environment`, `purpose` | Must match title and ops catalog |
| `owner`, `consumer`, `delivery_target` | Human owner, exact job/service and GitLab/Swarm/file/human destination |
| `variable_names`, `scope` | Names supplied and least-privilege resource/operation scope |
| `created_at`, `last_rotated_at`, `expires_at`, `rotation_days` | ISO dates; expiry mandatory where the provider supports it |
| `status`, `replaces` | `active`, `rotating`, `retired`, `breakglass`; link the prior item during rotation |
| `recovery_notes` | How to rotate/rollback; never include the secret |
| Category | `PASSWORD` for tokens, `LOGIN` for service logins, `SSH_KEY`, `DOCUMENT`, or `SECURE_NOTE` |

## 5. Creating and reading items safely

- Build the item as a JSON template in an ephemeral memory-backed directory when available, with `umask 077` and mode `0600`; pass it with `op item create --template`, and delete it afterwards. Never put a secret on the command line, where it appears in the process list.
- Never print a concealed value. Compare or use it in memory; confirm with a round-trip check instead of showing it.
- Prefer `op run`, stdin, file descriptors or `*_FILE`. Read at the point of use without saving to disk:

```sh
op read "op://Homelab/backup - gitlab - age-private-key - recovery/credential" | age -d -i - -o OUT IN.age
```

App CI, runners and provisioning jobs must not receive a 1Password
service-account token. The owner-controlled provisioning workflow materializes
only the approved credential into a masked/protected GitLab variable or a
versioned Swarm secret. Recovery items are never copied to CI.

## 6. Local cache

Preferred ephemeral cache:

```text
${XDG_RUNTIME_DIR}/homelab-secrets/<app_id>/<env>/
```

Persistent cache is permitted only when the consumer cannot use stdin or
`*_FILE`, under `~/.local/share/homelab/secrets/<app_id>/<env>/`. Directories are
`0700`, files are `0600`, creation uses `umask 077` and atomic rename, and the
workflow has a TTL plus trap cleanup. Production secrets never live inside a
repository tree, even if ignored.

For local development only, `.secrets.local/` or `.env.local` is allowed when it
is covered by both `.gitignore` and `.dockerignore`, has mode `0600`, contains no
production value and is scanned as an ignored-file inventory. `.env.example`
contains only empty values or unmistakable placeholders.

Never pass a secret in argv, URL or a Git remote. Use stdin, `GIT_ASKPASS`, a
masked file variable, Docker/Swarm secret or `*_FILE`.

## 7. Items created for the GitLab backup (2026-10-31)

| Vault | Item | Purpose |
|---|---|---|
| `Homelab` (target; migrate from legacy recovery vault) | `backup - gitlab - age-private-key - recovery` | Decrypts every encrypted GitLab backup set on Drive. Round-trip verified; also verified against the real `age` binary on VM100 and by decrypting a real backup set |
| `Homelab` | `meta - vault - conventions - shared` | A short copy of this pattern, kept inside the vault |

Only the **public** recipient lives on the GitLab host, in `/etc/homelab-gitlab-backup/age-recipients.txt`. The private key is never stored on the host, on Drive or in Git.

## 8. Rotation

| Class | Rule |
|---|---|
| Backup `age` key | Yearly or on suspected exposure. Add the new recipient to the recipients file, **keep the old private key** (renamed `… (retired YYYY-MM)`) because old sets stay encrypted to it |
| Service-account and API tokens | Maximum 90 days unless provider constraints are documented; create new, update consumer, verify, revoke old and clear caches |
| Runtime DB/storage/signing credentials | Rotate by app/environment; Swarm secrets use versioned names and runtime/migration identities stay separate |
| Anything exposed in a shell, log or repository | Rotate immediately and record the event in the log, without the value |

## 9. Gaps to close

- Confirm that the other recovery-critical files on VM100 exist in 1Password too: `restic-password` and `rclone.conf` under `/etc/homelab-backup/secrets/` (unverified). If VM100 is lost, the restic repositories are unreadable without that password. They belong in `Homelab` as `backup - restic - repository-password - recovery` and `backup - drive - rclone-config - recovery`.
- Create or confirm the single `Homelab` vault, migrate items from all legacy Homelab vaults, verify every consumer and retire each legacy vault only when empty.
- Rename/tag every older item and populate owner, consumer, scope, rotation and lifecycle fields.
- Do not grant any automation service account access to the `Homelab` vault.
- Keep app build and delivery jobs free of 1Password service-account tokens; each job receives only the materialized key it needs.
- Move ignored production dotenv files out of repository trees and enforce `0700/0600` cache permissions.
- Add a second `age` recipient held offline, so one lost key cannot make all backups unreadable.

[^op-metadata-2026-10-31]: Item titles, categories and tags only; no values were read.
