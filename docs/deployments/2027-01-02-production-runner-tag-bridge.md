# Production runner tag bridge before stopped-app recovery

Status: dual-tag bridge applied and read back; selector MR remains unmerged.
No baseline capture/apply or app deployment.
Tracks [ops #68](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/work_items/68)
and [ops MR !268](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/268).

## Intended behavior and documentation plan

The current owner AGENTS contract selects protected runner ID 10 by
`cd-production`. Reconcile the runner and GitLab-to-Swarm standards, stopped-app
recovery record, and deployment index with the actual runner and a coordinated
transition. Preserve the single owner-created app `prod-<semver>` source tag,
immutable digest promotion and ops-only deployment. Verification consists of
GitLab API metadata readback, focused source tests, reviewed selector changes,
and a later protected-main capture receipt. Capture/apply is a separate task.

These private Markdown references are the human and AI-readable surfaces.
No public app/API behavior changes, so public app docs need no update.

## Observed state on 2 January 2027

A read-only API check found runner ID 10:

| Field | Observed value |
|---|---|
| Description | `homelab-cd-production` |
| Selectable tags | only `homelab-vm100-deploy` |
| State | `online`, `paused=false` |
| Protection | `ref_protected`, `run_untagged=false` |
| Assignment | `locked=true`, project ID 1 `homelab/homelab-ops` |

Ops !157 intentionally selected the legacy tag. Existing source uses that tag,
so changing source before runtime would leave deployment jobs pending. The
latest owner contract requires `cd-production`; its role and host do not change.
The clean GitLab vault main already named `cd-production` in the runner
standard, while the GitOps standard and restoration receipt still named the
legacy tag. Dirty primary-vault files were preserved, not imported wholesale.

Restoration implementation [ops !225](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/225)
is merged (`c3bd1deb72fae5a4ac3ef248b246aa1d36a0b6b7`). No accepted baseline
or production restoration is established by this record.

## Exact activation sequence and rollback

1. Pause new app receipt creation and verify runner ID 10 has no running
   deployment. Save only the sanitized fields above and current tags.
2. Update **only** ID 10's tag list to `homelab-vm100-deploy,cd-production`.
   Preserve executor, token, host, assignment, protection and untagged settings.
3. Read runner ID 10 and project ID 1 runner assignment back. Require both tags,
   online/unpaused, `ref_protected`, `run_untagged=false`, locked and assigned
   to ops. If any check differs, restore the saved tag list and stop transition.
4. Review/merge these vault standards and ops !268 only after that readback.
   !268 changes active CI selectors/includes and the restoration runtime guard;
   it must remain unmerged while the runner has only the legacy tag.
5. Run protected `main` web pipeline with `RESTORE_STOPPED_APP=<one app>` and
   `RESTORE_ACTION=capture`. Review runner ID/tag evidence and candidate metadata.
   Keep `apply` gated by separate baseline review and app dependencies. No app
   release tag is required for metadata capture.
6. Retain both tags until accepted current-source scheduling and an audit of
   active selectors plus queued jobs. Then remove the legacy tag in a separate
   recorded operation. This record does not claim that removal occurred.

If the new selector cannot schedule, retain both tags and revert ops !268.
Previous source continues selecting the legacy tag. Reconcile queued jobs before
removing `cd-production`; never remove the legacy tag while old jobs need it.
A source revert changes scheduling only; it does not revert app data or scale.

## Applied bridge receipt

The coordinating agent updated only runner ID 10's tag list, adding
`cd-production` while retaining `homelab-vm100-deploy`. Post-write API readback:
`online`, `paused=false`, tags `[homelab-vm100-deploy, cd-production]`,
`ref_protected`, `run_untagged=false`, `locked=true`, assigned only to
`homelab/homelab-ops`. The documentation agent independently repeated this API readback and all
listed predicates passed. No runner token or executor change was required.
Ops !268 remains unmerged at this receipt. The dual-tag merge prerequisite is
satisfied; source review and vault reconciliation remain required.

## Prepared verification and remaining gates

Ops !268 commit `8f01ed3` passed 47 focused Python tests and 7 Ruby event-matrix
tests (710 assertions), plus `git diff --check`. The restore guard rejects a
legacy-only runner tag. The source-preparation task performed no runner mutation or capture/apply;
the coordinator subsequently applied the bridge recorded above.

Remaining: source review/merge, protected-main
capture, reviewed per-app baseline enrollment, then one-at-a-time apply with
health/access/rollback evidence. The runner ID and protected-main guards remain
mandatory throughout. See the [restoration plan](2027-01-01-stopped-app-restoration-plan.md).
