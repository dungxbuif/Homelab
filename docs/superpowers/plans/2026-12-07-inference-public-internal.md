# Public and Internal Inference Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Serve the Mac mini's native oMLX/Qwen4 API and admin dashboard at `https://inference.dungxbuif.com` from both the Internet and the internal network, without changing the Mac's `dev-env` runner.

**Architecture:** One Rathole client container on the Mac connects outbound to a Pi5 Rathole server container. A Pi5 Nginx gateway container protects and forwards `/v1/*` and `/admin/*`; the existing Pi5 Traefik and VPS HostSNI path publish one hostname. oMLX remains native on `127.0.0.1:8000`, reached by the Mac container through `host.docker.internal:8000`.

**Tech Stack:** oMLX 0.8.5, Docker Desktop Compose on Mac, Rathole over Noise, Pi5 Docker Compose/attachable `homelab-net`, Nginx, Pi5 Traefik, existing VPS Rathole/Traefik, Homelab route catalog and guarded route apply.

**Spec:** `docs/superpowers/specs/2026-12-07-inference-exposure-design.md`

## Global Constraints

- The domain is exactly `inference.dungxbuif.com`; `/admin/*` is public as requested, behind gateway BasicAuth and the oMLX main-key login. `/v1/*` requires an inference-only oMLX sub-key.
- Do not put oMLX/MLX in Docker. Keep the 4-bit model, SSD offload, memory guard and two-request limit already benchmarked on the Mac.
- Mac `~/dev-env` is a separate Docker Compose project for the GitLab runner. Never edit its Compose file, network, runner config, or use a broad `docker compose down`/prune operation.
- Secret values and password hashes stay outside Git. Use immutable container digests and arm64 images. Preserve unrelated dirty changes in `homelab-ops` and the vault.
- Publish the Pi5/VPS route only through the guarded `automation/scripts/apply-routes.py` process and protected ops boundary. This is an infrastructure service, not a `lab-runtime` app release; do not invent a manual delivery tag, Portainer deployment, or app-pipeline SSH deploy.
- DNS wildcards already resolve public to `103.82.21.202` and internal to `10.10.0.5`; verify again at rollout. The Mac is assumed to remain on the home LAN for this first version.

## Review Focus

1. Docker Desktop cannot use host networking here; Task 1 must prove the client can reach loopback oMLX through `host.docker.internal` without changing its bind address.
2. A tunnel outage must cause a bounded gateway error, never a route to another backend; Task 2 and Task 5 test stop/reconnect.
3. The public admin page must not expose the main key to API clients; Task 2 and Task 5 test both authentication layers and sub-key denial at `/admin/api/*`.
4. Long agent responses must stream without proxy buffering or short timeouts; Task 2 and Task 5 test SSE, tool calls and a long prompt.
5. Publishing must not disturb the Mac runner or other Pi5/VPS routes; Task 3 and Task 4 record targeted diffs and rollback probes.

---

### Task 1: Mac tunnel client source and local smoke

**Files:**
- Create: `automation/mac/omlx/tunnel/compose.yaml`
- Create: `automation/mac/omlx/tunnel/client.toml.template`
- Create: `automation/mac/omlx/tunnel/render_config.py`
- Create: `automation/mac/omlx/tunnel/README.md`
- Test: `automation/tests/test_inference_tunnel_config.py`

**Interfaces:** `render_config.py --role client --token-file <0600 file> --noise-public-key-file <file> --output <private path>` writes a Rathole client TOML using service name `inference`, remote `10.10.0.5:18333`, and local `host.docker.internal:8000`. The Compose project name is `inference-tunnel`, with one container, no published ports, and no shared network with `dev-env`.

