# H → O consumer inventory and cutover preparation (Task 3)

Source: `/home/dungxbuif/workspace/vaults/homelab` at `b7e99deba2d94cd9ac0544d656b3e8afcb9f2662`.
Target: `/home/dungxbuif/workspace/homelab-ops-task1` at `7e9e078909828836e59f5ff4fd31719ca816a01b`.
No live system was changed, no push/delete/rotation was performed, and no credential value is recorded.

## Live-check status

- **LIVE_CHECK_BLOCKED**: host identity or network access unavailable.
- Local inventory and no-op validation are independent of live acceptance.

## GitLab CI

- Includes: **0**.
- Variables: **13**.
- Jobs: **8**.

| Line | Variable | Value |
| ---: | --- | --- |
| 12 | `EE_IMAGE` | `'$CI_REGISTRY_IMAGE/automation-ee'` |
| 13 | `EE_TAG` | `'$CI_COMMIT_SHA'` |
| 14 | `SEMAPHORE_RUNNER_IMAGE` | `'$CI_REGISTRY_IMAGE/semaphore-runner'` |
| 15 | `DOCKER_TLS_CERTDIR` | `'/certs'` |
| 16 | `DOCKER_HOST` | `'tcp://docker:2376'` |
| 17 | `DOCKER_DRIVER` | `overlay2` |
| 25 | `DOCKER_CERT_PATH` | `'$DOCKER_TLS_CERTDIR/client'` |
| 26 | `DOCKER_TLS_VERIFY` | `'1'` |
| 27 | `ANSIBLE_CONFIG` | `'$CI_PROJECT_DIR/automation/ansible/ansible.cfg'` |
| 93 | `DOCKER_CERT_PATH` | `'$DOCKER_TLS_CERTDIR/client'` |
| 94 | `DOCKER_TLS_VERIFY` | `'1'` |
| 95 | `ANSIBLE_CONFIG` | `'$CI_PROJECT_DIR/automation/ansible/ansible.cfg'` |
| 210 | `HOMEPAGE_IMAGE_DIGEST` | `'sha256:c128afca4e026cfc4f33d4cf1c77adc8cb08f01215a3f2bde76a1ecca12b79fd'` |

## Semaphore

- Live template files: **2**.
- Design-only template files: **1**.
- Design-only spec files: **8**; these are not live imports.
- Playbook files: **6**.

### Active paths

- `automation/semaphore/templates/backup-client-release.yaml`
- `automation/semaphore/templates/db-provision.yaml`
- `automation/semaphore/templates/host-audit.yaml` (design-only)
- `automation/semaphore/specs/ansible-apply.yaml` (design-only)
- `automation/semaphore/specs/ansible-check.yaml` (design-only)
- `automation/semaphore/specs/app-deploy.yaml` (design-only)
- `automation/semaphore/specs/backup-audit.yaml` (design-only)
- `automation/semaphore/specs/rollback.yaml` (design-only)
- `automation/semaphore/specs/route-publish.yaml` (design-only)
- `automation/semaphore/specs/tofu-apply-approved.yaml` (design-only)
- `automation/semaphore/specs/tofu-plan.yaml` (design-only)

### Repository/reference rows

