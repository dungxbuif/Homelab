# Infisical CE project boundary and revocation canary

Status: exact-instance synthetic canary passed; production CE reconciler,
13-project/7-reader rollout and real secret migration remain pending.

## Decision and preimplementation contract

The owner may serve commercial customers, so the non-commercial Homelab
license is excluded. Use CE built-in project Viewer roles, with one reader
assigned to each whole project. Every current or future environment, folder,
import and secret inside a project shares that reader's trust boundary.
Folder/environment names organize content and provide no isolation.

Before implementation, `automation/secret_migration/CE_CANARY.md` recorded a
synthetic two-project/one-reader plan, explicit owner witnesses, read and write
boundary probes, membership readback and resource cleanup. The canary uses
verified TLS, rejects redirects, keeps credentials and values in memory, and
writes only IDs/status/boolean receipts. Runtime projection remains disabled.

## Exact running instance

- Canonical URL: `https://secrets.dungxbuif.com`.
- Running service on VM100: `infisical_server`, image
  `infisical/infisical:v0.167.32`, replicas `1/1` at inspection.
- Owner authenticated from the existing `Private` Login and selected
  organization `be225c5a-fb3f-4616-85e0-a8f29949e442` (`Homelab`).
- The created identity used organization role `no-access`, Universal Auth
  token TTL/maxTTL `600` seconds and only one built-in permanent `viewer`
  project membership. Both memberships were read back from the actual API.

## Results

Final run: `2027-01-02T03:40:28Z`, prefix `ce-canary-06d9bc90ca`.
The two project IDs were `cec22014-5b41-4ca2-a1c1-dbc7d2fcbbab` and
`fb74d5b0-c5d8-4c7a-bdef-facb9b8e5aa0`; the identity ID was
`9b58aa76-1e04-4b9e-a130-59223bc238c5`. These resources were synthetic
and are now deleted.

| Check | Live result |
| --- | --- |
| Assigned project root, sibling folder and dev environment reads | 3 × HTTP 200; values equal owner witnesses |
| Other project's root, sibling folder and dev environment reads | 3 × HTTP 403; owner proved targets existed |
| Assigned-project create/update/delete across all 3 locations | 9 × HTTP 403; owner confirmed original values/existence unchanged |
| Membership role readback | Exactly one built-in non-temporary Viewer, no custom role |
| Organization role readback | No Access |
| Explicit token revoke | Next secret read HTTP 401 |
| Disable identity | Next secret read HTTP 401; new Universal Auth token issuance HTTP 401 |
| Reenable identity before final quiescence | Unrevoked old token became readable again; disable is not rotation |
| Reusable quiescence gate | Disable readback, old-token denial, issuance denial, explicit revoke and final denial all passed; old identity remained disabled |
| Cleanup | Identity and both projects deleted with HTTP 200; list readbacks proved absence and preservation of preexisting resources |

The first strict canary deliberately rejected immediate membership revocation:
the old token still returned 200. A bounded repeat measured 200 at 0.060,
2.127, 4.202, 6.263 and 8.334 seconds after detach, then 403 at 10.419
seconds. This matches the exact version's 10-second ActorGrantsCache marker
TTL. Do not treat membership deletion alone as immediate revocation.
A prior independent canary also deleted an enabled identity holding a valid,
unrevoked token; its next read returned 401.

## Enforced control-plane rule

`ce_revocation.quiesce_identity` requires a real owner existence witness and
an active controller-held token. It disables the exact identity, reads back
`isDisabled=true`, proves old-token denial and token-issuance denial, revokes
controller-held tokens, and proves denial again. It never reenables the old
identity and never enables runtime migration execution. Any failed step leaves
the gate unaccepted; a disable response without matching readback fails.

For a future scope replacement, first quiesce the old identity. Create a
replacement identity with its intended project memberships, prove the entire
positive/negative and write-denial matrix, and only then project production
secrets. Delete the retired identity after acceptance. This avoids both the
membership-cache lag and old-token revival after reenable. Unknown old tokens
remain blocked because the retired identity stays disabled.

## Source, verification and remaining work

Source MR [ops !274](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/274),
based on the separate CE candidate in
[ops !270](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/270).
Thirteen focused CE/canary/quiescence tests pass and `git diff --check` passes.
Tests reject unexpected reads/writes, missing owner witnesses, empty token
evidence, failed disabled-state readback and failed cleanup. Full value-free
operator receipts are at `/private/tmp/infisical-ce-canary-final-20270102.json`
and `/private/tmp/infisical-ce-canary-disable-20270102.json`.

Issue [#67](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/issues/67)
remains open for a supported CE membership reconciler, a production canary
matrix for all 13 projects and seven readers, and integration with migration
acceptance. The legacy folder/environment scoped engine in Draft !220 remains
blocked. No production secret values were imported or projected, no application
was restarted, and no local credential was removed in this work.

This private Markdown record is both human and agent readable. No public app
documentation changes are needed because application behavior did not change.

References:
[built-in roles and project boundaries](https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls),
[exact-version permission cache](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/domains/platform/access-control/ce/data-access/actor-grants-cache.ts),
[exact-version project membership API](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/server/routes/v2/deprecated-identity-project-router.ts).