- [ ] Test rendering with fixture secrets: client service name/address, missing/weak token rejection, owner-only output permissions, and absence of secrets in stdout. Run `rtk proxy python3 -m unittest automation.tests.test_inference_tunnel_config`; expect pass.
- [ ] Pin an official Rathole image by immutable multiarch digest after checking its `linux/arm64` manifest; start from upstream GHCR release evidence, then smoke the exact image on the Mac and Pi5. Reject an image lacking arm64 or Noise support.
- [ ] Implement template, renderer and Compose service with `restart: unless-stopped`, read-only config mount and no host port. Run `rtk proxy docker compose -p inference-tunnel -f automation/mac/omlx/tunnel/compose.yaml config`; expect one service and no `ports` or `dev-env` references.
- [ ] Re-run the disposable-container probe to `http://host.docker.internal:8000/health`; expect healthy oMLX while `lsof` still shows only `127.0.0.1:8000`. Record current `dev-env` runner name/state for the final comparison.
- [ ] Commit only Task 1 files after review; do not include rendered TOML or secrets.

### Task 2: Pi5 tunnel server and protected HTTP gateway

**Files:**
- Create: `automation/stacks/inference/compose.pi5.yaml`
- Create: `automation/stacks/inference/server.toml.template`
- Create: `automation/stacks/inference/nginx.conf`
- Create: `automation/stacks/inference/public/index.html`
- Create: `automation/stacks/inference/public/llms.txt`
- Create: `automation/stacks/inference/README.md`
- Test: `automation/tests/test_inference_gateway.py`

**Interfaces:** Two Pi5 containers: `inference-rathole-server` on private `inference-net`, publishing only `10.10.0.5:18333` for Mac control; `inference-gateway` on `inference-net` and external attachable `homelab-net`, listening at `inference-gateway:8080`. Rathole service data binds `18080` only inside `inference-net`. The gateway proxies to `inference-rathole-server:18080`.

- [ ] Test config: only `/v1/*`, `/admin`, `/admin/*`, and `/health` can reach oMLX; `/admin*` requires gateway BasicAuth; other upstream paths return 404; no header or cookie is stripped; streaming is unbuffered and the read timeout exceeds the tested 64K prompt time. Run `rtk proxy python3 -m unittest automation.tests.test_inference_gateway`; expect pass.
- [ ] Implement the Pi5 Compose stack with pinned arm64 Rathole and Nginx digests, a dedicated private network, no published data port, and bounded CPU/memory. Keep Rathole token/Noise private key and Nginx htpasswd in root-owned/0600 deployment files outside the checkout; track only templates and non-secret config.
- [ ] Configure Nginx to forward `Authorization`, `Host`, `X-Forwarded-*`, SSE and cookies; disable proxy buffering; set explicit request-body, connection and rate limits. Serve a short human quickstart at `/` and an AI-readable endpoint catalog at `/llms.txt` without credentials or internal addresses.
- [ ] Run `rtk proxy docker compose -f automation/stacks/inference/compose.pi5.yaml config` and `rtk proxy docker run ... nginx -t` against the staged config; expect parse success and no secret values in rendered output. Test the tunnel locally before adding a public route: gateway `/health` reaches oMLX, anonymous `/v1/models` returns 401, and `/admin` challenges for BasicAuth.
- [ ] Commit only Task 2 source and tests after review.

### Task 3: Guarded Pi5 deployment and Mac start

**Files:**
- Create: `automation/ansible/playbooks/inference-edge-apply.yml`
- Create: `automation/ansible/tests/test_inference_edge_apply.py`
- Modify: `.gitlab-ci.yml` with a protected manual infrastructure job scoped to this stack only
- Modify: `automation/mac/omlx/tunnel/README.md` with the exact local Mac start/stop commands

**Interfaces:** The protected job stages the Pi5 Compose source and private secret files, captures previous files/container state, runs targeted `docker compose -p inference-edge up -d`, checks gateway health/auth, and restores the previous state on failure. The Mac command uses only `docker compose -p inference-tunnel` and does not touch `~/dev-env`.

