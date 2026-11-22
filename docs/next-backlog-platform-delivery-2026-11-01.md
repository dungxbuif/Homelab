# Next backlog — IaC, CI/CD, secrets, registry and self-host inventory

Date: 2026-11-01

This is the execution backlog for the next platform wave. It does not deploy,
restart, delete, or rotate anything by itself.

## Owner decisions and release governance — 2026-11-01

All items below are **open** unless explicitly marked otherwise. Owner policy
is agreed; recording it does not mean the pipeline checks or migrations exist.
These decisions take precedence over conflicting older proposals. Apply them
to owned apps and to the deployment repositories for third-party services.

### GOV — one standard and gradual adoption of IaC

| ID | Work | Breakdown and acceptance |
|---|---|---|
| GOV-01 | Replace competing old standards | Consolidate today's approved flow into one current standard. Remove superseded policy bodies; update inbound links or leave redirect-only pages. Keep dated runtime evidence separate from policy. No old tag, runner-placement or registry proposal may silently override the new standard. |
| GOV-02 | Homelab owns docs; projects own implementation | Homelab contains mandatory lab standards, topology, internal docs, runbooks and sanitized receipts. App source stays in its corresponding `workspace/projects/<repo>`; shared IaC, scripts and CI templates stay in `homelab-ops`. Add references in repository agent guidance and a compliance check. Inventory and migrate legacy vault code with history and dirty-work preservation; do not delete it blindly. |
| GOV-03 | Migrate the entire lab progressively to IaC | Cover VMs, OS baseline, Swarm/Compose, DNS, routes, firewall, NetBird, databases, secrets references, monitoring and backup schedules. Inventory → import/adopt → zero-diff plan → canary → verified apply → drift check. Each resource has one implementation owner and recovery path; platform limitations need an explicit tracked exception. Existing databases are adopted without recreation or implicit password rotation. |
| GOV-04 | Proposal A and common release tags | GitLab orchestrates CI/CD. Use `dev-1.4.0-alpha.635`, `staging-1.4.0-rc.635`, `prod-1.4.0`; versions are per app and tags immutable. Promote the same tested image digest; inject environment config at runtime or document a build-time configuration exception. Deploy by digest. Enroll DBs in Databasus with first backup and isolated restore evidence (explicit backup adapter for unsupported engines). Define group/project/environment variables and versioned Swarm secret references. Reconcile the single local registry host against existing owner decisions before migration; test pull and restore before retiring any registry. |

### FLOW — Git flow, release completion and worktrees

| ID | Work | Breakdown and acceptance |
|---|---|---|
| FLOW-01 | Declare the Git flow of every repo | Record working-branch pattern, integration branch if used, exact release branch (`main`, `master`, or `prod` according to existing setup), authoritative remote and required mirrors. Publish in repo contributor/agent guidance and Homelab project doc. Do not invent a mandatory `develop` branch or create three competing release branches. |
| FLOW-02 | Merge and push before release | Feature/fix branch → tests/review → merge into declared release branch → push/verify authoritative remote plus required mirrors → verify integrated revision pipeline → tag/promote/deploy. The source commit in the release receipt must match the integrated revision that was tested. If merge changes the source commit, build/test that revision before promotion. A failed mirror is recorded as incomplete, not silently ignored; no automatic force-push. |
| FLOW-03 | Complete both documentation surfaces | Before implementation record behavior/decision/verification plan. Before release update repo README/config/API/migration/release notes as applicable, with a human-friendly and AI-readable surface. Update Homelab runtime, topology/dependencies, image digest, secrets names only, backup/rollback and verification evidence. Record why a documentation class is unaffected. Deployment outcome is reconciled after smoke tests. |
| FLOW-04 | Remove temporary worktree after release | Enumerate worktrees; verify the work is merged (including reviewed squash/rebase equivalence), pushed and recoverable remotely; inspect tracked/untracked changes and other active users of the worktree. Preserve outstanding work, then use ordinary `git worktree remove`, never force removal as cleanup. Do not remove the primary checkout or a worktree used by another task. Record removed path or an explicit retention blocker. A failed release retains work needed for diagnosis. |
| FLOW-05 | Enforce release completion in CI/tooling | A release checklist/receipt contains MR, release branch, source SHA, GitLab pipeline, required remote verification, tag, image digest, docs changes, deploy health, rollback pointer and worktree cleanup status. CI checks what it can; workstation tooling verifies local cleanup. Pilot one app with positive and refusal cases (wrong branch, dirty worktree, missing docs), then enroll every app. No claim that a CI job can see arbitrary workstation worktrees. |