- `automation/semaphore/project-resources.yaml:2` — `name: homelab-automation`
- `automation/semaphore/project-resources.yaml:3` — `repository:`
- `automation/semaphore/project-resources.yaml:4` — `url: ssh://git@gitlab.dungxbuif.com:2222/dungxbuif/homelab-automation.git`
- `automation/semaphore/project-resources.yaml:9` — `repository: registry-gitlab.dungxbuif.com/dungxbuif/homelab-automation/automation-ee`
- `automation/semaphore/project-resources.yaml:10` — `digest_variable: AUTOMATION_EE_IMAGE_DIGEST`
- `automation/semaphore/project-resources.yaml:5` — `main`
- `automation/semaphore/templates/backup-client-release.yaml:2` — `name: backup-client-release`
- `automation/semaphore/templates/backup-client-release.yaml:4` — `repository: homelab-automation`
- `automation/semaphore/templates/backup-client-release.yaml:5` — `revision: main`
- `automation/semaphore/templates/backup-client-release.yaml:7` — `repository: registry-gitlab.dungxbuif.com/dungxbuif/homelab-automation/automation-ee`
- `automation/semaphore/templates/backup-client-release.yaml:23` — `command: >-`
- `automation/semaphore/templates/backup-client-release.yaml:28` — `command: test -s artifacts/backup-client-release.json`
- `automation/semaphore/templates/db-provision.yaml:1` — `name: db-provision`
- `automation/semaphore/templates/db-provision.yaml:3` — `playbook: playbooks/db-provision.yml`
- `automation/semaphore/templates/db-provision.yaml:4` — `repository: Pi5 private playbooks`
- `automation/semaphore/templates/db-provision.yaml:5` — `branch: main`
- `automation/semaphore/templates/host-audit.yaml:2` — `name: host-audit`
- `automation/semaphore/templates/host-audit.yaml:4` — `availability: design_only`
- `automation/semaphore/templates/host-audit.yaml:5` — `repository: homelab-automation`
- `automation/semaphore/templates/host-audit.yaml:6` — `revision: main`
- `automation/semaphore/templates/host-audit.yaml:8` — `repository: registry-gitlab.dungxbuif.com/dungxbuif/homelab-automation/automation-ee`
- `automation/semaphore/templates/host-audit.yaml:24` — `command: ansible-playbook automation/ansible/playbooks/audit.yml --limit ${target} --check`
- `automation/semaphore/templates/host-audit.yaml:26` — `command: test -s artifacts/host-audit.json`
- `automation/semaphore/playbooks/backup-client-release.yml:5` — `import_playbook: ../../ansible/playbooks/backup-client-release.yml`

## Systemd and forced-command consumers

- Service ExecStart entries: **4**.
- Timer targets: **9**.
- Forced-command references: **12**.
- Source-only artifacts: **1**.

| Path | Line | Consumer |
| --- | ---: | --- |
| `automation/backup-runner/systemd/homelab-backup-health.service` | 22 | `/opt/apps/homelab-backup/app/backup/scripts/check-backup-health.sh --notify` |
| `automation/backup-runner/systemd/homelab-backup-restore-drill.service` | 16 | `/opt/apps/homelab-backup/app/automation/backup-runner/run-restore-drill.sh` |
| `automation/backup-runner/systemd/homelab-backup-verify-weekly.service` | 17 | `/opt/apps/homelab-backup/app/automation/backup-runner/run-vm100-scheduled.sh weekly-integrity` |
| `automation/backup-runner/systemd/homelab-backup@.service` | 16 | `/opt/apps/homelab-backup/app/automation/backup-runner/run-vm100-scheduled.sh %i` |
| `automation/backup-runner/systemd/homelab-backup-configs.timer` | 7 | `Unit=homelab-backup@configs.service` |
| `automation/backup-runner/systemd/homelab-backup-database-instances.timer` | 7 | `Unit=homelab-backup@database-instances.service` |
| `automation/backup-runner/systemd/homelab-backup-databases.timer` | 7 | `Unit=homelab-backup@databases.service` |
| `automation/backup-runner/systemd/homelab-backup-gitlab.timer` | 7 | `Unit=homelab-backup@gitlab.service` |
| `automation/backup-runner/systemd/homelab-backup-health.timer` | 7 | `Unit=homelab-backup-health.service` |
| `automation/backup-runner/systemd/homelab-backup-restore-drill.timer` | 7 | `Unit=homelab-backup-restore-drill.service` |
| `automation/backup-runner/systemd/homelab-backup-retention.timer` | 7 | `Unit=homelab-backup@retention.service` |
| `automation/backup-runner/systemd/homelab-backup-rustfs.timer` | 7 | `Unit=homelab-backup@rustfs.service` |
| `automation/backup-runner/systemd/homelab-backup-verify-weekly.timer` | 7 | `Unit=homelab-backup-verify-weekly.service` |
| `automation/backup-runner/homelab-backup-systemd-class.sudoers` | — | source-only deployment artifact; payload not copied |

## Documentation consumers

- Reference rows: **32**.