- [ ] Write a failing deployment test for absent token, non-attachable `homelab-net`, occupied `18333`, wrong image architecture, broken health, and rollback without touching other stacks. Run `rtk proxy python3 -m unittest automation.ansible.tests.test_inference_edge_apply`; expect the intended failures.
- [ ] Implement the guarded playbook/job. Validate with `rtk proxy ansible-playbook --syntax-check automation/ansible/playbooks/inference-edge-apply.yml` and the targeted tests; expect pass. Keep the existing app release CI rules and frozen runner contract unchanged.
- [ ] Use the protected ops path to deploy only `inference-edge` on Pi5. Start only the `inference-tunnel` Compose project on Mac. Verify direct Pi5 gateway health, login challenge, tunnel Noise connection, and that `homelab-gitlab-runner-mac` is still running with its original `dev-env_dev-env` network.
- [ ] Commit the scoped infrastructure change after review; no route is public yet.

### Task 4: Publish one split-DNS hostname

**Files:**
- Modify: `automation/routes/catalog.yml` with route ID `inference`, hostname `inference.dungxbuif.com`, `exposure: public`, backend `http://inference-gateway:8080`, and health path `/health`
- Modify: `automation/tests/test_route_contract.py` with route/auth/path expectations
- Modify: `automation/routes/README.md` with the new platform route ownership

**Interfaces:** One Pi5 HTTPS router serves both internal split-DNS and public VPS traffic. The VPS HostSNI allow-list gets this exact hostname; no wildcard widening and no new DNS record.

- [ ] Add tests that reject a duplicate/incorrect hostname, missing gateway backend, public route without `/health`, and an unintended change to other HostSNI entries. Run `rtk proxy python3 -m unittest automation.tests.test_route_contract`; expect initial failure then pass after the catalog edit.
- [ ] Render and verify the catalog with `rtk proxy automation/scripts/verify-routes.sh`; inspect the exact Pi5 router and VPS HostSNI diff. Because the route catalog is currently dirty with unrelated work, preserve those edits and do not publish a stale generated file.
- [ ] Run `rtk proxy python3 automation/scripts/apply-routes.py --route-id inference --expect-exposure public` for a check-only preview; expect no mutation. Then use its guarded protected apply path once the Pi5 gateway is healthy. Capture the live hashes/backup receipt and test rollback behavior.
- [ ] Verify internal DNS points to `10.10.0.5`, external DNS to `103.82.21.202`, and HTTPS certificate/HostSNI work from both sides. Commit the route change after review.

### Task 5: End-to-end acceptance, documentation and rollback drill

**Files:**
- Modify: Homelab vault `docs/services/omlx.md`, `docs/MAC.md`, `docs/STACK.md`, `docs/LOG.md`
- Modify: `automation/mac/omlx/README.md` and `automation/stacks/inference/README.md`

- [ ] Through internal and external HTTPS, test `/health`, `/v1/models`, one chat completion, tool calling, SSE streaming, two concurrent completions, and `/admin` login plus static assets. Confirm anonymous API 401, sub-key admin 401, missing BasicAuth admin 401, and unknown paths 404. Record latency against direct localhost.
- [ ] Stop only the Mac tunnel client and verify the gateway returns a bounded 502/503; restart it and confirm automatic reconnection. Restart oMLX and confirm model reload and tunnel recovery. Confirm the GitLab runner remains online.
- [ ] Update the vault and ops docs with actual image digests, ports, secrets locations (never values), runtime state, human access steps, machine-readable `/llms.txt`, verification output and rollback commands. Public docs need both the human page and AI-readable endpoint list; keep them aligned.
- [ ] Drill rollback in staging order: remove VPS HostSNI admission, remove Pi5 route, stop Pi5 and Mac tunnel projects; verify localhost oMLX and `dev-env` remain healthy, then restore only if the owner wants the published service live. Record the deployment and rollback evidence.

## Execution note

This is a plan only. No tunnel container, Pi5 stack, route, DNS or oMLX listener is changed by writing it. Before implementation, review the design and plan, especially public `/admin` exposure and the secret provisioning path. The Mac-side Docker/Desktop probe and Pi5 network checks above were read-only/disposable and did not modify the existing services.
