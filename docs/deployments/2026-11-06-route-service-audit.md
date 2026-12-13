# Route and service audit — 2026-11-06

## Scope

Read-only audit of all 28 catalog routes (27 unique hostnames), LAN Pi5 edge
(`10.10.0.5`), public gateway (`103.82.21.202`), wildcard DNS, and Pi5 Docker
runtime. No DNS, Traefik, container, or data changes were made.

## Result summary

| Area | Result | Evidence |
| --- | --- | --- |
| Catalog/render contract | PASS | Route validator/render produced all 28 routes. |
| LAN DNS | PASS | All 27 names resolve to `10.10.0.5`. |
| Public DNS | PASS | All 27 names resolve to `103.82.21.202`. |
| Private access policy | PASS | `k8s-syntax`, `db-management`, `cloudbeaver`, `databasus`, `portainer`, `openclaw`, `kubekosh` return 200 on LAN and 404 through the public gateway. |
| Edge probes | PARTIAL | LAN probes complete; public private-host TLS refusal is expected, while `stirling` is a public-route failure. |
| Public application routes | PARTIAL | Most respond; `stirling` is missing from the gateway HostSNI path and returns the Traefik default certificate/404 publicly. |
| Pi5 services | DRIFT | `librespeed` and `pgadmin` are declared active but have no Docker service/container. |

## Findings

### F1 — `speed.dungxbuif.com` is broken (high)

The catalog routes the hostname to `http://librespeed:80`. LAN and public probes
both return `502`. Pi5 `docker service ls` and `docker ps -a` contain no
`librespeed` runtime. `automation/policies/active-runtime.yaml` still declares
`librespeed` active, so this is runtime drift rather than a DNS failure.

### F2 — `pgadmin.dungxbuif.com` is broken on LAN (high)

The catalog routes the hostname to `http://pgadmin:80` with `lan-only`. LAN
probe returns `502`; public probe returns `404` as intended. Pi5 has no
`pgadmin` service/container, while `active-runtime.yaml` still declares it
active. Restore the app or explicitly retire the route/runtime policy.

### F3 — `stirling.dungxbuif.com` is public in the catalog but not admitted by the gateway (high)

LAN probe returns 200, while the public probe returns 404. The public TLS
certificate is `TRAEFIK DEFAULT CERT` rather than the wildcard certificate,
confirming that the VPS HostSNI allow-list is stale for this public hostname.
This is exactly the class of drift the new route-apply wrapper is intended to
reconcile; DNS already resolves correctly.

### F4 — `netbird-backend` health path is not a useful success signal (medium)

The route's `/api` probe returns 404 on both LAN and public paths, while the
NetBird gRPC and dashboard routes return 200. The service is reachable, but the
catalog health path likely needs a real endpoint or an explicit expected 404
contract; do not classify this observation as a service outage yet.

## Expected/non-breaking responses

- RustFS `cdn`/`storage` return 403 without credentials.
- Docker Registry and GitLab Registry return 401 without credentials.
- All private/retired public hostnames return 404.
- `mypocket`, GitLab, NetBird dashboard/gRPC, OCR, RelayHub, n8n, family,
  whiteboard, homepage, and Mezonhook returned successful responses.

## Recommended next actions

1. Decide whether to restore or retire `librespeed` and `pgadmin`; reconcile
   `active-runtime.yaml`, route catalog, and deployment inventory together.
2. Run the new code-driven route apply for the `stirling-pdf` route so the
   gateway public HostSNI set matches the catalog.
3. Replace `netbird-backend` `/api` with a verified health path or document the
   intentional 404 behavior.
