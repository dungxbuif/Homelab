---
type: Standard
title: Database Provisioning Process
description: Current and target contract for private PostgreSQL databases, PgBouncer access, backup and secret custody
status: draft
stale_after: 2027-01-31 00:00:00+07:00
tags:
- database
- provisioning
- ci
- security
---

# Database provisioning

## Current boundary (2027-01-02)

PostgreSQL 17.12 runs on Pi5. Raw PostgreSQL is private; PgBouncer is the
application endpoint. The old `homelab-provisioner_provisioner` Swarm service
was paused at `0/0` by [ops job #726](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/726).
Its `db-provision` Ansible playbook remains mutating if resumed. It is a
legacy path, not the target declaration workflow.

[Ops !218](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/218)
merged the new `automation/database_provisioning` source into ops `main`.
It supplies a strict `homelab/v1 Service` declaration, a read-only plan,
private PgBouncer and Databasus contracts, and a protected web-pipeline job.
The new job defaults to dry-run; the live backend is deliberately unenrolled
and `--execute` fails closed. **No database, role, pooler mapping, backup job
or credential was created by this merge.** See the
[operator runbook](../runbooks/db-provisioning.md) and the
[machine-readable request schema](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/blob/main/automation/database_provisioning/request.schema.json).

Do not treat the existence of a planner, a Swarm service or a green CI job as
proof that a new database has been provisioned or can be restored.

## Target contract for one PostgreSQL database

1. Declare one database and its exact roles in a reviewed
   `homelab/v1 Service` request. Choose `create` or `adopt`; adoption must
   preserve the existing database, role, password and data.
2. Select a private PgBouncer endpoint. Runtime roles use the pooler;
   migrations may have an explicitly reviewed direct connection exception.
   Raw PostgreSQL must not acquire a public route.
3. Keep each role least-privileged: `NOSUPERUSER`, `NOCREATEDB`,
   `NOCREATEROLE`, bounded connections and grants for the declared database.
   Revoke default `PUBLIC` database connect and schema create on new DBs.
4. Bind a dedicated backup policy and credential reference. Check Databasus
   enrollment, first successful backup, encrypted off-host readback, isolated
   restore of data **and** roles/config, natural schedule and freshness alert
   before marking the database onboarded. A catalog entry alone is insufficient.
5. Infisical is the runtime source for application secrets. Swarm secrets and
   protected GitLab variables are projections. 1Password holds human recovery
   copies. The current planner only records references; it creates and rotates
   no credentials.
6. The reviewed plan's `desiredSha256` is the apply pin. A protected manual
   job may execute only after a real backend, TLS/auth, backup API, credential
   custody and negative network-path checks have been separately accepted.
   The receipt must identify the database, changed resources, backup evidence
   and rollback result without secret values.

## Access for a consumer outside the LAN

The existing local application role stays private. A consumer gets a separate
`readonly` role selected by `endpoint.consumerRoles` in the same Service
declaration, a dedicated PgBouncer mapping and a scoped secret. The planned
NetBird path must prove peer policy, verify-full TLS, pooler role allowlisting
and denial for unapproved peers and writer roles. Declaring `scope: netbird`
does not configure or prove any of those live controls. A public TCP database
listener is not part of this contract. The exact example and schema live in
[the ops source](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/tree/main/automation/database_provisioning).

## Lifecycle

- **Create:** plan from a reviewed request, pin its hash, apply only through
  the protected job once its live backend is accepted, then check real
  connectivity and backup/restore evidence. Until that backend exists, the
  job can only rehearse.
- **Adopt:** inspect the existing database, owner, grants and backup first.
  Do not rename, recreate or reset its credential as a side effect of adoption.
- **Rotate:** use a separate per-app credential cutover with old and new
  projections, client restart and rollback checks. A simple PostgreSQL
  `ALTER ROLE ... PASSWORD` immediately changes new-connection auth; it does
  **not** guarantee an overlap in which the old password still works.
- **Retire:** stop writers, verify a final restorable backup, revoke access
  and retain data under an explicit policy. The new module produces a
  non-destructive rollback/containment plan; it does not auto-drop a DB.

The old CouchDB provisioning examples are retired with CouchDB. Do not use
them as templates for PostgreSQL or reintroduce CouchDB into this workflow.

## Acceptance work still open

The live executor needs a reviewed Pi5 PostgreSQL/PgBouncer adapter,
verify-full TLS and an accepted role-auth path, Databasus API enrollment,
Infisical credential projection, first-backup/restore proof, and a protected
pipeline acceptance with negative network tests. The
[2 January readback](../deployments/2027-01-02-pgbouncer-external-consumer-preflight.md)
confirmed the current LAN listener rejects TLS-required clients and uses a
bind-mounted `userlist.txt` without `auth_query`. Use a separately enrolled,
private TLS pooler for an outside consumer; do not repurpose the LAN listener. Keep
the old provisioner paused and treat any proposed resume/use as a separate
mutating legacy operation until it is fully retired.
