---
type: Research
title: "IaC apply path for Pi5 routes and VM100 lab stacks"
description: "What exists end to end to publish a route from routes/catalog.yml to the Pi5 Traefik file and to deploy a Compose/Swarm stack on VM100 from homelab-ops, what is missing to do it without hand edits, and an ordered proposal to bring exam-desk and localstack back under automation"
status: draft
generated:
  by: claude-code/fable-5.1
  at: 2026-11-02T23:30:00+07:00
stale_after: 2027-01-31T00:00:00+07:00
tags: [iac, routing, traefik, pi5, vm100, compose, gitlab-ci, drift]
sources:
  - id: homelab-ops-9ae97e3
    resource: "homelab-ops @ 9ae97e3 plus uncommitted working tree, read-only, 2026-11-02"
    title: homelab-ops repository state
---

# IaC apply path for Pi5 routes and VM100 lab stacks

Owner rule (2026-11-02): every change to Pi5 Traefik routes and VM100 services is made in `homelab-ops` and applied by its automation, never by editing live files over SSH. Two things violated this and must be brought back:

| Item | In Git | Live | Gap |
|---|---|---|---|
| Route `exam-desk.dungxbuif.com` (`exposure: lan`) | `automation/routes/catalog.yml:275-283` (commit `9ae97e3`) | Pi5 `/home/dungxbuif/edge/traefik/dynamic.yml` unchanged | no apply path for `lan` routes; generated artifact not re-rendered |
| Stacks `automation/stacks/localstack/`, `automation/stacks/exam-desk/` | committed in `9ae97e3` | deployed by hand (`rsync` + `docker compose up`) to `/opt/apps/<id>` on VM100 | not in `automation/stacks/catalog.yml`; no CI/Semaphore apply for third-party Compose images |

All paths below are relative to `/Users/dungxbuif/workspace/projects/homelab-ops` unless prefixed `vault:` (= `/Users/dungxbuif/workspace/vaults/homelab/docs`). No host was contacted; the live Pi5 file was **not** read.

## 1. Route publishing

### 1.1 What exists

| Stage | File | What it does | Wired to |
|---|---|---|---|
| Declare | `automation/routes/catalog.yml` | 30 routes; `lan-only` allowlist `10.10.0.0/24, 10.66.66.0/24, 10.0.0.0/24` (`:19-21`); exam-desk `:275-283` with `rollback_version: not-applied` | — |
| Validate + render | `automation/scripts/render-routes.py` | JSON-schema + policy checks (`:60-123`), auto-adds `lan-only` to `lan` routes (`:151-153`), renders `http.routers/services` (`:132-174`); needs `jsonschema` (`:15`) | `verify-routes.sh:22-24`; tests `automation/tests/test_route_contract.py` |
| Verify artifact | `automation/scripts/verify-routes.sh` | renders then checks every router targets a service and no DB/cache backend (`:26-42`) | CI `validate:automation-ee` (`.gitlab-ci.yml:78`), branch pipelines only (`:47-50`) |
| Checked-in artifact | `automation/routes/generated/pi5-traefik.yml` | must equal `render(catalog)` (`test_route_contract.py:49-53`) | CI test only |
| Publish primitive | `automation/scripts/publish-traefik-file.py` | refuses empty `http.routers/services` (`:13-16`), no-op when bytes equal (`:17`), writes in place with `O_TRUNC` so the single-file bind-mount inode survives (`:19-24`). **No** hash-of-last-applied check, **no** backup, **no** rollback, **no** verify | `automation/ansible/playbooks/gitlab-registry-lan.yml:66-71, 83-87` |
| Only end-to-end Pi5 publish | `automation/ansible/playbooks/gitlab-registry-lan.yml` | approval var + host pin (`:8-12`), slurp live file and keep a 0600 backup (`:14-39`), merge **one** router/service into the live document (`:41-61`), publish via the primitive (`:66-71`), LAN HTTPS probe with retries (`:73-81`), restore on failure (`:82-90`). Hard-coded to `gitlab-registry`; run by hand with Ansible, not from CI/Semaphore | inventory `automation/ansible/inventories/production/hosts.yml:15-20` (`pi5`, user `dungxbuif`) |
| One-off enrollment | `automation/routes/enroll_db_management_route.py` + `db-management-enrollment.md` | same shape (lock, inode, hash, private backup, probe, exact rollback) for one fixed route; notes the **live shared `lan-only` has an additional range not in the catalog** (`db-management-enrollment.md:15-17`) | manual, on Pi5 |
| VPS side | `automation/scripts/vps-hostsni-edit.py` | **remove** one `HostSNI` term only (`:48-74`), hash-guarded (`:181-184`), isolated Traefik start check (`:91-132`), backup/restore (`:135-157`). Cannot add names | manual |
| Legacy | `edge-registrar/scripts/edge-publish.sh` | Caddy-era: edits a Pi5 **Caddyfile** (`:18, :61-106`) and appends a VPS `HostSNI` with awk (`:114-141`); exposure `public|internal` only (`:46`); replaces the file with `mv` (`:94, :139`) which would break a bind-mounted inode. Obsolete | nothing |

