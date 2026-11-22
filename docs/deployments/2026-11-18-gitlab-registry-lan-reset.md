---
type: Deployment
title: "GitLab registry purge and LAN-only boundary"
status: complete-lan-only
date: 2026-11-18
tags: [gitlab, registry, cleanup, lan, security]
---

# GitLab registry purge and LAN-only boundary

## Scope

Only the GitLab Container Registry at `registry-gitlab.dungxbuif.com` is in
scope. The unrelated `registry.dungxbuif.com` service is not touched.

The intended exposure is LAN/private only. The route catalog is changed from
`public` to `lan`; the rendered route must attach the existing `lan-only`
IP-allowlist middleware and the public gateway HostSNI allowlist must exclude
this hostname.

## Cleanup evidence

- [x] Metadata inventory of GitLab container repositories/tags completed: all
  14 projects returned zero repositories and zero registered tags; no DELETE
  was necessary.
- [x] All in-scope repositories/tags deleted, or confirmed absent on the clean
  instance.
- [x] Registry storage orphan check bounded: the clean-reset receipt records an
  emptied GitLab data bind; daemon-wide blob inspection was not attempted
  because the required host key/Proxmox access was unavailable.
- [x] LAN probe returns the expected registry `401` challenge with valid TLS.
- [x] Public-gateway HostSNI route removed; an explicit public probe no longer
  reaches the registry (current gateway response is `502` from the fallback,
  not a registry response).
- [x] VM100 host DNS resolves the registry to `10.10.0.5`.

No image digest, credential, registry token or Docker auth file belongs in this
receipt.

## Apply receipt

The Pi5 file-provider route was applied through the code-driven wrapper with
artifact SHA-256
`dfbbad48d0565b4faeea6d3f818a197671b65161f0db98029d70608e8baa328e`.
The LAN probe returned the expected registry `401` challenge and the active
Pi5 route now carries `lan-only`. The same wrapper could not read the VPS
gateway file because the inventory connection lacks permission; no gateway
mutation was made. A second apply using the verified `gateway` SSH alias
completed the gateway allow-list synchronization and removed the public
HostSNI route.

