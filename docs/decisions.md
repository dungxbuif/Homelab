---
type: Decision Record
title: Standing Decisions
description: Architectural decisions and constraints still in force for the homelab
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T16:00:00+07:00"
stale_after: 2027-01-31 00:00:00+07:00
tags:
- decisions
- architecture
---

# Standing Decisions

Standing architectural decisions and constraints carried forward from earlier
entries. Current architecture marker: **v3.4** — Pi5 Swarm manager and active
edge, VM100 production worker, VM110 db-ops worker, GitLab CI
control plane (Semaphore retired 2026-11-02). The Proxmox K8s cluster (v2) is retired.

- **Topology:** one Swarm cluster managed from Pi5 `rpivn`. VM100 and VM110
  join it as workers; do not create a separate Swarm. Swarm service specs can
  only be changed from the Pi5 manager. `orangepizero3` is down but still a
  member and must not be treated as the edge.
- **Public boundary:** the VPS is the public boundary only (Traefik HostSNI
  allow-list, Rathole server, NetBird relay). Public traffic reaches the lab
  over Rathole to the Pi5 edge (`edge-traefik-pi5`, `edge-rathole-pi5`). GitLab
  HTTP uses its own isolated Rathole tunnel with TLS terminated on the VPS.
- **Data exposure:** pgAdmin/CouchDB host access is LAN-only on Pi5;
  `sync-db` is the only public CouchDB name and is path-restricted to the
  vault database.
- **Provisioning (changing in plan P1; Semaphore part superseded 2026-11-02):** `homelab-provisioner` is
  the only Docker API holder, has no published port, and accepts only the
  Swarm token secret. Production deploys go through protected/manual jobs. Target: GitLab CI + `db_provision` replace the provisioner ([process](/docs/standards/database-provisioning.md)).
- **Network isolation:** BDS `cloudflared` stays only on `bds-tunnel-net` and
  must not join `homelab-net`. Datastore access uses Docker DNS names, not IP
  literals; GitLab reaches Redis via the `gitlab-net` overlay alias
  `redis-prod`.
- **Pi5 memory policy:** 4 GiB NVMe swap with swappiness 10; Redis 1 GiB
  logical memory with `noeviction` and AOF kept.
- **Secrets:** never in docs or commits. Runtime secrets live in ignored
  `local_vars.json`, service `.env` files on the host, or the password manager;
  webhook URLs (Mezon) are runtime secrets. Never embed a credential in a Git
  remote URL.
- **Backups:** every backup class must verify manifest, completion marker,
  checksums and remote snapshot before reporting; a backup counts only after a
  real restore check. Databasus is the database backup path with
  after-backup restore verification for approved service DBs.
- **Resource limits:** measured canaries are required before applying new
  Docker/Swarm CPU/memory caps; logging policy for Swarm services is audited
  from the manager.
- **Image updates:** Diun runs notify-only; upgrades follow the per-service
  ledger (backup, smoke test, rollback) in
  [version-upgrade-2026-10-31](/docs/deployments/version-upgrade-2026-10-31.md).
- **Source code:** project checkouts live under `/workspace/projects`, never
  in the vault; LiveSync covers `docs/**` only.
- **Forward plan:** the only roadmap is
  [Lab IaC and automation rebuild](./superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md)
  (proposed).

Older history (entries before 2026-10-31) is available in git history of this
file.

## Decided 2026-10-31 (owner delegated the choices)

These decisions define the **target state** in the [IaC plan](/docs/superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md). Where they conflict with the "in force" bullets above, the bullets above describe today's runtime until the matching phase lands.

