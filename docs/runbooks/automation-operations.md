---
type: Runbook
title: "Homelab automation operations"
description: "Safe operator workflow for audit, plan, approval, apply, verification, and rollback"
timestamp: 2026-10-15T00:00:00+07:00
---

# Homelab automation operations

## Implementation status, 2026-10-15

The full flow below is still a target, but seven live production templates and
three isolated audit templates now exist. GitLab CI/registry publication,
restricted Pi5/VM100 observers, backup health, a fixed-digest Homepage release,
and the Homepage Mezon deployment notification boundary are installed. VM100
OpenTofu has a tested, read-only provider preflight and a versioned CI
source contract, but no live state import/apply environment is enrolled yet.
General route/app apply and full RBAC remain incomplete.
Do not execute arbitrary declarative apply templates as though they were enrolled.
Backup health reports
state and markers; it does not independently restore Drive payloads.

## Live jobs vs design specs, 2026-10-19

The live jobs are `db-provision`, `host-audit` (VM100/Pi5 observers),
`backup-health`, `homepage-release` and `backup-client-release`, run as GitLab
CI jobs on the protected VM100 runner (`homelab-vm100-deploy`). The former
design-only contracts (`ansible-check`, `ansible-apply`, `tofu-plan`,
`tofu-apply-approved`, `route-publish`, `backup-audit`, `app-deploy`,
`rollback`) were never enforced and have been removed; run apply-type changes
through reviewed CI/CLI procedures.

CI discovers tests rather than listing them: `validate:automation-ee` runs
`python -m unittest discover` over the test directories plus every
`test_*.sh`/`test-*.sh`/`test_*.rb`/`test-*.rb` it finds. One-off repair and
upgrade playbooks live in `automation/ansible/playbooks/archive/`.

## What you can run

Run the exact job below from GitLab CI on the protected VM100 runner
(`homelab-vm100-deploy`) or as a reviewed local step, and inspect its output.
Keep the job ID when reporting an issue.

| Job | Purpose and boundary |
| --- | --- |
| Provision database and application owner | Creates a DB and owner, generates its secret and enrolls it in the backup catalog; this changes state. Follow the DB provisioning runbook. |
| Verify GitLab source and control connectivity | Checks the source/control path, not every app or backup. |
| Check backup health (read only) | Checks backup state; it does not start a backup, retention or restore. |
| Inspect VM100 runtime (read only) | Collects rootful Docker, networks, listeners and resource observations. |
| Inspect Pi5 runtime (read only) | The equivalent Pi5 observation. |
| Release approved Homepage | Applies only the exact root-approved Homepage digest. It is not a generic deploy form or arbitrary-image input. |
| Release backup client (Pi5) | Installs the reviewed five-file backup runtime bundle under the Pi5 backup lock. It is Pi5-only, requires explicit release approval, and is not an application deployer. |

The backup-client release deliberately
accepts no service name, image digest, route, or arbitrary path: the only
mutation is the reviewed five-file backup-client release on Pi5, and the live
job remains Manager/approval-gated.

The backup health and host audit jobs require no application passwords or job variables. A successful
host audit means its declared collection completed, not that every application
works. Rootless CI,
VPS and Mac are not included by those host observers. A failed audit must be
investigated rather than rerun until a green result conceals missing coverage.

Backup schedules remain systemd timers on VM100. Adding a DB through
`db-provision` enrolls it for the next database run; it does not start an immediate upload.
The guarded retention scheduler is installed. The newly enrolled dedicated
RelayHub instance has a successful native VM100 backup and remote snapshot
post-check; remote Drive restore acceptance remains a separate bounded gate.
The Homepage release sends its validated receipt through a dedicated secret
variable; task 56 is the live notification acceptance record.
The backup-client release completed live task 65. The Pi5 canonical database
payload verifier then passed its full local source-run check for 29 artifacts
and 6,915,289,967 bytes. The separate targeted remote PostgreSQL rehearsal
passed, while full remote restore acceptance remains open. Follow-up task 66
ran the source-backed contract, produced the sanitized
`artifacts/backup-client-release.json` post-check artifact, and returned an
idempotent empty change set.

The target normal change path is GitLab change -> CI check/plan -> approved
apply -> post-check -> sanitized Mezon notice. An agent does not open a host
shell, receive a general host key, mount the Docker socket, or receive a
database credential.

## Break-glass workstation recovery

Use this only when the approved automation path cannot operate.
It is an operator recovery path, not a replacement for the read-only observer
or a general agent SSH channel. Never put a private key, password, setup key or
API token in this runbook, Git, a command line, or a remote URL.

1. Unlock the 1Password desktop app and approve the SSH signing prompt for the
   specific host key. Do not approve every identity or disable host-key checks.
