---
type: Reference
title: Homelab Backlog
description: Open Homelab work only, verified against the 2026-10-31 live audit and mapped to the IaC rebuild plan phases
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T11:05:44+07:00"
stale_after: "2026-11-30T11:05:44+07:00"
---

goal
# Homelab Backlog

Open work only; completed items live in git history and [log.md](./log.md). Backlog confirmed by the owner on 2026-10-31.
The forward roadmap is the
[Lab IaC and automation rebuild plan](./superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md)
(status: proposed). The **Plan** column maps each item to its phase (P0–P8).
Status values: `open`, `partial`, `blocked`, `decision`.

## Owner decisions and follow-up — 2026-11-01

These owner decisions supersede conflicting older proposals below. The policy
is agreed; automation and repository enrollment remain open until verified.
The detailed work and acceptance criteria are in the
[platform delivery backlog](./next-backlog-platform-delivery-2026-11-01.md#owner-decisions-and-release-governance--2026-11-01).

- Homelab is the authoritative home for lab documentation and mandatory
  standards. Application code belongs in its corresponding repository under
  `/Users/dungxbuif/workspace/projects`; shared infrastructure implementation
  belongs in `homelab-ops`. Migrate existing vault code deliberately, preserving
  history and uncommitted work.
- Prefer IaC for every new infrastructure change; progressively adopt the
  whole lab, including its network topology, without recreating existing data.
- Proposal A: GitLab orchestrates CI/CD. Release tags use
  `<env>-<major>.<minor>.<patch>[-<prerelease>]`, with `dev`, `staging`, `prod`.
- Every app follows its declared Git flow. Before release, merge the change
  into that repository's declared release branch (`main`, `master`, or `prod`),
  verify the remote commit and pipeline, and release the integrated revision.
  Do not create all three branches or rename existing branches merely to comply.
- Release completion includes documentation in both the application repo and
  Homelab, plus removal of the temporary worktree after verifying merge/push,
  clean state and preservation of any uncommitted or untracked work.
- Replace the old competing standards with today's consolidated standard.
  This cleanup and the automated compliance gates are tracked below; this
  backlog update itself does not claim they are implemented.

| ID | Work | Acceptance gate | Status |
|---|---|---|---|
| GOV-01–04 | Consolidate standards, enforce docs/source ownership, adopt IaC, and implement Proposal A/tag convention | One current standard; per-repo enrollment; verified IaC/promotion gates | open |
| FLOW-01–05 | Per-repo Git flow, release merge/push, dual documentation, safe worktree cleanup, CI enforcement | Release receipt proves every step; dirty/unmerged worktrees are retained | open |
| NET-01–03 | Document topology, separate runner permissions, reconcile Swarm managers | Inventory and diagrams match live evidence; no duplicate runner installation | open |
| HEALTH-01–07 | Resolve newly observed stopped services, broken routes/TLS, access and monitoring gaps | Per-service probe and recovery evidence; see dated inventory | open |

Latest evidence: [service and network audit, 2026-11-01](./deployments/service-network-audit-2026-11-01.md).
It supersedes older placement/health claims for the checked services only.

## Owner release and identity rules — 2026-11-07

These rules are mandatory for `lab-runtime` applications:

- One owner-created `prod-<semver>` tag from current app `main` must build,
  promote and deliver automatically through `homelab-ops`; no second manual
  delivery tag, Portainer path, SSH deployment or manual pipeline creation.
- Database migration is not implicit. Each manifest declares whether migration
  is required; code-only releases skip it. A manual migration remains available
  only to the authorized administrator when explicitly needed.
- Routine Homelab automation and GitLab operations use account `dungxbuif`.
  Do not use or modify the GitLab admin/root account for application delivery.
- Audit every application/ops/registry/OCR/MCP credential, name its owner and
  consumer, move runtime values into the supported Secret Store/SecretRef
  boundary, rotate stale credentials, and remove duplicated local variables
  only after each consumer passes a replacement probe.

| ID | Work | Acceptance gate | Status |
|---|---|---|---|
| REL-07 | Make app tag promotion start the matching ops tag pipeline automatically | Promotion commit has no `[skip ci]`; only its main push uses `ci.skip`; receipt tag deploy/verify starts without API/manual intervention | partial — MyPocket code corrected locally after `prod-1.3.3`; next tag is live acceptance |
| MIG-07 | Enforce declared, optional migration behavior | Code-only manifest skips backup/migrate; explicit migration path remains protected/manual | partial — MyPocket `1.3.3` verified code-only |
| ID-07 | Remove routine admin/root GitLab usage | Runner, project variables, tag protection and pushes all operate as `dungxbuif` | partial |
| SEC-07 | Audit keys and retire duplicated local variables | Inventory + owner/consumer map, SecretRef migration, rotations, replacement probes, then local cleanup | open |

## P0 Urgent / security

| ID | Item | Acceptance gate | Plan | Status |
|---|---|---|---|---|
| S0 | MikroTik DHCP may still advertise DNS `10.10.0.2` (Orange Pi, now down) | Verify live DHCP DNS; if still `10.10.0.2`, change to `10.10.0.5` with approval and confirm LAN split-DNS. | P0 | open (verify urgently) |
| S1 | Rotate credentials previously exposed in the public GitHub repo history | Public reachable refs audited clean on 2026-10-21; issuer-side rotation of anything previously exposed is still required. | P0 | partial |
| S3 | Rotate the GitLab PAT exposed in a shell error during the 2026-10-31 mirror preflight | Revoke/rotate the PAT, update the mode-`0600` local secret file, verify one authenticated API call. Value is never recorded. | P0 | open |
| S2 | VPS HostSNI edit outage root cause | Guarded edit path exists; live dry-run/smoke still needs an approved hash and operator access. Superseded long-term by catalog-rendered HostSNI. | P3 | partial |
| S4 | VPS hardening | UFW is inactive and no gateway container has a Docker healthcheck (see [VPS gateway audit](./deployments/vps-gateway-audit-2026-10-31.md)); enable firewall with the approved port list and add healthchecks; run authenticated NetBird/RustDesk session tests. | P3 | open |
| R8 | SSH/API key migration | Inventory consumers, move keys to the password-manager boundary, rotate/revoke one at a time, verify each consumer; one `automation` identity across hosts. | P0 | open |
| R13 | Rotate Homelab Mezon notifications into a Swarm secret | Webhook is in 1Password as `Homelab Secret/Mezon - Homelab channel webhook`; live `db-management_mezon_webhook` does not match. Replace via release path, verify sanitized delivery, remove old secret. | P0 | open |

## Backup and DR

The live audit found **no backup timers** on VM100, Pi5 or VM110. The
`databases` class gate passed on 2026-10-31
([backup repair](./deployments/backup-repair-2026-10-31.md)) and Databasus
verifies the six approved service DBs, but recurring schedules for the other
classes are unconfirmed.

| ID | Item | Acceptance gate | Plan | Status |
|---|---|---|---|---|
| B0 | Confirm where GitLab, RustFS, Redis and host-config backups are scheduled | If none, temporarily re-enable the previous runner until P6 assigns one owner per class. | P0 | open |
| B2 | Host config backup schedule | Re-enable/replace the configs class and observe a recurring scheduled run. | P6 | open (scheduler inactive) |
| B3 | VM100 vzdump | Add a separate failure-domain target (PBS/NAS/vzdump to off-host) before the first image backup. | P6 | open (target decision) |
| B4 | Dead-man's switch and alerts | Observe a live scheduled health run with external heartbeat. | P6 | open (scheduler inactive) |
| B5 | Health check false negatives | Capture a fresh lock-free scheduled health run. | P6 | open (scheduler inactive) |
| B8 | Monthly automated restore test | One scheduled restore marker/notification, run as a GitLab CI job on the protected VM100 runner (`homelab-vm100-deploy`). | P6 | open (scheduler inactive) |
| B9 | Make Pi5 passive for backups | RustFS/PostgreSQL native pull done; CouchDB native pull and moving the scheduled `databases` class off Pi5 remain. | P6 | partial |
| B12 | Restore GitLab backup schedule after the 2026-10-28 local purge | Fresh off-host GitLab backup, remote snapshot + restore marker, retention set. | P6 | open |
| R4 | Databasus coverage | Re-authorize Drive, then fresh-backup and isolated-restore every in-scope job; classify/enroll `relayhub_v1_staging_20261030`. | P6 | blocked (Drive OAuth 401; admin credential stale) |
| L5 | VM110 `db-ops` as backup/DB-ops worker | Currently runs only db-management Swarm tasks; migrate backup classes one at a time; rebuild-from-zero drill. | P6 | open |

## Platform and runtime

| ID  | Item                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Acceptance gate                                                                                                                                                                                                                                                                                                  | Plan | Status                                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | -------------------------------------------- |
| P1  | Swarm cleanup                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Remove down node `orangepizero3`; remove `0/0` services `edge_traefik`, `edge_rathole`, `edge_adguardhome`, `relayhub` (bootstrap legacy), `mypocket-web` after owner confirmation.                                                                                                                              | P2   | open                                         |
| P2  | Docker engine drift                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Pi5 28.4.0, VM100 29.8.2, VM110 29.1.3; pin one version and upgrade node by node.                                                                                                                                                                                                                                | P2   | open                                         |
| P3  | Pi5 edge as code                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Standalone `edge-traefik-pi5`, `edge-rathole-pi5` (`rathole:local`), `edge-adguardhome-pi5` (`latest`) into a managed compose with digests.                                                                                                                                                                      | P3   | open                                         |
| P5  | Retire legacy RelayHub Go                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | VM100 compose `prod` (relayhub-api/worker/nats/redis) is rollback-only; retire after owner confirms.                                                                                                                                                                                                             | P5   | decision                                     |
| RD1 | **RustDesk Mac connectivity root cause (2026-11-01).** The lab Mac is `10.10.0.10` (not the stale documented `10.10.0.6`): it is online, SSH reachable, and `/Applications/RustDesk.app` version `1.4.6` has a running UI process. However, both `/Library/LaunchDaemons/com.carriez.RustDesk_service.plist` and `/Library/LaunchAgents/com.carriez.RustDesk_server.plist` are missing; `launchctl` cannot find either job; the RustDesk log records `server plist uninstalled: true` and later `skipped config sync`. Separately, the Mac resolves `rustdesk.dungxbuif.com` to Pi5 `10.10.0.5`, where TCP `21115` is refused. The real RustDesk VPS `103.82.21.202` has `hbbs`/`hbbr` running and the Mac can reach TCP `21115` and `21117` there. Therefore this is not a locked Mac or a dead RustDesk VPS: the client service is uninstalled and LAN split-DNS points at the wrong host. No service or DNS change has been applied yet. | Install/start the RustDesk macOS service; verify Screen Recording and Accessibility permissions; make LAN DNS resolve the RustDesk hostname to the VPS (or deliberately forward the RustDesk ports); then verify the Mac registers and a real authenticated session completes through both LAN and public paths. | P1   | **open — root cause confirmed; fix pending** |
| R5  | Clean VM100 state                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Inventory volumes/runtime/rollback artifacts; move state to the approved host; remove only verified orphans. Disk 66% used.                                                                                                                                                                                      | P5   | open                                         |
| R1  | Audit and normalize Pi5 databases                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Owner, host, backup class, retention for each PostgreSQL/CouchDB/Redis/RustFS store.                                                                                                                                                                                                                             | P5   | open                                         |
| R2  | Move stray databases to Pi5                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | One engine at a time with restore checks before cleanup (legacy RelayHub PostgreSQL already retired).                                                                                                                                                                                                            | P5   | partial                                      |
| R10 | GitLab/RustFS write-path review                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Measure growth/write frequency, classify durable data, decide DB suitability without weakening restore.                                                                                                                                                                                                          | P5   | open                                         |
| R11 | Review every sync mechanism                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Map LiveSync, CouchLoom changes feed, backups, replication; verify source of truth, delete propagation, auth, rollback.                                                                                                                                                                                          | P5   | open                                         |
| C1  | Pi5 Cloudflared tunnel                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Native systemd unit flaps with `Unauthorized: Tunnel not found`; repair token/tunnel or retire.                                                                                                                                                                                                                  | P3   | blocked (deferred by operator)               |

## Image updates

Rule: capture current digest, back up, deploy one service at a time, run
canaries, keep a bounded rollback. Ledger:
[version-upgrade-2026-10-31](./deployments/version-upgrade-2026-10-31.md).

| ID | Service | Remaining gate | Status |
|---|---|---|---|
| U0 | GitLab CE `18.11.11` | Staged path `18.11.14` → `19.2.10` → `19.5.3` after a manageable native backup (B12). | open |
| U1 | n8n + runners `2.46.3` | Authenticated Code-node execution and gold-price/Mezon canary receipts. | partial |
| U5 | Databasus `v3.64.0` | Verify all jobs, latest-success markers, Drive target and failure notifier (see R4); current audit found Drive HTTP 401. | blocked |
| U8 | Family Tree `oven/bun:1-slim` | Pin tag/digest and pass app tests before rollout. | blocked |
| U9 | RelayHub Redis `7.4` | Queue/reconnect and latency receipts. | partial |
| U10 | Backup relay Nginx (3) | Reconcile Diun state with registry; no proven candidate. | blocked |
| U11 | Diun | Fix 15–16 registry failures per scan before trusting its signals. | blocked |
| U12 | Private/local app images | Repair registry visibility; current-vs-candidate digest inventory; drift-free digests (P5 exit). | blocked |

## Automation and documentation

| ID | Item | Acceptance gate | Plan | Status |
|---|---|---|---|---|
| A8 | GitLab CI deploy job with manual approval (Homepage) | Protected variables/environment plus one positive and one no-op live acceptance. | P1 | partial — local gate passed and digest→`homelab-ops`→VM100 runner flow is implemented; live tagged acceptance and rollback evidence remain |
| A1 | AI model rollout | Runtime and synthetic gates pass; owner business UAT remains. | — | partial |
| R6 | Homelab documentation organization | Small set of current, self-contained docs; history in git. | — | partial |
| R9 | Keep source code out of the vault | Automated guard for source/build output (LiveSync `docs/**` only). | P1 | partial |

## Standing decisions (not work items)

- Single encrypted Google Drive remote copy; no second off-site target (B7).
- Pi5 stays the DB/data host; VM100 is production compute (L1). No PITR /
  pgBackRest (L2).
- `homelab` CouchDB stays private/admin-only; no public `sync-db` route (E1).

## Control, standards and docs (added 2026-10-31)

| ID | Item | Acceptance gate | Plan | Status |
|---|---|---|---|---|
| C1 | Adopt hand-made services: 15 Swarm services without a stack, 7 VM100 compose projects | Every running service has a file in `homelab-ops/stacks/`; nightly drift report clean | P0.5 | open |
| C2 | Push local-only images (macocr-proxy, mezonhook, openclaw, k8s-syntax, relayhub-v1, relayhub-admin, couchloom, whiteboard-*, rathole) to GitLab Registry | Services pinned by registry digest | P0.5 | open |
| C3 | Promote GitLab Registry from trial per the [registry decision](./standards/registry.md): storage → RustFS bucket `gitlab-registry` (14 GiB today), metadata DB, GC, cleanup policy; move MyPocket off the Pi5 registry | All digests pull from RustFS-backed registry; bucket backed up + restore test | P4 / P4b | open |
| C4 | Read-only inventory of all databases, users and buckets; adopt with `adopt: true` | Plan shows 0 changes per app ([process](./standards/database-provisioning.md)) | P0.5 / P5 | open |
| C5 | Replace the `db-provision` playbook and the provisioner with `db_provision` | First new DB created by the CI job, with backup and secret | P1 | open |
| D1 | Repo-side docs per the [project doc standard](./standards/project-documentation.md): fix READMEs that describe other projects (MyPocket, devtool, pocketnode), add `docs/configuration.md` + CHANGELOG to deployed projects, remove lab internals from mac-ocr/mezonhook/k8s-syntax deploy docs | G7 pass for every deployed project | P4 / P5 | open |
| D2 | Whiteboard: reconcile uncommitted changes in `/opt/apps/whiteboard` on VM100 with the `devtool` checkout | Deploy dir clean, deployed revision recorded | P5 | open |
| D3 | k8s-syntax is class `lab` but publicly routed | Route made LAN-only or class changed with gates | P5 | open |
| D4 | Third-party docs: move `n8n-nodes-mezon` into Git; decide BDS leftovers (`bds-app_bds_network`, `bds_prod`) | Repo exists / leftovers retired | P5 | open |
| A1 | Build the automation glue: `hl new`, doc-bot, gate-bot, nightly/weekly reports, issue automation ([flows](./standards/automation-flows.md)) | Homepage completes flows A1–A10 with approvals only | P4b | open |
| A2 | Maintenance flows: unattended security patches, monthly rolling reboot, pinned Docker engine, weekly cleanup | Nightly check `changed=0`; reboot run receipt | P2 | open |
| C6 | One registry for the whole lab: GitLab protection plan G1–G6 (verified backup → VM 120 → registry on RustFS → move all images incl. third-party → delete `registry.dungxbuif.com`) | [GitLab protection plan](./superpowers/plans/2026-10-31-gitlab-protection-and-registry-consolidation.md) exit for G6 | P0.5–P4 | open |
| R0 | Measure the Proxmox host (RAM, CPU, thin pool) to pick the [sizing](./superpowers/plans/2026-10-31-compute-layout-and-sizing.md) row | Sizing row chosen; needs Proxmox read-only access | P0 | blocked (access) |
| R1 | Reclaim unused Docker images: VM100 10.7 GiB, Pi5 49 GiB (images + build cache); `fstrim` VM100 | Space reclaimed, no service touched | P0 | open |
| R2 | Create VM120 gitlab (6 vCPU / 12 GiB / 100 GiB), move GitLab, then VM100 16→12 GiB and VM110 8→12 GiB + scratch disk | Steps R3–R8 of the compute plan | P2 | open |
| R3 | Three Swarm managers (Pi5, VM100, VM110) | `docker node ls` shows 3 reachable managers | P2 | open |
| GP | **GitLab production task**: VMs under OpenTofu, safe migration to VM120, native scheduled backups to Drive that verify themselves and leave no junk ([task](./superpowers/plans/2026-10-31-gitlab-production-task.md)) | T0–T12 done, definition of done met | P0–P2 | open: T4 done (first verified set on Drive, timer still disabled); T3 done; T5 restore drill, timer enable and registry class pending; T0/T1/T6+ blocked on Proxmox access |
| GP17 | **Owner decision (2026-10-31): GitLab production must run on the dedicated new VM.** Migrate all GitLab-owned state from the old host, including the GitLab database/globals, repositories, uploads, artifacts, LFS/packages, registry, Redis state where required, secrets/config, runners and tunnel/runtime configuration. Treat GitLab as the primary production control plane; no old-host cleanup until the new VM has passed the cutover and soak gates. | New VM is the sole serving instance; project/repository/user/namespace counts and sample SHAs match; login, HTTPS/SSH clone+push, CI runner, registry push+pull, `gitlab:check` and `gitlab:doctor:secrets` pass; rollback window and old data retention are recorded | P0–P2 | **decision confirmed; execution pending** |
| GP18 | **Failure-safe GitLab backup ownership and scripts.** Maintain the backup runner and runbook as managed code: preflight/lock, unique run directory, native GitLab archive plus DB globals/config/secrets and separate registry class, age encryption, upload to a temporary Drive object, checksum/download verification, promote only after verification, and alert on every failure. Failed runs may clean only their own staging; never delete a prior verified set or production data. | Fault-injection tests cover every step and interruption; failed runs leave no orphan `.partial`/staging residue; retention acts only on verified `COMPLETE` sets; Mezon alert fires; at least two isolated restore drills and a scheduled freshness check pass | P0 | **open — production safety critical** |
| GP19 | **Temporary operating mode while the GitLab production goal is paused (2026-10-31).** Keep the VM120 native backup path and verified Drive sets intact; do not deploy the registry Restic job, copy the Restic password to VM120, delete VM100 state, or change the Drive namespace. Resume from the registry credential enrollment and second-host freshness checks. | Latest native set remains readable with `COMPLETE`; no failed-run residue; VM100 rollback data and prior verified sets remain untouched; resume checklist is recorded | P0 | **paused by owner** |
| GP1 | Enable `homelab-gitlab-backup.timer` on VM100 (daily 02:00) after the owner agrees | `systemctl is-enabled` = enabled and the next night's set appears and verifies | P0 | decision |
| GP2 | T5: restore the Drive set into an isolated GitLab and run the checklist | Drill passes; RTO and RPO recorded | P0 | **done 2026-10-31**: set `20261031T133629Z` (new host, new key) restored into an isolated instance on VM100, counts 39/3/0 equal production, doctor 0 failures, sign-in 200, instance removed (`gitlab-restore-rehearsal.py`). RTO measured about 20 min for restore plus 6 min to bring up the empty instance; login, pipeline and registry pull of the restored copy were not part of it |
| GP3 | Run the freshness check on a second host (needs the Drive config on VM110) | Alert fires when the newest set is older than 26 h | P0 | open |
| GP4 | Back up the GitLab registry directory (restic, weekly), separate from the native set | A registry restore is tested | P0 | **open — paused; VM120 has the 14 GiB registry but no `restic-password` runtime file yet** |
| S5 | Confirm `restic-password` and `rclone.conf` from VM100 exist in `Homelab-Recovery`; add a second offline `age` recipient; rename and tag older 1Password items | [Secrets standard](./standards/secrets-1password.md) section 8 closed | P0 | **partial — source files exist on VM100; Recovery vault item is missing; item creation was not completed after the 1Password authorization prompt was dismissed** |
| VB1 | **VM100 has no scheduled backup.** All 9 legacy `homelab-backup-*` timers are disabled; the last successful runs were 2026-10-21 and 2026-10-22. VM100 holds its own state that is not on Pi5: `/opt/apps/{n8n 571M, openclaw 841M, family-tree 804M, macocr-proxy 721M, couchloom 382M, netbird 33M, whiteboard 55M}` and volumes (`netbird_netbird_data` 59M, `couchloom_pgvector_data` 108M, one unnamed 585M). First inventory what each holds (n8n encryption key, NetBird server data and OpenClaw state are the likely critical ones; contents unverified), then add an encrypted app-state class using the same age + Drive tooling | Inventory recorded in each project doc; nightly class verified; restore of one app tested | P0 | parked: outside the GitLab task |
| VB2 | `/opt/apps/homelab-backup` is 3.8 GB of legacy runner output (rollback and release directories, old restore drills) | Review the list, delete what is obsolete with approval, keep what the disabled timers still need | P0 | parked: outside the GitLab task |
| GP5 | Free RAM and thin-pool space before VM120: `docker image prune` of unused images and `fstrim` on VM100; review `/home/homelab-ci/.local` (4.9 GiB) and the VM110 `db-management-backups` volume (18.2 GB); resize VM110 8 → 4 GiB | VM120 can start with 8 GiB; thin pool above 100 GiB free ([compute plan](./superpowers/plans/2026-10-31-compute-layout-and-sizing.md)) | P0 | open (needs approval per action) |
| GP6 | Align the VM100 tofu module so its import plan is zero-diff (cloud-init keys). VM110 is done and imported | `tofu plan` shows 0 changes for VM100 | P1 | partial |
| GP7 | LAN clients got 502 for `gitlab.dungxbuif.com` (Pi5 route pointed at the old Swarm service) | `curl` from the LAN and from outside both return 200 from VM120 | P0 | **done 2026-10-31 19:46**: GitLab runs on VM120 as Swarm service `gitlab_gitlab` (stack `automation/stacks/gitlab/stack.yml`, script `gitlab-swarm-adopt.py`); LAN via Pi5 = 200, public via VPS = 200 |
| GP8 | Verify migrated GitLab operator paths against old data. | SSH clone/push; CI checkout/build; registry image push/pull; authenticated web access and sign-in. Evidence: [production verification](./deployments/gitlab-production-verification-2026-11-01.md). | P0 | partial — old-data SSH push/pull passed; runner job 2052 passed; registry build/push/pull/marker/tag-cleanup job 2055 passed; authenticated Chrome project/job navigation passed. Fresh password/2FA sign-in was not independently tested. |
| GP9 | Four older Drive sets (`20261031T062156Z`, `T091156Z`, `T092228Z`, `T105352Z`) are encrypted to the age key that was exposed in a session transcript and rotated on 2026-10-31 | They age out through retention, or are re-encrypted to the new key and the old copies removed with the owner's approval | P1 | open (decision) |
| GP10 | Delete the frozen old GitLab on VM100 (data under `/opt/apps/gitlab`, the stopped Swarm service spec is saved in `/opt/apps/gitlab/old-swarm-service.json` on VM120). Its registry data is already deleted by the owner's order | After a soak period and with the owner's approval; never start it while VM120 serves | P1 | open (after soak) |
| GP11 | Shrink VM100 16 to 10 GiB RAM after the soak and grow VM120 8 to 12 GiB (tofu, `check-tofu-plan-policy.py` guard) | `tofu plan` shows only the memory change; both VMs healthy | P2 | open |
| GP12 | Repo cleanup after the Swarm move: the compose template `gitlab-compose.yml.j2` and `gitlab-host-deploy.yml` describe the old compose layout, `stacks/catalog.yml` still lists GitLab on VM100, and `routes` are unchanged on purpose. Align the catalog (target host `gitlab`, Swarm) and say in the playbook that compose is only the restore-target layout | Catalog and playbook match the running layout; route and stack tests pass | P2 | open |
| GP13 | **Owner rule (2026-10-31): every project pushes its images to the GitLab registry `registry-gitlab.dungxbuif.com`** (restored from the old data; not wiped). Audit every project pipeline and stack file for other registries and fix them | `grep` of all pipelines and `stacks/*` finds no other registry host; a pull of one image per project works | P1 | open |
| GP13b | Decide whether to run a separate registry later (`registry:3` or Zot) so GitLab outages do not block redeploys; the owner floated it on 2026-10-31 and then chose to keep the GitLab registry | Decision recorded in `docs/decisions.md`; if yes, a plan with stack, GC timer and restic backup (GP4) | P3 | open (decision) |
| GP14 | **Owner plan: set up a global secret for GitLab** (instance-level CI/CD variable or shared deploy token for the registry, so projects do not each hold their own). Per-job `CI_REGISTRY_*` and `CI_JOB_TOKEN` already work. Needs a short-lived admin token; the value lives only in `Homelab-Automation`, never in Git or docs | One instance-level variable exists, masked and protected; a pipeline of a second project uses it to push | P1 | open |
| GP16 | Verify GitLab through a browser (sign-in form, project list, pipeline page) once the Claude in Chrome extension is connected, because the CLI session had no browser tools; this closes the sign-in part of GP8 | Screens checked and recorded in the runbook | P1 | open (needs the extension) |
| GP15 | The `gitlab-backup-deploy.yml` freshness role on VM110 and the second-host check (GP3) were not redone after the Swarm move | `gitlab_backup_tools.py freshness` runs on VM110 and alerts on a stale set | P1 | open |
