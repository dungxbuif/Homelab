# Restore stopped app baselines through homelab-ops

Status: all four fresh `cd-production` protected-web captures passed independent live review and their exact baseline files are merged through ops !273/!276. Family apply #233 proved internal readiness but failed the public-route gate and returned to the exact stopped baseline. All four groups remain stopped; route planning and per-app runtime acceptance remain open under [#68](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/68). Implementation and runner bridge/selectors were merged through !225/!268.

## Intended behavior and decision

Existing RelayHub, Family, MyPocket and Whiteboard services are enrolled in Swarm but have zero replicas. Normal app receipt release scripts assume a running predecessor and cannot bootstrap this state. Add a protected main web pipeline operation in homelab-ops that only scales a reviewed, immutable, stopped baseline to one replica, without changing image, environment, secret/config attachments, topology or schema. The normal single owner-created app prod tag remains the source-release mechanism after baseline recovery.

A capture operation emits only non-secret metadata and full-spec hashes. An operator reviews and commits the app baseline JSON in ops; apply requires that exact file on current protected main, runner ID 10 and the expected runner tag. Apply validates service identities, immutable image digests, VM100 placement, network membership, mounts, secret/config references and published-port rules, then uses the Docker Engine version compare-and-swap API to change replicas only. Dependencies start in declared order. Task image/node/health and app HTTP probes must pass. A failure rolls back each touched service to its original zero-replica spec and verifies no running tasks remain; concurrent drift is reported and never overwritten.

## Affected flow and artifacts

- New automation/swarm/restore_stopped_app.py and module README.
- Optional reviewed automation/swarm/stopped-app-baselines/<app>.json, initially absent (no automatic authorization of captured state).
- Protected web pipeline selection RESTORE_STOPPED_APP and RESTORE_ACTION=capture|apply, per-app resource groups identical to normal release. No extra delivery tag.
- Non-secret candidate/receipt JSON artifacts; raw Docker specs and environment values are never written or printed.

## Verification plan

Use fake Engine state with real compare-and-swap behavior to verify all four ordered app groups; reject unpinned image, wrong node, network/port/mount drift, wrong service ID and stale baseline. Inject update timeout after commit, health failure and concurrent edits; require exact stopped-spec rollback and truthful rollback-failed receipts. Parse CI YAML and verify protected-main web-only rules and app resource group isolation. Run focused tests, secret scanner and diff checks. No live scale or production deploy in this implementation task.

## Documentation audience

This is internal operational behavior. The module README is the operator and AI-readable command reference; JSON baseline/receipt is the machine-readable surface. Public application behavior and public API documentation do not change.

## Implementation and verification receipt