### NET — topology and execution boundary

| ID | Work | Breakdown and acceptance |
|---|---|---|
| NET-01 | Canonical topology and connectivity matrix | Document physical LAN `10.10.0.0/24`, router/DNS, Proxmox, Pi5, VM100/110/120, Mac and VPS; public VPS → Rathole → Pi5 → app path; separate GitLab tunnels; NetBird access; overlays, firewall/ports, trust boundaries and dependencies. Record observed and desired state separately, with evidence/date. Test LAN, VPS ingress, and a genuinely off-LAN client separately. |
| NET-02 | Reuse existing runner; separate build and deploy privileges | VM100 already runs `homelab-gitlab-runner` under `homelab-ci` rootless Docker (`/run/user/1001/docker.sock`), confirmed in this audit. Reuse/adopt it, do not install a duplicate. Build jobs must not inherit production Docker socket or deploy credentials. Use a separately scoped protected deployment executor and restricted SSH/Ansible access; placement follows capacity and privilege review. Ansible does not require an agent daemon per target. |
| NET-03 | Reconcile Swarm manager topology | Observed: Pi5 leader, VM100 reachable manager; VM110 and VM120 workers; Orange Pi down. A three-manager topology remains unfinished. Update misleading worker/manager docs and plan failure domains before changing roles. Verify node list and quorum behavior without disrupting production. |

### HEALTH — findings to investigate, not automatic restart orders

Evidence: [read-only service/network audit](./deployments/service-network-audit-2026-11-01.md).

| ID | Work | Acceptance |
|---|---|---|
| HEALTH-01 | VictoriaMetrics exited on Pi5 | Confirm desired state, inspect startup/storage failure, restore or explicitly retire; metrics ingest/query and monitoring freshness pass. Exporter containers alone do not satisfy monitoring health. |
| HEALTH-02 | CouchLoom and Knowledge Hub Search stopped on VM100 | Inspect exit/startup cause and desired lifecycle; recover with data intact or record intentional retirement; app readiness and functional read/search pass. |
| HEALTH-03 | VM110 apps healthy but LAN domains return 404 | Reconcile routes for db-management, CloudBeaver and Databasus; each intended URL resolves and reaches the correct service with expected access controls. Do not infer that healthy Databasus proves backups succeed. |
| HEALTH-04 | pgAdmin and Speedtest routes return 502 | Confirm intended lifecycle and missing upstreams; restore managed services or remove stale routes after dependency checks. |
| HEALTH-05 | Stirling PDF LAN works; VPS TLS fails | Inspect VPS HostSNI/certificate chain and route; HTTPS verification must pass without insecure flags on both paths. |
| HEALTH-06 | Host/access cleanup | Verify VM120's changed SSH host key using trusted console evidence before updating known_hosts; investigate Pi5 failed logrotate/wait-online units and VM100 hostname-resolution warning. Treat SSH access and GitLab web health as separate gates. |
| HEALTH-07 | Complete functional and recovery coverage | Check authenticated registry/DB/storage operations, MyPocket worker, NetBird/RustDesk external sessions, Mac OCR worker and native network services. Classify the stopped PostgreSQL backup relay; verify backup freshness and restore separately. Extend inventory to router/Proxmox/Mac/native units; this audit is not a whole-subnet certification. |

## Current evidence

- The workstation has 42 Git checkouts under
  `/Users/dungxbuif/workspace/projects`.