CI has no route-publish job: the job list is `validate:*`, `build:*`, and per-app `validate/deploy/verify` (`.gitlab-ci.yml:31-455`), all on runner tags `homelab-vm100` / `homelab-vm100-deploy` (`:212, :227`). The only job that ever reaches Pi5 is `deploy:homepage-legacy` (`:187-207`, `when: never` at `:197`) via `automation/scripts/gitlab-homepage-release.sh:36-44`: SSH as `homelab-homepage-release@10.10.0.5` with protected file variables for key and pinned `known_hosts` (`:6-7`) and a forced command. That is the reusable pattern for a Pi5 apply from CI.

Semaphore: `route-publish` is a **design-only** spec that stages a rendered artifact and asserts `published: False` (`automation/semaphore/specs/route-publish.yaml:1, :92-93`; `specs/README.md:3-11`). It appears in the role catalog (`project-resources.yaml:33, :41`) and the approval policy requires LAN **and** public smoke for `route_publish` (`automation/policies/approvals.yml:14-17`), but no live template exists (`templates/` holds only `backup-client-release`, `db-provision`, `host-audit`).

### 1.2 What the standard intends vs. what is "migration" state

`vault:standards/domain-routing.md` (status `draft`, `:5`):

| Section | Intent | Reality |
|---|---|---|
| "Today" `:15` | adding a domain = hand-editing Pi5 `dynamic.yml` and VPS HostSNI | still true |
| §4 `:49-56` | after merge, Pi5 file written **in place**, Traefik hot-reloads, router visible in API, LAN curl; VPS only for `public`, manual click; **`lan`/`private` publish automatically after merge** | no job does this |
| §6 `:67-72` | compare live hash with last applied (mismatch = manual edit → stop), timestamped backup + auto rollback, VPS `gateway-publish` forced command, nightly drift of both edges | hash check: missing; backup/rollback: only inside `gitlab-registry-lan.yml`; VPS wrapper: missing; drift: missing (§3) |
| §7 `:74-78` (plan P3) | model the live routes until generated is byte-identical, switch source of truth, remove `migration/traefik/dynamic.yml`, `vps-hostsni-edit.py`, `edge-publish.sh` | not started; `automation/routes/README.md:22-25` and `automation/README.md:75-77` still call the generated file "a publish artifact" and the migration file the rollback source |

### 1.3 Does the renderer match the live file?

Not byte-for-byte, and not even semantically. Findings from rendering the catalog locally (schema validation stubbed because `jsonschema` is not installed on this Mac; the EE image has it):

