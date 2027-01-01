# RustFS backup ownership migration

Status: in progress; production unchanged as of initial implementation.

## Operator requirements

- db-management on VM110 owns 01:00 Asia/Ho_Chi_Minh nightly RustFS all-bucket S3 backups, retry and
  worker recovery, bounded cleanup, verified upload to the already designated
  Google Drive folder, and status delivery to the homelab webhook.
- Keep GitLab and PostgreSQL's independent backup mechanisms. Retire duplicate
  scheduled execution rather than moving unrelated backup ownership.
- All infrastructure code belongs in homelab-ops. Application job/S3/Drive logic
  belongs in db-management. Vault is documentation/evidence, never executable
  infrastructure source.
- After acceptance, remove retired backup timers/units and stale schedule
  sources from VM100 without deleting completed runs, repositories, credentials
  needed for recovery, active config recovery jobs or relay consumers.
- Reconcile the final state into workspace/vaults/homelab so future chats do
  not confuse dormant legacy scripts with actual scheduled backup coverage.

## Observations

RustFS is Pi5 container rustfs, image 1.0.4, bind
/ssd-data/infra/rustfs:/data, about 1.3 GiB. Seven buckets observed: family-tree,
mac-ocr, mypocket, obsidian, qn-office, registry-data, whiteboard. Dynamic S3
discovery must determine coverage each run, not this historical list.

VM100 homelab-backup-rustfs.timer is disabled; intended schedule 04:00 ICT.
Latest local success marker refers to rustfs-20261021-210001 and snapshot
73424bdc85835990f57bd6618f6382577df5cbf95674a50b1387e90b3ba068be.
Marker time is 2026-10-22 ICT; this does not prove current remote readability.
Legacy code exports only current bodies and checks restored key/size only.

VM110 worker is alive with scheduling enabled, but has no RustFS provider,
source or historical job. It has failing duplicate PostgreSQL/Couchloom daily
jobs at 00:00 UTC (07:00 ICT). CouchDB recent receipts are manual 2026-10-28.
Databasus is a separate healthy service, not proof of this worker's coverage.

Both RustFS and the worker already attach to homelab-net; RustFS also attaches
to s3-net. No public S3 port should be added. Use private S3 routing and enroll
dedicated read-only credentials through immutable secret references.

## Implementation / verification

App work is on codex/rustfs-managed-backup based on the remote native-backup
branch, reconciled against source recovered from the live worker image. Source
main is older than production; preserve existing progress/discovery/policy
features rather than deploying main as an accidental downgrade.

1. Complete app provider, schedule, Drive verification, bounded cleanup,
   fenced failover, isolated restore, and public Markdown docs/tests.
2. Validate configured Drive destination and webhook from runtime references
   without exposing credential values. No fallback destination or local-only
   success. Keep webhook payloads redacted.
3. Declare RustFS aggregate source, dedicated secret refs, RustFS-only schedule
   allow-list, required Drive storage and cleanup limits through ops.
4. Reconcile db-management CI to the frozen single prod-<semver> source tag ->
   Mac build/test/push -> direct ops digest commit/internal receipt -> protected
   VM100 app-specific validate/migrate/deploy/verify/rollback contract.
5. Verify runner assignment, protected source/receipt tags and masked/protected
   HOMELAB_OPS_PUSH_TOKEN before release. No app SSH deploy or second tag.
6. Run a real all-bucket backup, restore from Drive into an isolated empty
   RustFS target, compare complete object/version/checksum coverage, verify
   webhook delivery and cleanup. Only then retire old RustFS execution and
   record final ownership/runbook/evidence in the vault.

No production-readiness claim is valid before step 6. S3 export does not include
server IAM identities or external KMS keys; verify their separate secret/config
recovery coverage. Logical export is not an atomic cross-application PITR.

## Progress

App foundation commit 01233a6 passes 221 tests, full typecheck/build. Source
includes recovered live features so release must not downgrade the worker.
Drive OAuth mounted on the worker is currently invalid_client. Pi5's official
rclone.conf works; its OAuth also passed an SDK read of the existing configured
databases folder 1S8YuQBnnEJW_2iungVncqnZlxuDJzEho. New immutable secret
enrollment must retain that folder, not create another destination.

Added retire-vm100-backup-units.py plus three fixture-based tests. It is
read-only by default and requires fresh all-bucket/Drive/restore/webhook
acceptance evidence before application, fixed VM100 identity, root and the
legacy lock. It archives unit definitions, refuses running legacy services,
and preserves completed payloads/unrelated recovery services. NOT executed on
VM100. Source schedule/legacy re-enrollment retirement remains pending.

Root GitLab web session can read API prerequisites; old automation tokens are
401. Project IDs: app 6, ops 7. App lacks Mac runner assignment, protected prod-*
and HOMELAB_OPS_PUSH_TOKEN. Ops has protected *-prod-* and online protected deploy
runner 11. Fix these through the new release contract before source release.

