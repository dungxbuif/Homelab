# Task 4 Ops Preflight and Deployment Scaffolding Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deliver reviewable VM110 worker/preflight and private DB-management Swarm deployment scaffolding.

**Architecture:** Ansible separates read-only preflight, approved worker-only join, and approved stack deployment. A pinned-metadata Swarm stack places CloudBeaver, Databasus, and the DB-management API/worker on VM110 using private overlay networks and external secret references.

**Tech Stack:** Ansible YAML, Docker Compose/Swarm stack YAML, JSON lock metadata, Python `unittest`, PyYAML, Docker CLI.

**Spec:** `docs/superpowers/specs/2026-10-24-task4-ops-preflight-design.md`

## Global Constraints

- VM110 (`db-ops`, `10.10.0.32`) joins the existing Swarm as a worker only.
- Pi5 remains the manager and production database host.
- No manager promotion, `swarm init`, Docker socket mount/API, public database ports, or public ingress.
- Secrets are external references only; no secret values in Git, logs, or stack environment.
- No apply, SSH write, or push in this task.
- Live DNS/host-key/membership/capacity checks are blocked and must be reported as blocked.

## Review Focus

- A join path that can promote VM110 or initialize a competing cluster is rejected by the worker-join contract test.
- A stack that leaks a port, Docker socket, or secret value is rejected by the deployment contract test.
- A service without VM110 placement or private ingress is rejected by the deployment contract test.
- A preflight that silently treats missing host keys/DNS as healthy is rejected by the preflight contract test.
- A mutable/unknown tool version is rejected by the version-lock contract test.

## File structure

- Create `automation/ansible/playbooks/db-management-preflight.yml`: read-only host, Docker, Swarm, capacity, and private-transport checks; no mutation.
- Create `automation/ansible/playbooks/db-management-swarm-join.yml`: explicit worker-only join gate, with no manager promotion or init path.
- Create `automation/ansible/playbooks/db-management-deploy.yml`: approved stack deployment gate, using the reviewed stack file and no direct host mutation outside Swarm deployment.
- Create `automation/stacks/db-management/stack.yml`: API, worker, CloudBeaver, and Databasus services with placement, networks, volumes, health checks, and external secrets.
- Create `automation/stacks/db-management/versions.lock.json`: exact semver image pins and verification status; no credentials.
- Create `automation/tests/test_db_management_deploy.py`: static contract tests for all safety boundaries.
- Modify `automation/routes/catalog.yml`: private LAN/NetBird route entries for the API and tools only.

### Task 1: Contract tests (RED)

**Files:** Create `automation/tests/test_db_management_deploy.py`.

- [ ] Add tests for the four service IDs, VM110 placement, private networks, no published ports, no Docker socket, external secret references, and exact image pins.
- [ ] Add tests for worker-only join wording/guards and rejection of `swarm init`/manager promotion.
- [ ] Add tests for preflight blocked-state wording and no mutating tasks.
- [ ] Run `python3 -m unittest discover -s automation/tests -p 'test_db_management_deploy.py'` and confirm it fails because the new files do not exist.

### Task 2: Minimal ops definitions (GREEN)

**Files:** Create the three playbooks, stack, and version lock.

- [ ] Implement preflight with `gather_facts: false`, `check_mode: true`-compatible read-only commands, explicit private-address and worker-role assertions, and a blocked-live-check message for unavailable host-key/DNS evidence.
- [ ] Implement worker join with `db_management_join_approved: false` by default, `db_management_swarm_role: worker`, a required external token variable, and a join command only when approved and not in check mode.
- [ ] Implement deploy with `db_management_deploy_approved: false` by default and a check-mode-safe `docker stack config` validation followed by `docker stack deploy` only when approved and not in check mode.
- [ ] Implement the stack with `db-management-api`, `db-management-worker`, `cloudbeaver`, and `databasus`, all constrained to `db-ops`, with no ports and no socket mounts.
- [ ] Add only private route catalog entries using the existing `lan-only` middleware and service DNS backends.
- [ ] Run the focused contract tests and confirm GREEN.

### Task 3: Local validation and evidence

- [ ] Run focused tests, then the full repository unittest discovery commands available in CI.
- [ ] Run YAML parsing, `docker stack config -c automation/stacks/db-management/stack.yml`, and Ansible syntax checks if `ansible-playbook` is installed; otherwise run the pinned execution-environment command if available and record missing tooling.
- [ ] Run a read-only DNS/SSH preflight probe only; do not add host keys, connect for writes, apply, or push. Record missing host keys/DNS as blocked live checks.
- [ ] Review diff for secret values and unintended files, then commit the scoped change if all local gates pass.
