---
type: Service
title: NetBird
description: Self-hosted NetBird management server and dashboard (stack netbird) on VM100; relay/STUN on the VPS
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T15:00:00+07:00"
stale_after: "2027-01-29T15:00:00+07:00"
lifecycle: active
class: internal
owner: dungxbuif
deployed_revision: server 0.82.0 / dashboard v2.96.0
---

# NetBird

## Summary

Private mesh VPN for admin access to the lab (replaced Headscale, Tailscale
and WireGuard admin access). Third-party app; class `internal` (unverified
intake), status `active`.

## Source

| Field | Value |
|---|---|
| Upstream | https://github.com/netbirdio/netbird, https://github.com/netbirdio/dashboard |
| Pinned version | `ghcr.io/netbirdio/netbird-server:0.82.0@sha256:7b5b53b2…`; `netbirdio/dashboard:v2.96.0@sha256:340b13c0…` |
| Deploy source | Swarm stack `netbird` (stack label still says `:latest` → image was updated by hand after deploy); stack file location in `homelab-ops` (unverified) |

## Internal architecture

`netbird-server` (management + signal, embedded relay off) and the
`netbird-dashboard` UI on VM100. Relay and STUN run on the VPS as the
`netbird-relay` Compose project (TCP 443 via HostSNI, UDP 3478, and UDP 443
published directly for QUIC);
`netbird-relay.dungxbuif.com` resolves to the VPS from LAN DNS too.

For remote desktop, Linux should connect to the Mac peer directly at
`100.69.16.144:21118`. RouterOS forwards WAN UDP 51820 to the Mac's NetBird
listener at `10.10.0.10:51820`, allowing ICE to establish P2P even when the
remote Linux peer is behind a mobile hotspot. VM100 remains the routing peer
for the broader `10.10.0.0/24` LAN, but is not in the direct Mac data path.

## Runtime

| Field | Value |
|---|---|
| Host / placement | VM100 (`node.hostname == vm100-prod`) |
| Services | `netbird_netbird-server`, `netbird_netbird-dashboard` |
| Domain / exposure | `netbird.dungxbuif.com` (public, required for remote peers) |
| Networks | server: `netbird-net`, `edge-http-net`, `pg-net`; dashboard: `netbird-net`, `edge-http-net` |
| Limits | server 1 CPU / 1 GiB; dashboard 0.5 CPU / 512 MiB |
| Healthcheck | none on either service |
| Update | `failure_action: rollback` |

## Data

| Store | Name | Backup class | Last restore evidence | RPO / RTO |
|---|---|---|---|---|
| PostgreSQL (Pi5, `pgbouncer:6432`) | `netbird`, `netbird_activity`, `netbird_idp` | Databasus → Google Drive | automatic restore verification passed 2026-10-31 | not stated |
| Config | `/opt/apps/netbird/config.yaml` (bind) | none | none | not stated |
| Volume | `netbird_netbird_data` → `/var/lib/netbird` | none | none | not stated |

## Secrets

No Swarm secrets. Server secrets live in `config.yaml` on VM100; dashboard
gets `AUTH_CLIENT_SECRET` etc. as env vars. 1Password paths (unverified).

## Delivery

- Manual image updates from the Pi5 ([version-upgrade-2026-10-31](../deployments/version-upgrade-2026-10-31.md)).
- Rollback: `docker service rollback` on both services; config file and volume
  are not versioned.

## Operations

- Health: dashboard `https://netbird.dungxbuif.com/` loads and peers connect (no probe)
- Logs: `docker service logs netbird_netbird-server` (Pi5)
- Check the remote path at both ends with `netbird status --detail`. The Mac
  peer should say `Connection type: P2P`; `Relay server address` may still be
  populated as the available fallback and does not mean the active path is
  relayed.
- RustDesk direct-IP target: `100.69.16.144:21118`. Keep the ID-based session
  only as a fallback while validating a new direct session.
- Relay runtime is `/root/netbird-relay/docker-compose.yml` on the VPS. The
  pre-QUIC backup is
  `/root/netbird-relay/docker-compose.yml.bak-20261126-netbird-quic`.
- Relay rollback: restore that backup and recreate only `netbird-relay`.
- Router rollback: remove the NAT rule by its stable comment:
  `/ip firewall nat remove [find comment=netbird-mac-p2p-20261126]`.
- Known issue: if NetBird is down, remote admin access depends on LAN; keep a
  LAN path to the Pi5.
- Known issue: a mobile hotspot can dominate latency after P2P succeeds. On
  2026-11-26 the Linux-to-hotspot gateway hop averaged 14 ms and spiked to
  107 ms with no packet loss; the end-to-end P2P sample averaged 55 ms and
  spiked to 161 ms. This jitter is outside the VPS relay path.

## Gate status

| Gate | State | Evidence / exception (expiry) |
|---|---|---|
| G0 Intake | fail | no `app.yml` |
| G1 Build | partial | upstream images pinned by digest |
| G2 Security | not assessed | secrets in config file/env |
| G3 Runtime | fail | stack drifted from file; no healthchecks |
| G4 Data | partial | DBs restore-verified; config/volume not backed up |
| G5 Observability | not assessed | |
| G6 Release | not assessed | |
| G7 Docs | partial | this doc |
| G8 Operate | not assessed | |

## Recent changes

- 2026-11-26: published VPS relay UDP 443 for QUIC fallback, forwarded WAN
  UDP 51820 to the Mac, verified Linux-to-Mac `P2P` (`srflx/prflx`), and
  established RustDesk TCP directly to `100.69.16.144:21118`.
- 2026-10-31: server `0.82.0`, dashboard `v2.96.0` applied.
- 2026-10-31: three NetBird DBs enrolled in Databasus restore verification.
