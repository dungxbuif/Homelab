# Deployment evidence

Dated evidence records for the current runtime. Older records live in git history.

## Deployment evidence

- [Current live checkpoint and continuation — 2027-01-02](/docs/deployments/2027-01-02-live-handoff.md) — Accepted evidence, blocked gates and exact resume order for secrets, stopped apps, OIDC, GitLab restore and PostgreSQL 18.7
- [Infisical / 1Password sync review — 2027-01-02](/docs/deployments/2027-01-02-infisical-1password-sync-review.md) — Direction, conflict/deletion behavior, exact-version CE evidence and recovery-vault recommendation; read-only
- [Infisical CE project boundary canary — 2027-01-02](/docs/deployments/2027-01-02-infisical-ce-project-boundary-canary.md) — Exact-instance Viewer read/write proof, measured revocation lag and mandatory identity quiescence gate
- [Keycloak permanent master administrator — 2027-01-02](/docs/deployments/2027-01-02-keycloak-permanent-master-admin.md) — Temporary-admin retirement gates, 1Password Login and coordinated Swarm startup change
- [Production runner tag bridge — 2027-01-02](/docs/deployments/2027-01-02-production-runner-tag-bridge.md) — Actual runner metadata, coordinated selector merge gate and rollback before app recovery

- [PgBouncer external-consumer preflight — 2027-01-02](/docs/deployments/2027-01-02-pgbouncer-external-consumer-preflight.md) — Live TLS/auth gap and acceptance gates before outside DB access
- [PostgreSQL 16 → 18.7 sequential upgrade — 2027-01-01](/docs/deployments/2027-01-01-postgresql-18-7-upgrade.md) — Stage1 PG17.12 live PASS; GitLab 19 and PG18.7 gates remain
- [GitLab Drive set ciphertext readback — 2027-01-01](/docs/deployments/2027-01-01-gitlab-drive-20270101T020515Z-ciphertext-readback.md) — Full encrypted-stream checksums, current producer status, and restore limits
- [Local credential cleanup host gate — 2027-01-02](/docs/deployments/2027-01-02-local-credential-cleanup-host-gate.md) — Prevent a wrong-node execute receipt before per-app plaintext cleanup
- [Infisical local-account decision — 2027-01-02](/docs/deployments/2027-01-02-infisical-local-auth-decision.md) — Human login baseline, canceled Google pilot, and remaining acceptance gates
- [Secret migration checkpoint and scope gates — 2027-01-02](/docs/deployments/2027-01-02-secret-engine-checkpoint-gates.md) — Resume, recovery and effective-scope acceptance before live delivery
- [Identity, secret and app restoration handoff — 2027-01-02](/docs/deployments/2027-01-02-identity-secret-app-readiness.md) — Integrated work, exact production gates, and current limits
- [Whiteboard SSO secret CLI — 2027-01-01](/docs/deployments/2027-01-01-whiteboard-secret-cli.md) — Native guarded reconciliation, snapshot rollback, and gates before production apply
- [Secret file projection correction — 2027-01-01](/docs/deployments/2027-01-01-secret-file-projection-correction.md) — Host and format gates, recovery behavior, and blocked catalog entries; prepared without production writes
- [Family migration through a Swarm secret — 2027-01-01](/docs/deployments/2027-01-01-family-migration-secret-file.md) — One-shot migration job, cleanup gates, and verification before application activation
- [Application CI/CD rollout completion — 2026-11-19](/docs/deployments/2026-11-19-app-cicd-rollout-completion.md) — Final source-tag, pipeline, immutable digest, live health, credential-boundary and scope matrix for the clean GitLab rollout
- [Service and network audit — 2026-11-01](/docs/deployments/service-network-audit-2026-11-01.md) — Live container/Swarm inventory, LAN and VPS probes, observed failures and limits
- [Backup remote repair and database restore acceptance](/docs/deployments/backup-repair-2026-10-31.md) — Evidence for the backup/restore gate used before stateful image upgrades
- [Databasus PostgreSQL backup and restore audit](/docs/deployments/databasus-audit-2026-10-31.md) — Evidence-led audit of the Databasus backup path and PostgreSQL restore coverage
- [GitLab Redis network repair](/docs/deployments/gitlab-redis-network-repair-2026-10-31.md) — Root-cause analysis and reversible network repair after the 2026-10-31 Redis update
- [Controlled Docker image upgrades](/docs/deployments/version-upgrade-2026-10-31.md) — Per-service backup, upgrade, smoke-test and rollback ledger
- [VPS Gateway Live Audit — 2026-10-31](/docs/deployments/vps-gateway-audit-2026-10-31.md) — Read-only SSH audit of the public gateway VPS, Docker workloads, resources, listeners and bounded route smoke
