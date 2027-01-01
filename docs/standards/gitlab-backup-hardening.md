# VM120 backup reliability work — 2026-11-01

## Current acceptance result

The candidate/deployment notes below are chronological evidence, superseded by
this result: release `4c14155` is deployed and the real backup plus post-backup
retention completed successfully (systemd inactive/dead, Result=success,
ExecMainStatus=0). At 20:45:08 Vietnam time retention logged deletion of only
`20261031T062156Z` after verifying retained payload checksums. A subsequent
remote listing confirmed exactly seven sets, including the newest
`20261101T133729Z`; the deleted set is absent and `.partial` is empty.
Native staging is 4 KiB, no work directory remains, and exactly two local
encrypted sets remain (874 MiB total state directory).

Backup timer: 09:00 Vietnam time plus up to five minutes jitter; independent
sweep: 12:00 plus up to five minutes jitter. Both enabled and persistent.
They share `/var/lib/homelab-gitlab-backup/lock`; contention exits 75.
Retention preserves GFS buckets (14 daily, 8 weekly, 6 monthly), pins, and
at least seven verified sets; at most three targets are deleted per sweep.
On cleanup errors inspect the failure notification/journal and run sweep
without `--apply` first. Stale partial cleanup has a 24-hour threshold.
Keep the old release for rollback by restoring the previous `current` symlink
only while both jobs are idle and holding the same lock.

Fourteen tests cover checksum corruption with real rclone, lock contention,
retention minimum/pins/deletion budget, invalid dates, symlinks, and actual
shell cleanup code with upload/move/delete failures. No production fault
injection was performed. A power loss may leave staging until the next
sweep/backup; this is bounded recovery, not a promise of zero transient files.
Registry is excluded; this acceptance covers native GitLab backup and
retention, not registry disaster recovery or a new full restore rehearsal.

## Evidence and scope

Authenticated Proxmox SSH and read-only debugfs access to VM120's disk
verified its SSH public host key. Direct SSH then confirmed the deployed
release: `1cc07ce2417dc4c881ffa01a2b627521cc946fd2b1740e038083da74d2b83fd6`.
Backup and sweep completed on November 1 with exit 0. Backup logs record
four matching remote files, zero differences, 38 repositories, and set
`20261101T020459Z` promoted. This does not prove failure-path safety.

## Required changes and verification

Recover the deployed scripts into source control before changing runtime.
Serialize sweep with the backup's state-directory lock. Fail visibly when
container cleanup fails. Verify cleanup results rather than unconditionally
claiming partial data was removed. Handle an interrupted remote move, including
a partially created destination. Reject invalid retention inputs and avoid
following local symlinks. Check remote set validity before destructive retention.

Test with isolated fake command adapters and temporary data: lock contention,
upload/move/delete failures, interrupted runs, invalid names, pinned sets,
minimum retained sets, and bounded deletion. Deploy an immutable release only
after these checks, then inspect dry-run retention and a real backup result.
Never fault-inject against production backup sets.

GitLab registry is excluded by the current native backup. This work must not
claim that native backup proves registry recovery. Historical backup data is
preserved while repairing the implementation.

These are internal operator scripts; no public application API changes.

## Candidate verification

Eight isolated Python safety tests pass: lock contention prevents remote IO,
invalid timestamps are ignored, symlinked sets are excluded, retention keeps
the minimum and pinned sets, container deletion errors propagate, pinned
incomplete sets survive, invalid COMPLETE blocks verification, and corrupt
payload checksums fail verification. Shell syntax validation passes.

Candidate sweep dry-run executed on VM120 on 2026-11-01 with its real
environment and remote credentials: exit 0, no proposed deletions. No runtime
release switch or destructive sweep has been performed. Remote retained-set
payload validation is only invoked when applying a plan with retention
deletions; this dry-run does not prove that branch against real payloads.
Upload/move failure injection, deployment, and a full post-deployment backup
remain required. Candidate path: `/tmp/gitlab_backup_tools_candidate.py`.

Follow-up: 12 tests now pass, including execution of the production shell
cleanup and promotion functions with fake external commands. Failed upload
purges its partial directory; failed move purges both partial and destination;
failed purge is reported; a promoted backup is preserved when container
cleanup fails and the process returns nonzero. The first test attempt hit
macOS Bash 3's empty-array/nounset behavior in the fixture; matching the real
nonempty retry arguments fixed the fixture. These tests do not exercise the
entire native GitLab export. Deployment and a real backup remain outstanding.

## Deployment in progress

Release `4c14155` was installed on VM120 under the backup lock and published
through an atomic `current` symlink replacement. Previous release is retained
as `1cc07ce2417dc4c881ffa01a2b627521cc946fd2b1740e038083da74d2b83fd6`.
Both jobs were inactive before publication. Script SHA-256 matches source.
An operator-triggered systemd backup is running as set `20261101T133729Z`,
invocation `ff516a43a78046e9abc1453b862bd27b`. Native export observed active.
Do not restart solely because the observing SSH session ends; inspect this
invocation and systemd state first. Completion evidence is still pending.

An additional local-backend integration test uses real rclone to verify the
three checksummed payloads, then modifies one payload and confirms rejection.
All 13 tests pass. This verifies checksum handling without touching production
backup data. The real backup has advanced from native export to remote
download verification (`rclone check`).

Live run result: set `20261101T133729Z` promoted at 13:40:36 UTC
(20:40:36 Asia/Ho_Chi_Minh), 458772480 native/config bytes, 38 repositories.
Download comparison: four matching files, zero differences. No work directory
remained; native staging returned to 4 KiB, local sets bounded to two
(`20261101T020459Z`, `20261101T133729Z`). ExecStartPost sweep remains active,
streaming SHA-256 verification of retained remote sets before retention.
Do not treat the service's interim Result=success as final completion while
SubState=start-post. Observer session 55002 tracks this same invocation.

Live lock contention verification: a second dry-run sweep returned 75 with
`backup or sweep holds the lock` while ExecStartPost was active. A fourteenth
isolated test verifies that an apply plan with 13 eligible old sets invokes
only three purges and never purges any of the seven verified retained sets.
All 14 tests pass. Remote verification continues to advance through different
retained sets; changing rclone child PIDs/targets confirm live progress.
