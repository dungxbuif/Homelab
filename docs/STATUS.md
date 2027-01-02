---
type: Dashboard
title: Homelab Current Status
description: One-page current status and genuinely open gates
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T12:00:00+07:00"
stale_after: "2026-11-30T12:00:00+07:00"
---

# Homelab Current Status — 2026-10-31

> **2027-01-02 update:** This historical dashboard has stale host, app and
> backup rows. Use the [live checkpoint and operator handoff](deployments/2027-01-02-live-handoff.md)
> for the current rollout status, accepted evidence and next actions. Reconcile
> this dashboard only after the remaining live rollout gates pass.

Based on the 2026-10-31 read-only live audit (Pi5, VM100, VM110) and the
[VPS gateway audit](./deployments/vps-gateway-audit-2026-10-31.md). Proxmox
and MikroTik were not audited live. Full catalog: [STACK.md](./STACK.md).
Open work list: [BACKLOG.md](./BACKLOG.md).

## Summary

| Area | State |
|---|---|
| Public edge | Up. VPS Traefik -> Rathole -> Pi5 Traefik; homepage 200, GitLab 302, NetBird relay 404 (expected) |
| Swarm | Pi5 leader + VM100 + VM110; `orangepizero3` down but still a member; five 0/0 leftover services |
| Apps | All production Swarm services 1/1; RelayHub v1 (Rust) is the public writer, legacy Go Compose on VM100 is rollback only |
| Data | Pi5 hosts PostgreSQL 16.15, PgBouncer, CouchDB 3.5.3, RustFS 1.0.4, Redis 7.2 — all upgraded and restore-checked 2026-10-31 |
| Backups | PostgreSQL remains Databasus-owned; GitLab follows its VM120 owner [runbook](runbooks/gitlab-backup-restore.md). db-management RustFS schedule is 01:00 ICT: Drive backup completed 2026-11-01 23:32 ICT and full isolated data restore passed 2026-11-02 00:07 ICT; old VM100 backup units retired. CouchDB scheduling stays in the worker; Redis/config evidence remains separate. [Current RustFS evidence](deployments/rustfs-managed-backup-2026-11-01.md) |
| Monitoring | VictoriaMetrics + Alertmanager on Pi5; VM100 drift timer active |
| Capacity | Pi5 disk 42%, VM100 66%, VM110 65%, VPS 20% |
| Automation | GitLab CI on the protected VM100 runner (`homelab-vm100-deploy`) for reviewed host tasks; most stacks still deployed by hand (see plan) |

## Open gates

| ID | Gate | Done when |
|---|---|---|
| S0 | MikroTik DHCP may hand out DNS `10.10.0.2` (dead Orange Pi) — **verify urgently** | Live DHCP DNS confirmed `10.10.0.5` |
| S1/S3 | Rotate previously exposed GitHub credentials and the GitLab PAT exposed 2026-10-31 | Issuer-side revocation evidence |
| S4 | VPS: UFW inactive, no container healthchecks, no external NetBird/RustDesk session test | Firewall on with approved ports, probes, session smoke |
| B0 | RustFS nightly backup/real Drive restore accepted; GitLab uses its VM120 runbook. Remaining CouchDB/Redis/host-config recurring evidence stays under the respective owners. | Owner-specific scheduling and recovery evidence for remaining classes |
| B3 | No VM image backup (no separate failure-domain target) | Off-host target plus verified `vzdump` restore |
| U0 | GitLab 18.11.11 not upgraded; native backup too large to complete | Feasible GitLab backup/restore, then staged upgrade (needs PostgreSQL 17) |
| C1 | Pi5 cloudflared flaps: `Unauthorized: Tunnel not found` (deferred) | Token repaired or connector retired |
| P1/P5 | Swarm leftovers, down Orange Pi node, legacy RelayHub Go rollback | Owner-confirmed removal |

## Completed scoped update — 2026-11-02

R13 is closed: canonical homelab webhook enrolled through ops, mounted value
matched, backup success and both real verification events sent on the first
attempt. RustFS backup/restore is accepted and 23 old VM100 unit paths retired.
[Acceptance and exact evidence](deployments/rustfs-managed-backup-2026-11-01.md).
Other baseline rows above retain their October 31 audit context.

## Forward plan

[Lab-wide IaC automation rebuild](./superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md)
(status: proposed) is the only roadmap.

## Operator rules

1. Read this page, STACK.md and BACKLOG.md before changing infrastructure.
2. Code changes go to `/home/dungxbuif/workspace/projects/homelab-ops`; this
   vault records current state, evidence and rollback notes.
3. Stateful changes need a fresh backup, a restore check and a recorded
   rollback. Never delete or recreate data volumes as a first response.
4. No secret values in this vault — names and locations only.
