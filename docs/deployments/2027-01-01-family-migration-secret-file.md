# Family migration with a Swarm database secret

Status: [ops MR !226](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/226) merged into the secret-migration integration branch; no production deployment.

## Intended behavior

Family runtime accepts either legacy `DATABASE_URL` or `DATABASE_URL_FILE`.
The release migration must also support the file form without reading secret
bytes into the runner filesystem, command line, logs, or service environment.
The existing inline path remains available during phased secret migration.

## Decision and flow

For the file form, validate exactly one matching Swarm secret reference, then
create a temporary singleton Swarm service from the promoted immutable image.
Attach only that database secret and the Family data overlay, constrain execution
to the current manager node, disable restarts and image health checks, and run
`/app/scripts/migrate-release.mjs`. Pass only `DATABASE_URL_FILE` as environment.
Require exactly one task completing with exit code zero; reject retries,
replacement tasks, failed/rejected/orphaned tasks and timeout. Remove the job
service and wait for its task to leave active states before application topology
validation. No source bind, uploads mount, ingress overlay or S3 secret belongs
to the migration job. Concurrent application updates remain guarded by the
existing release compare-and-swap checks and exact rollback policy.

## Verification plan

Focused Python tests will cover the exact digest/network/secret projection,
zero secret values in argv or environment, task completion and wrong-node or
multiple-attempt refusal, failure/timeout cleanup, invalid file attachments and
existing legacy inline migration behavior. Live acceptance requires the protected
ops release pipeline and an application image containing file-aware migration
code; this change does not create a production release tag.

Public app behavior and API are unchanged; this is protected deployment
operation documentation. The app migration file reader already exists on the
Family OIDC feature branch.

## Verification result

39 Family release tests pass with the existing validation virtual environment,
including 6 new tests for projection, failure paths, cleanup, unsafe references,
and deploy dispatch. Existing inline migrations and compare-and-swap recovery
checks still pass. `git diff --check` passes. The first attempt with the system
Python lacked PyYAML; verification used the established homelab validation venv.
No service, secret, image, source release tag or production state was changed.

The temporary service explicitly uses `bun` as entrypoint, so the migration
script does not depend on an executable filesystem mode. It mounts the database
secret as root-owned mode 0400 and runs as UID 0 solely for that ephemeral job.
The file-aware application script strips the password out of psql arguments and
passes it to the subprocess environment. Cleanup failure blocks activation.

If task inspection fails after removal because Swarm already collected the task,
cleanup succeeds only after independent service and manager-node task inventories
both confirm absence. Inventory errors or a remaining service/task block the
release. This race and its refusal cases are covered by the focused suite.

Review: https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/226
