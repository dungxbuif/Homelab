---
type: Runbook
title: Homelab automation operations
description: Safe operator workflow for audit, plan, approval, apply, verification, and rollback
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T00:00:00+07:00"
stale_after: "2027-01-29T00:00:00+07:00"
---

# Homelab automation operations

## Current state

The former UI-based control plane was retired on 2026-11-02 (see
[decisions](../decisions.md)); its leftover Swarm services and Pi5 route are
an open decommission item there. Normal production app deployments run from
the protected VM100 runner (`homelab-vm100-deploy`) under the
[release contract](../standards/ci-cd-runner-contract.md). Other infrastructure
changes use their own reviewed, protected path. The legacy DB provisioner was
paused at `0/0` by [ops job #726](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/726),
while the new [DB workflow](db-provisioning.md) is source-only
and cannot apply live changes. The playbooks below are run from CI or as a
reviewed local step; the former design-only contracts
(`ansible-check`, `ansible-apply`, `tofu-plan`, `tofu-apply-approved`,
`route-publish`, `backup-audit`, `app-deploy`, `rollback`) were removed with
the old control plane. Run apply-type changes through reviewed CI/CLI.

Limits: apply jobs are protected and manual; there is no fine-grained RBAC
beyond GitLab protected branches and environments. The target design is
the [Lab IaC automation rebuild plan](../superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md).

## Playbooks (`homelab-ops/automation/ansible/playbooks/`)

| Playbook | Boundary |
| --- | --- |
| `db-provision` (legacy provisioner request) | Mutating PostgreSQL path if resumed; service paused at `0/0`. See [DB provisioning](db-provisioning.md). |
| `automation/database_provisioning` (new ops source) | Read-only plan and protected dry-run; live backend unenrolled. Creates no DB or secret. See [DB provisioning](db-provisioning.md). |
| Source and control connectivity check | Source/control path only. |
| `backup-audit.yml` (read only) | Reports markers/locks; starts nothing. Meaningless while VM100 backup timers are absent. |
| `audit.yml` on VM100 (read only) | Docker, networks, listeners, resources. |
| `audit.yml` on Pi5 (read only) | Same for Pi5. |
| Homepage release (`automation/scripts/gitlab-homepage-release.sh`) | Applies only the root-approved Homepage digest; sends a Mezon receipt. |
| `backup-client-release.yml` (Pi5) | Installs the reviewed five-file backup runtime bundle under the Pi5 backup lock; approval-gated. |

A green host audit means collection completed, not that every app works.
VPS, Mac, VM110 and rootless CI are not covered. Investigate a failed audit;
do not rerun until green.

## Read-only checks (pinned execution environment, `homelab-ops`)

```bash
automation/scripts/audit-runtime.sh --json
automation/scripts/verify-routes.sh
ansible-playbook automation/ansible/playbooks/audit.yml --syntax-check
ansible-playbook automation/ansible/playbooks/backup-audit.yml --syntax-check
```

The declarative audit returns `status: not_verified` and marks live
observations `not_run` — a checkout is never proof of live health.
`report-drift.py` rejects declarative, incomplete or >15-minute-old
observations (exit 2); a pass only proves inventory IDs match. The host audit
can save per-host JSON with `-e audit_artifact_dir=/path` (controller-side,
0700/0600); these `host_runtime_only` records must not feed the full drift gate.
Scripts use `python3` from the EE; tests may set `PYTHON_BIN`.

## Change gates

1. Edit the catalog/playbook in Git; CI lint, policy and secret scan pass.
   CI discovers tests (`python -m unittest discover` plus `test_*.sh|rb`).
2. Run the host audit playbook, then the Ansible check or OpenTofu plan as a reviewed
   local/CI step.
3. OpenTofu: `vm_name` explicit; executor injects the Proxmox token, state
   passphrase and CA file. Review the plan bundle (binary `vm100.tfplan`,
   text, JSON, SHA-256, manifest). VM100 plans must be import-only or
   zero-destroy; the approved apply refuses a mismatched plan ID/hash.
4. App changes use an immutable image digest, a health check and a rollback
   reference. Route changes need LAN and public smoke checks.
5. Keep commit, task ID, previous image/route hash and post-check artifact as
   the rollback record.

## Image security gate

Automation image builds (EE, arm64 provisioner) run a pinned Trivy scan
before push; reports are in the job's `security-reports/` artifact (14 days).
HIGH/CRITICAL, scanner errors and EOL bases fail the job. Fix and rerun; never
bypass with `allow_failure`, ignore files or `--ignore-unfixed`.

## Break-glass workstation recovery

Only when the approved CI path cannot operate. Never put a key,
password or token in this runbook, Git, a command line or a URL.

1. Unlock 1Password and approve the SSH signing prompt for the specific host
   key only.
2. Check the agent without printing secrets:
   `ssh-add -L` and `ssh -G pi | grep -E '^(hostname|user|identityagent|identityfile|identitiesonly) '`.
   Confirm the agent socket for the workstation actually in use. The Mac and
   Linux SSH agent socket paths differ; do not copy a path from this runbook.
   Empty output or signing timeouts mean repair 1Password; do not loop.
3. Verify the pinned host key: `ssh-keygen -F 10.10.0.5` (Pi5),
   `ssh-keygen -F 10.10.0.31` (VM100), the `gateway` alias for the VPS. A
   changed key is a stop condition.
4. Start with an identity-only read command via `pi`, `vm100` or `gateway`.
   Record host, UTC time, reason, command and output in a private incident note.
5. For an approved mutation: snapshot config/data, run one bounded command,
   run app/route/backup post-checks, keep the rollback path with the note.
6. Close the access and return to the GitLab CI path.
