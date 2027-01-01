# Public and internal Qwen4 inference design

## Intent

Expose the Mac mini's existing native oMLX/Qwen4 service at `https://inference.dungxbuif.com` for both Internet and internal clients. The owner also wants the authenticated oMLX dashboard at `/admin/*`. Keep model inference native on macOS for MLX/Metal performance; a container handles the tunnel to the Mac. The Mac's `~/dev-env` GitLab runner must continue independently.

## Current facts

- oMLX 0.8.5 is healthy on `127.0.0.1:8000`; its 4-bit model is pinned on `/Volumes/AI_STORAGE`, with two concurrent requests and API-key authentication. The active LaunchAgent and tracked settings are in `automation/mac/omlx/`.
- Public wildcard DNS sends `*.dungxbuif.com` to the VPS `103.82.21.202`; Pi5 split DNS sends it to `10.10.0.5`. The VPS exact HostSNI allow-list and Pi5 Traefik still need a route for this name.
- The existing public path is VPS Traefik → existing VPS/Pi5 Rathole → Pi5 edge Traefik. Pi5's `homelab-net` overlay is attachable and the edge Traefik container is connected to it. Ports 18333 and 18080 were free on Pi5 at planning time.
- Docker Desktop on the Mac is running `~/dev-env`'s GitLab runner. A disposable Docker container successfully fetched `http://host.docker.internal:8000/health` while oMLX stayed bound to loopback. A `--network host` container could not reach `127.0.0.1:8000`, so host networking is not part of this design.

## Approaches

| Approach | Benefit | Cost / reason not selected |
|---|---|---|
| Direct Mac LAN listener behind Pi5 | Fewest containers | Opens a Mac listener to the LAN and does not meet the requested tunnel-container boundary |
| Cloudflare tunnel container on Mac | Simple public path | Bypasses the current VPS/Pi5 ingress and makes internal clients depend on a public path or a second route |
| **Mac → Pi5 Rathole tunnel, Pi5 gateway** | One Mac tunnel container; public and internal share the existing Pi5 route and split DNS; oMLX stays native/loopback | Adds two small Pi5 containers and a LAN-only tunnel control port |

## Chosen topology

```text
Internet client ─HTTPS─> VPS HostSNI allow-list ─existing Rathole─> Pi5 Traefik ┐
LAN client ─HTTPS/split DNS───────────────────────────────> Pi5 Traefik ─────────┤
                                                                       inference-gateway (Nginx)
                                                                       ├─ /v1/*: oMLX sub-key
                                                                       └─ /admin/*: gateway BasicAuth + oMLX admin login
                                                                       ↓ private inference-net
                                                                       inference-rathole-server (Pi5)
                                                                       ↑ Noise + service token, LAN-only control port
                                                                       inference-rathole-client (Mac Docker Desktop)
                                                                       ↓ host.docker.internal:8000
                                                                       native oMLX on 127.0.0.1:8000
```

The Pi5 stack has exactly two new containers: `inference-gateway` and `inference-rathole-server`. The Mac has one new `inference-rathole-client` container in its own Compose project, separate from `dev-env`. Neither Mac container publishes a port. The Pi5 server publishes only its control port on `10.10.0.5:18333`; the forwarded data port `18080` is reachable only on a dedicated Docker network. The gateway alone joins `homelab-net`, so the edge Traefik routes to `http://inference-gateway:8080`.

Use one public route in `automation/routes/catalog.yml` with hostname `inference.dungxbuif.com`, `exposure: public`, and backend gateway. Split DNS gives internal users the same URL without visiting the VPS. The route is published through the guarded `apply-routes.py` flow, which updates Pi5 and the VPS HostSNI allow-list with backups and rollback. No new DNS record is needed while both wildcards remain correct.

## Access and safety

- Keep oMLX's existing main key for `/admin` only. Create an inference-only sub-key for `/v1/*`; never put either key, the Rathole token/Noise keys, or the gateway password in Git. The public admin path requires gateway BasicAuth and then the oMLX admin login. The gateway denies other upstream paths except `/health` and a small public usage page/`llms.txt`.
- Preserve streaming responses and long prompts: disable proxy response buffering, allow long read timeouts, pass Authorization and Host/forwarded headers correctly, and test SSE plus tool calls through both access paths.
- Keep Rathole transport encrypted with Noise and a separate service token. Store its rendered TOML and the gateway password hash outside the checkout with owner-only permissions. Pin all container images by digest after verifying `linux/arm64` support on Mac Docker Desktop and Pi5.
- Public exposure does not imply anonymous inference. Confirm unauthenticated API returns 401, an inference sub-key cannot call admin APIs, and the gateway rejects admin requests without BasicAuth. Limit request rate and body size at the gateway without breaking normal agent traffic.
- oMLX's two-request scheduler remains the capacity boundary. Additional requests queue. No model, OpenClaw provider, FPT AI or `~/dev-env` runner configuration changes are part of this release.

## Success and rollback

## Owner correction, 2026-12-07

The domain must forward request paths to the native oMLX HTTP server without a gateway-authored landing page. Native oMLX returns 404 at `/`; the dashboard is `/admin/`. Keep the gateway BasicAuth guard on `/admin` and `/admin/*`, and keep `/llms.txt` as a machine-readable public reference. Verify that `/` on the domain has the same status as direct localhost, while `/admin/` still requires both authentication layers.

## Final owner correction, 2026-12-07

Forward 100% of HTTP paths directly to oMLX. Remove the Nginx gateway and BasicAuth entirely. Attach only the Pi5 Rathole server to `homelab-net`; Pi5 Traefik targets its data port directly. oMLX's own authentication remains enabled. Native `/` returns 404 and `/admin/` uses only oMLX's login. The public `/llms.txt` extension is removed because it is not part of the origin server. Verify parity for root, admin, API and unknown paths between local origin and both domain paths.

Success means internal DNS resolves to Pi5, external DNS to VPS; both paths serve HTTPS `/v1` and `/admin` through the same gateway; required authentication and streaming work; two simultaneous completions succeed; tunnel reconnection and model restart recover; the GitLab runner remains online. Record internal/public latency against the existing direct localhost baseline.

For rollback, remove `inference.dungxbuif.com` from the VPS HostSNI allow-list first, then the Pi5 route, then stop the dedicated Pi5 and Mac Compose projects. Leave native oMLX, its model/cache and `~/dev-env` untouched. If the Mac or SSD is unavailable, the gateway returns a bounded 502/503; it must never fall back to an unrelated service.
