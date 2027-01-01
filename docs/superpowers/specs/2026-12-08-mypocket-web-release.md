# MyPocket web release enrollment

Status: protected `prod-0.0.8` app and matching ops pipelines passed;
`mypocket-web` is healthy at 1/1 and the Pi5 route is published. See the
[go-live receipt](../../deployments/2026-12-08-mypocket-web-golive.md) for
digests, probes and rollback path. Authenticated deployed-host parity UAT
remains open. Source request: restore and expose the full MyPocket web app
after porting mobile behavior. The implementation plan is in the MyPocket
repository at `docs/superpowers/plans/2026-12-08-mypocket-web-port.md`.

## Historical baseline and staged worktree state

Before enrollment, `environments/prod/mypocket.json` on `origin/main` was schema 1 at `prod-0.0.5`, with one immutable API/worker digest, migration version 61 and no web fields. Commit `feeb359` now stages `services.web: mypocket-web` on `main` without a `web_image` digest. The updated deployer treats that staged receipt as API/worker-only and enrolls web only when a later promotion supplies the real digest. The route catalog separates `/api` from the web catch-all, but the live route still sends all paths to `tasks.mypocket-api:8080`; public `/` returns 404 while `/api/v1/health` returns 200. The older local ops checkout has unrelated dirty edits and an obsolete MyPocket shell deploy script. Read-only `docker service inspect` on VM100 confirms `mypocket-web` exists at 0/0, pinned to `vm100-prod`, with `data-net`, `mypocket-net`, and `edge-http-net`, an HTTP root healthcheck, and a legacy image at `registry.dungxbuif.com/mypocket-web:release-d5c6ba8c@sha256:86446191e1e3b79486d055bee0c4e249d959a97cb24fc0f486ee830ff288ade0`. The deployer validates this service identity and prior complete spec before scaling to 1/1.

## Intended release contract

- One owner source tag `prod-<semver>` on the app's current GitLab `main` triggers the existing Mac runner. The app pipeline builds the Go API/worker/migrator image plus one web image from root `app/Dockerfile`, pushes both and records immutable digests with source labels. No second manual tag, app-side SSH, Portainer deploy or promotion MR.
- The app promoter writes both digests to `homelab-ops/main` in one promotion transaction and creates only the matching internal `mypocket-prod-<semver>` receipt. The ops pipeline, and only it, validates the receipt, declared migration, topology, service updates, health and exact-spec rollback on the protected VM100 runner.
- Expand the MyPocket manifest with an explicit web image and `services.web`; validate repository path, digest, architecture, source labels and migration unchanged. Deploy the web service at one replica after API/worker readiness, and verify internal web HTML/static assets before exposing it.
- Before the first web source tag, enroll the existing `mypocket-web` service identity in `homelab-ops/main` without inventing a `web_image` digest. The deployer must accept this staged legacy receipt as API/worker-only. The app promoter may then require that predeclared identity and add only the real promoted digest on the next source tag; its receipt becomes the first three-service release. Cover both shapes in tests so the initial production tag does not fail at promotion.
- Use two Traefik rules on the existing host: a high-priority `/api/*` route to `tasks.mypocket-api:8080` and a catch-all web route to `tasks.mypocket-web:80`. Keep the route catalog/generated config as source; publish it through the guarded infrastructure route procedure only after the web service is healthy. The route cutover is an ops infrastructure step, not a second app delivery path. Preserve and verify rollback of both route file and web Swarm spec.

## Required checks before implementation and release

1. Preserve the inspected live `mypocket-web` 0/0 service spec as rollback evidence. Validate its placement, three networks and healthcheck before enrollment; reject a missing or nonconforming service.
2. Confirm MyPocket GitLab project inherits `homelab-ci-build`; source `prod-*` and ops `*-prod-*` tags protected; the app promotion token is masked/protected with `write_repository`; VM100 `cd-production` runner is protected and app-specific rules do not start unrelated jobs.
3. Add contract tests for both digest fields, invalid/mismatched release identity, old manifest rejection, web deploy/rollback and route priority. Run route renderer/schema/path tests and local app web image smoke. No broad test bypass.
4. Before route publication, verify live web task, source/image labels, internal root and deep links, API proxy behavior if accessed through Nginx, and existing public API. After publication verify public and LAN root/deep links/assets, `/api/v1/health`, OpenAPI and safe authenticated read. Record previous route and service specs for rollback.

## Decisions and limits

Direct API routing keeps the native app available if the web container fails. The web container's own `/api` proxy remains useful for local image smoke but is not the public API edge. Do not claim release completion from an image build or green API health alone. Production financial writes are not test fixtures. Browser Face ID and iOS Shortcuts capture need explicit platform-equivalent designs and cannot be silently counted as web parity.

## Historical local implementation evidence