- **Compute layout:** VM100 runs prod apps only. VM120 (new) runs GitLab with runners `build` and `plan`. VM110 runs backup, DB operations and restore drills. Pi5 runs data, edge and the `deploy` runner. There are 3 Swarm managers: Pi5, VM100 and VM110. Sizing is in the [compute plan](/docs/superpowers/plans/2026-10-31-compute-layout-and-sizing.md).
- **GitLab exception:** GitLab moves to bundled PostgreSQL and Redis on VM120. This is the one deliberate exception to "Pi5 holds the data". Its backups still leave the host.
- **One registry:** GitLab Container Registry, with storage on the GitLab VM disk (RustFS only as a fallback if Proxmox storage is short). Third-party images are copied into it. `registry.dungxbuif.com` is deleted ([decision](/docs/standards/registry.md)).
- **Control plane:** GitLab CI only. Semaphore and the provisioner are retired in P1. *(Semaphore part superseded by the 2026-11-02 entry below: Semaphore is already retired.)* `hl` is written in Python.
- **Secrets:** 1Password is the single source, with two service accounts (plan, apply). Recovery-only secrets (backup encryption keys) live in the human-only vault `Homelab-Recovery`, never readable by CI ([standard](/docs/standards/secrets-1password.md)).
- **Backup owners:** PostgreSQL → Databasus. CouchDB → db-management. GitLab, RustFS, Redis, configs and tofu state → role `backup`. VM images of VM120 and VM110 → `vzdump` to Drive until a NAS exists. **Correction 2026-10-31:** an earlier note said VM100 needs no backup because its data is on Pi5. That was wrong: VM100 holds about 4 GB of its own application state (see BACKLOG VB1) that no backup covers, so VM100 gets an app-state backup class.
- **Delivery policy:** staging only for `internal`/`public` apps that have a database. Prod deploys are manual for the first 3 months. A pipeline is green only after smoke tests and a 10-minute bake ([reliability](/docs/standards/reliability.md)).
- **Domains:** `app.yml` is the single source. Generated Pi5 routes and the VPS HostSNI list are published with automatic rollback ([domain routing](/docs/standards/domain-routing.md)).
- **Retire:** RelayHub Go legacy, `bds_prod`, Semaphore *(done 2026-11-02, superseded by the entry below)*, the provisioner, `homelab-legacy` (archived to Drive first). KubeKosh stays LAN-only.
- **Out of scope for IaC:** the Mac (runbook only).
- **Scripts first in `homelab-ops` (rule, 2026-10-31):** a script is created, reviewed and committed in `homelab-ops` before it runs on a server; no ad-hoc scripts on servers or in scratch directories. Earlier today a few operator helpers (tofu runner, Proxmox audit, restore staging) were used from a scratch directory; they were moved into the repository (`automation/tools/`, `gitlab-restore.py`) the same day.

## Decided 2026-11-02

- **Semaphore retired:** not used by the owner; all Semaphore code, CI jobs, playbooks, policies and docs removed from homelab-ops and this vault; GitLab CI on the protected VM100 runner is the only apply path. The live `semaphore_semaphore` and `semaphore-executor_runner` Swarm services on VM100 and the `semaphore.dungxbuif.com` Pi5 route are still running and must be decommissioned through an IaC change (open item). This supersedes the Semaphore parts of the 2026-10-31 "Control plane", "Retire" and "Provisioning" entries above; those remain as history. Semaphore credentials were moved to `credentials/deprecated/` (not deleted) until the live services are gone.
  - **Apply receipt 2026-11-02 (live decommission, IaC):** VM100 stacks `semaphore` and `semaphore-executor` and the three `semaphore_*` Swarm secrets removed earlier the same day; `homelab-control-net` kept for the provisioner. Pi5 route `semaphore` (router + service) removed with `automation/ansible/playbooks/routes-remove-lan.yml` (homelab-ops commit 39617e6, `route_ids: [semaphore]`, `expected_sha256` ac21d103…906a matched the reviewed copy): inode 2475801 preserved, backup at `/home/dungxbuif/edge/traefik/dynamic.yml.bak-routes-remove-20261102T165004Z` on Pi5; probes `https://semaphore.dungxbuif.com/` → 404 and `https://k8s-syntax.dungxbuif.com/readyz` → 200 via `--resolve …:443:10.10.0.5`. Pi5 data moved (not deleted) from `/ssd-data/infra/semaphore` to `/ssd-data/infra/semaphore.retired-20261102` with `path-retire.yml`; Postgres untouched. SSH keys revoked with `ssh-keys-revoke.yml` (`authorized_key state=absent`): `semaphore-backup-health` from `homelab-audit@vm100`, `semaphore-host-audit` from `homelab-observer@vm100`, `semaphore-pi-backup-release` from `dungxbuif@pi5` (it was an unrestricted key); `semaphore-homepage-release` in `homelab-homepage-release@pi5` and `semaphore-host-audit` in `homelab-observer@pi5` are root-owned files and need the Pi5 sudo password, run started but not confirmed at receipt time. GitLab registry images `homelab-automation/semaphore-runner` NOT deleted: `credentials/gitlab-automation-registry.json` is a deploy token with `read_registry` only (API returns 401), so deletion needs an `api`-scoped token; open item. Catalog in homelab-ops already lacks the route (835d7f1).
