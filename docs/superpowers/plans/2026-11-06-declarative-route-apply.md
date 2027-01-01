# Declarative Route Apply Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a guarded code-driven apply command that reconciles the route catalog to Pi5 Traefik and the VPS HostSNI edge without manual live-file editing.

**Architecture:** The local wrapper renders and validates the catalog, derives the selected route probes and the public HostSNI desired set, then invokes one Ansible playbook with a temporary JSON variable file. The playbook publishes the generated Pi5 artifact and synchronizes the gateway allow-list with expected-hash, timestamped backup, provider validation, restart, health probes, and rollback gates. The catalog remains the only route source of truth; DNS and AdGuard are out of scope.

**Tech Stack:** Python 3, PyYAML/jsonschema, Ansible, Traefik file-provider YAML, curl probes, existing inode-preserving publish helpers.

**Spec:** `docs/standards/private-service-routes.md` and `automation/routes/catalog.yml`.

## Global Constraints

- `automation/routes/catalog.yml` is the only route declaration source; generated YAML is an artifact.
- `--apply` and an explicit approval flag are required before any remote write.
- Every remote edit must preserve the live inode, record SHA-256 and a timestamped backup, and restore the exact bytes on failed verification.
- Private routes use the committed `lan-only` middleware; public routes are the only hosts admitted to the VPS public HostSNI rule.
- DNS, AdGuard, service containers, and application data are not changed by this feature.
- Existing unrelated worktree changes must not be reverted or included in the feature scope.

## Review Focus

- A private-to-public transition must add the host to the gateway rule and pass a public probe; test the sync planner with an added host.
- A public-to-private transition must remove the managed host while preserving unknown gateway hosts; test the sync planner with a stale managed host.
- The first gateway HostSNI term cannot be silently removed; test an explicit refusal and rollback-safe failure.
- A stale Pi5 or gateway file must fail an expected-hash guard before mutation; test both playbook contracts.
- A failed probe after either publish must restore the previous bytes and leave a receipt path; test rescue task presence and publisher behavior.

### Task 1: Extend the gateway HostSNI planner for declarative sync

**Files:**
- Modify: `automation/scripts/vps-hostsni-edit.py`
- Test: `automation/tests/test_vps_hostsni_edit.py`

**Interfaces:**
- Consumes: current Traefik dynamic YAML bytes, a managed-host list, and a desired-public-host list.
- Produces: `propose_sync(raw, managed_hosts, desired_hosts) -> bytes`; the existing single/multi `--remove-host` mode remains compatible.

- [x] Write failing tests for add, remove, preservation of unknown hosts, and refusal to remove the leading term.
- [x] Run the focused VPS tests and confirm the new tests fail for the missing sync interface.
- [x] Implement validation, deterministic term reconciliation, `--desired-host`, `--managed-host`, and optional deterministic `--backup-path` while preserving existing removal mode.
- [x] Run the focused VPS tests and confirm all pass.

### Task 2: Add the route-apply Ansible playbook

**Files:**
- Create: `automation/ansible/playbooks/routes-apply.yml`
- Test: `automation/tests/test_route_apply.py`

**Interfaces:**
- Consumes: generated artifact path, selected route probe targets, managed/desired gateway hosts, explicit approval, and optional expected hashes.
- Produces: Pi5 and gateway apply receipts with backups, hashes, probe results, and rescue rollback.

- [x] Write failing contract tests for approval guards, Pi5 publish/restore tasks, gateway sync/restart/probes, and no DNS tasks.
- [x] Run the focused playbook contract tests and confirm they fail for the missing playbook.
- [x] Implement the two-host playbook using existing `publish-traefik-file.py`, `vps-hostsni-edit.py`, explicit target paths, and rescue restoration.
- [x] Run the focused playbook contract tests and confirm all pass.

### Task 3: Add the local code-driven apply wrapper

**Files:**
- Create: `automation/scripts/apply-routes.py`
- Create: `Makefile`
- Test: `automation/tests/test_route_apply.py`
- Modify: `automation/routes/README.md`

**Interfaces:**
- CLI: `python automation/scripts/apply-routes.py --route-id <id> [--route-id <id> ...] --apply --approve-apply`.
- Convenience targets: `make routes-check ROUTE_ID=<id> ROUTE_EXPOSURE=<lan|public>` and `make routes-apply ...`.
- Optional: `--expect-pi5-sha256`, `--expect-gateway-sha256`, `--inventory`, `--ansible-playbook`, and `--check` (default).
- Produces: validated temporary artifact and JSON extra-vars file passed to Ansible; no secrets printed.

- [x] Write failing tests for route selection, exposure assertion, public-host derivation, deterministic Ansible arguments, and check-only behavior.
- [x] Run focused wrapper tests and confirm they fail for the missing wrapper.
- [x] Implement local render/verify, route-target derivation, temporary-file cleanup, approval gating, and Ansible invocation.
- [x] Run focused wrapper tests and confirm all pass.

### Task 4: Reconcile documentation and run the full verification gate

**Files:**
- Modify: `docs/standards/private-service-routes.md`
- Modify: `automation/README.md`

- [x] Document the one-command workflow, required approval, route selection semantics, rollback behavior, and a LAN/public example.
- [x] Run route, VPS, playbook-contract, and wrapper tests plus `verify-routes.sh` and `git diff --check`.
- [x] Confirm no live apply is run as part of implementation; record that production execution requires the explicit command.