- 20 owned GitHub checkouts now have a local `gitlab` remote pointing to the
  corresponding `dungxbuif/<project>.git` over SSH. `origin` remains the
  existing GitHub remote. The GitLab heads were read successfully; GitHub
  authentication from this workstation still needs an appropriate key/token
  check and was not changed.
- Seven inferred GitLab paths returned no heads and need a naming/ownership
  decision: `GraphQL_Real-time-Digital-Auction-Hub`, `datcom-clone`, `devtool`,
  `donation`, `goclaw`, `my_family_tree`, `secondbrain_rag_server`.
- Four checkouts are local-only: `Flotsam`, `homelab-tunnel`, `learn`, and
  `n8n-nodes-mezon`.
- Pi5 currently runs a private `registry:2` container backed by
  `/ssd-data/infra/registry/data`; its domain answers `401 Unauthorized`, so
  the route is alive but catalog access requires authentication.
- Several running services still use the old Pi5 registry, unqualified local
  images, GHCR, Docker Hub, or vendor registries. The local registry migration
  is therefore a migration project, not a single container restart.
- Latest read-only checks cover Pi5, VM100, VM110 and VPS over SSH, with
  VM120 observed through the Swarm manager and GitLab/registry endpoints.
  Direct VM120 SSH is blocked by a changed host key. The detailed scope and
  observed failures are in the dated audit linked above; no runtime state changed.

## Backlog and acceptance gates

### MIRROR — project source and dual remotes

| ID | Work | Breakdown | Gate |
|---|---|---|---|
| MIRROR-01 | Finish remote mapping | Resolve the seven no-head paths; decide whether each is a GitLab project, renamed project, upstream-only checkout, or local-only repo. | Every checkout has an explicit ownership and remote decision. |
| MIRROR-02 | Reconcile dual remotes | For each of the 20 candidates, compare default heads, branch names, commit ancestry and tags before any push. | A report proves what is ahead/behind on GitHub vs GitLab. |
| MIRROR-03 | Protect dirty worktrees | `MyPocket`, `goclaw`, `my-cv`, `obsidian-livesync`, `selfhost`, and `urbanx-sample` need snapshots/patches before reconciliation. | No uncommitted work is lost; each dirty state has a recovery artifact. |
| MIRROR-04 | Standardize push policy | Define `origin` as GitHub and `gitlab` as GitLab; push a branch to both, never force-push default branches without approval. | A reusable check reports missing remotes and divergent default branches. |

### IAC — infrastructure and application declarations

| ID | Work | Breakdown | Gate |
|---|---|---|---|
| IAC-01 | Inventory model | Give every service an owner, repo, deploy class, host, networks, ports, volumes, image source, secrets, backup class and health probe. | Inventory has zero unnamed production services. |
| IAC-02 | Host/VM IaC | Reconcile OpenTofu imports for VM100/110/120 and the Swarm node topology; keep `prevent_destroy`, disk-shrink and restart policy guards. | `tofu plan` is zero-diff before changes and rejects unsafe plans. |
| IAC-03 | Swarm stack catalog | Move hand-managed Swarm services into `homelab-ops/stacks/` with pinned images, placement, resources, healthchecks and rollback. | Every intended service has one declarative source and drift report is clean. |
| IAC-04 | Compose/host workloads | Declare VM100 Compose projects (CouchLoom, RelayHub legacy/canary, Knowledge Hub Search, Whiteboard, KubeKosh and app state) without copying secrets into Git. | Rebuild-from-zero rehearsal brings up one selected app from the repo. |
| IAC-05 | Edge and VPS IaC | Declare Pi5 Traefik, Rathole, AdGuard, registry and VPS gateway/Rathole/RustDesk/NetBird/Coturn. | Route render, config validation and bounded smoke tests pass. |
| IAC-06 | Drift and change control | Nightly read-only drift report; production deploys only through reviewed MR/manual approval. | A deliberate drift is detected and a no-op reconciliation is proven. |

