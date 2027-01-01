---
type: Runbook
title: Database Provisioning Runbook
description: Plan a private PostgreSQL database and identify the live apply gates
stale_after: "2027-01-29T00:00:00+07:00"
---

# Plan a PostgreSQL database

**Current state (2027-01-02):** [ops !218](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/218)
has merged the declaration, read-only planner and protected CI job. Its live
executor is **disabled**. Running `plan` or `apply --dry-run` creates no DB,
role, PgBouncer mapping, backup job or credential. A direct `--execute`
without an enrolled backend fails closed. The legacy
`homelab-provisioner_provisioner` service was paused at `0/0` by
[ops job #726](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/726).
The old `automation/semaphore/playbooks/db-provision.yml` call remains
mutating if that service is resumed; do not confuse it with the new workflow.
Full removal of the old provisioner waits for replacement acceptance.

The policy and acceptance requirements are in the
[database provisioning standard](../standards/database-provisioning.md).
The exact input, output and examples are in the
[ops module](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/tree/main/automation/database_provisioning)
(`request.schema.json`, `evidence.schema.json`, `receipt.schema.json`,
`examples/request.yml`, `examples/adopt-request.yml` and
`examples/netbird-consumer.yml`). These are also the agent-readable contract.

## Prepare and review a request

1. Start from the ops `examples/request.yml` for a new database or
   `examples/adopt-request.yml` for an existing one. Keep exactly one
   `homelab/v1 Service` declaration, either embedded in the request or passed
   as `--service`; do not maintain two divergent copies. Use one database per
   request. Supply references, not passwords, SQL or full connection strings.
2. Declare a private PgBouncer endpoint, dedicated role grants, secret
   references, backup owner/policy/schedule/store and freshness target. For a
   consumer outside the LAN, use the NetBird example's separate readonly role
   and `endpoint.consumerRoles`. This is a plan for access, not a live tunnel
   or firewall change.
3. Commit the reviewed request under `automation/database_provisioning/` in
   `homelab-ops`. Check its Service contract, exact database name, grants,
   PgBouncer mapping source, backup policy and runtime secret references.
   The CI job accepts only a relative `.yml`/`.yaml` path under that folder.
4. From a trusted ops checkout, run the read-only planner with the repo's
   pinned Python dependencies:

   ```sh
   python3 -m automation.database_provisioning plan \
     automation/database_provisioning/examples/request.yml \
     --out /tmp/db-plan.json
   python3 -m automation.database_provisioning apply \
     automation/database_provisioning/examples/request.yml \
     --dry-run --out /tmp/db-dry-run.json
   ```

   Replace the example path with the reviewed request. The plan's
   `desiredSha256` is the exact apply pin. `evidenceStatus: pending` and
   `onboarded: false` mean the live acceptance evidence is still missing;
   exit code 0 validates the declaration, not production readiness.
5. A protected ops `main` web pipeline can run `plan:db-provision` with
   `DB_PROVISION_ACTION=plan` and `DB_PROVISION_REQUEST` set to that reviewed
   relative path. Download and review its plan and dry-run receipt artifacts.
   The manual `apply:db-provision` job requires the matching
   `DB_PROVISION_DESIRED_SHA256`, but currently remains dry-run by default and
   cannot be used to assert that a database was created.

## Gate before a future live apply

The live Pi5 backend, verify-full TLS and PgBouncer auth path, Databasus API
enrollment, Infisical secret projection, source mapping and negative network
tests need independent evidence. The backup acceptance must cover a first
backup, encrypted off-host readback, isolated data and roles/config restore,
retention, a natural schedule and freshness alert. The current planner
records reference claims and does not verify remote receipts or create any
secret. Keep the protected live executor disabled until those checks pass and
the reviewed ops code actually implements the backend.

The [2 January Pi5 readback](../deployments/2027-01-02-pgbouncer-external-consumer-preflight.md)
confirmed the current LAN PgBouncer listener rejects `sslmode=require` and
uses a bind-mounted `userlist.txt` without `auth_query`. Do not point an
external client or the protected apply job at that listener. A separate
NetBird-scoped TLS pooler and its auth path must be installed and tested first.

Ops [!266](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/266)
added a read-only client-TLS preflight. From a trusted ops checkout, use the
private listener and its actual certificate name/CA:

```sh
python3 -m automation.database_provisioning probe-tls \
  --host <private-pooler-ip> --port <private-port> \
  --server-name <certificate-dns-name> --ca-file <trusted-ca.pem> \
  --out <metadata-receipt.json>
```

Exit 0 proves only the client-to-pooler CA/hostname-verified TLS handshake;
`productionAccepted` remains false. The existing LAN listener returns
`server-declined-tls` with exit 1. Follow the
[operator/agent CLI reference](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/blob/main/automation/database_provisioning/README.md#tls-preflight-before-external-pooler-enrollment)
for all failure codes. Server-side TLS, role/peer denial and restore require
their own evidence.

After that future cutover, a DB counts as onboarded only when the protected
apply receipt, authenticated connectivity through PgBouncer, least-privilege
checks, real backup/restore receipt and consumer health all pass. Adoption
must preserve existing credentials and data. Do not use the non-destructive
rollback plan as a database drop script.

## Legacy path and credential custody

If explicitly resumed, the old provisioner can create a role/database and a
Swarm secret, but a
successful old job does not prove the target PgBouncer, Databasus and restore
contract. If an existing service urgently requires that path, treat it as a
separate mutating change: review the exact request, private network path,
backup enrollment, restore proof and rollback before use. Do not use old
CouchDB examples: CouchDB has been retired.

The target secret custody is Infisical for runtime, Swarm/CI projections at
consumers and 1Password for human recovery. Neither the new planner nor a
legacy job output is a reason to put a password in Git, logs or a local
unprotected `.env` file. Per-app cleanup waits for its new login, secret
projection, backup and rollback acceptance.
