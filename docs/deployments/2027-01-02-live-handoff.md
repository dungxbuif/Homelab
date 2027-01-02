---
type: Deployment
title: "Homelab live checkpoint and continuation"
date: 2027-01-02
status: in-progress
---

# Homelab live checkpoint — 2027-01-02 04:00 UTC

This is the current operator handoff. Read the linked issue, MR, pipeline and receipt before applying a change. The timestamp is a snapshot, not a claim that an unfinished task has passed acceptance. Update this page after each accepted milestone or failed rollout. Never put credential values in this file.

## Fixed scope and release rules

- Orange Pi, secondary DNS and VLAN work are outside the current rollout. No new hardware is assumed. Pi5 remains the local network/edge node; VPS remains the public entry point.
- GitLab `homelab-ops` is the central deployment source. For an app release, the owner creates exactly one `prod-<semver>` tag from the app's current `main`; its Mac pipeline builds/tests/pushes an immutable digest and writes the digest to ops/main. The ops pipeline on protected runner ID 10 (`cd-production`) is the only normal production deployer. See [runner contract](../standards/ci-cd-runner-contract.md). Do not use Portainer or app-pipeline SSH to bypass it.
- 1Password holds human Login and recovery credentials. Infisical is the intended runtime secret source. Keep live local values until the corresponding app has passed deployment and rollback checks; credential cleanup is last. Never back up Redis (owner decision).

## Verified status and immediate action

| Work | Verified result | Remaining gate / next action |
| --- | --- | --- |
| Core identity | Permanent Keycloak master admin replaced the temporary admin; both Keycloak and Infisical admin Logins appear in the owner's 1Password Private vault. [Receipt](2027-01-02-keycloak-permanent-master-admin.md). | Keep break-glass access independent of app OIDC. |
| Infisical CE boundary, [#67](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/67) | Live Viewer scope canary proved same-project read and cross-project/write denial. Revocation behavior measured; explicit token revoke or identity disable is required for immediate cut-off. Production boundary apply receipt accepted: 13 projects, 7 reader identities, 13 memberships, 612 checks; synthetic values removed and test tokens revoked. Candidate source [!278](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/278) was merged into a candidate branch. | Independently read back live resources and merge **CE-only** source to ops/main. Real secret import and runtime projection remain disabled. Do not merge the old blocked branch wholesale. |
| Stopped app capture, [#68](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/68) | Four exact capture pipelines passed on runner ID 10: [Family #229](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/229), [RelayHub #230](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/230), [MyPocket #231](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/231), [Whiteboard #232](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/232); 13 stopped specs matched live metadata. Baseline MRs [!273](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/273) and [!276](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/276) merged. | Stage only the reviewed Family public route safely, then rerun its ops apply. Keep the other apps stopped until their own route/backend and secret checks pass. |
| Family apply | [Pipeline #233](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/233) started the exact pinned service; internal `/readyz` returned HTTP 200. Public `/readyz` returned Traefik 404 because the Family hostname was missing from live Pi5 and VPS route files. The job failed and restored the exact original stopped spec. | Route source work is being staged in `work/agy-family-route-stage-20270102`; no live route change accepted yet. Require compare-and-swap live-file checks, scoped rollback and public health before accepting a new apply. Also reconcile Whiteboard's stale source backend name with `devtool-frontend`. |
| App OIDC, [#34](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/34) | Five Keycloak clients prepared **disabled** for RelayHub, Family, MyPocket web/iOS and Whiteboard. Four confidential client secrets stored in 1Password; iOS is public PKCE. App-side dormant OIDC code is on app mains. Reviewed source [Draft !275](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/275); 78 tests and independent live client/1Password checks passed. | Keep clients disabled until each app's restored route, runtime secret projection, release and browser acceptance are ready. Merge docs [!67](https://gitlab.dungxbuif.com/dungxbuif/homelab/-/merge_requests/67) after review. |
| PostgreSQL 18.7, [#69](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/69) | Production remains PostgreSQL 17.12. Isolated PG17→18.7 rehearsal restored all 20 databases from encrypted off-host snapshot, checked owners, roles/extensions, `pg_upgrade --check`, PgBouncer and exporter; PASS. Script [!277](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/277) awaits review. | Do not cut over live PG. First prove isolated GitLab restore, confirm compatible GitLab upgrade path/client, then prepare quiesced cutover and rollback. |
| GitLab restore, [#50](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/50) | GitLab CE 18.11.14 is healthy. Daily backup resumed, four green sets through `20270102T020235Z`. Full encrypted Drive ciphertext readback SHA matched. This proves transfer integrity, **not decryption or restore**. | Locate/verify the age private key and run an isolated full restore. Current 1Password account lists five vaults but **no `Homelab-Recovery` vault or named GitLab age key item**, despite older docs claiming one. `op whoami` failure alone is not the blocker because desktop `op vault list` works. Do not say #50 is restored until receipt passes. Confirm VM120 SSH host key through trusted PVE path. |

## Infisical ↔ 1Password decision

Infisical's 1Password Secret Sync continuously sends an Infisical project environment/folder to a selected 1Password vault through a 1Password Connect server. Its optional initial import is not continuous two-master replication. A later Infisical sync can overwrite a value edited in 1Password. The current live instance has no 1Password app connection and no sync was enabled. Keep admin/bootstrap/recovery Logins in 1Password independently. If a recovery copy of selected runtime secrets is needed, test a dedicated non-Private vault, initial manual sync, collision policy, deletion disabled and restoration behavior before activation. [Infisical overview](https://infisical.com/docs/integrations/secret-syncs/overview) · [1Password sync](https://infisical.com/docs/integrations/secret-syncs/1password) · [1Password Connect](https://www.1password.dev/connect/manage-connect/).

## Exact continuation order

1. Finish Family route source review; make a bounded, reversible live route stage with checksums and verify hostname resolves to the expected stopped backend response. Then rerun the official ops Family apply and accept public `/readyz`, service spec/digest and rollback evidence.
2. Restore RelayHub, MyPocket and Whiteboard **one at a time** from their captured specs. Correct their routes/backend names before each apply. Keep each stopped on failure; record pipeline and live public/internal result.
3. Finish #67 live readback and CE-only merge. Import actual per-app secrets with project-scoped identity, then wire GitLab/Swarm runtime delivery. Verify each app can read only its own folder and that revoke works. The 1Password copy is recovery, not a second active writer.
4. After each restored app works without OIDC, enable that app's OIDC client, release its app code with the frozen source-tag contract, test owner Google login and rollback, then remove only that app's obsolete local credential copies. Do not bulk-delete local values.
5. Complete #50 isolated GitLab restore and GitLab compatibility upgrade before any live PostgreSQL 18.7 cutover. Keep backup and credential cleanup at the end, as requested by the owner.

## How to resume safely

- Read this note, [STATUS](../STATUS.md), the linked issue/MR and its most recent pipeline. Inspect live state before changing it; source branch or test PASS alone is not production acceptance.
- Source worktrees used in this session: `workspace/worktrees/homelab-ops-agy-family-route-20270102`, `workspace/worktrees/homelab-infisical-ce-production-boundary-20270102`; Agy route process log: `/private/tmp/agy-homelab-family-route-stage-20270102.stdout`. These local paths are ephemeral handoff aids; GitLab MR/issue and committed receipt are authoritative.
- On any failure, stop the specific rollout, preserve the receipt and captured spec, and use its exact rollback. Do not start all four apps simultaneously.
- After each accepted milestone update this page (timestamp, pipeline, live checks, rollback outcome), reconcile service/runbook docs, commit and push through a docs MR so another operator can continue from GitLab alone.
