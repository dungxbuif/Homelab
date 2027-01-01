# CouchLoom Swarm adoption

VM100 has no CouchLoom application container or Swarm service at the audit
point. The previous known-good release is `9541933`. PostgreSQL and Ollama
still run on the existing Compose bridge. PostgreSQL has pgvector 0.8.6, a
768-dimensional vector column, and the pg-boss queue schema. Ollama already
holds `nomic-embed-text`. The existing backup relay remains on the bridge.

The protected ops receipt will install only the CouchLoom Swarm app, bound
to the VM100 node and existing data volume and runtime files. A separate
private overlay connects the two existing dependency containers to the app.
Both existing client overlays remain in use. There are no host ports or a
public MCP route. Validate the digest and source receipt before mutating live
state. No migration is declared for the restored production baseline.
Verify real schema, embedding, readiness, authentication and read-only MCP.
On failure, restore the exact prior effective service spec or remove a failed
first installation and its added networking. Keep the database, source vault,
and persistent volumes in place.

The ops provenance check uses the CouchLoom project deploy token with
`read_repository` only. Its username and token are exposed to protected ops
CI as `COUCHLOOM_SOURCE_READ_USER` and `COUCHLOOM_SOURCE_READ_TOKEN`. The
recovery item in Homelab Secret is
`credential - gitlab - app - couchloom - source-read`. The CouchLoom app
uses its separate ops project token to write promotion commits.

## Pre-release validation

- GitLab project 13 uses protected `main` and `prod-*`. The two main pushes
  recorded zero pipelines. The group build runner and protected ops runner
  were online. The historical Auto DevOps pipeline #9 remains in GitLab.
- The linux/amd64 image passed synthetic vault and authenticated MCP smoke.
  The 188 unit tests and 31 MCP integration tests passed locally.
- An isolated Swarm rehearsal used populated pgvector and pg-boss 45 fixtures,
  authenticated CouchDB, and a 768-dimensional embedding fixture. The app
  served MCP and semantic search on both private networks. The rollback gate
  restored and reverified the baseline effective service specification.

## First delivery and verification correction

[CouchLoom pipeline 118](https://gitlab.dungxbuif.com/homelab/couchloom/-/pipelines/118)
published `prod-0.0.1` and the internal receipt. In
[ops pipeline 119](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/119),
private source validation and the deploy gate passed. The VM100 service
was healthy at the promoted digest and both private overlays returned
authenticated semantic results. The independent verify job timed out in
MCP while the index was backfilling. The same live task returned
`search_notes` successfully in 60.296 seconds, with other MCP calls under
one second and zero failed RAG jobs. Its 25-second client deadline was
shorter than the queued embedding response.

The next source tag keeps the authenticated semantic checks and gives each
semantic request 120 seconds. The ops probe container gets a bounded
240-second run window. The existing private service serves traffic during
preparation for the fresh receipt.

## Verified production receipt

| Field | Verified value |
| --- | --- |
| Source | `prod-0.0.2` at exact GitLab main `3cd76ceacefd5b8456ea6faab3c3e62713030cd1` |
| Source jobs | Validate 359, build and image smoke 360, promote 361. [App pipeline 120](https://gitlab.dungxbuif.com/homelab/couchloom/-/pipelines/120) |
| Ops receipt | `couchloom-prod-0.0.2` at `ec7be908ce34da8d9860ccebed03ad77633b06a2` |
| Ops jobs | Validate 362, deploy 363, verify 364. [Ops pipeline 121](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/121) |
| Desired and running digest | `sha256:997d05d529e9df06224415954b0e892154d96519f6737051ab8e6c6bf3fd4358` |
| VM100 | `couchloom` 1/1 healthy, task `szguc9yiqjlg`, zero restarts, no published ports |
| Effective spec | `e109ef16c59f895ff4b21bd88282d9437a0e8e468af6104645bcde7c555f7749` |
| Captured prior spec | `2d75d22d9d2e2976ea679435c319809dd12d360a16699d7429ac3354c278f84e` |
| Data | Existing CouchDB vault, PostgreSQL volumes, pgvector width 768, and pg-boss 45 verified. No migration declared. Independent check counted 1,327 vector documents and 6,186 chunks. |
| Private clients | `homelab-net` and `knowledge-hub-net` both passed liveness, readiness, authentication, and semantic search. Live `n8n` and `n8n-runners` each returned HTTP 200 on `/health` and `/ready`. |
| RAG | Backfill in progress, zero failed jobs at readiness verification. |
| Public exposure | Public hostname health probe returned HTTP 404. |
| Evidence | [Redacted verification artifact](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/364/artifacts/file/release-receipts/couchloom.json) |

The protected GitLab flow preserves the `codex/multi-vault-rag-mvp` branch and
pipeline 9. The jobs in that historical Auto DevOps run expired with
`stuck_or_timeout_failure` before producing traces. Main remains a zero-pipeline
ref. Testing covered an isolated rollback to the prior effective Swarm spec,
the delayed semantic probe fixture, 188 unit tests, and 31 MCP integration
tests. The broad ops inventory suite still reports a pre-existing MyPocket
network assertion. The scoped CouchLoom network and binding checks passed.

The app repository documents the private production endpoint in
[README](https://gitlab.dungxbuif.com/homelab/couchloom/-/blob/main/README.md),
[llms.txt](https://gitlab.dungxbuif.com/homelab/couchloom/-/blob/main/llms.txt),
and the [VM100 runbook](https://gitlab.dungxbuif.com/homelab/couchloom/-/blob/main/docs/VM100_RUNBOOK.md).
