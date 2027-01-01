# Runbooks

Step-by-step operating procedures.

## Runbooks

- [Homelab automation operations](/docs/runbooks/automation-operations.md) — Safe operator workflow for audit, plan, approval, apply, verification, and rollback
- [Homelab Backup and Restore Runbook](/docs/runbooks/backup-restore.md) — Current backup paths, coverage gaps, restic runner procedures and restore order
- [Databasus backup operations](/docs/runbooks/databasus-backup-operations.md) — Verify, clean up and onboard PostgreSQL backups safely
- [Database Provisioning Runbook](/docs/runbooks/db-provisioning.md) — Provision a database and owner through the CI provisioning job, then enroll it in Databasus
- [GitLab Backup and Restore](/docs/runbooks/gitlab-backup-restore.md) — How GitLab is backed up to Google Drive, how junk and failures are handled, and the exact procedures and cautions for restoring after an incident or when moving GitLab to a new host
- [GitLab ↔ Pi5 Redis network operations](/docs/runbooks/gitlab-redis-network.md) — Installation, update, verification and rollback procedure for the standalone Pi5 Redis container used by GitLab
- [NetBird secret migration](/docs/runbooks/netbird-secret-migration.md) — Gated VPS control/relay secret cutover and acceptance
- [oMLX auth secret migration](/docs/runbooks/omlx-secret-migration.md) — Coupled Mac settings and inference-client file cutover, checks and rollback
- [Secret Rotation and History Purge Runbook](/docs/runbooks/secret-rotation-and-history-purge.md) — 
- [Vault Git protection](/docs/runbooks/vault-git-protection.md) — Local Git history and GitLab remotes for the Obsidian and Note vaults