- Implemented capture/apply CLI, non-secret baseline and intent/rollback receipts, Engine version compare-and-swap replica-only updates, exact-spec checks, reverse rollback and concurrent-drift refusal.
- Added one capture job and four app-scoped restore jobs on protected-main web pipelines. Resource groups match normal release jobs. Shared branch toolchain jobs are excluded from recovery pipelines. No new app release or delivery tag is introduced.
- Used current fetched ops CI selectable tag `homelab-vm100-deploy`. On 2027-01-01, [GitLab runner #10](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/runners/10) showed **Online Idle**, **Protected**, tag `homelab-vm100-deploy`, and one assigned project: `homelab/homelab-ops`. Its description is `homelab-cd-production`; older jobs displayed `cd-production` from the previous tag. That was the implementation-time state; the current owner contract selects `cd-production`. The [2 January coordinated bridge](2027-01-02-production-runner-tag-bridge.md) adds the new tag before [ops !268](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/268) changes selectors and runtime guards. Keep ID10 and protected-main checks; do not schedule capture until the bridge readback and source merge are accepted.
- Read-only actual VM100 metadata checks passed all 13 existing stopped services. Inspected pinned images, topology, port 18080 and existing healthchecks. Family's old pinned image already declares Bun `/readyz` with status `ready`; app readiness reuses Docker's configured healthchecks. NATS existing args include monitor 8222; MyPocket worker uses process/stable-task evidence.
- `python3.12 -m unittest -v automation/tests/test_restore_stopped_app.py`: 14 tests PASS (including CI YAML parsing, all app groups and fault injection). `python3 -m py_compile` PASS; secret scan and whitespace checks PASS after staging the new files.
- No baseline JSON was committed, no Docker Engine update was sent, no scale/migration executed. This is reviewable recovery tooling, not a claim that apps have been restored.
- Hard host loss/SIGKILL can interrupt rollback; unfinished intent receipts must be reconciled before another operation. Replica rollback restores specs/stop state and cannot undo app data writes.
- Module human/AI reference: `automation/swarm/RESTORE_STOPPED_APP.md`; structured artifacts use schema_version=1. Public app API/login behavior does not change, so public app docs need no update.

## 2 January live preflight and remaining gates

Runner ID10 was read through GitLab API as online, unpaused, protected and
locked to the ops project, with both `homelab-vm100-deploy` and
`cd-production` tags. The legacy tag is retained for queue rollback. Current
ops source selects `cd-production` and requires the same tag in its runtime
guard. Earlier capture pipelines [#226](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/226)
and [#227](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/227)
used the predecessor selector; latest main pipeline #228 was a legacy
provisioner operation, not a new capture receipt.

The Run pipeline rejection was traced to a trailing newline in clipboard
values. [Ops !269](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/269)
documents clean form values; the strict workflow allowlist remains intact.
Use literal `RESTORE_STOPPED_APP=my-family-tree` (or another declared app)
and `RESTORE_ACTION=capture` with no newline. An API-created pipeline has
source `api`, so it cannot substitute for the required source `web`.

A fresh read-only VM100 preflight re-ran `validate_shape` for all 13 existing
stopped services. All four groups passed identity, immutable image, expected
overlay membership, mount, published-port, placement and stopped-task checks.
This was operator review evidence, not a protected capture artifact, and it
does not authorize baseline enrollment or apply.

| Group | Stopped services | Credential state visible through names only | Additional review |
| --- | ---: | --- | --- |
| RelayHub | 4 | `relayhub_v1_secret_encryption_key`, `relayhub_v1_staging_db` mounted | Confirm the declared staging DB source is the intended baseline before accepting production access. |
| Family | 1 | S3 secret files mounted; `DATABASE_URL` remains an environment key | Keep its inline DB credential until the replacement is verified; map the runtime-secret migration before accepting the new release. |
| MyPocket | 3 | Legacy credential environment keys remain on API/worker; one assertion secret file on API | Baseline recovery must not be called secret migration or OIDC completion. Runtime replacement remains a separate verified cutover. |
| Whiteboard (`devtool`) | 5 | Versioned role-specific secret files on backend/collab/feature worker | Confirm the mounted payload and DB boundary during app-specific release acceptance. |

During the earlier AX control attempt, the UI form was populated with clean values, but no new pipeline was observed
after submission attempts. Browser focus and macOS session access prevented
reliable control; no service update or baseline commit was performed during
that attempt. Coordinate one browser owner, create a fresh web capture, then
inspect its runner ID/tag, commit SHA, capture age, service IDs and full spec
hashes. Commit only a reviewed candidate under
`automation/swarm/stopped-app-baselines/<app>.json`; apply on current
protected main within 24 hours and inspect its rollback receipt. Do not
reuse an operator-side preflight as the accepted CI artifact.

## Family capture acceptance and baseline enrollment decision

Protected web pipeline [#229](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/229)
completed successfully on current ops/main `404e7d335f66c8b2166f673bcecacc38ae87dbf9`.
Its only job [727](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/727)
used runner ID10 and selectable tag `cd-production`; the exact variables were
`RESTORE_STOPPED_APP=my-family-tree`, `RESTORE_ACTION=capture`.
The candidate was captured at `2027-01-02T03:39:57.890912+00:00`, with raw
artifact SHA-256
`e51feb575186472fc61ee780061ede6bc912bcf8639c95b23389510f019ee2f2`.

An independent live readback matched every candidate field, including service
ID `jempdsub0vzr8nznwwj4bswn4`, normalized full spec hash
`a204448e4b6fcf35ade99f75799e7e500f4e384dcb24fc9fa2a983ee9c07591b`,
immutable image digest, exact two-overlay boundary, uploads bind mount, two S3
secret references, environment key set and absence of published ports. The
candidate passed schema and age checks. This accepts the exact candidate for
enrollment at `automation/swarm/stopped-app-baselines/my-family-tree.json`.

After review and merge, run a new protected-main source-web apply for Family.
The existing compare-and-swap gate must recheck the stopped hash and current
main, change replicas only, then prove task/container health and the public
`https://family.dungxbuif.com/readyz` probe. Require the sanitized receipt and
exact stopped rollback if health fails. This baseline keeps the existing
credential representation; it does not establish Infisical migration, OIDC
release or authorization to delete local credentials.

## Remaining candidate acceptance

The other three protected-web captures completed on ops/main
`02d842284f8225639af2ad4cd8cd425673755dce`. Each contained only its declared
capture job, used runner ID10/tag `cd-production`, and had exact app plus
`RESTORE_ACTION=capture` variables. Independent current VM100 readbacks
matched all candidate service metadata, including full normalized spec hashes.
Each candidate passed schema and age validation.

| App | Pipeline/job | Captured UTC | Raw artifact SHA-256 | Matched services |
| --- | --- | --- | --- | ---: |
| RelayHub | [230](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/230) / [728](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/728) | 2027-01-02 03:42:24 | `dff89888d40ce2f08774f99ebaccfa62b6c2cc3551ee5d9c42083cd751980790` | 4 |
| MyPocket | [231](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/231) / [729](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/729) | 2027-01-02 03:43:24 | `43d0430b843db572cec12361b5f726c531e298d6560f11c022bea5e376b67b09` | 3 |
| Whiteboard (`devtool`) | [232](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/232) / [730](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/730) | 2027-01-02 03:44:13 | `0e87054761fc6b555829ecd686fefac17c1b5768a45a28a54978e22832508fc7` | 5 |

The exact reviewed bytes were enrolled through
[!273](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/273)
(Family) and [!276](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/276)
(the other three), leaving ops/main at
`3ddc3479adcf6901b4a611a548ec00da31424118`. An apply must
occur within 24 hours of the candidate's full `captured_at` timestamp and must
recheck live stopped hashes/current main. Run Family first, inspect its receipt,
then proceed one app at a time. Baseline acceptance preserves the existing
image and credential shape only; app-specific OIDC and runtime-secret releases
retain their own acceptance gates.

## Family apply: internal health passed, route gate rolled back

Protected source-web pipeline [#233](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/233)
ran the sole job [731](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/731)
on runner ID10/tag `cd-production` against ops/main `3ddc3479` with exact
`my-family-tree`/`apply` variables. It finished failed at
`2027-01-02T03:50:37.775Z` after public readiness could not pass.

The app task ran from the exact pinned image and matched the expected
replica-only spec hash
`b04dce8228373dc091c9ee727fd294b4bdd75893be3cb00cbeb9d7f6f5e4ecc2`.
Docker health was healthy, and an independent localhost request inside that
container returned HTTP 200 with `{"status":"ready"}` from `/readyz`.
Both public `/readyz` and `/healthz` returned HTTP 404. The active Pi5 Traefik
file `/home/dungxbuif/edge/traefik/dynamic.yml` has no Family route; this is
consistent with the source catalog's `exposure: 'off'`, so it is not evidence
of a missing app readiness endpoint or unplanned route drift.

The sanitized pipeline receipt reports
`rollback.family-tree=exact-stopped-spec-restored`. Its raw artifact SHA-256 is
`8c2fdb1e47df98d990cdd1e87994c77c5ef5fc679e3b453f00385c2d0945138f`.
Independent post-job inspection proved replicas zero, no running Family
container, original normalized spec hash
`a204448e4b6fcf35ade99f75799e7e500f4e384dcb24fc9fa2a983ee9c07591b`,
and every enrolled metadata field unchanged. No direct scaling or route
mutation was used to make the job pass.

Before another apply, reconcile the desired route exposure and guarded edge
enrollment with this restoration command's required public probe. The route
owner must review and implement that source/config change separately; keep
all other app applies pending. Replica rollback does not claim to reverse any
database effects from the briefly running task. Infisical, OIDC and local
credential deletion remain separate unfinished work.

Read-only inventory for the remaining apps found the same intentional `off`
state and no active Pi5 route for `relayhub.dungxbuif.com`,
`money.dungxbuif.com` or `whiteboard.dungxbuif.com`. Pi5 Traefik is already
attached to `edge-http-net` and `family-ingress-net`. The source Whiteboard
backend still names `whiteboard-frontend`, while the enrolled actual service
is `devtool-frontend`; review this backend as part of route staging. Existing
container health contracts confirm Family port 3000, MyPocket web port 80,
Whiteboard frontend port 80 and RelayHub admin port 8080. Do not enable the
catalog unchanged or run the other app applies before route verification.