| Comparison | Result |
|---|---|
| `migration/traefik/dynamic.yml` vs `render(catalog)` | snapshot has 21 routers, render has 30. Missing in snapshot: `cloudbeaver, databasus, db-management, exam-desk, k8s-syntax, kubekosh, semaphore, sync-db, whiteboard`. Differences on shared routers: `couchdb` rule (`Host(couchdb) \|\| Host(sync-db)` vs split `sync-db` router with paths) and no `lan-only`; `pgadmin` no `lan-only`; `passHostHeader: true` on `gitlab-registry`, `netbird-*` services in the snapshot only; `llm` backend `http://10.10.0.6:1234` (snapshot) vs `http://103.82.21.202:18123` (catalog `:116`) |
| `migration/traefik/dynamic.yml` validity | **not valid YAML**: `- url:` at column 0 on lines 230 and 235 (`git blame`: `ccd55fa`, 2026-10-24). It cannot serve as a rollback source as `automation/routes/README.md:23-25` claims |
| `automation/routes/generated/pi5-traefik.yml` (HEAD) vs `render(HEAD catalog)` | generated is **stale**: it lacks the `exam-desk` router and service (the only diff). Commit `9ae97e3` changed the catalog without re-rendering |
| working tree | `catalog.yml` also flips `k8s-syntax` `public → lan` and `health_path / → /readyz` (`:266-274`) and reorders exam-desk; `generated/pi5-traefik.yml` was hand-edited to add `lan-only` to `k8s-syntax` (`:204-206`) but still lacks exam-desk |
| Live Pi5 file | unknown (not read). Known to differ from the catalog: shared `lan-only` has an extra range (`automation/routes/db-management-enrollment.md:15-17`); `gitlab-registry` was published with `passHostHeader: true` (`gitlab-registry-lan.yml:58`) while the renderer only sets it for routes in `PASS_HOST_ROUTES` (`render-routes.py:33-44`, `gitlab-registry` not included) |

CI consequence: `test_route_contract.py:49-53` (artifact == render) and `:55-58` (`len(routes) == 29`) both fail at HEAD, so `validate:automation-ee` is red on `main` since `9ae97e3`.

### 1.4 What is missing to publish a `lan` route automatically after merge

1. A green artifact: re-render `generated/pi5-traefik.yml`, replace the `29` pin with a check that does not count routes.
2. An executor on Pi5 that implements §6: hash-of-last-applied check, timestamped backup, in-place write, verify, rollback. `gitlab-registry-lan.yml` has all of it except the hash check and is hard-coded to one route.
3. A CI job that runs it on `main` when `automation/routes/**` changes, for `exposure: lan` only, with a Pi5 credential. Today only `homelab-vm100*` runners exist (`vault:standards/ci-runner-pool.md:24-26`); the job must SSH to Pi5 like `gitlab-homepage-release.sh:36-44` does, with a dedicated user/key and forced command, not the homepage key.
4. A first-time **adopt** step: the live file is not derivable from the catalog (extra `lan-only` range, `passHostHeader`, `llm` backend). A full-file publish would silently narrow the allowlist. Until the §7 reconciliation is done, the job must **merge** the selected routers/services into the live document (the `gitlab-registry-lan.yml:41-61` shape), never overwrite the whole file.
5. Receipt: record the applied SHA-256 (on Pi5 next to the file, and as a CI artifact) and flip `rollback_version: not-applied` in the catalog by a follow-up commit or a generated receipt file.

Smallest safe change: generalise `gitlab-registry-lan.yml` into `automation/ansible/playbooks/routes-publish-lan.yml` that takes `route_ids` (from the rendered artifact), refuses any route whose exposure is not `lan`, checks `sha256(live) == receipt` (first run: `--adopt` records it after the diff is reviewed), merges, publishes with `publish-traefik-file.py`, probes `https://<host>/` through `10.10.0.5` with `--resolve`, restores on failure. Run it from a new `publish:routes-lan` job (`stage: deploy`, `tags: [homelab-vm100-deploy]`, `rules: if $CI_COMMIT_BRANCH == "main"` + `changes: [automation/routes/**]`, `resource_group: pi5-edge`, `when: manual` for the first two runs, then automatic as §4 says) using the `automation-ee` image, which already has Ansible (`.gitlab-ci.yml:56`). VPS is never touched by this job.

## 2. Stack deployment

### 2.1 How apps are deployed today