### CICD — full delivery pipeline

| ID | Work | Breakdown | Gate |
|---|---|---|---|
| CICD-01 | Shared pipeline template | Build a GitLab CI template for lint, unit/integration tests, secret scan, container build, SBOM/scan, registry push by digest and deploy receipt. | Template runs on a sample app without project-specific hacks. |
| CICD-02 | Repo/component enrollment | Enroll each deployed component with `app.yml`, `delivery_scope`, Dockerfile/build target, path rules, test command, deployment class and vault doc link. A mixed repo can enroll only its lab component. | Every deployed component has a green pipeline or a documented exception; external-client and source-only components are explicitly excluded from lab deploy jobs. |
| CICD-03 | Environment promotion | Separate dev/staging/prod variables and protected environments; require manual approval for production. | A no-op production deploy and one canary deploy both leave receipts. |
| CICD-04 | Rollback | Keep previous digest, config revision and migration guard; rollback is a pipeline action, not a hand command. | One throwaway service rolls forward and back successfully. |
| CICD-05 | Runner capacity | Verify runner tags, architecture (amd64/arm64), resource limits, cache and network access to the registry. | One real pipeline runs on the intended runner and uploads artifacts. |
| CICD-06 | Release evidence | Store commit, image digest, test result, deploy time, health result and rollback pointer in the GitLab job/artifact and project doc. | A deployed revision can be reconstructed from GitLab alone. |
| CICD-07 | Component path rules | Trigger lab build/deploy jobs only when a `lab-runtime` component or its runtime contract changes. Native/client-only paths do not deploy the lab proxy. | Mac OCR native-only change produces no proxy deployment; proxy change produces the expected pipeline. |
| CICD-08 | Mac OCR proxy pilot | Enroll `mac-ocr/proxy` as the first `lab-runtime` component. Keep `mac-ocr/native` as `external-client`; add proxy API/transport compatibility evidence without building the Mac app in GitLab. | Proxy image is promoted by digest, Swarm remains one replica, `/healthz` and `/readyz` plus API smoke pass, rollback is demonstrated, and native scope remains excluded. |

### SECRET — GitLab variables plus runtime secret injection

| ID | Work | Breakdown | Gate |
|---|---|---|---|
| SECRET-01 | Secret inventory | For every service, classify build-time, deploy-time, runtime, backup and operator secrets; record owner, scope and rotation. | No secret is only documented in a `.env`, shell history or server scratch file. |
| SECRET-02 | GitLab secret boundary | Put CI values in masked/protected project or group variables, with environment scope and expiration where supported. Never commit values or print them in jobs. | Redaction test proves values do not appear in logs/artifacts. |
| SECRET-03 | Swarm/runtime bridge | CI deploys references to pre-created Swarm secrets/configs or a controlled host secret file; the job does not copy plaintext into the repo or image. | Service starts from a clean node using only declared secret references. |
| SECRET-04 | 1Password/recovery | Keep recovery keys, backup keys and break-glass credentials outside GitLab; rotate exposed PATs and document recovery steps. | A non-production recovery drill reads the secret without exposing it. |
| SECRET-05 | Rotation | Rotate one secret at a time, redeploy dependants, verify health, then revoke the old value. | Rotation receipt and rollback window exist for each critical secret. |

### REG — local registry as the image path