The checked-in `prod-0.0.5` receipt now pre-enrolls `services.web: mypocket-web` without inventing a `web_image` digest. The ops deployer accepts that staged shape as API/worker-only and enrolls web only when a future source promotion supplies both `web_image` and `services.web`; it rejects a `web_image` without the service identity or any incomplete service map. It validates the canonical `/homelab/mypocket/web@sha256:` image, source labels, VM100 web topology, 0/0-to-1/1 transition, static HTML/assets, and exact-spec rollback to the prior replica count. The route catalog and generated Traefik file contain a priority-100 API rule and priority-1 web catch-all. The live route has not been published.

Coordinator reran 36 focused unit tests with the project dependency environment: all passed. `verify-routes.sh` passed for 31 routes, `git diff --check` passed, and the existing `prod-0.0.5` manifest still validates under its receipt tag. Remaining gates are the app-side two-digest promotion, full web parity, live web deployment and guarded route publication.

Read-only GitLab API checks on 2026-12-08 confirmed project `homelab/mypocket` (ID 9) has group runner `homelab-ci-build` (ID 9, `ci-build`, online), source `prod-*` tags protected for Maintainers, and hidden/masked/protected `HOMELAB_OPS_PUSH_TOKEN`. The active `mypocket-ops-push` access token in ops project metadata declares `write_repository` and expires 2027-05-18; GitLab hides the variable value, so its identity cannot be directly compared to that token. Ops project `homelab/homelab-ops` (ID 1) has protected `*-prod-*` tags and project runner `homelab-cd-production` (ID 10, `cd-production`, `ref_protected`, online). Source GitLab `main` is `f08a18c142bdce07b6bdcb2ae8e15d7c26a0efa6`, matching the app worktree baseline; latest source release tag is `prod-0.0.5`. Recheck these mutable controls immediately before creating a release tag.

## Source web browser release gate — 2026-12-08

The app source branch `codex/mypocket-web-port` now includes commit `6884a755`:
`test:web:browser` uses the existing protected source-tag rule, installs
Chromium in a Linux Node container and runs the recurring owner/draft plus
Portfolio owner/history suites. `build:web:image` depends on both `test:web`
and `test:web:browser`. The four suites passed 23/23 in a disposable root
Linux Docker container and on macOS; YAML syntax, job wiring and the local
promotion contract passed. This gate is on the app branch, not on app `main`
or in a protected GitLab tag pipeline yet. It does not cover disposable
PostgreSQL/Redis real-API tests, which remain manual release evidence.

