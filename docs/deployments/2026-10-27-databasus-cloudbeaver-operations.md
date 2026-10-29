# Databasus and CloudBeaver operations — 2026-10-27

## Intended behavior

- CloudBeaver must have one known `admin` credential that authenticates against
  its persistent workspace and the mounted runtime secret/credential record.
- Databasus must expose a named production workspace with an explicitly tested
  database connection, storage provider, backup policy, retention policy and
  restore evidence before it is treated as a production backup control plane.
- VM100 cleanup must preserve active services and backup evidence until remote
  receipt, checksum and isolated-restore gates pass.

## Current evidence before changes

- CloudBeaver is in the supported recovery wizard at `#/setup`; the
  final `FINISH` action is intentionally user-confirmed in the browser.
- Databasus API login succeeds. Its `Homelab Production` workspace now has one
  logical PostgreSQL database and one Google Drive storage, with a configured
  backup task; the production backup/restore evidence is recorded below.
- `db-management` is healthy and reports native PostgreSQL/CouchDB backup jobs;
  its five historical failed jobs remain an operational review item.
- VM100 has duplicate legacy backup data, but deletion is gated on current
  remote and restore verification.
- The latest `db-management` source is on the operator laptop at
  `10.10.0.13:/home/dungxbuif/workspace/db-management`, local `main` commit
  `535c81d` (ahead of `origin/main`). The laptop checkout passed 109 tests,
  typecheck and production build; it has not been deployed by this audit.
- The deployed `db-management` API exposes authentication, but its live
  SQLite `accounts` table currently contains zero rows. A pre-change database
  snapshot was created at
  `/var/lib/db-management/control.sqlite.before-account-20261027` on VM110
  (SHA-256 `8ad2f167c25dfddd9db5ec8b2eb7bb249b47f9fc38119acd647c16c38ae8359b`).
  The laptop SSH password is not used as the application password; the app's
  provisioning contract requires at least 12 characters.
- The latest auth/bootstrap implementation pass is currently blocked by the
  source laptop being offline: `10.10.0.13` did not respond to ping or SSH and
  port 22 was closed. No source patch or deployment was made from that pass.

## VM100 cleanup evidence — 2026-10-27

- VM100 remains at about `85%` usage with roughly `31 GB` free. The largest
  paths are GitLab data and backup staging; these were not removed blindly.
- The APT archive cache was checked while no apt/dpkg process was active, then
  cleaned with `apt-get clean`. It decreased from `113 MB` to `16 KB`.
- Two empty, stale GitLab staging runs were removed using `rmdir` only:
  `gitlab-20261016-033316` and `gitlab-20261018-193000`. No backup payload was
  present in either run.
- The two complete GitLab staging runs, GitLab native backup files, an orphaned
  CouchDB Docker volume, and the `whiteboard-v1-20261019T160500Z` rollback tree
  remain intact. Their deletion still requires a current remote receipt,
  checksum/restore gate, and an exact bounded target list.
- The VM100 retention wrapper is not installed at the documented path, and the
  old success markers are stale; automated retention was therefore not run.
- One bounded staging deletion was completed: the older complete run
  `gitlab-20261020-220000` was removed after its completion marker, manifest,
  checksum and restic summary were checked. The newer
  `gitlab-20261021-220021` run and all GitLab live/remote backup data remain.
  VM100 decreased from about `164 GB` used / `30 GB` free to `156 GB` used /
  `39 GB` free (`85%` to `81%`). GitLab and the three db-ops relay containers
  remained running and healthy.
- A second bounded cleanup target is the GitLab backup directory's 37 files
  selected by the conservative `-mtime +7` rule (about `20.3 GB`); files from
  the last eight days remain in place. This target is limited to regular files
  directly under `/opt/apps/gitlab/data/backups` and excludes live GitLab data,
  registry data, Docker volumes and remote repositories.
- The GitLab file cleanup completed: exactly 37 eligible regular files were
  removed. Nine recent backup/config files remain (18–21 October), the GitLab
  container still reports `healthy`, the three db-ops relay containers remain
  up, and VM100 is now about `71%` used with `58 GB` free.
- The unmounted rollback tree `whiteboard-v1-20261019T160500Z` was retained,
  while its two `node_modules` trees and generated `dist`, Playwright report
  and test-result artifacts (about `967 MB`) were removed. Source, config and
  migrations remain; current whiteboard services still report healthy.

## Implementation and verification plan

1. Complete CloudBeaver wizard with the user, verify login, GraphQL admin role,
   runtime secret alignment and credential-record alignment without exposing
   the password.
2. Configure Databasus only with verified existing database/storage credentials;
   test connection and storage first, then save backup/retention policy and
   perform an isolated backup/restore verification.
3. Reconcile the production-gates and credential-audit runbooks with actual
   results, including rollback paths and any unresolved gates.
4. Produce a read-only VM100 deletion manifest, then request approval for each
   bounded cleanup class before deleting anything.

## Databasus configuration evidence — 2026-10-27

- Workspace `086a5ec8-f509-454d-862a-816a6806504b` now has a Google Drive
  storage named `Google Drive backup`; its storage connection test returned
  `200` and `storage connection test successful`.
- A logical PostgreSQL database named `PostgreSQL production` was created with
  the existing internal `postgres:5432/postgres` endpoint and passed the
  direct connection test (`200`, `connection successful`).
- Backup policy is enabled with a daily schedule at `00:00`, encrypted output,
  retry-on-failure (three attempts), `BACKUP_FAILED` notifications, and a
  three-month time-period retention policy.
- A manual encrypted backup completed successfully: backup id
  `3f79c7ff-1d14-4409-89dd-1aeb2795241d`, duration about `3.9s`, stored on the
  configured Google Drive storage. Its payload is small because the selected
  production database currently contains no user tables.
- A second manual backup was triggered at `2026-10-26T17:28:26Z` to verify the
  worker after the daily schedule boundary. Backup id
  `2a20d67d-2ce8-46bb-8f84-eb3c22e26c4c` reached `COMPLETED` and reports
  encrypted output.
- A restore was completed successfully into the isolated temporary database
  `databasus_restore_verify_20261027`; the target was checked through `psql`
  and then dropped. Two earlier restore attempts were rejected because the
  restore endpoint expects the `postgresqlDatabase` logical connection object
  directly; those failed records are retained as audit history.
- A fresh API read confirms the workspace has one configured database and one
  Google Drive storage, and the backup configuration is enabled with the
  daily schedule and three-month retention policy. Databasus still reports
  the completed backup's own `restoreVerificationStatus` as `NOT_VERIFIED`;
  the successful isolated restore above is the independent verification
  evidence and should not be conflated with that UI field.
- The Google refresh token was refreshed successfully but was not written to
  the repository or this document.

## Safety boundaries

- Do not click the final CloudBeaver `FINISH` button on behalf of the user.
- Do not invent database or Google Drive credentials.
- Do not delete VM100 files, Docker volumes, containerd layers, registry data,
  snapshots or live logs until the documented gates pass.
