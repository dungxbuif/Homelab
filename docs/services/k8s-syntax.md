# K8s Syntax

## Private domain configuration — 2026-11-01

Desired exposure: private. Domain: `k8s-syntax.dungxbuif.com`.
Runtime: VM100, Linux amd64, service `k8s-syntax`, persistent volume
`k8s-syntax-data`. Backend: `http://tasks.k8s-syntax:80`; readiness: `/readyz`.

The executable configuration is in `homelab-ops/automation/routes/catalog.yml`.
It uses `exposure: lan`, the existing renderer's private allowlist profile,
which adds `lan-only`. The renderer does not yet support `private` as an enum.
Allowed source CIDRs are 10.10.0.0/24, 10.66.66.0/24 and 10.0.0.0/24.
NetBird source addressing must be verified before claiming peer access works.

Configuration only: live domain publication has not been changed by this work.
The owner requests agent-run domain apply separately. Apply must remove public
VPS HostSNI access and publish the private Pi5 router, then verify denial from
the internet and access from permitted networks. Existing wildcard DNS stays.

Use this route entry as the configuration example for subsequent private apps.
The operational guide is `homelab-ops/docs/standards/private-service-routes.md`;
the lab routing standard remains [Domain Routing](../standards/domain-routing.md).
