# Homelab application CI/CD rollout — verified state

Date: 2026-11-19 (Asia/Ho_Chi_Minh)

This receipt supersedes the readiness classifications recorded before the
clean-instance rollout. It records the source tag, application pipeline,
internal ops receipt, production pipeline and currently observed runtime for
every application in the rollout. A green source pipeline alone is not counted
as completion.

## Frozen delivery path

Each application accepts only a protected `prod-<semver>` tag created from its
production `main`. The Mac `homelab-ci-build` runner builds and smokes the
Linux artifact, pushes an immutable digest to the LAN GitLab Registry, writes
that digest to `homelab-ops/main`, and creates an internal
`<app>-prod-<semver>` receipt. Only the protected VM100
`homelab-cd-production` runner performs validation, declared migration,
Swarm delivery, health verification and guarded rollback. Branch and merge
request pushes create no application or ops pipeline.

## Clean-instance baseline

- The destructive reset receipt records removal of the former GitLab bind
  data, recreation of `gitlabhq_production`, Redis DB2 flush and a healthy
  redeployment. The current API identifies active owner `dungxbuif` as user ID
  2 and the private `homelab` group contains the newly numbered project set
  IDs 1–14 only.
- All historical local application tags were removed before source import.
  Tags listed below are new immutable release evidence from this rollout;
  failed release tags are intentionally retained rather than rewritten.
- Runner `homelab-ci-build` ID 9 is online, group-scoped, tag `ci-build`, does
  not accept untagged work and has three configured build slots. Runner
  `homelab-cd-production` ID 10 is online, locked to `homelab-ops`, protected,
  tag `cd-production`, and has one delivery slot.
- `registry-gitlab.dungxbuif.com` resolves to LAN address `10.10.0.5` and its
  authenticated `/v2/` boundary returns the expected HTTP 401 challenge. All
  17 application runtime service images inspected on VM100 use an immutable
  `registry-gitlab.dungxbuif.com/homelab/...@sha256:...` reference; there were
  zero non-LAN or mutable-image violations.

## Verified application matrix

| Application | Source release | App / ops pipelines | Production evidence |
| --- | --- | --- | --- |
| `my-family-tree` | `prod-0.1.33`, `9891775a` | app `#99`, ops `#100` | `family-tree` 1/1 healthy at `sha256:70739e0f87c33ab7f9e471fa0993c5752abf41787c52b9e0783f9452ab55640f`; Heritage Modern UI source is the exact tagged `main`; `/readyz` is ready. |
| `bds-ngoctinh` | `prod-0.0.7`, `31baddee` | app `#93`, ops `#96` | `bds-app` and `bds-content-crawler` 1/1 healthy at `sha256:16fa74326fb45a3e41c752be2aaff0610fd3b9a23d9b27d47d09fca1808d204c`; both Prisma migration paths and database-backed public health passed. |
| `homepage` | `prod-0.0.3`, `3929caac` | app `#97`, ops `#98` | `homepage` 1/1 healthy at `sha256:9de118811ffaed799859b4c697611b0a4bb862a003f7a3749380fbb2bf8b6be0`; `https://dungxbuif.com/` returns HTTP 200. |
| `mypocket` | `prod-0.0.2`, `0cef4f2e` | app `#103`, ops `#104` | API and worker 1/1 at `sha256:92a56125e12a1e03fb9fb964da5a595ffbe35abba4f56a47643ee60d947639d2`; backup restore and schema 55→58 passed. Legacy web and Finance Assistant were intentionally not mutated. |
| `relayhub` | `prod-0.0.3`, `f287e2d3` | app `#111`, ops `#112` | Rust API and admin 1/1 healthy at digests `cc127661…` and `19427ba4…`; read-only schema gate saw migrations 1–18 and existing workspace/event/delivery data; public readiness and docs return 200. |
| `devtool` / Whiteboard | `prod-0.0.3`, `8138b57e` | app `#116`, ops `#117` | backend, collab, feature worker, frontend and MCP are all 1/1 healthy at their promoted digests. PostgreSQL schema 29, scoped RustFS browser PUT/GET, MCP and isolated DB/S3/audit restores passed. Original Compose containers are retained stopped for rollback. |
| `couchloom` | `prod-0.0.2`, `3cd76cea` | app `#120`, ops `#121` | 1/1 healthy at `sha256:997d05d529e9df06224415954b0e892154d96519f6737051ab8e6c6bf3fd4358`; both private overlays passed authenticated search, pg-boss schema 45 and pgvector 768 checks. Semantic verification has a bounded 120-second deadline while Ollama backfills. |
| `mac-ocr` | `prod-0.0.2`, `a73d865e` | app `#124`, ops `#125` | Linux API proxy 1/1 healthy at `sha256:37cae4a92231e904db3a528d3e0a99b9401058dc7bcc6d564a5dc68b86e7290c`; database counts remained 2 users and 473 documents. Native macOS worker was not redeployed. Its source now fixes capacity at 6 and passed 16 Swift tests plus a local arm64 release build. |
| `k8s-syntax` | `prod-0.0.1`, `43ddb726` | app `#28`, ops `#30` | 1/1 healthy at `sha256:ab843f17558bad531d371e62d3f7585de54de0da190c1c3ecb54b6c10fc36752`; `/readyz` reports the loaded question set. |
| `mezonhook` | `prod-0.2.0`, `6bd7c5f3` | app `#105`, ops `#106` | 1/1 healthy at `sha256:c30495f3042a32717e47c93f8df05f7d0cab7291fbb683eb167abb71f883813b`; public route returns HTTP 200. |