| Source | Mechanism |
|---|---|
| `docs/standards/gitlab-swarm-gitops.md:7-26, :83-89` | app repo builds on `homelab-mac`, writes a digest commit to `homelab-ops/main` and pushes `<app>-prod-<semver>`; the ops pipeline on the protected `homelab-vm100-deploy` runner validates and runs `docker service update` with rollback settings; Portainer is not in the path |
| `.gitlab-ci.yml` | per-app triplets gated on the promotion tag: homepage `:209-267`, mezonhook `:269-326`, k8s-syntax `:328-397` (uses `automation/swarm/deploy-service.sh`), db-management `:400-455` (`automation/swarm/db_management_release.py`); rootful socket + Swarm-manager check (`:237-240`); registry creds `LAB_REGISTRY_PULL_*` (`:242-246`) |
| `environments/prod/<app>.yaml` | desired digest, service name, health, migration (`k8s-syntax.yaml:1-16`) |
| Semaphore | `app-deploy` / `rollback` are design-only; executors `deploy-service`, `smoke-service`, `rollback-service` do not exist (`automation/semaphore/specs/README.md:10-11`, `README.md:65-71`); Homepage template 6 is the only enrolled release (`README.md:75`), via Pi5 helper `automation/scripts/homepage-release.py` |
| Contract test | `automation/tests/test_swarm_gitops_contract.py:22` asserts the pipeline never contains `docker stack deploy` |

### 2.2 What "enrolled" / `deployable: true` requires

`automation/stacks/README.md:11-23` and `automation/scripts/verify-deploy.sh`:

| Requirement | Check |
|---|---|
| `deployable: true` | `verify-deploy.sh:45` |
| `release_template_id` positive int (Semaphore template) | `:47-49` |
| `image.digest` equals the requested `sha256:` | `:24-27, :50` |
| `networks` non-empty | `:52-53` |
| `published_ports` empty (catalog default `automation/stacks/catalog.yml:6`) | `:54-55` |
| `health.path` + `expected_status` | `:56-58` |
| `rollback_image` | `:59-60` |

Only `homepage` (`catalog.yml:23-35`, template 6) and `mezonhook` (`:36-48`, template 7) carry the full set. `verify-deploy.sh` is invoked only by the legacy `gitlab-homepage-release.sh:28-30`; the live tag-driven jobs instead grep `environments/prod/*.yaml` (`.gitlab-ci.yml:217-222`). `automation/tests/test_deploy_contract.py:56-58` pins the deployable set and must be updated on any enrollment.

### 2.3 Third-party images without a build step

- The catalog already models `mode: compose` entries (`relayhub :49-60`, `kubekosh :134-145`, `bds-app :146-158`) but all are `deployable: false`; `kubekosh` has a digest but no template or executor.
- `compose_app` exists only in the plan: `vault:superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md:149` (Ansible role "render compose + .env from secrets, up") and `:413` (P5: keep KubeKosh via `compose_app` or retire). `vault:services/kubekosh.md:65` records G3 fail for that reason. Nothing in `automation/ansible/` implements it (grep: no hits in the repo).
- There is no generic "copy stack dir to host and `compose up`" job anywhere. The closest primitives: Ansible file deploys to VM100 (`automation/ansible/playbooks/backup-db-ops-runtime-deploy.yml:37-43`) and the socket-only pattern in `automation/swarm/deploy-service.sh:32` (`docker cp … - | docker run --rm -i … tar -x`), which moves files onto host paths from a job that only has the Docker socket.

### 2.4 Smallest compliant enrollment for `localstack` and `exam-desk`

Both stacks are class `lab` (`vault:services/localstack.md:10`, `exam-desk.md:10`), digest-pinned (`automation/stacks/localstack/docker-compose.yml:6`, `exam-desk/docker-compose.yml:6`), and currently publish host ports on `10.10.0.31` (`localstack :9-10`, `exam-desk :19-20`), which the catalog default and `verify-deploy.sh:54-55` forbid.

