# GitLab 18.11.14 security upgrade — 2026-11-05

## Decision

Upgrade the live single-node Swarm service `gitlab_gitlab` from
`gitlab/gitlab-ce:18.11.11-ce.0` to `gitlab/gitlab-ce:18.11.14-ce.0`.
The current instance is reachable through the public VPS tunnel as well as the
LAN route, so this is an urgent security patch rather than a feature upgrade.

## Security impact

GitLab's 2026-10-29 patch release identifies CVE-2026-111943: GitLab removes
trust for compromised eMudhra intermediate CA certificates. GitLab versions
before 18.11.14 are affected. The release also carries the 18.11.13 critical
security fixes, including the CVSS 10.0 unauthenticated regular-expression
compiler RCE fixed in 18.11.13. The live 18.11.11 service is therefore behind
both security patch levels.

The patch does not change application data, repository URLs, registry paths,
or tunnel endpoints. It replaces the immutable GitLab image and reruns
Omnibus initialization against the existing bind-mounted state.

## Preflight evidence

- Live image before change: `gitlab/gitlab-ce:18.11.11-ce.0`.
- Live task: one healthy Swarm replica on VM120 (`10.10.0.33`, node `gitlab`).
- Public HTTPS sign-in probe: HTTP 200.
- LAN HTTPS sign-in probe through Pi5: HTTP 200.
- Latest verified backup set before upgrade: `20261105T020130Z`, GitLab
  18.11.11, 38 repositories, encrypted native/config archives, checksums
  present, backup and sweep units successful.
- GitLab Runner image is `alpine-v19.5.2`, already newer than the security
  release's required Runner 19.5.1.
- No self-hosted GitLab AI Gateway service is present in Swarm.

## Expected operational impact

This is a single-node upgrade. GitLab is expected to be unavailable while the
old task stops, the 18.11.14 image starts, and Omnibus checks complete. Keep a
maintenance window of roughly 10–20 minutes, with longer time allowed for
reconfigure or database checks. GitLab's release notes explicitly warn that
single-node installations have downtime for this patch.

CI jobs, pushes, web sign-in, registry requests, and SSH clones are paused only
during that window. The persistent bind mounts and Swarm service name remain
unchanged. The old image digest is retained as the rollback target until
post-upgrade verification passes.

## Verification and rollback

After convergence, verify the service image/version, Swarm health, GitLab
readiness and sign-in endpoints through both Pi5 and VPS paths, then run
`gitlab:check` and `gitlab:doctor:secrets`. If the new task fails health or
readiness, pause the update and restore the previous immutable image
`gitlab/gitlab-ce:18.11.11-ce.0`; do not downgrade after migrations without
restoring the matching backup.

The backup runner's expected-version guard must be updated to 18.11.14 before
the next scheduled backup. No secret values belong in this note.

## Execution record

- The first 18.11.14 task reached Omnibus migration/reconfigure but was killed
  by the inherited image healthcheck (`502`, exit `137`) before web readiness;
  Swarm automatically rolled back to 18.11.11. No data or migration failure
  was observed.
- Mitigation: set the service healthcheck start period to `15m` so the health
  check does not race the one-time Omnibus initialization.
- Retry completed successfully on 2026-11-05 13:40 UTC. The active service is
  `gitlab/gitlab-ce:18.11.14-ce.0@sha256:bbfd0b2d484574ffd18fa71aa5023df39cb0c5e99f50f121ec68af52cb60dac8`.
- Final checks: container `running/healthy`; `gitlab:doctor:secrets` passed;
  `gitlab:check SANITIZE=true` reported all migrations/configuration/storage
  checks healthy; background migration status returned `Database: main`;
  backup and sweep units both remain successful; expected backup version is
  `18.11.14`.
- External sign-in probes after convergence returned HTTP 200 through both
  LAN/Pi5 and public VPS routes; container-local `/-/readiness` and `/-/health`
  both returned HTTP 200. The public proxy does not expose `/-/readiness` and
  returns 404 for that health path, without affecting sign-in. The observed
  maintenance impact was approximately 15 minutes including the automatic
  rollback and successful retry.

The direct Swarm update was an emergency security action because the current
catalog still marks this legacy GitLab service `deployable: false`; future
patches should be reconciled into the normal homelab-ops GitOps deployment
path before release.
