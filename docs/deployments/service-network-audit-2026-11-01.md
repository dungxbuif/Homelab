# Service and network audit — 2026-11-01

Read-only observation around 01:00–01:07 Asia/Ho_Chi_Minh. No service was
restarted, installed, deleted or reconfigured. Container state was read over
SSH on Pi5, VM100, VM110 and VPS; VM120 was checked through Swarm and HTTP.
VM100 containers/replicas were sampled twice with consistent active tasks.
This is point-in-time readiness, not proof of long-term stability or of every
application workflow. Historical exited Swarm tasks are not counted as current
failures when their replacements are running.

## Topology observed and limits

| Node | Address | Observed role |
|---|---|---|
| Pi5 / rpivn | 10.10.0.5 | Ready, Swarm leader; edge, data, management |
| VM100 / vm100-prod | 10.10.0.31 | Ready, reachable Swarm manager; apps and rootless CI runner |
| VM110 / db-ops | 10.10.0.32 | Ready, Swarm worker; database operations |
| VM120 / gitlab | 10.10.0.33 (inventory) | Ready, Swarm worker; GitLab task running approximately five hours |
| Orange Pi | 10.10.0.2 (inventory) | Swarm node Down |
| VPS | 103.82.21.202 | SSH accessible; ingress/tunnels/remote-access containers running |

Two managers are present, not three. Proxmox, MikroTik and Mac were not
independently audited in this pass. Direct VM120 SSH was refused because its
host key differs from known_hosts; verification was not bypassed.

LAN HTTP probes resolved to Pi5 `10.10.0.5`. Separate public-path probes used
TLS-verified curl with the same hostnames forced to VPS `103.82.21.202`.
This tests VPS ingress from the LAN; it is not an off-LAN NetBird/RustDesk test.
The general documented path is VPS → Rathole → Pi5 → app; GitLab has dedicated
HTTPS/SSH/registry tunnels to VM120. Portainer agent reports 4/4 nodes.

Observed overlays include `homelab-net`, `edge-http-net`, `data-net`,
`db-management-edge-net`, `db-management-net`, `gitlab-net`, `gitlab_internal`,
`homelab-control-net`, `family-data-net`, `knowledge-hub-net`,
`macocr-redis-net`, `mypocket-net`, `mypocket-redis-net`, `netbird-net`,
`pg-net`, `s3-net`, `portainer_agent_network`, `relayhub-v1_relayhub-v1`,
and Swarm `ingress`. Existence does not prove isolation; membership/firewall
validation is NET-01 in the backlog.

## Applications and management services

Healthy means Docker reported healthy. HTTP 200 means the specific path
responded; it does not prove authenticated business operations.

| Service | Host | Evidence |
|---|---|---|
| Homepage | VM100 | Healthy; root HTTP 200 on LAN and VPS |
| MyPocket API | VM100 | Healthy; `/api/v1/health` 200 on LAN and VPS |
| MyPocket worker | VM100 | Running, Swarm 1/1; job execution not tested |
| Mac OCR proxy | VM100 | Healthy; `/health` 200 on LAN and VPS; native Mac worker not tested |
| n8n | VM100 | Healthy; `/healthz` 200 on LAN and VPS |
| n8n runners | VM100 | Running 1/1; workflow execution not tested |
| Family Tree | VM100 | Healthy; root 200 on LAN and VPS |
| OpenClaw | VM100 | Healthy; root 200 on LAN and VPS |
| Whiteboard frontend/backend/MCP/collab/feature-worker | VM100 | All five containers healthy; frontend root 200 on LAN and VPS |
| Mezonhook | VM100 | Healthy; root 200 on LAN; notification delivery not tested |
| K8s Syntax | VM100 | Healthy; root 200 on LAN |
| KubeKosh | VM100 | Running; root 200 on LAN |
| Stirling PDF | VM100 | Healthy; root 200 on LAN; VPS TLS certificate validation failed |
| RelayHub v1 core/admin/NATS/Redis | VM100 | Core healthy, all four 1/1; domain root 200 on LAN/VPS, `/healthz` 200 on LAN; route-to-version mapping needs reconciliation |
| RelayHub legacy API/worker/NATS/Redis | VM100 | All four containers healthy; still running alongside v1 |
| RelayHub canary API/worker/NATS/Redis/PostgreSQL | VM100 | All five containers healthy; intended retention requires review |
| NetBird server/dashboard | VM100 | Both running 1/1; dashboard 200 on LAN; OIDC discovery 200 on LAN and VPS |
| GitLab | VM120 | Swarm 1/1; sign-in page 200 on LAN and VPS; `/-/health` returned 404 via LAN and is not a passing health probe |
| GitLab Runner | VM100 | `homelab-gitlab-runner` Up 6 hours in homelab-ci rootless Docker, socket `/run/user/1001/docker.sock`; no new job run in this audit |
| Semaphore UI | Pi5 | Running; root 200 on LAN |
| Semaphore executor | VM100 | Running 1/1; task execution not tested |
| homelab-provisioner | Pi5 | Running 1/1; provisioning not exercised |
| Portainer | Pi5 | Running 1/1; `/api/status` 200 on LAN |
| Portainer agents | Pi5/VM100/VM110/VM120 | Global service 4/4 |
| db-management API/web | VM110 | Both healthy and 1/1; domain root and `/health` return 404 on LAN |
| db-management worker | VM110 | Running 1/1; backup execution not tested |
| CloudBeaver | VM110 | Healthy 1/1; documented `/status` URL returns 404 on LAN |
| Databasus | VM110 | Healthy 1/1; domain root returns 404 on LAN; backup/Drive auth not tested |

