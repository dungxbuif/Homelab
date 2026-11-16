---
type: DeploymentReceipt
title: Batdongsan break-glass restore
date: 2026-11-09
status: restored
---

# Batdongsan break-glass restore — 2026-11-09

## Why this exception exists

The BDS Cloudflare tunnel had zero replicas and the VM100 runtime had no
`bds-app` or `bds-cloudflared` container. The owner requested an urgent manual
recovery while the normal CI/CD enrollment is still absent. This is a
break-glass recovery record, not a new normal delivery path.

## Recovery evidence

- Source: `bds-ngoctinh` `origin/production`, commit `9196828`.
- Database: Pi5 PostgreSQL `bds_prod` through `pgbouncer:6432`; build-time
  query access was verified and returned 31 listings.
- Fresh SQL backup: `/home/ubuntu/bds-recovery/bds_prod_20261109.sql` on VM100;
  SHA-256 is recorded beside the file.
- Image: `registry.dungxbuif.com/homelab/bds-app:restore-20261109-9196828`
  (digest `sha256:b2ca4f753f9935f2eb2ed93bcc9703909bc00c94df227a725e4dd6a0eed4e388`).
- Runtime: VM100 containers `bds-app` and `bds-cloudflared`, both with
  `restart: unless-stopped`.
- Networks: app on `homelab-net` and `bds-tunnel-net`; connector only on
  `bds-tunnel-net` and routes to `http://bds-app:3000`.
- Verification: public `/` returned HTTP 200 and `/api/health` returned HTTP
  200 after four Cloudflare tunnel connections registered.

## Map navigation hotfix

The first restored image exposed an existing client-side navigation bug: the
map component manually called Leaflet `map.remove()` during unmount while
React Leaflet also owned cleanup, causing a double-remove crash when leaving
`/ban-do`. Marker rendering also relied on a `window.L` global that was never
guaranteed. Hotfix commit `3094a43` removes the duplicate lifecycle cleanup,
uses the React Leaflet client tree and direct `divIcon` markers, and adds
resize cleanup. The replacement image is
`registry.dungxbuif.com/homelab/bds-app:restore-20261109-mapfix-3094a43`
(digest `sha256:12b273cd12d1bdb4011d35c36bf8d0204f50cd7387443b76810596a048b6bb3e`).
After restart, `/`, `/ban-do` and `/api/health` each returned HTTP 200.

## Secret handling

The tunnel token is stored only in the mode-600 runtime env file on VM100 at
`/home/ubuntu/bds-recovery/bds-runtime.env`. It is intentionally not copied
into Git, this document, or any public documentation.

## Follow-up

The next normal release should move BDS into the lab CI/CD contract: build on
the Mac runner, push an immutable registry digest, and deploy through the
protected VM100 delivery runner. The UAT redesign must use an isolated
database, runtime env and Cloudflare tunnel; it must not reuse `bds_prod` or
the production tunnel.
