# BDS ops enrollment

Prepare the rebuilt GitLab ops repository for the single source tag release
contract. The app builds one immutable Linux amd64 image in
`registry-gitlab.dungxbuif.com/homelab/bds-ngoctinh`; promotion writes its digest
and source commit here and creates `bds-ngoctinh-prod-<semver>`.

The receipt pipeline runs only BDS validation, app and crawler migrations,
Swarm delivery, public/internal health and inline rollback on `cd-production`.
Keep `bds-cloudflared` on its existing bridge `bds-tunnel-net` and connect it
only to the dedicated attachable Swarm overlay `bds-tunnel-overlay`; never join
the connector to the shared `homelab-net` data overlay. The BDS Swarm service
uses both `homelab-net` (database/runtime) and `bds-tunnel-overlay` (Cloudflare
upstream), preserving the production hostname `batdongsanhntrieudo.com.vn`.
Credentials remain in the existing runtime file and Swarm secrets, outside Git.
A fresh verified crawler backup/restore receipt and scoped database roles are
required before migrations.

Verification plan: validate both allowed GA4 configurations and receipt/image
identity, run focused runtime and release tests, check YAML/syntax and CI job
selection, and run a promoter fixture against the enrolled catalog/manifest.
This enrollment creates no source tags and performs no production deployment.

Implemented the selected release/runtime helpers, protected receipt jobs and
catalog/manifest in the rebuilt ops baseline. The committed placeholder source
and digest are rejected by validation; the app promoter replaces both before
creating a receipt. All three receipt jobs use `cd-production`. General unit
suites run locally only and are absent from the production receipt pipeline.

Verification result: 29 focused runtime/release tests passed. YAML parsing,
receipt rule/runner checks, `git diff --check`, and a fixture using the app's
actual catalog promoter followed by the ops manifest validator all passed.
The fixture pinned both roles to the promoted image, preserved the Cloudflare
tunnel topology, and used the production health URL. Runtime backup freshness,
Swarm secrets, GA4 credential and live database role checks remain release
preflight gates and require current production evidence before a source tag.

No public/user-facing docs change is needed: this change restores the internal
delivery mechanism and retains existing public routes and application APIs.
This Markdown note and the JSON manifest provide the operator and AI-readable
configuration reference.

When preflight rejects a release, the receipt also records a short
`preflight_error` stage diagnostic. Failed delivery receipts also include a
bounded `failure_error`. Both are intentionally non-secret and record the
operation/stage with credential-like details redacted. This distinguishes
which Docker resource, migration, service convergence, or health check failed
without printing credential values.

## Delivery receipt

The first successful GitOps enrollment used source tag `prod-0.0.6` and the
receipt tag `bds-ngoctinh-prod-0.0.6`. The immutable image digest was
`sha256:f14ea4469fd95d8950d1dc6d481a90170aa02f63057af1ef9dfde14d129c329f`.
Validation, deploy retry (`#234`) and production verify (`#233`) passed. VM100
reported `bds-app` and `bds-content-crawler` at `1/1`; the public health URL
returned `{"status":"healthy","database":"connected","environment":"production"}`
and the homepage rendered through the Cloudflare tunnel.

The release required three safe corrections before the retry: recognition of
the runner's wrapped `no such service` response for first enrollment, replacing
the invalid materialized Mezon webhook secret with the canonical 1Password
value, and removing the PgBouncer-incompatible `statement_timeout` startup
parameter from the crawler runtime. The legacy container was restarted before
retry so the rollback baseline was present; no application data was deleted.

## Tag-only rollout follow-up

The production services are now enrolled. The next source release will exercise
the tag-only app and operations workflows against these existing services.
Keep both Prisma migration paths and the dedicated Cloudflare overlay. Compare
the full Swarm service spec before and after rollback, including service-level
settings such as replicas and update policy. Store only the SHA-256 hash and
image reference in the deployment receipt.

Verify the rollback check with a fixture whose task is unchanged but whose
service-level configuration differs. Check the live network aliases, runtime
files, Swarm secret names and fresh restore evidence before tagging. After
delivery, verify both exact-digest tasks, crawler readiness, public homepage,
public database health and the redacted artifact. Public route and API behavior
remain the same, so operator Markdown and receipt JSON cover the documentation
changes.

### Production receipt for `prod-0.0.7`

- Source `31baddee5b42227b90a0b4373bc7c251113d12f1` was the exact protected app `main` head. The Mac runner checked the ref, built and smoked the Linux amd64 image, and promoted it. [App pipeline #93](https://gitlab.dungxbuif.com/homelab/bds-ngoctinh/-/pipelines/93), [promotion artifact #277](https://gitlab.dungxbuif.com/homelab/bds-ngoctinh/-/jobs/277/artifacts/file/promotion-receipt.json).
- The app bot committed `7f4289fa8773d64fbab430f31a370f996ffe08b2` to ops `main` and created `bds-ngoctinh-prod-0.0.7`. The app and ops `main` pushes created zero pipelines. [Ops pipeline #96](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/96).
- VM100 validation `#284`, migration and deploy `#285`, and verification `#286` passed. Both Swarm services converged at `1/1` healthy on `sha256:16fa74326fb45a3e41c752be2aaff0610fd3b9a23d9b27d47d09fca1808d204c`. The deploy and verify artifacts contained the same redacted release record. [Production receipt #286](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/286/artifacts/file/release-receipts/bds-ngoctinh.json).
- Crawler `/readyz` returned `ready`. The existing Cloudflare route returned HTTP 200 for the homepage and database-backed health. The dedicated tunnel overlay reached `bds-app:3000`. The read-only probe on the new task found 34 sitemap URLs and retrieved existing R2 media with HTTP 200. [Homepage](https://batdongsanhntrieudo.com.vn/), [public health](https://batdongsanhntrieudo.com.vn/api/health).

The release receipt recorded full Swarm `Spec` fingerprints for both prior
services. The manager retained the old immutable digest in both rollback
snapshots. Docker inserts service defaults into the active inspection `Spec`.
Applying those same defaults to the stored web `PreviousSpec` reproduced its
pre-release fingerprint. The crawler snapshot already matched. The local
regression test verified that a change to service replicas is detected even when
the task template matches. [SwarmKit inspection and rollback](https://github.com/moby/swarmkit/blob/master/manager/controlapi/service.go#L727-L845).

Preflight included 137 passing app tests with 4 opt-in probes skipped, 31
passing BDS ops tests, GitLab lint for both CI files, and a local build and smoke
with both migration paths against disposable PostgreSQL. VM100's crawler backup
archive matched its recorded SHA-256 and its restore and role checks were
within the 24-hour window. Public documentation covers the same behavior and
interfaces as the prior release.