- `automation/README.md:42` — `--tag homelab-automation-ee:local \`
- `automation/README.md:44` — `docker run --rm homelab-automation-ee:local --run`
- `automation/README.md:51` — `-v "$PWD:/workspace" -w /workspace homelab-automation-ee:local \`
- `automation/README.md:54` — `-v "$PWD:/workspace" -w /workspace homelab-automation-ee:local \`
- `automation/ansible/README.md:23` — `- The forced-command backup key remains separate from the `automation` user.`
- `automation/ansible/README.md:39` — `-v "$PWD:/workspace" -w /workspace homelab-automation-ee:local \`
- `automation/ansible/README.md:44` — `-v "$PWD:/workspace" -w /workspace homelab-automation-ee:local \`
- `automation/backup-runner/README.md:60` — ``BACKUP_PI_RESOURCE_MODE=systemd` to enforce the stronger transient-scope`
- `automation/backup-runner/README.md:62` — `to run if this launcher is missing, and strict systemd mode refuses to run when`
- `automation/backup-runner/README.md:63` — ``systemd-run` is unavailable. This is a temporary guard while Pi5 still does`
- `automation/backup-runner/README.md:117` — `shorter than the systemd service timeout, so a stuck job is reported before`
- `automation/backup-runner/README.md:118` — `systemd eventually kills it.`
- `automation/backup-runner/README.md:149` — `The VM100 systemd unit keeps `PrivateTmp=yes`. Restic therefore must not create`
- `automation/backup-runner/README.md:151` — `namespace cannot see systemd's private temporary directory. Set`
- `automation/execution-environment/README.md:27` — `--tag homelab-automation-ee:local \`
- `automation/execution-environment/README.md:29` — `docker run --rm homelab-automation-ee:local`
- `automation/execution-environment/experiments/README.md:48` — ``homelab-automation-ee:no-pip-20261015` image (recorded source image ID`
- `automation/execution-environment/experiments/README.md:73` — `FROM homelab-automation-ee:alpine-experiment-20261015`
- `automation/provisioner/README.md:62` — ``registry-gitlab.dungxbuif.com/dungxbuif/homelab-automation/provisioner` by commit`
- `automation/semaphore/README.md:11` — `- Metadata: local SQLite file under `/ssd-data/infra/semaphore/data``
- `automation/semaphore/README.md:12` — `- Job repository: private local Git repository under `/ssd-data/infra/semaphore/repository``
- `automation/semaphore/README.md:73` — `The private GitLab project `dungxbuif/homelab-automation` now exists and CI runs`
- `automation/semaphore/README.md:112` — `runner/systemd deployment, so there is no second schedule template to import`
- `automation/semaphore/README.md:142` — `curl -fsS https://semaphore.dungxbuif.com/api/ping`
- `docs/deployments/backup-scheduler-2026-10-06.md:19` — `The same window found independent deployment defects: VM100's systemd runner`
- `docs/deployments/backup-scheduler-2026-10-06.md:113` — `VM100 systemd timers`
- `docs/deployments/backup-scheduler-2026-10-06.md:158` — `does not kill processes or delete data; systemd's 12-hour service timeout is`
- `docs/deployments/backup-scheduler-2026-10-06.md:223` — `config copy was created under `/tmp`. Docker runs outside systemd's private`
- `docs/migrations/2026-10-24-copy-evidence.md:9` — `- Source: `/home/dungxbuif/workspace/vaults/homelab`, commit `b7e99deba2d94cd9ac0544d656b3e8afcb9f2662`.`
- `migration/README.md:14` — `| `pi5-swap.service` | Pi5 systemd unit deployed as `/etc/systemd/system/homelab-pi5-swap.service` for the 4 GiB NVMe swapfile | Current |`
- `migration/README.md:81` — ``gitlab.dungxbuif.com` router to `tasks.gitlab_gitlab:80`. Public Git SSH`
- `migration/README.md:88` — `The bundled GitLab Registry trial on `registry-gitlab.dungxbuif.com` is a`

## Read-only validation contract

Run `python3 scripts/check-consumer-cutover.py validate --no-op ...` to recompute the local inventory without writing files or invoking a mutating command.
