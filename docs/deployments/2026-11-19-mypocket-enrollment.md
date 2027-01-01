# MyPocket production enrollment

Current web publication and verification are recorded in
[the 2026-12-08 go-live receipt](2026-12-08-mypocket-web-golive.md). The
zero-replica web state described below is the historical enrollment state.

MyPocket production delivery covers `mypocket-api` and `mypocket-worker`
on VM100. Both run the same promoted Go image with different commands.
The active `money.dungxbuif.com` route targets the API. The web service is
dormant at zero replicas. The separately deployed legacy Finance Assistant
stack is deprecated and outside current CI/CD scope. Its service identities,
named volume, connections and Docker secret attachments remain in place.

The protected Mac runner will publish one Linux amd64 digest and promote it
to `environments/prod/mypocket.json` with its source revision and source tag.
Only the matching protected receipt starts ops validation and delivery.
Before refreshing the two Swarm services, ops validates their existing
placement, networks and command overrides. The two images must match the
promoted digest and OCI source revision after convergence.

Migration to clean schema 58 uses direct PostgreSQL on attachable `pg-net`.
A backup of the public MyPocket schema is stored under the existing VM100
backup directory before an actual schema upgrade. Validate the archive by
restoring in an isolated disposable database. Service rollback compares
effective Swarm specs and preserves the database, Redis, object storage and
all runtime secret attachments. A database restore uses a separate recovery
decision.

The release is ready for a source tag after local Go, image, schema,
promotion and rollback checks pass, protected runner and tag rules are
confirmed, and the app-specific promotion and direct migration credentials
are installed. After rollout, verify both live task digests, HTTP health and
OpenAPI, clean schema state and the redacted delivery receipt.

## Preflight evidence

- GitLab `mypocket/main` is protected, defaults to `main`, and inherits online
  `ci-build` runner 9. The project protects source tag pattern `prod-*`.
  Ops protects `*-prod-*` and has locked protected VM100 runner 10.
- The app promotion bot is ops project access token 15, scoped to
  `write_repository` and expiring 2027-05-18. Its canonical vault item is
  `credential - gitlab - app - mypocket - ops-push`. GitLab mirrors
  `HOMELAB_OPS_PUSH_USER` and `HOMELAB_OPS_PUSH_TOKEN` as protected, masked
  project variables. `credential - postgres - app - mypocket - migration`
  is the canonical ops-only PostgreSQL credential, mirrored as protected,
  masked `MYPOCKET_DATABASE_URL`.
- A direct production read proved clean schema 55 and readable owner and
  wallet data. Disposable PostgreSQL 16 proved the backup, isolated full
  restore and schema 55 to 58 migration with synthetic data. Backup and
  restore use the same PostgreSQL release as production.
- Finance Assistant was deployed as separate legacy stack
  `mypocket-assistant`. Its service DNS and the shared assertion secret
  attachment on `mypocket-api` predate this enrollment.

## First receipt attempt

The source pipeline built and promoted `prod-0.0.1`. Ops deployment stopped
at its first receipt write. Python's `Path.open()` does not accept the
`opener` keyword. Built-in `open()` supports the existing mode-0600 opener.
Exercise the actual receipt and temporary database environment files in
local regression tests before publishing a new source tag. No migration or
service update ran during this attempt.
[App pipeline #101](https://gitlab.dungxbuif.com/homelab/mypocket/-/pipelines/101),
[ops deploy job #303](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/303).

## Verified production release

| Field | Evidence |
| --- | --- |
| Protected source tag | `prod-0.0.2` at `0cef4f2e9cc9a99b43c676f638973143b3a16f3a` |
| Source jobs | [guard #305](https://gitlab.dungxbuif.com/homelab/mypocket/-/jobs/305), [build #306](https://gitlab.dungxbuif.com/homelab/mypocket/-/jobs/306), [promotion #307](https://gitlab.dungxbuif.com/homelab/mypocket/-/jobs/307) |
| Protected internal receipt | `mypocket-prod-0.0.2` at `a8b5de0cc7da5a992990765ad688953da9087c09` |
| Ops jobs | [validate #308](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/308), [deploy #309](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/309), [verify #310](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/310) |
| Promoted and live image | `registry-gitlab.dungxbuif.com/homelab/mypocket@sha256:92a56125e12a1e03fb9fb964da5a595ffbe35abba4f56a47643ee60d947639d2` |
| VM100 Swarm | API `1/1` and healthy. Worker `1/1` and running. |
| Public route | [API health](https://money.dungxbuif.com/api/v1/health) HTTP 200 with `status=ok`; [OpenAPI](https://money.dungxbuif.com/api/v1/docs/doc.json) HTTP 200 with 119 paths. |
| Database | Clean schema 55 → 58. Independent read-only PostgreSQL check verified schema 58 and readable owner and wallet rows. |
| Pre-migration archive | `/var/backups/mypocket/mypocket-0cef4f2e9cc9a99b43c676f638973143b3a16f3a-1795039677942951202.dump`, SHA-256 `cd9894a9bd3d00ec07d3bb5856d9a412e221365bde6bd05fa31d4eae83102bc9`. Isolated full restore succeeded before migration. Independent VM100 check confirmed the checksum and mode 0600. |
| Evidence | [App pipeline #103](https://gitlab.dungxbuif.com/homelab/mypocket/-/pipelines/103), [ops pipeline #104](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/104), [redacted verify artifact](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/310/artifacts/file/release-receipts/mypocket.json) |

The first source build failure, [job #97](https://gitlab.dungxbuif.com/homelab/mypocket/-/jobs/97),
could not resolve the Alpine package index from the nested builder. Go's
bundled IANA archive replaced the `apk add tzdata` step. This release fixes the
separate receipt-file error from `prod-0.0.1`; four release regression tests
pass locally and under Python 3.12 Alpine. The 15 route contract tests passed.
Four generic deployment-contract assertions for other applications failed
identically on untouched ops base `7404de1`.

The active service specifications matched the verification artifact.
The previous effective specs are captured by hash for each service. The
production run needed no rollback. The rollback fixture verifies rejection of a
mismatched prior spec and exact restoration of the expected spec. The inactive
web service and both deprecated assistant services match their pre-release
Swarm IDs and spec hashes.
