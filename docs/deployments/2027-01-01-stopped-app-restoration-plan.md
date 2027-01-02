# Restore stopped app baselines through homelab-ops

Status: implementation merged in [homelab-ops MR !225](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/225), and the runner bridge/selectors are merged through !268. All four app groups remain stopped. A fresh `cd-production` protected-web capture, baseline enrollment and per-app apply remain open under [#68](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/68).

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

The UI form was populated with clean values, but no new pipeline was observed
after submission attempts. Browser focus and macOS session access prevented
reliable control; no service update or baseline commit was performed during
that attempt. Coordinate one browser owner, create a fresh web capture, then
inspect its runner ID/tag, commit SHA, capture age, service IDs and full spec
hashes. Commit only a reviewed candidate under
`automation/swarm/stopped-app-baselines/<app>.json`; apply on current
protected main within 24 hours and inspect its rollback receipt. Do not
reuse an operator-side preflight as the accepted CI artifact.