2. Confirm the agent is responding without printing secret material:

   ```bash
   ssh-add -L
   ssh -G pi | grep -E '^(hostname|user|identityagent|identityfile|identitiesonly) '
   ```

   An empty `ssh-add -L`, a signing timeout, or repeated authentication
   failures means the operator must repair/unlock 1Password; do not retry in a
   loop and do not substitute an untracked key.
3. Verify the pinned host key before any write. Use `ssh-keygen -F 10.10.0.5`
   for Pi5, `ssh-keygen -F 10.10.0.31` for VM100, and the existing `gateway`
   alias for the VPS. A changed key is a stop condition until reconciled by an
   operator.
4. Start with an identity-only, read-only command through the configured
   aliases (`pi`, `vm100`, or `gateway`). Record the host, UTC time, reason,
   command, and output in a private incident note. Do not open a shell if a
   fixed observer or CI job can answer the question.
5. For an approved mutation, take the relevant backup/config snapshot first,
   execute one bounded command, and run the application, route and backup
   post-checks. Keep the rollback path and evidence with the incident note.
6. Revoke or close the temporary operator access and return to the normal
   GitLab CI workflow. A break-glass session is not evidence that
   general agent SSH should be enabled.

## Read-only checks

Run these in the pinned execution environment:

```bash
automation/scripts/audit-runtime.sh --json
automation/scripts/verify-routes.sh
ansible-playbook automation/ansible/playbooks/audit.yml --syntax-check
ansible-playbook automation/ansible/playbooks/backup-audit.yml --syntax-check
```

The declarative audit returns `status: not_verified`, reports the active policy and marks live transport,
resources, and backup observations as `not_run` until the CI runner executes the
host audit with its restricted credential. This prevents a local Git checkout
from being mistaken for proof of live health.

`report-drift.py` rejects declarative, incomplete or older-than-15-minute
observations (exit 2). A successful comparison only proves inventory IDs
match; it does not certify service health, resource capacity or backups.
The complete cross-host inventory collector remains pending. See
`docs/deployments/runtime-audit-evidence-2026-10-14.md` for its input contract.

The host audit can now save partial host evidence using
`-e audit_artifact_dir=/path/to/private/artifacts`. It writes per-host JSON
on the controller (0700 directory, 0600 files), not on the production host.
These `host_runtime_only` records contain safe container/network summaries and
a resource sample; they must not be fed directly into the full drift gate.

The runtime audit and deploy-verification scripts use `python3` from the
execution environment by default. Local contract tests may set `PYTHON_BIN` to
the test interpreter so the same pinned dependency set is used; jobs must not
install Python packages at runtime on production runners.
Pi5 and VM100 now have restricted controller credentials and live CI
jobs. Bootstrap administration is still used for unenrolled operations;
general agent SSH has not been removed. Complete route/backup/remote-host
collection remains pending.

## Change gates

1. Edit the catalog or playbook in Git and run CI lint/policy tests.
2. Run the live host-audit jobs, then the Ansible check or OpenTofu plan
   as a reviewed local/CI step (`ansible-check` and `tofu-plan` are specs, see below).
3. For OpenTofu, use the controlled environment contract: `vm_name` is an
   explicit input and the executor must inject the Proxmox token, state
   encryption passphrase and trusted CA file. Review the private plan bundle:
   binary `vm100.tfplan`, human text, raw JSON, SHA-256, and manifest. VM100 plans must be import-only or
   zero-destroy; carry the plan ID and binary hash into the approval. The
   approved apply refuses to run when either value or any saved plan view does
   not match the bundle. Application changes must use an immutable image digest.
4. Mutating jobs are protected and manual. Route publication needs LAN and
   public smoke checks; application changes need a health check and rollback
   reference.
5. Keep the task ID, commit, previous image/route hash, and post-check artifact
   as the rollback record.

## Current limits

### Image security before publication

New automation builds run a pinned Trivy scan before pushing each EE or
arm64 provisioner image. Open the build job's `security-reports/` artifact to
inspect HIGH/CRITICAL findings. Reports are retained for 14 days, including
failed jobs. Scanner errors and end-of-life OS also fail the gate; a failed
scan does not stop an already running application or authorize an upgrade.

Fix the affected dependency/base image and rerun CI. Do not bypass the gate with
`allow_failure`, an ignore file or `--ignore-unfixed` to obtain a green pipeline.
See the [security gate record](../deployments/automation-image-security-2026-10-15.md)
for pinned version, tests and the current rollout status. Passing this scan is
not proof of complete system security or permission to deploy without approval.

The active production inventory has `vps-gateway`, `pi5`, and `vm100` host
roles plus the explicit Mac-native dependency exception. Kubernetes is not an
active lab target. KubeKosh is a LAN-only learning application and is not a
Kubernetes cluster managed by this control plane.

The route and application catalogs are contracts first. A generated route is
not live until it is smoke-tested and atomically published. An observed app
whose registry digest is not reconciled remains `deployable: false`.

Break-glass administration remains a separately audited recovery path. It is
not the default route for an agent or a routine deployment.
