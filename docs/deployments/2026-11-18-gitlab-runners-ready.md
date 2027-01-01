# GitLab runner pool bootstrap receipt — 2026-11-18

## Status

`foundation-ready-for-app-ci`

The clean GitLab instance now has the two runner classes required by the
frozen release contract. Role aliases are active and the first three app
projects have protected CI variables and ops-push tokens.

## Runner inventory

| Runner | Scope | Protected tag | Executor | Capacity | Network boundary |
|---|---|---|---|---:|---|
| `homelab-ci-build` | group `homelab` | `ci-build` | Docker | 3 | GitLab and registry pinned to `10.10.0.5` |
| `homelab-cd-production` | project `homelab/homelab-ops` | `cd-production` | Docker on VM100 | 1 | GitLab and registry pinned to `10.10.0.5` |

Both runners were verified against the rebuilt GitLab instance. The build
runner now has three concurrent slots. The VM100
runner is locked to the ops project and restricted to protected refs.

## Credential storage

Runner registration tokens are stored as masked credentials in the single
`Homelab Secret` 1Password vault:

- `credential - gitlab - runner - ci-build - shared`
- `credential - gitlab - runner - cd-production - shared`

Only metadata belongs in this receipt; token values must never be committed,
printed, or copied into project variables. Local runner configuration is
0600 / Docker-volume scoped and is recovery-only.

## Verification evidence

- Mac runner container is running and `gitlab-runner verify` reports the
  `homelab-ci-build` runner valid.
- VM100 runner container is running and `gitlab-runner verify` reports the
  `homelab-cd-production` runner valid.
- Mac and VM100 resolve `gitlab.dungxbuif.com` and
  `registry-gitlab.dungxbuif.com` to the LAN address `10.10.0.5`.
- Registry route is LAN-only on Pi5; the public gateway no longer publishes
  the registry HostSNI route.

## Current next step

Run the first protected `homepage` release only after the live runner and
registry smoke reports a passing job. Do not configure a second manual
delivery tag, Portainer delivery, SSH delivery, or a bare `CI_COMMIT_TAG`
shared-ops rule.