IAM metadata preflight: existing non-root RustFS read-only key can list versions
and read versioning but gets403 for policy/lifecycle/CORS/encryption/object-lock/
notifications on all buckets. Add a dedicated all-bucket read-only metadata
policy to that exact classified identity only. Enrollment must be dry-run by
default/idempotent, use the official pinned rc client with temporary mode0600
alias config, never expose secret values, and grant no Put/Delete/admin rights.
Root reviews the enrollment invocation before application. No IAM mutation has
been performed at this point.

2026-11-01 release enrollment applied through existing GitLab root session:
app6 assigned Mac runner9/protected prod-* Maintainer tags; app registry push
variables and90day scoped ops write_repository bot enrolled protected/masked;
ops7 immutable Drive/S3/webhook FILE inputs scoped production/db-management.
Legacy app OPS_REF override removed. No release tag/service deploy yet.
Registry JWT permission probes confirm pull+push for all3 app repositories;
ops CI_JOB_TOKEN allowlist includes app6; both main branches protected.
Mac runner9 rootless DinD prerequisites (privileged services and/certs/client)
are present. Preserve all unrelated route and VM120 backup work; current main
merged before release with upstream VM120 retention tests/docs retained.

Ops release733 failed before any service mutation: DockerCLI27.5.1 removes
config/secret references by ConfigName/SecretName, but runtime helper passed
IDs. Official source cli/command/service/update.go getUpdatedSecrets/removeConfigs
confirms names are the lookup keys. Old reference therefore remains when adding
the new same-target reference; no candidate task started, timestamps unchanged.
Fix emitted removal names with a CLI-semantics regression; keep rollback
receipts and failed receipt/source tags immutable. Release through a new app
source tag after pushing the reviewed ops fix.

Private ingress prerequisite audit during prod-0.2.2: livePi has no db-management
router despite committed catalog intent; backendroot/readiness200fromedge.
VM100 systemDNS resolvespublic103.82.21.202 with invaliddefaultcertificate.
Direct10.10.0.5 with originalhostname validatesLEwildcard butroute404.
Enroll ONLY approveddb-managementLANroute as initialinfraprerequisite using
canonicalops tested inode-preserving bootstrap (no appserviceupdate), preserve
allunrelatedroutes anddirtycatalogfiles. Healthconnector must target10.10.0.5
while retaining approvedhostnameSNI/Host/defaultCAverification; no globalDNS or
TLSverification bypass. Test actualtrustedTLS/wronghostname/untrustedCA and
unapprovedendpointfailclosed, plus liveVM100 TLSverifiedreadiness afterenrollment.

Private TLS fixture tests generate short-lived certificates with OpenSSL; db-management scoped ops jobs explicitly install openssl with python3. This keeps the runtime10/privateTLS regression executable on the DockerCLI Alpine runner image.

RealrestorePASSED7buckets/614versions/2523markers andall3webhookeventssent.
VM100retirement firstattempt stoppedbeforeunitmutation: rootopen('a') of
existing /run/lock/homelab-backup.lock wasdeniedby protected_regular behavior.
Retirement neverwriteslockcontent; openexistingregularlock O_RDONLY|O_NOFOLLOW,
keepLOCK_EX|LOCK_NB, refusemissing/symlink/nonregular paths. Preservefileowner,
mode,bytes,inode. Testreadonlyexistinglock, busylockrefusal andunsafepaths before
retryingtheacceptedretirement. No bypass/permissionchange ofsharedlock.


## Final acceptance — 2026-11-02 ICT

The preceding implementation ledger is historical. Production release
`prod-0.2.3` passed app pipeline 743 and ops pipeline 746. The selected job
`58cb4253-cb59-41a2-8a30-5a3ef00a9966` completed to the designated Drive folder;
full download verification and isolated logical S3 restore both passed for
7 buckets, 614 version bodies and 2523 delete markers. All three success events
were accepted by the canonical webhook. The worker owns the nightly 01:00
Asia/Ho_Chi_Minh schedule.

The existing-lock fix passed its regression checks and VM100 retirement then
completed: 23 enumerated obsolete unit/drop-in/editor-backup paths were archived
under `/opt/apps/homelab-backup/retired-units/20261101T172004Z` and removed.
No legacy backup timer remains. Historical payloads and independent owners remain.

The private VM110 restore report is retained at
`/var/lib/homelab-backup/restore-evidence-rustfs-20261101/58cb4253-cb59-41a2-8a30-5a3ef00a9966.json`,
SHA-256 `79e264ddb5ef431641a17aa474eca3ca6dc13477a8024cfaf586662afe03215a`.
Persisted restore evidence now points to its SHA-bound `vm110-host-report://`
reference. Final readback confirmed passed evidence, no successful-job staging
and no scratch containers or volumes. Operator code copies and local temporary
credential copies are removed after verification. This acceptance covers logical
data recovery; configuration/IAM cutover remains an explicit operator procedure
(`settingsApplied:false`), with no promise of arbitrary PITR or cross-VM HA.

Current context and detailed evidence are in the homelab vault at
`docs/deployments/rustfs-managed-backup-2026-11-01.md`.
