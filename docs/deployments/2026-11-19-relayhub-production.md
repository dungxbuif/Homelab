# RelayHub production enrollment

The current customer hostname returns HTTP 502 on Pi5 Traefik because the
file-provider upstream is `relayhub-api:8080` and that Go container has
stopped. From the Traefik container, the Rust `tasks.relayhub-v1_relayhub`
readiness endpoint and `tasks.relayhub-v1_admin` root both return HTTP 200.
Restore the Rust API/UI route split from the source cutover, publish only the
RelayHub route changes through the ops route catalog with a pre-change
backup, and verify both backends and their public endpoints.

The active VM100 production workload consists of the existing
`relayhub-v1_relayhub` and `relayhub-v1_admin` services and their existing
NATS and Redis dependencies. API storage uses the already imported Rust
PostgreSQL database through PgBouncer and the existing Swarm secrets
`relayhub_v1_staging_db` and `relayhub_v1_secret_encryption_key`. The
`staging` naming is historical. The API is connected to `pg-net`,
`edge-http-net`, and the existing Rust stack-private overlay. NATS uses
`relayhub-v1_relayhub-v1-nats`; Redis state is ephemeral. The app and admin
services have no local data mounts.

Keep the VM100 placement, existing credential and data references, and
current split services. Require exact runtime and docs digests from the
protected source tag before release. Confirm schema status with a read-only
check before deciding whether the declared migration is required. Run
a declared migration once with the release API digest and existing
database authentication. Do not replay the Go-to-Rust data import.
Snapshot the effective prior Swarm spec for each updated service and verify
exact restoration on failure. The receipt records hashes and probe outcomes
with no raw secrets, environment contents, or database payloads.

Before release, check the runner, GitLab rules, image smoke, authenticated
database/schema probes, and current route. After the receipt tag deploys,
verify the public API, dashboard, OpenAPI and agent docs, both exact
digests and healthy tasks.

## Enrollment checks

A read-only check of the live PostgreSQL database found all ordered schema
versions 1–18 and existing workspace, event, and delivery rows. The first
tag therefore declares migration disabled. The exact promoted API image
runs a disposable read-only schema check through the existing Swarm secret
references before updating the long-running services. Production API tasks
use `RELAYHUB_SCHEMA_MODE=verify` and require PostgreSQL, JetStream, and
Redis readiness. For a later schema change, review backwards compatibility
and declare `migration: {enabled: true, command: migrate}` in ops before
the owner tags. The one-shot schema task writes only the declared migrations
to the existing database.

Pi5 route publication first exercised rollback when the Traefik v3
router rejected a multi-argument path matcher. The backup matched the
restored file byte-for-byte. Commit `f58ccad` switched to single-path
matchers. The scoped retry passed, and LAN and VPS readiness returned 200.
Pi5 retained the previous bytes at
`/home/dungxbuif/edge/traefik/relayhub-route.wamfeycw/previous.yml`.

## First receipt and schema gate correction

