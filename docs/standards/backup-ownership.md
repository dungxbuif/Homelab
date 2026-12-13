# Backup ownership and host boundaries

Status: active from 2026-11-01.

## Decision

Backup execution, health checks, and retention are owned by the host that
actually runs the export. VM100 is no longer a control point for GitLab or
database backup state.

| Scope | Owner | VM100 behavior |
| --- | --- | --- |
| GitLab native backup, freshness, and retention | VM120 (`gitlab_gitlab`) | No GitLab backup unit, timer, marker check, or local GitLab staging cleanup |
| Primary PostgreSQL/database backup health | DB backup owner (Pi5/DB operations worker) | No database marker or remote database health check |
| VM100-local application/config backup | VM100, only where explicitly enabled | May keep its own config/restore checks; unrelated hosts are not inspected |

Historical backup repositories and completed staging runs are preserved by
this change. Removing ownership logic must not delete recoverable backup data.
Only an explicitly verified, empty incomplete staging marker may be removed as
housekeeping.

## Runtime contract

The VM100 health unit must use an explicit class allow-list and must not call a
remote Pi health command that reports database state. Shared backup scripts may
still contain database/GitLab adapters because the DB operations worker and
VM120 deployment use those adapters; deployment targeting, not shared source
deletion, enforces host ownership.

## Verification

After deployment, verify all of the following on VM100:

1. No GitLab or database backup timer is enabled or running.
2. `homelab-backup-health.service` checks only VM100-owned classes.
3. The health journal contains no GitLab/database marker or Pi database-health
   failure.
4. Existing backup repositories and historical completed runs remain present.

VM120 must be checked separately for GitLab backup freshness and retention;
VM100 is not used as a proxy for that check.
