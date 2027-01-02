---
type: Deployment
title: Four-App Keycloak OIDC Client Preparation and Ops Contract Alignment (#34)
date: 2027-01-02
status: clients-preprovisioned-disabled-ops-mr-opened
ops_branch: work/agy-oidc-rollout-20270102
ops_commit: f2fdc7607e1f0f75fdd31d3d863b51f51510ce41
ops_merge_request: https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/275
canonical_issuer: https://identity.dungxbuif.com/realms/dungxbuif
scope:
  - relayhub
  - my-family-tree
  - mypocket
  - devtool (whiteboard)
related_issues:
  - "homelab/homelab-ops#34"
  - "homelab/homelab-ops#68"
  - "homelab/homelab-ops#67"
---

# Four-App Keycloak OIDC Client Preparation & Ops Contract Alignment

## Independent review correction plan

Review of candidate `f2fdc76` found that the new MyPocket and Whiteboard
public OIDC configuration probes were only defined and unit-tested; release
verification did not call them. A release could therefore pass while the
public login button advertised a different enabled state, mobile readiness,
or Whiteboard connection from the declared runtime configuration. The
correction will invoke the probes during actual deploy/verify health gates,
compare MyPocket web/mobile readiness and Whiteboard's exact connection ID,
and cover the call paths with regressions. Whiteboard rollback to an older
image will retain its preexisting route probes, so an older recovery image
without the new config endpoint is still usable. This is an ops verification
change; no app API or public client configuration is changed.

Current independent coordination evidence: all four fresh protected captures
and baseline enrollments passed through ops !273/!276. Family apply #233
then failed its public route gate and restored the exact stopped baseline.
All four groups remain stopped pending route staging. The historical audit
and receipt below describe the earlier observation time; they do not override
the current #68 restoration record.

Independent correction receipt: both probes are now invoked by deploy and
verify health paths. MyPocket additionally compares strict web/mobile
readiness booleans and its native public client/redirect; Whiteboard compares
the exact configured connection ID and checks the dormant endpoint during
isolated rehearsal. Regression tests prove a wrong advertised state blocks
acceptance. The nine focused modules now pass **78 tests**.

A fresh read-only Admin API and 1Password inspection independently verified
all five live clients remain disabled, require PKCE `S256`, have exact
callbacks, disallow non-code grants, and have `fullScopeAllowed=false`.
All four confidential Keycloak secrets matched their `Homelab` recovery
items in memory; no value was printed. The public MyPocket iOS client has
no secret custody item, and canonical discovery returned HTTP 200. These
checks do not establish a live application login; app restores and OIDC
cutover remain open.

## 1. Pre-Implementation Live & Source Audit (2027-01-02)

### Live Keycloak `dungxbuif` Realm (Read-Only Admin API Verification)
- **Canonical Issuer:** `https://identity.dungxbuif.com/realms/dungxbuif` (`200 OK`, trusted TLS, PKCE `S256` advertised).
- **Realm Policy:** `enabled=true`, `registrationAllowed=false`, `duplicateEmailsAllowed=false`, `bruteForceProtected=true`, `sslRequired=external`.
- **Google Identity Provider:** `alias=google`, `providerId=google`, `enabled=true`, `trustEmail=false`, `storeToken=false`, `firstBrokerLoginFlowAlias=first-broker-login-deny-unlinked`, `pkceEnabled=true`, `pkceMethod=S256`, `defaultScope="openid profile email"`.
- **Owner Account:** `username=dungxbuif`, `id=6da5a411-ad19-4243-8af5-c282e28c41e4`, `enabled=true`, `emailVerified=true`, federated identity `["google"]`.
- **Existing Non-Builtin Clients:** `gitlab` (`enabled=true`), `grafana` (`enabled=true`).
- **Missing Live Clients:** `relayhub`, `family-tree`, `mypocket-web`, `mypocket-ios`, `whiteboard` do not yet exist in `dungxbuif`.

### Authoritative App Repo `main` Audit (Zero Email-Based Privileged Auto-Link Confirmed)

| App | Repo & `main` Head | OIDC App Code Status | Account Linking & Anti-Takeover Contract | Current Gaps in `homelab-ops/main` (`404e7d3`) |
| --- | --- | --- | --- | --- |
| **RelayHub** | `homelab/relayhub@70af33a3` (MR `!2` merged) | Ready, dormant by default. Confidential `relayhub`, PKCE `S256`, `RELAYHUB_OIDC_CLIENT_SECRET_FILE`, `RELAYHUB_OIDC_BINDINGS_FILE`. | Explicit JSON map `{"<keycloak-sub>":"<relayhub-user-uuid>"}` only; zero email auto-link, zero auto-provisioning; local password preserved. | `relayhub-oidc/` module and `relayhub_release.py` dual-mode contract exist; live disabled Keycloak client not yet provisioned. |
| **Family Tree** | `homelab/my-family-tree@f3ad501b` (MR `!2` merged) | Ready, dormant by default (`OIDC_ENABLED=false`). Confidential `family-tree`, PKCE `S256`, `OIDC_CLIENT_SECRET_FILE`, `DATABASE_URL_FILE`, additive migration `20270101000000_add_oidc_identities.sql`. | `utils/auth/oidc-flow.ts` queries ONLY explicit `(issuer, subject)` in `user_oidc_identities` (`oidc_unlinked` on miss); authenticated `/dashboard/account` link flow; local Super Admin password preserved. | Missing `swarm/platform/keycloak/family-tree-oidc/` client spec, post-bootstrap token-file provisioner, README, tests, and live disabled client. (`family_tree_release.py` `DATABASE_URL_FILE` migration is owned by `#67` MR `!226` — untouched here.) |
| **MyPocket** | `homelab/mypocket@3adde8ff` (MRs `!44`, `!45`, `!46` merged) | Ready, dormant by default (`OIDC_ENABLED=false`). Confidential Web (`mypocket-web`, `OIDC_CLIENT_SECRET_FILE` on API only) + Public iOS (`mypocket-ios`, PKCE `S256`, no secret), additive migration `000066_oidc_identities` (`MYPOCKET_MIGRATION_VERSION=66` aligned in CI), image smoke gate. | `backend/internal/usecase/oidc.go` `LoginWithOIDCClaims` queries ONLY `(issuer, subject)` (`403 OIDC_ACCOUNT_NOT_LINKED` on miss); explicit authenticated web/mobile linking; local password + Face ID preserved. | Missing `swarm/platform/keycloak/mypocket-oidc/` (both `mypocket-web` and `mypocket-ios`), provisioner, README, tests, live disabled clients, and `mypocket_release.py` OIDC topology/worker-isolation contract guard. |
| **Whiteboard (`devtool`)** | `homelab/devtool@157203a7` (MRs `!6`, `!7` merged) | Ready, dormant by default (`SSO_DEFAULT_CONNECTION_ID=""`, `SSO_ALLOW_AUTO_PROVISION=false`). Confidential `whiteboard`, PKCE `S256`, RS256/RFC9207 `iss`, `SSO_TRUSTED_PRIVATE_ISSUER_HOSTS=identity.dungxbuif.com`, native `userctl` encrypted DB reconciler + snapshot/verify/restore preserving `SSO_ENCRYPTION_KEY`. | `src/backend/internal/usecase/sso_ucase.go` denies email match (`ErrSSOEmailLinkDenied` / `409 SSO_LINK_REQUIRED`) and disables auto-provision by default; explicit `/api/v1/sso/link/begin`; local password + break-glass preserved. | Missing `swarm/platform/keycloak/whiteboard-oidc/` client spec, provisioner, README, tests, live disabled client, and `devtool_release.py` SSO env guard (`SSO_ALLOW_AUTO_PROVISION != true`) + `/api/v1/sso/config` probe helper. |

### External Concurrent Gates (Respected Strictly)
- **Issue `#68` (Stopped-App Capture/Apply):** All 4 app groups (`relayhub`, `my-family-tree`, `mypocket`, `devtool`) remain `0/0`. Clean-form protected `cd-production` capture, baseline enrollment, and baseline `apply` are still pending under `#68` (which owns shared Chrome). **No live app deployment, service scaling, or `prod-<semver>` release tag will be performed here.**
- **Issue `#67` (Infisical CE Scope/License):** Draft MR `!220` / `!270` still evaluating CE whole-project Viewer boundaries. **No edits to `automation/secret_migration/`, `family_tree_release.py`, `mypocket_runtime_secrets.py`, `environments/prod/mypocket-runtime-secrets.json`, or `automation/swarm/README.md`.**

---

## 2. Intended Technical Changes

### 2.1 `homelab-ops` Source Changes (Isolated Branch `work/agy-oidc-rollout-20270102`)
1. **New Least-Privilege Keycloak Client Preparation Modules** (following the exact `relayhub-oidc/` post-bootstrap-retirement `/run/secrets/keycloak_admin_token` contract — no password grant, allowlisted payload fields only, disabled by default, read-only check on existing match, fail-closed on drift/secret mismatch without rotating, zero secret values in output/errors):
   - `swarm/platform/keycloak/family-tree-oidc/{client.json,provision-client.py,README.md}`:
     - `clientId=family-tree`, confidential, `enabled=false`, PKCE `S256`, exact redirect `https://family.dungxbuif.com/api/auth/oidc/callback`, origin `https://family.dungxbuif.com`, `fullScopeAllowed=false`, scopes `["web-origins", "acr", "profile", "email"]`, all non-code grants disabled.
   - `swarm/platform/keycloak/mypocket-oidc/{client-web.json,client-ios.json,provision-client.py,README.md}`:
     - `clientId=mypocket-web`, confidential, `enabled=false`, PKCE `S256`, exact redirect `https://money.dungxbuif.com/api/v1/auth/oidc/callback`, origin `https://money.dungxbuif.com`, `fullScopeAllowed=false`, scopes `["web-origins", "acr", "profile", "email"]`, all non-code grants disabled.
     - `clientId=mypocket-ios`, public (`publicClient=true`, zero client secret), `enabled=false`, PKCE `S256`, exact redirect `mypocket://auth/oidc/callback`, `rootUrl=""`, `webOrigins=[]`, `fullScopeAllowed=false`, scopes `["acr", "profile", "email"]`, all non-code grants disabled.
   - `swarm/platform/keycloak/whiteboard-oidc/{client.json,provision-client.py,README.md}`:
     - `clientId=whiteboard`, confidential, `enabled=false`, PKCE `S256`, exact redirect `https://whiteboard.dungxbuif.com/api/v1/sso/callback`, origin `https://whiteboard.dungxbuif.com`, `fullScopeAllowed=false`, scopes `["web-origins", "acr", "profile", "email"]`, all non-code grants disabled.
2. **Post-Bootstrap Token Inventory & Guard Alignment:**
   - Register all 3 new `provision-client.py` helpers in `swarm/platform/keycloak/README.md` and `automation/tests/test_keycloak_admin_token.py`.
3. **Ops Release OIDC Guards (Zero Overlap with `#67`/`#68`):**
   - `automation/swarm/mypocket_release.py`: add `validate_oidc_contract(role, container)` invoked during `preflight()` — enforces zero `OIDC_*` env or OIDC secret mounts on `mypocket-worker`/`mypocket-web`, rejects inline `OIDC_CLIENT_SECRET`, rejects stale `sso.dungxbuif.com` issuer or non-canonical redirects, and validates dormant vs enrolled canonical `mypocket-web` (+ optional `mypocket-ios`) attachment.
   - `automation/swarm/devtool_release.py` & `automation/swarm/devtool_rehearsal.py`: add `validate_sso_env(backend_env)` invoked in `runtime_env()` — refuses `SSO_ALLOW_AUTO_PROVISION=true`, requires exact `SSO_CALLBACK_URL=https://whiteboard.dungxbuif.com/api/v1/sso/callback` when set, requires exact `SSO_TRUSTED_PRIVATE_ISSUER_HOSTS=identity.dungxbuif.com` when `SSO_DEFAULT_CONNECTION_ID` is set, validates `SSO_DEFAULT_CONNECTION_ID` UUID format; add `probe_sso_config()` helper for `/api/v1/sso/config`.

### 2.2 Live Keycloak `dungxbuif` Disabled Client Pre-Provisioning & 1Password Custody
- Generate 4 separate 256-bit cryptographically random secrets in memory (one per confidential client: `relayhub`, `family-tree`, `mypocket-web`, `whiteboard`; `mypocket-ios` is public and has no secret).
- Store each secret directly into 1Password `Homelab` vault via `op item create` (zero plaintext written to disk, logs, or Git), matching `#67`'s recovery item naming (and using dedicated `runtime - relayhub - keycloak-oidc-client-secret - prod` for RelayHub so DB/key custody is not collided):
  - `runtime - relayhub - keycloak-oidc-client-secret - prod`
  - `runtime - family-tree - keycloak-oidc-client-secret - prod`
  - `runtime - mypocket - keycloak-oidc-client-secret - prod`
  - `runtime - devtool - whiteboard-sso-provider-secret - prod`
- Run the exact reviewed `provision()` functions against live `https://identity.dungxbuif.com/realms/dungxbuif` using an ephemeral short-lived bearer token minted from the permanent master admin (discarded immediately after the run).
- All 5 clients are provisioned strictly **`enabled=false`** so live auth (`gitlab`, `grafana`, `google` IdP) is completely unaffected.

---

## 3. Verification & Rollback Plan

### Automated Offline Verification
- `python3.12 -m unittest automation/tests/test_keycloak_admin_token.py automation/tests/test_relayhub_client_preparation.py automation/tests/test_app_oidc_client_preparation.py automation/tests/test_mypocket_oidc_contract.py automation/tests/test_devtool_oidc_contract.py automation/tests/test_mypocket_release.py automation/tests/test_relayhub_release.py automation/tests/test_devtool_pgbouncer_routing.py -v`
- `bash automation/tests/test_no-secret-output.sh` and `bash automation/scripts/check-secrets.sh .`
- `git diff --check` and strict diff audit confirming zero `#67`/`#68` files modified.

### Live Read-Only Verification (Post-Provisioning)
- Independent read-only Keycloak Admin API inspection proving:
  - All 5 new clients exist in `dungxbuif` with `enabled=false`, exact redirect URIs, exact web origins, PKCE `S256`, `fullScopeAllowed=false`, disabled non-code grants, and zero secret values emitted.
  - Idempotent re-run of `provision()` returns `created=false` with zero write calls.
  - Existing `gitlab`, `grafana`, `google` IdP (`first-broker-login-deny-unlinked`), and owner user `dungxbuif` (`6da5a411-ad19-4243-8af5-c282e28c41e4`) are completely unchanged.
  - Public discovery `https://identity.dungxbuif.com/realms/dungxbuif/.well-known/openid-configuration` still returns `200 OK`.

### Rollback Plan
- **Git/Ops:** Revert or close the `homelab-ops` MR; no production service or CI schedule is changed.
- **Live Keycloak:** All 5 clients are `enabled=false` and unreferenced; delete each client by UUID via Admin API and archive the 4 1Password items (zero DB migration, zero impact on live `gitlab`/`grafana`/`google` auth).

---

## 4. Implementation & Live Evidence Receipt (2027-01-02)

### 4.1 `homelab-ops` Source & Test Evidence
- **Branch / Commit:** `work/agy-oidc-rollout-20270102` @ `f2fdc7607e1f0f75fdd31d3d863b51f51510ce41` (rebased cleanly onto `origin/main` `02d8422`, zero conflict with `#67` or `#68`).
- **Merge Request:** [homelab/homelab-ops!275](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/275).
- **Files Changed (18 files, +1,339 lines):**
  - `swarm/platform/keycloak/family-tree-oidc/{client.json,provision-client.py,README.md}`
  - `swarm/platform/keycloak/mypocket-oidc/{client-web.json,client-ios.json,provision-client.py,README.md}`
  - `swarm/platform/keycloak/whiteboard-oidc/{client.json,provision-client.py,README.md}`
  - `swarm/platform/keycloak/README.md` (helper inventory updated to 14 token-file helpers)
  - `automation/swarm/mypocket_release.py` (`validate_oidc_contract()`, `probe_oidc_config()`)
  - `automation/swarm/devtool_release.py` (`validate_sso_env()`) & `automation/swarm/devtool_rehearsal.py` (`probe_sso_config()`)
  - `automation/tests/test_keycloak_admin_token.py`, `test_app_oidc_client_preparation.py`, `test_mypocket_oidc_contract.py`, `test_devtool_oidc_contract.py`
- **Automated Verification (`python3.12`):**
  - 9 test modules (`test_keycloak_admin_token`, `test_relayhub_client_preparation`, `test_app_oidc_client_preparation`, `test_mypocket_oidc_contract`, `test_devtool_oidc_contract`, `test_mypocket_release`, `test_relayhub_release`, `test_devtool_pgbouncer_routing`, `test_restore_stopped_app`): **75/75 PASS** (`0.111s`).
  - `bash automation/tests/test_no-secret-output.sh`: **PASS**.
  - `bash automation/scripts/check-secrets.sh .`: **PASS**.
  - `git diff --check origin/main..HEAD`: **PASS**.

### 4.2 Live Keycloak `dungxbuif` Disabled Client & 1Password Custody Evidence
Provisioned strictly **`enabled=false`** against `https://identity.dungxbuif.com/realms/dungxbuif` using the exact reviewed `provision()` functions, followed by a second idempotent readback pass (`created=false`, constant-time secret match PASS) and independent Admin API + public discovery readback (`200 OK`, zero secret values printed):

| App / Client ID | Keycloak Client UUID (`dungxbuif`) | Type / PKCE | `enabled` | Exact Redirect URI | 1Password Custody (`Homelab` Vault) |
| --- | --- | --- | --- | --- | --- |
| **RelayHub** (`relayhub`) | `da5b1db8-a80e-4e95-8e0f-cfb96b379589` | Confidential / `S256` | `false` | `https://relayhub.dungxbuif.com/api/v1/admin/oidc/callback` | `y5uulyknyh7427v37m5e53tf2a` (`runtime - relayhub - keycloak-oidc-client-secret - prod`) |
| **Family Tree** (`family-tree`) | `4654e2da-6ec7-4140-ad9c-81a482212f2e` | Confidential / `S256` | `false` | `https://family.dungxbuif.com/api/auth/oidc/callback` | `wbxe7tqm6bextsc3p7tcfgjoae` (`runtime - family-tree - keycloak-oidc-client-secret - prod`) |
| **MyPocket Web** (`mypocket-web`) | `2fd98c16-df8f-4953-84eb-723197434915` | Confidential / `S256` | `false` | `https://money.dungxbuif.com/api/v1/auth/oidc/callback` | `wyjoacwmfi4y2ylg45g3wtiqii` (`runtime - mypocket - keycloak-oidc-client-secret - prod`) |
| **MyPocket iOS** (`mypocket-ios`) | `3f351ee4-a53f-49cf-bcd6-daab57a69bcc` | Public / `S256` (no secret) | `false` | `mypocket://auth/oidc/callback` | N/A (public native client; zero secret) |
| **Whiteboard** (`whiteboard`) | `e12c3c9f-4d5e-43d7-a95f-439f9bb51b72` | Confidential / `S256` | `false` | `https://whiteboard.dungxbuif.com/api/v1/sso/callback` | `imxf4qoyh5kyawwzl3ph5uetwe` (`runtime - devtool - whiteboard-sso-provider-secret - prod`) |

- **Unchanged Live Identity Controls Confirmed:** `gitlab` (`554c6dcd-7458-4848-a268-690a33b379ff`, `enabled=true`), `grafana` (`868689dc-5a81-40bb-a0e4-02041a74a35e`, `enabled=true`), Google IdP (`first-broker-login-deny-unlinked`, `trustEmail=false`, `pkceMethod=S256`), and owner user `dungxbuif` (`6da5a411-ad19-4243-8af5-c282e28c41e4`, `emailVerified=true`, `federatedIdentityProviders=["google"]`).

### 4.3 Exact Remaining Gates Before Live App OIDC Cutover
1. **#68 Stopped-App Baseline Capture & Apply (Blocking Live App Deploy):**
   - `my-family-tree`: captured at pipeline `#229` / merged `!273` (`02d8422`); protected `apply` still pending (`0/0`).
   - `relayhub`, `mypocket`, `devtool`: fresh `cd-production` protected-web capture, baseline enrollment, and `apply` still pending (`0/0`).
2. **#67 Infisical CE Scope & Runtime Secret Projection (Blocking Secret Cutover):**
   - Exact-instance CE whole-project Viewer positive/negative scope and write-denial proofs before projecting the 4 custodied 1Password client secrets via Infisical into Swarm (`relayhub_keycloak_oidc_client_secret_v<N>`, `family_tree_oidc_client_secret_v<N>`, `mypocket_oidc_client_secret_v<N>`, and native `userctl` encrypted Whiteboard DB row preserving `SSO_ENCRYPTION_KEY`).
3. **Frozen Single-Tag Source Releases (One App at a Time):**
   - After `#68` baseline `apply` and `#67` projection are green for an app, owner creates one `prod-<semver>` tag on app `main` -> Mac `ci-build` digest -> direct `homelab-ops/main` promotion -> internal `<app>-prod-<semver>` -> VM100 `cd-production` validate/migrate/deploy/verify/rollback.
4. **Browser-Only Acceptance Gate (Shared Chrome Owned by #68 Worker):**
   - Enable the app's Keycloak client, verify unlinked rejection (no email auto-link, no duplicate account), perform explicit authenticated owner account linking (or RelayHub subject binding JSON with `sub=6da5a411-ad19-4243-8af5-c282e28c41e4`), verify Google -> Keycloak login + DB readback + local break-glass login + rollback receipt.