The source gate has since expanded on [draft MyPocket MR !1](https://gitlab.dungxbuif.com/homelab/mypocket/-/merge_requests/1)
through commit `97921e9f`. The protected-tag browser job
now runs thirteen Chromium suites; the coordinator reran the complete job
matrix in a root Linux container and observed 95/95 passing, followed by a
passing full-repository web build. A focused Sổ nợ service/UI run passed 29/29
after binding direct repayment's transaction create and obligation link to the
same owner token. A separate 375 px Chromium owner-switch suite passed 4/4 on
macOS and Linux. These are local branch checks: MyPocket `main` is still
`f08a18c1`, no new source tag has run, and public `/` still returns 404 while
`/api/v1/health` returns 200. The earlier four-suite figures above record the
initial gate only.

Commit `6180426b` on the same draft app MR adds a 375 px Bank Import
owner-switch and ambiguous approval retry suite. The coordinator reran all
fourteen protected browser suites in root Linux Docker: 99/99 passed. The
app build and GitLab CI YAML parse passed locally. This is fixture evidence;
real-API retry, desktop and deployed-host checks remain open.

Commit `806cfeb1` on the draft app MR adds a 375 px Notifications
owner-switch suite and first-frame privacy fix. Four cases failed against the
pre-fix panel and all five pass after the fix; the existing notification suite
passes 7/7. The coordinator reran all fifteen protected browser suites in
root Linux Docker (104/104) and the app build, both passing. These remain
local branch proofs; the protected source tag and live web route are pending.

Commit `5c8f56ee` on the draft app MR adds a disposable real Go
API/PostgreSQL/Redis/Chromium Credit acceptance (1/1). It exercises the root
Credit route at 375 px through entry, refund, paired payment and deletion;
SQL and API readbacks confirm exact-key receipt replay adds no rows, a real
409 keeps the UI draft, and the Credit UI makes no ordinary transaction write.
The coordinator reran the test and design guardrail. The test needs local
PostgreSQL/Redis/Go/Chrome and is manual release evidence, not a CI gate;
protected-tag and deployed-host acceptance remain open.

Commit `9bb831cd` on the draft app MR adds disposable real Go
API/PostgreSQL/Redis/Chromium Sổ nợ acceptance (1/1). The coordinator reran
the real route at 375 px through create/edit, real version 409, direct
repayment, unlink/relink, a client-side link network failure with link-only
retry, archive and deep-link refresh. API and read-only SQL confirm no extra
wallet transaction. The 29 focused Sổ nợ contracts and design guardrail pass.
This remains manual release evidence; server-side partial-link failure,
browser lost-response create retry and deployed-host acceptance remain open.

Commit `04a5edc5` on the draft app MR adds disposable real Go
API/PostgreSQL/Redis/Chromium Bank Imports acceptance (1/1), independently
rerun by the coordinator. The 375 px route receives pending rows seeded through
the supported shortcut/device-authority API; approval after a real committed
response is lost retries the identical browser key/body and leaves one SQL
ledger row. Rejection leaves none. Mapping mask/delete, deep-link refresh and
two-owner scope pass. The real backend replays a committed approval with the
same key even if a later override body differs (HTTP 200); a different key
returns 409. The 15 focused contracts and design guardrail pass. This is local
manual release evidence, not a protected CI gate. Desktop, deployed-host and
full mobile parity acceptance remain open; no release tag or route cutover has
occurred. Follow-up app commit `a4e9ebba` extends the same real-API browser
run to 1440 px: terminal rows remain read-only, mapping remains reachable and
the route has no horizontal overflow. Deployed-host UAT remains open.

App commit `c694854` adds disposable real Go API/PostgreSQL/Redis/Chromium
Notifications acceptance (1/1), independently rerun by the coordinator. Two
synthetic owners cover list/mark-read, persisted read state, local-midnight
dates, a real 404 rollback, Bearer isolation and no push/device call. Goal
notification delivery and deployed-host UAT remain open.

App commits `77359d1`, `883f988` and `676b943` add the owner-scoped web
`/account/wallets/$walletId` route and a separate `Chi tiết` action while the
main wallet row keeps the scoped ledger. Fixture navigation/Chromium passes
13/13 for basic/goal/credit, edit refresh, deep links, 401, owner isolation
and 375 px/desktop layout. The coordinator independently reran a disposable
real Go API/PostgreSQL/Redis/Chromium acceptance (1/1): API-created
basic/goal/credit wallets, distinct list actions, one real transaction PATCH
with SQL readback, scoped ledger, deep links, two owners and genuine 401 after
session revocation. Full create/activate UI lifecycle and deployed-host UAT
remain open. The source branch is still under draft MyPocket MR !1; no
protected source tag or public route cutover has occurred.

Follow-up app commit `5a6c8ce` fences the wallet management list to its
authenticated owner. The new Chromium suite failed before the fix on the
first owner-transition frame, late owner-A reads and a late delete that
triggered six owner-B-token GETs; after the fix it passes 9/9 at 375 px and
desktop. The coordinator reran all eighteen protected browser suites in a
root Linux container (125/125), the web build, and the wallet-detail real-API
acceptance (1/1). This remains local source-branch evidence; the protected
tag pipeline and deployed-host checks have not run.

The guarded Pi5 route publication playbook is now staged on this ops MR.
Its eight focused contract tests and 21 related route/release tests pass;
Ansible syntax and a synthetic template/inode-safe publish/restore fixture
pass. It verifies healthy API/web upstreams before writing, changes only the
two MyPocket routes/services, retains exact previous bytes, probes public
web/API paths and restores on failure. It has not been run against Pi5; the
web service must be healthy before the route cutover.

## Rollback fingerprint normalization — 2026-12-08

The `prod-0.0.7` ops deployment (pipeline 166, deploy job 539) failed with
`MyPocket web did not retain the expected rollback spec`. The live web `Spec`
stated `RollbackConfig`, `UpdateConfig` (`Parallelism=1`,
`FailureAction=pause`, `Monitor=5000000000`, `MaxFailureRatio=0`,
`Order=stop-first`) and `ContainerSpec.StopGracePeriod=10000000000`
explicitly. Swarm stored a `PreviousSpec` that omitted exactly those
default-valued fields and matched the original everywhere else, so the strict
fingerprint rejected a valid rollback point. API and worker rolled back; web
was restored manually to its exact prior spec at zero replicas.

`automation/swarm/mypocket_release.py` now expands only the known Swarm
defaults (`StopGracePeriod`, `RestartPolicy`, `UpdateConfig`,
`RollbackConfig`) before fingerprinting. `apply_services` and `rollback` both
accept a `PreviousSpec` that omits default-valued fields, while any explicit
non-default value (image, replicas, env, networks, healthcheck, update or
rollback settings) still fails the comparison. Regression fixtures cover the
observed omission shape and each drift class.

## Documentation affected

Internal: this design, ops route/runbook, MyPocket deployment/release docs, validation and receipt, Homelab `STACK.md` and `VM100.md`. Public: user-facing web setup/help and agent-readable Markdown/OpenAPI where web behavior changes. No REST schema change is planned by this release-enrollment slice; if implementation requires one, revise the app design and API reference before code.
