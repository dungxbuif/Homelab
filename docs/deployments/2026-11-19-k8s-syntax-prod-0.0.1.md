# K8s Syntax `prod-0.0.1` first GitOps release

Status: complete

The app pipeline built and published the immutable image from source commit
`43ddb726bb585b6cafcc994dca73fc665c8cc30d`, updated `homelab-ops/main`, and
created the protected `k8s-syntax-prod-0.0.1` receipt.

Ops validation and deployment succeeded. Initial external verification failed
because the VM100 runner resolved `k8s-syntax.dungxbuif.com` to the public VPS
(`103.82.21.202`) instead of the Pi5 LAN edge (`10.10.0.5`) and therefore
received `TRAEFIK DEFAULT CERT`. The application rollout itself was healthy.

Repair the runner DNS boundary, retry the existing verification job, then
record the desired/live digest and both endpoint results. Do not create a
second source tag or rebuild the image.

## Checklist

- [x] Source `prod-0.0.1` is protected and points at app `main`.
- [x] App pipeline `28` succeeded on `homelab-ci-build`.
- [x] Receipt `k8s-syntax-prod-0.0.1` is protected.
- [x] Ops validate and deploy jobs succeeded on `homelab-cd-production`.
- [x] Deploy runner job containers use the LAN DNS resolver.
- [x] Desired and live image digests match at
  `sha256:ab843f17558bad531d371e62d3f7585de54de0da190c1c3ecb54b6c10fc36752`.
- [x] `/healthz` returns `ok` and `/readyz` returns
  `{"ok":true,"questions":1228}` over the production route.

Ops pipeline `30` completed after retrying only verification as job `80`; the
existing deployed artifact and receipt were reused. Migration remained disabled
for this release.
