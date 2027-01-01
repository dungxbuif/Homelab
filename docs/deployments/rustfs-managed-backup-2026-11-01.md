---
type: Evidence
title: RustFS managed backup and restore acceptance
description: Current ownership, real Drive recovery proof and VM100 legacy-unit retirement
---

# RustFS backup — accepted 2026-11-02 ICT

**Status: complete for logical S3 data backup/recovery.** Runtime release
`prod-0.2.3`; nightly schedule **01:00 Asia/Ho_Chi_Minh**. This record supersedes
older notes that RustFS is outside db-management or has no recurring owner.

## Current ownership

- All infra/operational code is in `/Users/dungxbuif/workspace/projects/homelab-ops`.
- App/provider/scheduler code is in `/Users/dungxbuif/workspace/projects/db-management`.
- This vault is documentation/evidence only, not executable infrastructure.
- db-management owns `rustfs-all`: every bucket, including empty/new buckets,
  all retained version bodies, delete markers, metadata/tags/ACL and supported
  bucket configuration. PostgreSQL and GitLab retain their independent owners.
- RustFS 1.0.4 data lives on Pi5 at `/ssd-data/infra/rustfs` mounted at `/data`.
  Backups use S3 SDK; no hot directory copy is used.

## Accepted real point

| Item | Evidence |
| --- | --- |
| Job | `58cb4253-cb59-41a2-8a30-5a3ef00a9966`, succeeded; scheduled local-day attempt 2 |
| Drive receipt | [Selected point](https://drive.google.com/drive/folders/1PGw-JvIkMk_u91hFKOcYR2Hsj86KEUks), `gdrive://1PGw-JvIkMk_u91hFKOcYR2Hsj86KEUks` |
| Designated destination | Existing databases folder `1S8YuQBnnEJW_2iungVncqnZlxuDJzEho`; no alternate destination created |
| Coverage | 7 buckets, 614 version bodies, 2523 delete markers; 621 artifacts plus 3 completion controls, 656883382 artifact bytes |
| Backup completed | 2026-11-01T16:32:28.441Z = November 1, 23:32:28 ICT |
| Download and SHA-256 | Passed 2026-11-01T16:51:39.079Z = November 1, 23:51:39 ICT |
| Isolated data restore/readback | Passed 2026-11-01T17:07:19.142Z = November 2, 00:07:19 ICT; 7 buckets/614 versions/2523 markers, 3137 mappings |
| Mezon webhook | Canonical mounted value matches; backup-success and both verification-success events all `sent`, attempt 1 |
| Webhook timestamps | 16:32:29.396Z, 16:51:39.790Z, 17:07:19.886Z; HTTP acceptance by the intended webhook |
| Local cleanup | Successful staging row/directory absent; recovery temp dirs 0; own scratch containers 0/volumes 0 |

The 7 buckets are `family-tree`, `mac-ocr`, `mypocket`, `obsidian`, `qn-office`,
`registry-data`, `whiteboard`. Empty buckets and the marker-only history are
included. This is a complete real Drive download/restore check, separate from
synthetic protocol tests. No production bucket or service data was restored over.

Private report on VM110:
`/var/lib/homelab-backup/restore-evidence-rustfs-20261101/58cb4253-cb59-41a2-8a30-5a3ef00a9966.json`
(mode 0600), SHA-256
`79e264ddb5ef431641a17aa474eca3ca6dc13477a8024cfaf586662afe03215a`.

Persisted reference:
`vm110-host-report://vm110/var/lib/homelab-backup/restore-evidence-rustfs-20261101/58cb4253-cb59-41a2-8a30-5a3ef00a9966.json#sha256=79e264ddb5ef431641a17aa474eca3ca6dc13477a8024cfaf586662afe03215a`.
Resolve this private host reference with SSH/sudo. The original CLI temp reference
was replaced through a one-row fenced metadata update after validating the
retained report; checked_at/status/artifacts/jobs/outbox stayed unchanged.

## Runtime guarantees and boundaries

S3 source credentials are a restricted read-only service account, separate from
root: 23 read actions, wildcard bucket coverage, no source write/delete/admin
rights. New bucket discovery is automatic. Export compares inventories before
and after; unsupported/excluded/changed data fails the whole job.

Durable 180-second leases, 15-second heartbeats and generation-specific Drive
folders allow recovery after worker restart. Daily retry is limited to three
attempts with 5/30-minute backoff. The first attempt was interrupted by rollout
rollback; the successful second attempt was automatically scheduled. Whole-VM
loss has an independent database-free operator recovery procedure; automatic
cross-VM state replication/standby promotion is separate infrastructure.

The configured retention is 7 days while always protecting the newest verified
point. Success staging is removed; failed terminal staging follows 24-hour
forensic cleanup. Abandoned managed Drive attempt folders older than 24 hours are
checked by daily, source-scoped retention, protecting active IDs. Historical
legacy backup payloads/repositories/credentials and manual restore tools remain.

Metadata calls have 60-second cancellation; transfers have size-aware deadlines
up to 2 hours. Export/download share 20 GiB/100,000-file bounds and a 512 MiB free-space
reserve. First-run timing was approximately 58 minutes for export/upload,
18 minutes for download/verification and 16 minutes for isolated S3 replay/readback.
Reassess duration/capacity as the dataset grows; these are observed timings,
not a guaranteed RTO or cross-application point-in-time recovery.

The restore report explicitly has `settingsApplied:false`. Original version IDs
and timestamps map to new target identities. Configuration/ACL/retention/IAM,
external KMS and application cutover remain the documented operator review.
Scratch target lifecycle/notifications are deliberately not enabled.

A separate synthetic probe found RustFS 1.0.4 drops requested Expires on Put/Get;
all 614 actual source versions were checked and had no expiry. The unchanged
adapter passed the valid-expiry wire tests and correctly rejected the dropping
target fixture. This does not weaken the real current-point verification.

## VM100 retirement — completed

After the actual coverage, Drive download, restore and webhook gates passed,
`automation/backup-runner/retire-vm100-backup-units.py` archived and removed
**23** fixed legacy unit/drop-in/editor-backup paths at 2026-11-01T17:20:04Z.
Archive: `/opt/apps/homelab-backup/retired-units/20261101T172004Z`.
Acceptance: `/opt/apps/homelab-backup/acceptance/rustfs-20261101-58cb4253-cb59-41a2-8a30-5a3ef00a9966.json`.

Post-check: 0 matching definition paths, 0 backup timers, 0 loaded legacy backup
units after resetting the obsolete failed health unit. The helper acquired the
existing global lock readonly/no-follow, preserving its owner/content/inode;
no lock bypass or permission change was used. Only enumerated obsolete units
were removed. PostgreSQL/GitLab owners, unrelated recovery units, relays,
historical backup data, repositories and secret files were preserved.

Canonical old RustFS scheduled entry/producer branches are removed and both old
entrypoints refuse RustFS before touching locks/credentials/staging/markers.
The current scheduler is the worker, not the old VM100 04:00 timer.

## Release and access evidence

[App pipeline 743](https://gitlab.dungxbuif.com/dungxbuif/db-management/-/pipelines/743)
and [ops pipeline 746](https://gitlab.dungxbuif.com/dungxbuif/homelab-ops/-/pipelines/746)
passed for source `c04ae7cacdd9acd903957d6075726139ce338bb2`.
Mac runner 9 built/tested/scanned immutable API/worker/web refs; automatic ops
receipt `db-management-prod-0.2.3` triggered protected VM100 runner 11.

Private route and VM100 health verify the original hostname/SNI against the
Let’s Encrypt certificate while connecting to 10.10.0.5. A narrowly merged route
preserved unrelated edge entries and the shared LAN policy. The designated
Drive folder and point have user-only permissions, no anyone/domain grant;
quota had about 1.35 TB free. No secrets were placed in code, logs or this vault.

Failed source tags remain immutable: 0.2.0 stopped on emulated web Bun crash;
0.2.1 stopped before service mutation on Docker config/secret-name semantics;
0.2.2 automatically rolled back all 3 services after discovering absent private
routing/publicDNS mismatch. All were resolved without app SSH/Portainer delivery.
The final data point/recovery above used the accepted 0.2.3 release.

## Canonical operating instructions

- App: `docs/runbooks/rustfs-backup.md`, `docs/project-context.md`, `docs/ci-cd.md`.
- Ops: `automation/rustfs-backup/scratch-restore.md` (normal selected-run drill).
- Ops: `automation/rustfs-backup/disaster-recovery-without-sqlite.md` (lost VM/disk).
- Ops: `automation/rustfs-backup/README.md` (IAM/version compatibility).
- Ops: `automation/backup-runner/README.md` (retired execution/units and archives).

A healthy container is not backup proof. Use the selected Drive receipt and
persisted remote/restore evidence, with the private SHA-bound report above.


## Session cleanup

Final live readback reconfirmed the succeeded job, both passed verification
levels, the stable SHA-bound report reference, all three sent notifications,
zero successful-job staging rows and zero scratch containers/volumes. The API
readiness endpoint reported API and production worker healthy.

Removed the three task-owned VM110 helper code copies, local temporary
credential/session/config-export/source copies and pointer files; stopped the
local S3 SSH tunnel. Retained the private restore report, original IAM policy
rollback, bounded synthetic reports and historical backups. Failed-attempt
staging/remote fragments still follow the documented age-based cleanup policy.