1. Catalog entries (`automation/stacks/catalog.yml`), `target: {host: vm100, mode: compose}`, `image.digest` from the compose file, `rollback_image` = the same digest reference (first enrollment; later the previous digest), `networks: [localstack-net]` / `[edge-http-net]`, `health: {path: /_localstack/health, expected_status: [200]}` / `{path: /, expected_status: [401]}`, `routes: []` / `[exam-desk]`, `published_ports: ['10.10.0.31:4566']` for localstack with an exception recorded in `automation/policies/` (not an HTTP app, LAN only); `[]` for exam-desk once the route is live. Replace `release_template_id` with `release: {kind: gitlab-ci, job: apply:lab-stack}` and teach `verify-deploy.sh:47-49` to accept either.
2. One hidden job `.lab-stack-apply` in `.gitlab-ci.yml` (`stage: deploy`, `tags: [homelab-vm100-deploy]`, socket setup as `:237-240`, `resource_group: lab-<id>`, rules `main` + `changes: [automation/stacks/<id>/**, automation/stacks/catalog.yml]`, `when: manual` for the first run). Script: `verify-deploy.sh --service <id> --image <digest> --environment production`; sync host-side files with the tar-over-socket pattern (`exam-desk/custom-cont-init.d/` → `/opt/apps/exam-desk/custom-cont-init.d/`); `docker compose -p <id> -f automation/stacks/<id>/docker-compose.yml [--env-file "$EXAM_DESK_ENV_FILE"] up -d --pull missing --remove-orphans`; then `curl` the health contract from the runner (VM100 itself, so `10.10.0.31:*` and `exam-desk.dungxbuif.com` through Pi5 are reachable). On failure: `docker compose up -d` with `rollback_image` and exit 1. Confirm the compose plugin is present in `docker:27.5.1-cli` or use the `automation-ee` image.
3. Verify step = the same job's health curl plus a `docker inspect --format '{{.Image}}'` digest match, written to `release-receipts/<id>.json` like `deploy:db-management` (`:438-441`).

Secrets for exam-desk (`CUSTOM_USER`, `PASSWORD`, `exam-desk/docker-compose.yml:3, :14-15`): `.env` is gitignored (`.gitignore` `**/.env`), today lives only in the vault `credentials/` dir and on VM100, and is **not in 1Password** (`vault:services/exam-desk.md:39`). Per `vault:standards/secrets-1password.md`: runtime secrets used by automation go in `Homelab-Automation` (`:25`), named `runtime - exam-desk - webtop login` with tags `homelab, runtime, exam-desk, env-prod` (`:34-61`), created from a `/dev/shm` template (`:74`), never printed (`:75`). The `homelab-apply` service account does not exist yet (`:103`), so the CI job cannot `op read` it; the compliant interim is the existing precedent of a **protected, masked file variable** (`gitlab-homepage-release.sh:6-8`) `EXAM_DESK_ENV_FILE` whose content is copied from the 1Password item, passed to `docker compose --env-file`, never written to the host by the job (the container gets the values from the API; the hand-placed `/opt/apps/exam-desk/.env` becomes unused and should be removed). localstack has no secrets.

## 3. Proposal (ordered)

| # | Step | State | Effort (h) |
|---|---|---|---|
| 1 | Fix the artifact: re-render `generated/pi5-traefik.yml`, drop the `len == 29` pin (`test_route_contract.py:58`), commit the exam-desk-only change **separately** from the uncommitted k8s-syntax exposure flip | partial (render/test exist) | 0.5 |
| 2 | Add a live-hash receipt to `publish-traefik-file.py` (`--expect-sha256`, write `<target>.applied.sha256`) or a small wrapper; unit test next to `test_traefik_publication.py` | missing | 2 |
| 3 | Generalise `gitlab-registry-lan.yml` → `routes-publish-lan.yml` (route ids from the rendered artifact, `lan` only, merge not overwrite, backup, probe, restore, receipt); ansible-lint already runs in CI (`.gitlab-ci.yml:56`) | partial | 4 |
| 4 | Pi5 side: user `homelab-route-publish` with forced command limited to the playbook's two scripts, protected file variables (key, `known_hosts`) as in `gitlab-homepage-release.sh`; document in the Pi5 doc | missing (pattern exists) | 2 |
| 5 | CI job `publish:routes-lan` on `homelab-vm100-deploy`, `main` + `changes: automation/routes/**`, manual for the first two runs; first run `--adopt` after reviewing the live-vs-generated diff | missing | 2 |
| 6 | Publish exam-desk through step 5; verify `curl --resolve exam-desk.dungxbuif.com:443:10.10.0.5 https://exam-desk.dungxbuif.com/` → 401; set `rollback_version: current`; remove the interim port `10.10.0.31:3000` | — | 0.5 |
| 7 | Catalog entries + `verify-deploy.sh` `release.kind: gitlab-ci` + policy exception for the localstack port; update `test_deploy_contract.py:56-58` | partial | 2 |
| 8 | `.lab-stack-apply` job + `apply:localstack`, `apply:exam-desk`; 1Password item + `EXAM_DESK_ENV_FILE`; first run manual and idempotent against the hand-deployed state (same digest → no restart) | missing | 4 |
| 9 | Drift guard, routes: scheduled pipeline (`rules: $CI_PIPELINE_SOURCE == "schedule"`, nightly) that reads `sha256sum` of the live Pi5 file through a read-only forced command and compares with the receipt and `render(catalog)`; alert to Mezon via the `notify-homepage-release.py` pattern. Today `report-drift.py` compares **ids only** (`:94-95`) against `automation/policies/active-runtime.yaml`, whose `routes` list has 8 entries (`:384+`) vs 30 in the catalog; `collect-runtime-evidence.py:157-171` stays `not_verified` because no route collector exists and `host-observer.py` does not observe Traefik; there is no schedule in `.gitlab-ci.yml` | missing | 3 |
| 10 | Drift guard, stacks: same scheduled job on the deploy runner lists `docker compose ls` / `docker service ls` with image digests and feeds `report-drift.py` (unknown service / wrong digest); fold the catalog into `active-runtime.yaml` or point the report at `stacks/catalog.yml` | partial (`report-drift.py`, `test_runtime_network_drift.py`) | 3 |

