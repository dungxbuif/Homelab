---
type: Deployment
title: "DB-management, VM100 storage and credential audit"
description: "Read-only runtime evidence, bounded cleanup plan, and credential reconciliation gates"
timestamp: 2026-10-26T23:50:00+07:00
---

# DB-management, VM100 storage and credential audit

## Intent

Verify the live `db-management` application, identify VM100 backup/cache/file
growth without deleting recovery evidence, and reconcile human login records
for CloudBeaver, CouchDB and Databasus with their independent runtime auth
stores. No password value, token, cookie or secret payload belongs in this
document.

## Observed runtime

- The `db-management` Swarm stack has five services at `1/1` on VM110
  (`db-ops`, `10.10.0.32`). Pi5 (`10.10.0.5`) remains the manager, private
  DNS/Traefik edge and data-plane host.
- Application readiness, CloudBeaver status and GraphQL schema, and Databasus
  health returned HTTP `200` through the private Pi5 route.
- The application catalog exposed eight sources: two PostgreSQL, five CouchDB
  and one monitor-only Redis source. Job history contained 26 successful jobs
  and five retained historical failures; the newest observed job succeeded.
- VM100 root storage was 85% used (`164 GiB / 194 GiB`, `31 GiB` free).

## VM100 storage findings

1. `/opt/apps/gitlab/data/backups` uses about `51.47 GiB`. Older native GitLab
   archives account for `43.35 GiB` when retaining the newest archive; a
   conservative `mtime > 7 days` boundary currently selects `18.92 GiB`.
2. `/opt/apps/homelab-backup/runs` uses about `19 GiB`. The older of two
   complete GitLab staging runs is about `8.14 GiB`; smaller duplicate complete
   RustFS/config/database-instance runs total about `1.15 GiB`.
3. All nine legacy `homelab-backup-*` timers are disabled and no corresponding
   backup unit was running. The three `homelab-backup-db-ops-*` relay
   containers are active dependencies of the current source path and are not
   cleanup candidates.
4. Containerd, the GitLab registry, database/named volumes, rootless-CI active
   volumes, the newest verified staging run, and incomplete evidence are not
   junk. Direct deletion or broad volume pruning is prohibited.
5. The GitLab JSON log is unbounded and was about `694.5 MiB`, growing near
   `43 MiB/hour`. Rotation must be introduced through the reviewed service or
   daemon configuration; the live file must not be truncated.
6. `/opt/apps/whiteboard-v1-20261019T160500Z` is a `1.6 GiB` rollback checkout
   and requires a separate rollback-retirement decision.

## Cleanup plan and gates

1. Verify the newest remote Restic/Drive receipt, checksums and isolated GitLab
   restore before any local deletion.
2. Choose one native GitLab retention boundary:
   - conservative: delete only archives older than seven days (`18.92 GiB`
     observed candidate set); or
   - documented keep-one policy: retain only the newest verified native
     archive (up to `43.35 GiB` observed candidate set).
3. Preview candidates with metadata-only `find`/`du`; the existing staging
   cleanup script has no dry-run mode.
4. After approval, run the bounded staging cleanup with
   `BACKUP_LOCAL_RUN_KEEP=1` for GitLab, preserving incomplete evidence and the
   newest verified run. Evaluate the smaller complete duplicate classes only
   after their own remote receipt checks.
5. Add bounded GitLab Docker JSON log rotation in a reviewed deployment and
   verify size/file-count enforcement after restart or rollout.
6. Decide separately whether the Whiteboard rollback checkout can be retired.
7. Recheck guest free space. Reclaiming guest files does not prove Proxmox
   thin-pool recovery; discard/TRIM is a separate approved operation.

## Credential architecture and current status

- Credentials are independent; there is no shared SSO. CloudBeaver, CouchDB,
  Databasus, LiveSync users, backup proxy tokens and service accounts must use
  distinct generated secrets and separate 1Password items.
- CouchDB's current live admin credential authenticated successfully through
  the private route and its 1Password item was reconciled without exposing the
  value.
- CloudBeaver's mounted Swarm secret does not authenticate the persistent local
  admin. The corresponding 1Password item now reflects that runtime secret,
  but the login remains unusable; this requires supported admin recovery, not
  repeated login attempts or secret-only replacement.
- Databasus has one active bootstrap admin in its persistent data volume but no
  Swarm credential secret. Its password was reset through the supported
  version-matched CLI, saved to its dedicated 1Password item, and verified by
  the v3.60.0 sign-in API: HTTP `200`, a non-empty login token and no pending
  second factor. The token and password were not recorded.
- Ignored local credential references under `credentials/db-management-*` are
  now mode `0600` (previously `0644`). Keep 1Password as the human credential
  authority; versioned Swarm secrets remain service runtime copies.

## Credential change verification plan

1. Back up the relevant persistent auth/workspace data before recovery or
   reset.
2. Generate a unique password per service and save it only to its dedicated
   `Homelab-Automation` 1Password item.
3. CloudBeaver: use the documented admin-recovery workflow during an approved
   maintenance window, update/repoint the immutable Swarm secret, roll only
   CloudBeaver, verify new login, old-login rejection, non-anonymous
   `ADMINISTRATOR` role, GraphQL health and an unsaved private PostgreSQL
   `testConnection`.
4. Databasus: prefer authenticated Profile -> Change Password. If unavailable,
   use the v3.60.0 CLI reset for the known admin email, then verify login,
   workspace, provider/storage, retention, backup and isolated restore.
5. CouchDB: do not rotate casually. A future rotation must coordinate the
   authoritative Compose/env, live admin hash, backup proxy, db-management
   consumers and smoke tests; migrate away from container-environment secrets
   where supported.

## Rollback and exclusions

- Storage deletions have no local rollback; remote restore proof is the gate.
- CloudBeaver recovery must preserve the workspace volume and begin with a
  backup. Databasus reset must preserve `/databasus-data`.
- Do not change DNS/routes, delete volumes/snapshots, remove db-ops relays,
  truncate live logs, or run production restores as part of this plan.
- No public documentation surface changes are required: this is an internal
  operations/security workflow with no public API, configuration or user-facing
  behavior change.
