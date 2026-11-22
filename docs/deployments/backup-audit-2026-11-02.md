---
type: Evidence
title: Backup follow-up audit — 2026-11-02
description: Read-only verification of November 1–2 GitLab, RustFS and PostgreSQL backups
---

# Backup audit — 2026-11-02, approximately 19:50 ICT

Read-only audit; no backup, retention, restore, deployment or credential changes
were triggered. Times below are Asia/Ho_Chi_Minh unless marked UTC.

| Owner | November 1 | November 2 | Current conclusion |
| --- | --- | --- | --- |
| GitLab native / VM120 | Scheduled set `20261101T020459Z`, COMPLETE at approximately 09:08; additional set `20261101T133729Z` | Set `20261102T020139Z`, COMPLETE at 09:05:17 | Remote completed sets present both days |
| RustFS / db-management | Accepted real backup at 23:32; isolated full logical restore passed November 2 at 00:07 | 01:00 attempt failed upload/verification at 01:46; automatic retry 01:51 succeeded 02:44:55 | Retry recovered; latest backup succeeded, no separate restore evidence yet for this newer point |
| PostgreSQL / Databasus | 15 configured logical jobs COMPLETED around 07:00 | Same 15 jobs COMPLETED around 07:00 | Dump/upload healthy; scheduled restore verification unhealthy |

## GitLab evidence and limit

Drive sets folder: https://drive.google.com/drive/folders/1S8Qeq1h_QTXELSrPmG863sbmPDs3hkZI

Latest set: https://drive.google.com/drive/folders/1FevrXV9irBmMk1RSJu2qHA6qFKW_5i_k

Both daily sets contain native.tar.age, config.tar.age, manifest.json,
checksums.sha256 and COMPLETE. Latest native encrypted payload is 482411704
bytes versus 456846424 yesterday. Both manifests record GitLab 18.11.11,
38 repositories and registry_included=false. Seven completed set folders
remain; the remote .partial folder is empty. This audit checked remote inventory
and manifests, not full decryption/download checksums or a new restore rehearsal.
VM120 SSH is blocked by a changed host key, already tracked in HEALTH-06.
No host-key bypass was used; today's systemd exit, retention and webhook result
therefore remain unverified directly.

## RustFS evidence and limit

Read-only worker SQLite shows failed job
`743b653b-333f-4a1a-bcd3-879d1fec981d` with bounded error
`Google Drive backup upload or verification failed`; retry
`478664cb-cb6e-493a-975e-b6509817c161` succeeded at
2026-11-01T19:44:55.182Z (November 2, 02:44:55 ICT).

Latest point: https://drive.google.com/drive/folders/1zeJn8DxP6pvOvBh-kpBao_ZdrjILPrlM

Its COMPLETE, checksums.sha256, manifest.json and rustfs payload directory
are present remotely. Failure and recovery success notifications are both sent,
attempt 1. The precise transient Drive failure is not exposed by the bounded
error; no unsupported root-cause claim is made. Latest separately persisted
remote-download/full logical restore proof remains job
`58cb4253-cb59-41a2-8a30-5a3ef00a9966`, not the newer daily point.
Three RustFS staging rows from the two failed jobs remain stale, all younger
than the 24-hour forensic cleanup threshold at audit time; no successful
RustFS staging row remains. Other-provider staging was not classified here.
See [initial acceptance](rustfs-managed-backup-2026-11-01.md).

## PostgreSQL verification incident

Databasus read-only PostgreSQL metadata confirms 30 COMPLETED jobs across both
days, no failed backup rows, all 15 configured sources AVAILABLE with null
last_backup_error_message, enabled daily schedules and retry. Live Drive listing
confirms 15 payloads plus 15 matching .metadata files on each date, no missing
pair. Storage: https://drive.google.com/drive/folders/1Zyu5LIzQOHkLRMaBQ3Do3kRFoHo87F-j

Verification agent pi-verifier-1 last_seen_at is
2026-10-31T14:27:58.097976Z = October 31, 21:27:58 ICT.
Four November 1 checks (netbird, netbird_idp, homelab, n8n) timed out with
`verification was not picked up by any agent in time`; relayhub and
netbird_activity were canceled when superseded. Six November 2 checks remain
PENDING: relayhub, netbird_activity, homelab, netbird, netbird_idp, n8n.
No fresh successful restore verification exists in this two-day window.
This is an agent pickup/availability failure, not evidence of pg_restore failure
or backup corruption. Investigate the Pi5 service, connectivity and enrollment
before controlled re-verification. Pi5 direct SSH access was unavailable in this
session; the host-side cause was not established.

Scope: these are the 15 configured shared-cluster PostgreSQL jobs, including
the legacy shared gitlabhq_production DB; that DB does not replace the native
VM120 GitLab backup. A full live-cluster inventory comparison, other dedicated
PostgreSQL instances and globals/roles exports were not revalidated here.

## Follow-up priorities

1. Restore pi-verifier-1 connectivity and prove controlled restore verification.
2. Diagnose the transient RustFS Drive failure; monitor subsequent daily runs.
3. Resolve VM120 SSH host-key provenance using trusted console evidence, then
   inspect systemd/retention/notifications directly.

Public documentation is unchanged: this is a private operational audit, with no
product/API/configuration behavior change.