All listed app and ops pipelines were re-read from the GitLab API and reported
`success`. A fresh VM100 inspection found every listed Swarm service at the
desired replica count. All HTTP services with container healthchecks reported
`healthy`; `mypocket-worker` is a non-HTTP worker and was verified running by
its app-specific ops receipt.

## Scope decisions

- `finance-assistant` is retired from this rollout by owner decision. Its
  existing legacy service IDs, volume and credentials were not changed by the
  MyPocket release. The unused Finance promotion token was revoked and its two
  `HOMELAB_OPS_PUSH_*` CI variables were removed after the final audit.
- `homelab-ops`, `homelab-automation` and `db-management` are platform/tooling
  repositories, not ordinary application runtimes in this rollout.
- Mac OCR CI builds and deploys only the Linux API proxy. The native macOS
  Vision worker is built locally for verification when its source changes and
  is never packaged, signed, installed or restarted by this pipeline.

## Credentials and controls

- The bootstrap/admin GitLab credential remains only in 1Password and is not a
  CI variable.
- Each application uses its own `homelab-ops` project access token with only
  `write_repository`; the matching `HOMELAB_OPS_PUSH_USER` and token variables
  are protected, and all ten promotion-token variables were checked against
  their canonical 1Password items and normalized to masked/hidden.
- Private source verification for Devtool, Couchloom and Mac OCR uses separate
  `read_repository` credentials. These have no API or write scope.
- Runtime credentials remain in the single `Homelab Secret` vault and are
  materialized through protected variables or Swarm secrets. Devtool Whiteboard
  uses a dedicated RustFS service account restricted to
  `whiteboard/workspaces/*`; its out-of-scope deny canary passed.
- The LAN registry is the only application image registry used by this flow.
  Its shared push and pull passwords were checked against the canonical
  `credential - gitlab - registry - shared` item and normalized to protected,
  masked and hidden group variables during the final audit.

## Historical failed releases

Failed tags and pipelines are retained as immutable diagnostics. They were not
deleted or reused. The succeeding release always used the next semantic
version after the root cause was fixed. Recorded examples include Swarm default
normalization, nested-DinD DNS, private source authentication, a short semantic
probe deadline and an implicit `linux/amd64` platform field. Each failure
stopped before unsafe mutation or completed a guarded rollback.