| ID | Work | Breakdown | Gate |
|---|---|---|---|
| REG-01 | Reconcile local registry | Confirm the `registry:2` storage, auth, TLS, retention/GC, route, LAN split-DNS and backup. Preserve existing blobs before any rebuild. | Authenticated login, catalog, push, pull and restart persistence pass. |
| REG-02 | Create canonical naming | Use one host/name convention such as `registry.dungxbuif.com/<owner>/<project>:<release>` and immutable digest references. | All manifests can be mechanically rewritten and audited. |
| REG-03 | Mirror/build images | Copy or rebuild every required image into the local registry, preserving multi-arch manifests where needed. Start with MyPocket, homepage, db-management, provisioner, RelayHub, OpenClaw, Mezonhook, OCR, Whiteboard, K8s Syntax, Family Tree, n8n runner and third-party dependencies. | Each service has a local-registry digest and a pull test from its target host. |
| REG-04 | Migrate deployments | Replace old `registry.dungxbuif.com`/unqualified/GHCR/Docker Hub/vendor references in stacks and Compose. Keep only a documented break-glass bootstrap exception for rebuilding GitLab itself. | Runtime image scan finds no unapproved external registry. |
| REG-05 | Auth and CI | Issue least-privilege deploy credentials per project/environment; use GitLab CI to push to the local registry without sharing a global password. | Build job pushes, target host pulls, and credentials are masked/rotatable. |
| REG-06 | Registry resilience | Add cleanup policy, storage alert, registry backup and isolated restore of blobs plus metadata. | Registry restore pulls a known image and all running services remain recoverable. |

### SELFHOST — runtime inventory and cleanup

| ID | Work | Breakdown | Gate |
|---|---|---|---|
| SELFHOST-01 | Adopt active services | Map every active container/service to repo, stack, owner and desired state. | 100% of active services have an owner and source path. |
| SELFHOST-02 | Remove stale declarations | Review Swarm `0/0` services and old tunnels; delete only after route and rollback checks. | No unexplained `0/0` service remains. |
| SELFHOST-03 | Health and probes | Add Docker healthchecks and external probes for critical HTTP, Git SSH, registry, database and backup paths. | Probe failures alert and recover/rollback according to policy. |
| SELFHOST-04 | Resource and disk budget | Record CPU/RAM/disk per host, log rotation, image cache and persistent volumes; set alert thresholds. | A full backup/image rollout stays below the disk safety threshold. |
| SELFHOST-05 | Docs reconciliation | Correct stale docs saying GitLab is on VM100; actual runtime is VM120. Reconcile all service docs with live placement and image digest. | `docs/services/*` matches the runtime scan. |

## Runtime inventory snapshot

- **Pi5 / `rpivn`**: Swarm leader; PostgreSQL, PgBouncer, CouchDB, RustFS,
  Redis, Traefik, AdGuard, Rathole, local `registry:2`,
  provisioner, Portainer and exporter/monitoring containers. Disk: 42% used.
- **VM100 / `vm100-prod`**: Swarm manager and Compose host. Active workloads
  include RelayHub v1, legacy RelayHub rollback services, CouchLoom dependencies and
  Ollama, n8n and runners, NetBird server/dashboard, OpenClaw, Family Tree,
  K8s Syntax, Mezonhook, Mac OCR, Whiteboard, KubeKosh, Stirling PDF,
  backup relays and Diun. CouchLoom itself and Knowledge Hub Search are stopped
  in the latest check. Disk: 49% used in the earlier scan (not remeasured).
  Swarm has stale `0/0` services.
- **VM110 / `db-ops`**: db-management API/web/worker, CloudBeaver,
  Databasus and Portainer agent. Disk: 66% used.
- **VM120 / `gitlab`**: GitLab CE `18.11.11`, GitLab HTTPS/SSH/registry
  tunnel clients and Portainer agent. Disk: 30% used; GitLab health is good.
- **VPS gateway**: Traefik, Rathole server, GitLab tunnel servers, RustDesk
  HBBS/HBBR, NetBird relay and Coturn. Disk: 20% used; public listeners on
  80/443/2222/7002/7003.

## Execution order

1. Freeze the inventory and resolve repo/remote ownership.
2. Reconcile secrets and create the GitLab CI/runtime secret boundary.
3. Make the local registry durable and authenticated; test push/pull.
4. Mirror/build images and migrate one non-critical service at a time.
5. Adopt stacks/Compose/edge/VPS into IaC and add drift protection.
6. Enroll projects into CI/CD waves, then run canary and rollback tests.
7. Re-run the full self-host inventory, backup/restore and production smoke
   matrix before declaring the platform backlog complete.