## Data, networking and supporting containers

| Host | Running components | Evidence boundary |
|---|---|---|
| Pi5 | PostgreSQL, PgBouncer, Redis-prod, CouchDB, RustFS | PostgreSQL healthy and pg_isready accepting connections. Redis responds NOAUTH; CouchDB/sync-db return 401. RustFS domains cdn/storage return 403; authenticated use untested. |
| Pi5 | Docker Registry (`registry:2`) | `/v2/` returns 401 on LAN; no authenticated image round-trip in this audit |
| VM120 | GitLab Registry | `/v2/` returns 401 on LAN and VPS; earlier round-trip evidence is separate |
| VM100 | CouchLoom PostgreSQL and Ollama | Both healthy; CouchLoom app itself is stopped |
| Pi5 | Traefik, Rathole, AdGuard Home | Running; listed HTTP paths tested, DNS server functionality not independently queried |
| Pi5 | cAdvisor, blackbox-exporter, snmp-exporter, postgres-exporter | cAdvisor healthy; others running. VictoriaMetrics is stopped, so full monitoring is not healthy. |
| VM100 | Diun | Healthy; upstream registry checks not retested |
| VM100 | CouchDB and CouchLoom PostgreSQL backup relays | Two running; general PostgreSQL backup relay stopped; no backup freshness conclusion |
| VM100 | couchloom-network anchor, pg-net anchor | Running 1/1; supporting network containers, not application endpoints |
| VM120 | GitLab HTTPS/SSH/registry tunnel clients | Each current service 1/1; older tunnel service declarations are 0/0 |
| VPS | gateway-traefik, main Rathole, GitLab HTTPS/SSH/registry Rathole servers | All five containers running; selected VPS HTTP paths verified |
| VPS | RustDesk hbbs/hbbr, NetBird relay, Coturn | All four running; external interactive sessions and TURN allocation not tested |

## Problems and intentionally inactive declarations

- Pi5 `victoriametrics`: exited 255 approximately seven hours before the check.
- VM100 `couchloom`, `knowledge-hub-search-knowledge-hub-search-1`, and
  `homelab-backup-db-ops-postgres-relay`: exited 255 approximately six hours
  before the check. Desired lifecycle must be confirmed before recovery.
- `speed.dungxbuif.com` and `pgadmin.dungxbuif.com`: LAN 502; their upstream
  containers were absent from the inspected running inventory.
- db-management, CloudBeaver and Databasus documented LAN routes: 404 despite
  healthy containers. Stirling PDF public path: TLS validation failure.
- Pi5 failed systemd units: `logrotate.service` and
  `systemd-networkd-wait-online.service`. VM100 sudo reports local hostname
  resolution failure; runner was nevertheless inspected successfully.
- Swarm `mypocket-web`, old `relayhub`, old `edge_*` services, and three old
  GitLab tunnel declarations are 0/0. Current edge/tunnel replacements are
  running. Do not classify these intentionally scaled-down entries as 0/1
  outages or start them blindly.
- Every Swarm service with a nonzero desired count had matching replicas at
  both list observations. No current `unhealthy` Docker status was seen on
  the hosts directly inspected; many services have no healthcheck.

Follow-up: [HEALTH, NET and release-governance backlog](../next-backlog-platform-delivery-2026-11-01.md).
Internal documentation only; no public product behavior/configuration changed,
so no public documentation or product AI reference update is needed here.
