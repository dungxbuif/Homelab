# Infisical CE project boundary and revocation canary

Status: exact-instance canary and the production 13-project/seven-reader
boundary passed. Real secret import, runtime projection and local credential
cleanup remain pending and disabled.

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

The later production rollout and independent readback are recorded below.
Integration with migration acceptance remains pending. The legacy
folder/environment scoped engine in Draft !220 remains blocked. No production
secret values were imported or projected, no application was restarted, and no
local credential was removed in this work.

## Production rollout and independent acceptance

The reviewed create-only adapter in
[ops !278](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/278)
was applied from `2027-01-02T03:54:17Z` to `03:56:30Z` with exact plan digest
`78f54fdf756e6dd350db3cf6bf6349e7c3be9eebd96ea42b418dd22033a3858d`.
The CLI required the live service image to match
`infisical/infisical:v0.167.32@sha256:d557edb65d346e072f7ce5e75692a60482438dd9d11b9398c3d6be6c5c470336`.

All 13 production projects were created with delete protection. Seven machine
identities were created disabled with organization No Access. Each newly issued
Universal Auth credential was stored directly over stdin in a concealed
1Password `Homelab` API Credential item and read back in memory before the
reader was enabled. The sole intended Viewer membership per project was
audited before and after the synthetic matrix.

Sixty-one synthetic targets covered every intended root/folder and a temporary
second environment in every project. Across all seven readers, **427 read
checks** and **183 create/update/delete denials** passed, with owner existence
and unchanged-value witnesses. Two exact membership audits bring the receipt
to **612 passed checks**. Synthetic keys and temporary environments were
removed; every controller test token was revoked and its next read denied.

A separate owner API readback then confirmed all 13 project IDs and delete
protection, exactly one intended Viewer per project, seven enabled Universal
Auth identities with org No Access, temporary environments absent and all 48
intended root/folder locations empty. Metadata listing confirmed every recovery
item exists in the `Homelab` vault. These readers can authenticate later, but
they currently hold no production application values.

| Operational reader | Infisical identity ID | 1Password Homelab recovery item ID |
| --- | --- | --- |
| `mi-gitlab-ci-sync-reader` | `3b915492-002c-4092-9096-db64850314b2` | `sr2cf4spdvu652d6ai4skc2i6u` |
| `mi-mac-workstation-reader` | `ef0e207a-e0b9-4205-91f1-96e1ff2bd38d` | `lqiuobpvp5reppqh2p6d44goza` |
| `mi-ops-platform-core-reader` | `6ee48f3c-edfc-4200-9ef2-4dcb295d6562` | `ru4o623xgwket3armjykmrr7n4` |
| `mi-ops-swarm-apps-reader` | `4c3eb5f7-e8e0-4e00-b401-244e72e434ef` | `gknv7u5yacexnwlvjukpsapiwu` |
| `mi-pi5-infra-materializer` | `ee8230de-0fae-48d2-8f4e-b4310ad1bfd0` | `cwcdeabgrm2xnfxuzujezden2q` |
| `mi-vm110-dbops-reader` | `73b9ac17-1992-4b95-9271-45e8efac9f0b` | `2wgbsvdr2o2svbbc56wfgqit3y` |
| `mi-vps-gateway-materializer` | `2e2c4c9d-fd8b-4d4b-934e-20a6e91f6603` | `q2nxg537k5iynjlxldagnqspfq` |

Each recovery title is `automation - infisical - <reader> - prod`; its concealed
field `credential` contains the Universal Auth bundle. Applications and agents
must not call 1Password at runtime. Human administrator Logins remain in
`Private`, separate from these machine recovery items.

The [full value-free production receipt](evidence/2027-01-02-infisical-ce-production-boundary.json)
contains all project IDs, recovery references and individual checks. Its SHA-256
is `c085182e7b35b414302c32453a0990c3174b946f0652933ea9ce075e68a5f914`.
The source was extracted into an independent CE-only main MR
[ops !279](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/279)
without the blocked legacy migration engine. Nineteen focused tests pass,
including an assertion that extraction preserves the exact live plan digest.

Next: integrate this CE boundary into the reviewed per-consumer import and
projection path. A live boundary receipt alone must not unlock the legacy
folder-scoped engine or trigger local cleanup.

This private Markdown record is both human and agent readable. No public app
documentation changes are needed because application behavior did not change.

References:
[built-in roles and project boundaries](https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls),
[exact-version permission cache](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/domains/platform/access-control/ce/data-access/actor-grants-cache.ts),
[exact-version project membership API](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/server/routes/v2/deprecated-identity-project-router.ts).
