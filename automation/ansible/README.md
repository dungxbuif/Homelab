# Ansible host baseline

This tree is the active production inventory for the homelab control plane.
It intentionally contains only the public gateway, Pi5 manager/datastore, and
VM100 production worker, and the private VM110 DB-operations worker.
Kubernetes is not an active lab target.

VM110 is intentionally a private worker, not a database host. Pi5 remains the
production data host. Its first enrollment only installs the guest agent and
operations prerequisites; backup scheduler ownership is migrated separately,
one class at a time.

## Safety boundary

- `playbooks/audit.yml` is read-only and may run without an apply approval.
- `playbooks/bootstrap.yml` fails unless `automation_apply_baseline=true` is
  explicitly supplied by an approved GitLab CI job.
- Docker, Swarm membership, SSH, logging, and swap roles are disabled by
  default through `automation_manage_*` flags.
- The inventory contains transport addresses only. Application endpoints,
  passwords, API tokens, and SSH keys come from protected GitLab CI variables
  or the approved secret broker.
- The forced-command backup key remains separate from the `automation` user.
- Inventory variables live beside `hosts.yml` in `group_vars/`, with filenames
  matching actual inventory groups. Default privilege escalation is disabled.
- The base role creates an unprivileged user only. It grants no sudo or Docker
  socket access. Privileged enrollment and execution credentials are not yet
  implemented; this is not a production-ready rollout mechanism.

## Local validation

Run through the pinned execution environment:

```bash
ANSIBLE_CONFIG=automation/ansible/ansible.cfg ansible-inventory \
  -i automation/ansible/inventories/production/hosts.yml --graph
docker run --rm --entrypoint ansible-playbook \
  -e ANSIBLE_CONFIG=/workspace/automation/ansible/ansible.cfg \
  -v "$PWD:/workspace" -w /workspace homelab-automation-ee:local \
  -i automation/ansible/inventories/production/hosts.yml \
  automation/ansible/playbooks/audit.yml --syntax-check
docker run --rm --entrypoint ansible-playbook \
  -e ANSIBLE_CONFIG=/workspace/automation/ansible/ansible.cfg \
  -v "$PWD:/workspace" -w /workspace homelab-automation-ee:local \
  -i automation/ansible/inventories/production/hosts.yml \
  automation/ansible/playbooks/bootstrap.yml --syntax-check
```

The first production run is audit-only. Baseline application follows the
approved order `vm100`, `pi5`, `db-ops`, then `vps-gateway`, one host at a time, after
the restricted account and transport path have been verified.
