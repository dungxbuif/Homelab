# Task 4 Ops Preflight and Deployment Scaffolding

## Intent

Add a reviewable, non-applying operations boundary for the DB-management
pilot. VM110 (`db-ops`, `10.10.0.32`) is enrolled as a Swarm worker only;
Pi5 remains the Swarm manager and production database host. The scaffold
describes placement and private ingress for CloudBeaver, Databasus, and the
DB-management API/worker without claiming that live enrollment or provider
compatibility has been verified.

## Goals

- Provide read-only VM110 preflight checks and an explicitly approved,
  idempotent worker-join playbook.
- Provide a Swarm stack with API, worker, CloudBeaver, and Databasus services
  constrained to VM110.
- Keep secrets as external secret references; never commit values.
- Keep admin ingress on private overlay networks, publish no ports, and mount
  no Docker socket into API, worker, or upstream tools.
- Make the safety boundary executable through RED→GREEN contract tests and
  local YAML/stack/syntax checks.

## Non-goals and anti-goals

- No live apply, SSH write, worker join, service deployment, or public route
  publication in this task.
- No manager promotion, `swarm init`, Docker socket API, public database
  ports, public signup, or production restore endpoint.
- No claim that DNS, host keys, current Swarm membership, VM110 capacity, or
  provider API/retention/restore behavior is live-verified.

## Design

Use three Ansible playbooks: `db-management-preflight.yml` performs read-only
checks and fails closed on missing live evidence; `db-management-swarm-join.yml`
contains only the worker join path and requires an explicit approval variable;
`db-management-deploy.yml` installs the reviewed stack only with an explicit
approval variable and remains safe in check mode. The stack uses an internal
`db-management-net` overlay plus the existing private `homelab-control-net`
for ingress. Service placement is constrained by `node.hostname == db-ops`.

The API and worker share a named local data volume for the initial SQLite
control-plane state. CloudBeaver and Databasus have separate persistent
volumes. All credential inputs are external Swarm secrets and are referenced
by file path or secret name only. The stack does not publish any port and does
not mount `/var/run/docker.sock`.

The edge-facing services also join the external, attachable, unencrypted
`db-management-edge-net`. Pi5's Docker 28.4 manager and VM110's Docker 29.x
worker cannot reliably carry encrypted overlay traffic between engines, so
this edge network is deliberately limited to LAN ingress traffic. The API and
worker remain off this network; their internal control network stays separate.

## Acceptance

Static tests prove the playbook and stack invariants. `ansible-playbook
--syntax-check` and `docker stack config` pass locally when their tools are
available. Live checks are explicitly blocked in this environment by missing
host keys/DNS and are recorded as blocked evidence, not converted to a pass.