Total ≈ 23 h. Steps 1-6 (route) and 7-8 (stacks) are independent; 9-10 can follow.

### Risks and constraints

- **Inode:** the Pi5 file is a single-file bind mount. Only `publish-traefik-file.py` (`O_TRUNC` in place, `:19-24`) or `vps-hostsni-edit.py:_write_in_place` may touch it; never `ansible.builtin.copy`/`template` on the live path (atomic rename), never `mv` as `edge-publish.sh:94` does. Write once with `fsync`; Traefik's watcher may observe the truncation window, so the probe + restore in step 3 is mandatory.
- **Do not overwrite the live file** until §7 reconciliation: the live `lan-only` has an extra range (`db-management-enrollment.md:15-17`) and `gitlab-registry` has `passHostHeader`; `llm` backends differ. A full-file publish would narrow access and change `llm`. Merge per route; reconcile the catalog first (add the range or decide to drop it, explicitly).
- **VPS HostSNI must never receive LAN names.** Keep the job `lan`-only and VPS-free; `semaphore` is already guarded in the renderer (`render-routes.py:79-84`) and `README.md:145` of Semaphore repeats the rule. Adding `public` routes later needs the §6 `gateway-publish` wrapper, which does not exist; `vps-hostsni-edit.py` can only remove.
- **Unrelated uncommitted change:** the working-tree catalog also flips `k8s-syntax` to `lan` (`catalog.yml:266-274`, backlog D3, `docs/standards/private-service-routes.md` untracked). That change requires removing `k8s-syntax.dungxbuif.com` from the VPS HostSNI list first (`private-service-routes.md:24-25`) and would be applied by the same job; keep it in its own commit and run. `verify:k8s-syntax-production` curls from VM100 (`.gitlab-ci.yml:396-397`), which stays inside `10.10.0.0/24`, so that job keeps working.
- **CI is red on `main`** (stale artifact + route count pin) since `9ae97e3`; step 1 must land before any publish job can be trusted.
- **`migration/traefik/dynamic.yml` is invalid YAML** and 9 routers behind; stop calling it the rollback source (`automation/routes/README.md:22-25`, `automation/README.md:75-77`). The pre-publish backup on Pi5 is the rollback.
- **Published host ports** on both lab stacks conflict with `catalog.yml:6` and `verify-deploy.sh:54-55`; localstack needs a recorded exception, exam-desk's port goes away with the route.
- **Secrets:** no secret value in Git, vault or CI logs; the hand-placed `/opt/apps/exam-desk/.env` should be deleted after step 8 so the file variable is the only source. `docker compose` with `--env-file` passes values through the API only.
- **Runner reach:** `homelab-vm100-deploy` is a Docker executor; a job's `$CI_PROJECT_DIR` is not a host path, so host files must be streamed through a container (`deploy-service.sh:32` pattern), not bind-mounted.