Source `prod-0.0.1` built and promoted both images from commit
`f287e2d3ace154b577999f149846c56fbf76e31c`. Ops commit `73bbe7d` and
receipt `relayhub-prod-0.0.1` ran ops pipeline 108.
[Source pipeline 107](https://gitlab.dungxbuif.com/homelab/relayhub/-/pipelines/107)
and [ops pipeline 108](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/108).

Validation and both image-provenance checks passed. The deployment stopped
before any runtime update when its schema helper counted multiple entries in
Swarm task history. That count does not determine job success. The schema
gate will inspect the task states and exit codes, require a successful run
on VM100, reject concurrent executions, and capture redacted task states
before cleaning up the job. The one-shot task disables the runtime HTTP
healthcheck since it exits after the schema command. PostgreSQL independently confirmed all 18
migrations were readable by the existing app role.
[Deploy artifact](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/322/artifacts/file/release-receipts/relayhub.json).

On `prod-0.0.2`, ops 110 observed three simultaneous `starting` tasks
on the same VM100 node for one replicated-job request. The deployment
stopped before updating either service. The Swarm task history makes this
a scheduler duplication, rather than three sequential process failures.
Use a single ordinary replicated service with restart disabled for each
short-lived schema command. Keep the exact-image, exit-code, local-node,
and no-concurrent-task checks before cleanup.
[Ops pipeline 110](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/110).
[Deploy artifact](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/329/artifacts/file/release-receipts/relayhub.json).

## Verified release prod-0.0.3

- Source project `homelab/relayhub` main `f287e2d3ace154b577999f149846c56fbf76e31c`.
  The main push created zero pipelines. Its source-tag pipeline passed
  the exact-branch guard, both builds and smoke probes, and the atomic
  promotion. [Source pipeline 111](https://gitlab.dungxbuif.com/homelab/relayhub/-/pipelines/111).
- Ops receipt `relayhub-prod-0.0.3` resolves to
  `6bf0a2a6ba51e8f17fbc648f9a14f2deb998733e`. Only RelayHub validate, deploy,
  and verify jobs ran. All three succeeded on the protected delivery runner.
  [Ops pipeline 112](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/112).
- The API task `czcuj5ttnwz22dkbjb6vkcqrp` runs
  `registry-gitlab.dungxbuif.com/homelab/relayhub@sha256:cc12766129a50ee2d23596ad07852ff1d81ace0f408a3b8652f9bf0e91074a2c`.
  The admin task `if0lj4eh8kdahgc7lz5uk0dhi` runs
  `registry-gitlab.dungxbuif.com/homelab/relayhub/admin@sha256:19427ba48552bd116bee189f0a68e9da41ea1b7be8226d39ea0d0d6fcad026ab`.
  Both are healthy, one replica each, pinned to VM100.
- The exact API image authenticated through the existing Swarm secret
  references and completed one read-only schema task at exit 0. The release
  declared migration disabled. A post-release read-only PostgreSQL probe as
  the app role found all 18 ledger entries and existing workspace, event, and
  delivery rows. The original NATS volume, Redis, overlays and PostgreSQL
  identity remain in service.
- Both LAN and public VPS edge returned HTTP 200 for `/`, `/admin/`,
  `/healthz`, `/readyz`, `/api/v1`, `/api/v1/openapi.json`, `/llms.txt`
  and `/versions/v1/reference.json`. The verification job matched public
  response bodies to both running services. The product API and agent export
  contracts are unchanged by the release plumbing.
- Swarm retained each service's complete effective prior specification.
  The local Docker 29.8.2 rehearsal restored the exact prior configuration
  after a rollback. The live rollout converged without a service rollback.
  [Redacted verification artifact](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/337/artifacts/file/release-receipts/relayhub.json).
- The promotion credential is the RelayHub-specific ops project token with
  `write_repository` only. Its canonical item is
  `credential - gitlab - app - relayhub - ops-push` in `Homelab Secret`.
  `HOMELAB_OPS_PUSH_USER` and `HOMELAB_OPS_PUSH_TOKEN` are protected in
  the source project. The token is masked and hidden. The registry push and
  pull passwords come from protected, masked `LAB_REGISTRY_*` group
  variables. The runtime uses the existing Swarm secrets
  `relayhub_v1_staging_db` and `relayhub_v1_secret_encryption_key`.

Local verification included both Linux amd64 images, disposable migration
and schema checks, Rust readiness and current authenticated event publish
with idempotent replay, dashboard persistence, 36 admin tests, seven
agent reference tests, and the ops rollback and route contracts. The
full Rust run still has six pre-parity host cases targeting the former
event payload and an isolated webhook router case expecting the event
status route that now resides in the compatibility router. The current
wire-format and dashboard contract cases passed separately. A delivery
fixture that hit a parallel Docker loopback-port assertion passed on its
targeted rerun.
