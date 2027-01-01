---
type: Deployment
title: PgBouncer external-consumer preflight
date: 2027-01-02
status: remediation-open
---

# PgBouncer external-consumer preflight

Read-only inspection of Pi5 and a deliberately invalid `psql` TLS probe
confirmed the current private boundary. No credential, database, listener,
certificate, firewall rule or container was changed.

| Item | Observed state | Consequence |
| --- | --- | --- |
| Pi5 PostgreSQL | Container running and healthy, no Docker host-published port | Raw PostgreSQL is not the client endpoint. |
| Pi5 PgBouncer | Running; `10.10.0.5:5432` maps to container `6432`; `pool_mode=session` | Existing internal apps depend on this listener. |
| PgBouncer auth | `scram-sha-256`, `auth_file` backed by bind-mounted `/ssd-data/infra/pgbouncer/userlist.txt`; no `auth_query` directive | New roles are not automatically enrolled through the proposed query path. |
| PgBouncer TLS | No client or server TLS directives in the inspected config; `psql sslmode=require` returned `server does not support SSL, but SSL was required` before authentication | The current listener must not be offered to an external consumer. |

## Decision and implementation boundary

Keep the current LAN pooler unchanged while building a **separate** PgBouncer
instance for approved external consumers under ops #35/#36. Its reviewed
source definition must specify a dedicated private listener, session pooling,
strict role/database allowlisting, bounded connections, a dedicated auth
path, certificate and secret custody, health probes and rollback. Route only
an approved NetBird peer/resource to that listener; do not publish it through
VPS, Rathole or Swarm routing mesh. The external client must use
`sslmode=verify-full` with a hostname and CA it can verify. If the pooler-to-
PostgreSQL connection is required to use `server_tls_sslmode=verify-full`,
PostgreSQL must first support and present a verifiable certificate on the
private backend path. The live auth path and PostgreSQL TLS are prerequisites,
not properties established by the current dry-run planner.

The implementation must prove, from an independent client, that correct-host
TLS and the approved read-only role succeed; wrong hostname, untrusted CA,
plaintext, unapproved NetBird peer, write, cross-database access and raw
PostgreSQL access fail. Revocation must block new sessions. Before declaring
the database onboarded, record a fresh encrypted off-host backup and isolated
restore of data, roles and config. The old provisioner remains paused at 0/0;
the new provisioning backend remains dry-run until these gates are accepted.

No public endpoint or client instructions change in this preflight, so no
public documentation or AI-agent reference surface changes are needed yet.
