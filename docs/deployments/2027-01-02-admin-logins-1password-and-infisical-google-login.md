---
type: Deployment
title: "Admin logins in 1Password (Keycloak master + Infisical superAdmin) and Infisical CE direct Google login"
date: 2027-01-02
status: verified-live
owner: admin-logins-and-infisical-google-login
tags: [keycloak, infisical, 1password, google-oauth, admin-access, recovery, security]
---

# Admin Logins in 1Password & Infisical CE Direct Google Login (2027-01-02)

> **Before-change plan & security decision record.** Written prior to any live
> mutation per `AGENTS.md`. Reconciled with live verification evidence after
> execution. Zero secret values appear in this document, Git, logs, or chat.

## 1. Intended Behavior

1. **Keycloak master admin (`homelab-admin`, realm `master`):**
   - Verify the existing live master admin account on
     `https://identity.dungxbuif.com/admin/master/console/` (`homelab-admin`,
     user ID `b3b54c76-cb59-440b-84a6-a1d3ac71020a`, sole user in realm
     `master`). Never create a duplicate master admin.
   - Recover the authoritative current password in-memory from Swarm secret
     `keycloak_bootstrap_password_v1` mounted at
     `/run/secrets/keycloak_bootstrap_password` inside `identity_keycloak` on
     `vm100`, and create/update a clearly named 1Password `LOGIN` item for
     `https://identity.dungxbuif.com/admin/master/console/` with username
     `homelab-admin`.
   - Verify a live authenticated master Admin API request using the password
     read back from 1Password (`POST /realms/master/protocol/openid-connect/token`
     and `GET /admin/realms/master/users`), plus interactive master-console
     login in Chrome where feasible without printing secrets.
2. **Infisical sole superAdmin local recovery (`https://secrets.dungxbuif.com/login/admin`):**
   - Verify the existing authoritative password from
     `pi5:~/.local/share/homelab-bootstrap/infisical-bootstrap.json`
     (`admin_email: dungxbuif@gmail.com`) live against
     `POST https://secrets.dungxbuif.com/api/v3/auth/login` without modifying
     `users.hashedPassword` or any encryption key (`encryptionVersion = 2`,
     `passwordHashSha256 = 37409c9eb38baa138b066b6469592bccb055187d2b2a02f498986d4373d255fc`).
   - Store the live-verified credential in a clearly named 1Password `LOGIN`
     item for `https://secrets.dungxbuif.com/login/admin`.
   - Preserve user ID (`2801df03-a3a5-4fb0-8c3d-c465ea30092a`), `Homelab`
     organization (`be225c5a-fb3f-4616-85e0-a8f29949e442`, `homelab-sm-sv`),
     all 4 projects, secret readback, and local `/login/admin` recovery path.
3. **Infisical CE direct native Google sign-in (`dungbui.dungbui.00@gmail.com`):**
   - Create a **dedicated fresh Google OAuth 2.0 Web client** in GCP project
     `homelab-backup-488616` (`Infisical Homelab Secrets`, authorized redirect
     URI `https://secrets.dungxbuif.com/api/v1/sso/google`, authorized origin
     `https://secrets.dungxbuif.com`). Never reuse Keycloak, Drive/rclone, or
     any previously leaked/deleted Google OAuth client. Never use Keycloak OIDC
     for Infisical CE.
   - Store the new Google OAuth client ID and secret directly in 1Password via
     stdin JSON template (never printing or snapshotting the client secret).
   - Apply the owner- and Codex-approved **guarded Option A alias** from
     `homelab-ops` MR `!221` (`a848545`), binding existing owner
     `2801df03-a3a5-4fb0-8c3d-c465ea30092a` to the independently verified
     21-digit numeric Google `sub` from Keycloak realm `dungxbuif`
     (`subSha256 = df3141b74cef2c5f9420193007f9ae2cd257326c567ed006b2f77e67ce9634bf`).
   - Provision `infisical_google_oauth_client_id_v1` and
     `infisical_google_oauth_client_secret_v1` via stdin and deploy
     `infisical_entrypoint_google_b0da616083e0` onto `infisical_server` via
     `manage_google_login.py`.
   - Complete interactive browser Google login as `dungbui.dungbui.00@gmail.com`
     at `https://secrets.dungxbuif.com/login`, update the Infisical local admin
     1Password item username from `dungxbuif@gmail.com` to
     `dungbui.dungbui.00@gmail.com` in the same cutover window, and re-verify
     both Google login, existing org/projects/secret readback, and local
     `/login/admin` break-glass login.

## 2. Security Decisions

- **Zero secret disclosure:** Secret bytes are transferred exclusively in memory
  or stdin pipes (`docker secret create ... -`, `op item create --template -`),
  never printed to stdout/stderr/chat/logs/Git/artifacts, and never passed in
  CLI argv or browser tool arguments. When downloading the GCP OAuth JSON file,
  the modal is not snapshotted/screenshotted and the downloaded file is unlinked
  immediately in a `finally:` block after verified 1Password import.
- **No password hash or encryption key mutation:** Infisical `users.hashedPassword`
  (`37409c9eb38baa138b066b6469592bccb055187d2b2a02f498986d4373d255fc`),
  `user_encryption_keys.encryptionVersion = 2`, and the 5 existing Infisical
  Swarm secrets remain untouched.
- **Anti-duplicate & fail-closed guarantees:** `super_admin.allowSignUp` stays
  `false`, `users` stays `1`, `organizations` stays `1` (`homelab-sm-sv`),
  Keycloak realm `master` stays `1` user (`homelab-admin`).
- **1Password vault placement:** Verify live vaults (`op vault list`) once
  1Password Mac is unlocked. Honor the user's requested vault ("Homelab Secret"
  if active, or `Homelab` per [secrets-1password.md](../standards/secrets-1password.md)
  — report exact vault and item IDs transparently).
- **Clean worktree discipline:** All work runs in isolated worktrees
  (`homelab-ops-admin-logins-infisical-google-20270102` from `origin/main`
  `741493e` + MR `!221` commits; `vault-admin-logins-infisical-google-20270102`
  from `main` `9dc6e3e`) without modifying dirty shared checkouts.

## 3. Affected Flows & Configuration

| Component | Host / Surface | Planned Change |
| --- | --- | --- |
| 1Password vault | Mac (`op` CLI, `my.1password.com`) | Create/update Login items for Keycloak master (`homelab-admin`), Infisical local superAdmin (`dungxbuif@gmail.com` → `dungbui.dungbui.00@gmail.com` post-Google-login), and dedicated Infisical Google OAuth client item |
| GCP OAuth 2.0 Client | `homelab-backup-488616` | Create new Web application client `Infisical Homelab Secrets` (`https://secrets.dungxbuif.com/api/v1/sso/google`) |
| Pi5 PostgreSQL `infisical` DB | `pi5` (`postgres` container) | Guarded single-row Option A `INSERT INTO user_aliases` (`aliasType='google'`, verified Keycloak `sub` SHA-256), backed up at `/home/dungxbuif/infisical-google-link-backup-20270101/infisical-pre-google-link-20270101T155600Z.dump` (SHA-256 `a494af1b5768e096a3ba13b7aa7b44a5815bc764fbf07bb9b6e2a8fa7613e8cd`) |
| Swarm secrets & config | `pi5` manager → `vm100` `infisical_server` | Add `infisical_google_oauth_client_id_v1`, `infisical_google_oauth_client_secret_v1`, switch `/run/homelab/entrypoint.sh` config from `infisical_entrypoint_tls_5e0b562b5623` to `infisical_entrypoint_google_b0da616083e0` |
| `identity_keycloak` | `vm100` | Read-only verification only (zero mutation) |

## 4. Pre-Change Read-Only Baseline (Verified 2027-01-02)

- **Keycloak master:** `identity_keycloak` `1/1` (`quay.io/keycloak/keycloak:26.8.4`),
  `KC_BOOTSTRAP_ADMIN_USERNAME=homelab-admin`, password length `48` from
  `/run/secrets/keycloak_bootstrap_password` (`keycloak_bootstrap_password_v1`).
  Live `POST /realms/master/protocol/openid-connect/token` returned `HTTP 200`;
  `GET /admin/realms/master/users` returned `HTTP 200` with `1` user
  (`b3b54c76-cb59-440b-84a6-a1d3ac71020a`, `homelab-admin`, `enabled=true`).
- **Infisical local superAdmin:** Authoritative password verified in
  `pi5:~/.local/share/homelab-bootstrap/infisical-bootstrap.json` (`admin_email:
  dungxbuif@gmail.com`, password length `54`). Live
  `POST https://secrets.dungxbuif.com/api/v3/auth/login` returned `HTTP 200`;
  `GET /api/v1/user` returned `2801df03-a3a5-4fb0-8c3d-c465ea30092a`,
  `superAdmin=true`, `authMethods=["email"]`; `GET /api/v1/organization`
  returned `be225c5a-fb3f-4616-85e0-a8f29949e442` (`Homelab`, `homelab-sm-sv`);
  `POST /api/v3/auth/select-organization` returned `HTTP 200`; `GET /api/v1/workspace`
  returned 3 user workspaces (`cert-manager-j-n-no`, `pam-pb3l`,
  `secret-scanning-b-kzm`), and bootstrap identity secret readback on
  `homelab-acceptance` (`INSTALLATION_ACCEPTANCE`) matched `true`.
- **MR `!221` preflights (`manage_google_login.py`):**
  - `test_infisical_google_login.py`: `10/10 PASS`
  - `validate`: `valid-offline` (`infisical_entrypoint_google_b0da616083e0`)
  - `check-keycloak-sub`: `matchesPinnedContractSha256=true` (`df3141b74cef...`)
  - `snapshot-baseline`: `users=1`, `organizations=1`, `user_aliases=[]`,
    `encryptionVersion=2`, `projectsCount=4`, `secretsV2Count=1`,
    `allowSignUp=false`, `passwordHashSha256=37409c9eb38b...`
  - `verify-health --expect-disabled`: `apiStatus=Ok`, `allowSignUp=false`,
    `adminLoginHttp=200`, `googleRedirectHttp=500`
  - `check-link-gate`: fail-closed `exit 2` as expected prior to Option A SQL.
- **Pre-change DB backup verified on Pi5:**
  `/home/dungxbuif/infisical-google-link-backup-20270101/infisical-pre-google-link-20270101T155600Z.dump`
  (`4,633,792` bytes, SHA-256 `a494af1b5768e096a3ba13b7aa7b44a5815bc764fbf07bb9b6e2a8fa7613e8cd`).

## 5. Verification Plan

1. **Keycloak master:** `op read` round-trip → live `POST /realms/master/protocol/openid-connect/token` (`200`) + `GET /admin/realms/master/users` (`1` user `homelab-admin`) + interactive Chrome console login verification.
2. **Infisical local recovery (pre- & post-Google-login):** `op read` round-trip → live `POST /api/v3/auth/login` (`200`) + `GET /api/v1/user` + `POST /api/v3/auth/select-organization` (`Homelab`) + secret readback.
3. **Infisical Option A + Google OAuth:**
   - `verify-post-link --phase pre-login-alias` PASS & `check-link-gate` PASS
   - `verify-health --expect-enabled` PASS (`302` to `accounts.google.com`, exact callback `https://secrets.dungxbuif.com/api/v1/sso/google`, PKCE `S256`, `state`)
   - Interactive Chrome Google sign-in as `dungbui.dungbui.00@gmail.com` → lands in `Homelab` org with same user ID, existing projects, and verified secret read
   - `verify-post-link --phase post-login` PASS (`users=1`, `organizations=1`, `superAdmin=true`, `authMethods=["email","google"]`, `passwordHashSha256` unchanged, `encryptionVersion=2`, `allowSignUp=false`).

## 6. Rollback Plan

- Swarm: `python3 automation/infisical-google-login/manage_google_login.py rollback --approve-apply`
  (restores `infisical_entrypoint_tls_5e0b562b5623` and detaches Google secrets).
- Database: Rollback A1 (pre-first-login: delete `google` `user_aliases` row) or
  Rollback A2 (post-first-login: delete `google` `user_aliases` row + restore
  `users.email`/`username='dungxbuif@gmail.com'`, `authMethods=ARRAY['email']`,
  `isGoogleVerified=NULL`, verifying `passwordHashSha256` unchanged; plus full
  `pg_restore` fallback from verified Pi5 dump).
- 1Password: revert local admin item username to `dungxbuif@gmail.com` if
  Rollback A2 is executed.

## 7. Live Execution & Verification Receipt (2027-01-02)

All changes executed with zero secret values printed to chat, logs, Git, or
artifacts.

### 7.1 1Password Items Created & Round-Trip Verified

The item IDs in this table are historical IDs from the original creation
receipt. Both human Login items were later moved to the default `Private`
vault; use the current IDs in section 8. The OAuth credential remains in
`Homelab`.

| Vault | Item ID | Title | Category | Verified Usage |
| --- | --- | --- | --- | --- |
| `Homelab Secret` | `rputnhhpqxiwuz5hfjs3kj7xje` | `Keycloak Master Admin (identity.dungxbuif.com)` | `LOGIN` | `https://identity.dungxbuif.com/admin/master/console/`, username `homelab-admin`. Round-trip `op item get` -> `POST /realms/master/protocol/openid-connect/token` (`200`) + `GET /admin/realms/master/users` (`200`, sole user `b3b54c76-cb59-440b-84a6-a1d3ac71020a`). Interactive Chrome login via 1Password extension verified (`master realm` console loaded as `homelab-admin`; Keycloak's temporary-admin banner noted; zero duplicate master admin created). |
| `Homelab Secret` | `j6zc44fgim6acb337m3uam3fi4` | `Infisical SuperAdmin Local Login (secrets.dungxbuif.com)` | `LOGIN` | `https://secrets.dungxbuif.com/login/admin`, username initially `dungxbuif@gmail.com` (verified `200`), updated to `dungbui.dungbui.00@gmail.com` after first Google login and re-verified via `op item get` -> `POST /api/v3/auth/login` (`200`) + `GET /api/v1/user` (`superAdmin=true`, `authMethods=["email","google"]`) + `POST /api/v3/auth/select-organization` (`200`, `Homelab`). |
| `Homelab` | `ulcpbkj52oqvcoiiaysecukkpi` | `Infisical Google OAuth (secrets.dungxbuif.com)` | `API_CREDENTIAL` | Fresh dedicated Web OAuth 2.0 client `Infisical Homelab Secrets` in GCP project `homelab-backup-488616` (`client_id` suffix `2.apps.googleusercontent.com`, `client_id` SHA-256 prefix `437fe5dc24fb`, `client_secret` SHA-256 prefix `cdfca5fbe509`, redirect URI `https://secrets.dungxbuif.com/api/v1/sso/google`). Imported directly from Chrome download JSON into 1Password via stdin template; downloaded file zero-overwritten and unlinked immediately. |

### 7.2 Option A Guarded Pre-Link, Bug Fix Caught Live, & Swarm Deploy

1. **Option A guarded SQL applied on `pi5` (`infisical` DB):**
   - Verified `v_sub` fetched inside Pi5 from `keycloak.federated_identity` (`dungxbuif` realm, `google` IdP, `dungbui.dungbui.00@gmail.com`, `email_verified=true`, SHA-256 `df3141b74cef...`), asserted `users=1`, `organizations=1`, `superAdmin=true`, `passwordHashSha256=37409c9eb38b...`, `encryptionVersion=2`, `allowSignUp=false`, `ROW_COUNT=1`.
   - `manage_google_login.py verify-post-link --phase pre-login-alias` -> **PASS** (`pre-post-pass:pre-login-alias`).
   - `manage_google_login.py check-link-gate` -> **PASS** (`verifiedGoogleAliases=1`).
2. **Swarm secrets provisioned via stdin (`provision-secrets --op-item-id ulcpbkj52oqvcoiiaysecukkpi --op-vault Homelab --approve-apply`):**
   - `infisical_google_oauth_client_id_v1` (`z88iwhic4sueschjt8yyj3l2e`, SHA-256 prefix `437fe5dc24fb`)
   - `infisical_google_oauth_client_secret_v1` (`ho2a5u9gt2qmfd4fj5q1lppfl`, SHA-256 prefix `cdfca5fbe509`)
3. **Live bug caught & fixed in `manage_google_login.py`:**
   - First deploy attempt with MR `!221`'s `mode=0440` (root:root) failed fail-closed (`cannot open /run/secrets/infisical_google_oauth_client_id: Permission denied`, exit 2) because `infisical/infisical:v0.167.32` runs as `uid=1001(non-root-user) gid=1001(nodejs)`; Docker Swarm automatically rolled back to `infisical_entrypoint_tls_5e0b562b5623`.
   - Fixed `build_deploy_service_update_args()` to mount both Google secrets with `uid=1001,gid=1001,mode=0400` and added regression test `test_deploy_args_mount_google_secrets_readable_by_non_root_uid_1001` (`11/11` tests PASS).
   - Redeploy succeeded cleanly: `UpdateStatus.State = "completed"`, active entrypoint config `infisical_entrypoint_google_b0da616083e0`, container `running health=healthy`, all 5 existing Infisical Swarm secrets & `infisical_db_tls_ca_v1` preserved untouched.

### 7.3 Post-Deploy Health, Browser Google Sign-In, Data/Secret Readback & Local Recovery

- **`verify-health --expect-enabled`:** **PASS** (`apiStatus=Ok`, `allowSignUp=false`, `adminLoginHttp=200`, `googleRedirectHttp=302` to `accounts.google.com`, `redirectUri=https://secrets.dungxbuif.com/api/v1/sso/google`, `pkceMethod=S256`, `statePresent=true`, `scopes=["email","profile"]`).
- **Interactive Chrome Google Sign-In (`dungbui.dungbui.00@gmail.com`):**
  - Clicked "Continue with Google" at `https://secrets.dungxbuif.com/login`, chose `dungbui.dungbui.00@gmail.com`, authenticated directly into Infisical as sole superAdmin `Dũng Bùi` (`dungbui.dungbui.00@gmail.com`).
  - Completed Infisical's pending web onboarding step (`/admin/setup`, `onboardingCompleted` was `false` from initial API bootstrap) preserving **Invite only** (`allowSignUp=false`) and **Email, Google** login methods.
  - Confirmed live browser dashboard at `https://secrets.dungxbuif.com/organizations/be225c5a-fb3f-4616-85e0-a8f29949e442/projects/secret-management` showing `Homelab` org, `Secrets Management: 1 secret, 3 environments, 1 project`, and `Homelab Acceptance` under `All projects`.
- **`verify-post-link --phase post-login` & `verify-account-link --expect-linked`:** **PASS** (`userCount=1`, `orgCount=1`, `ownerId=2801df03-a3a5-4fb0-8c3d-c465ea30092a`, `ownerEmail=dungbui.dungbui.00@gmail.com`, `superAdminPreserved=true`, `localPasswordUnchanged=true`, `encryptionVersion=2`, `verifiedGoogleSubSha256Prefix=df3141b74cef`, `authMethods=["email","google"]`, `googleAliasCount=1`, `allowSignUp=false`).
- **Post-Google secret readback:** Verified `INSTALLATION_ACCEPTANCE` in project `homelab-acceptance` (`dev`, `/`) matches `infisical-acceptance.json` (`post_google_secret_read_ok=True`, `matches_acceptance=True`).
- **Post-Google local recovery verification:** Read updated 1Password item `j6zc44fgim6acb337m3uam3fi4` (`dungbui.dungbui.00@gmail.com` + unchanged password) -> `POST https://secrets.dungxbuif.com/api/v3/auth/login` returned **HTTP 200** (`select-organization` `200`, `Homelab`, 3 user workspaces).

### 7.4 Independent Codex readback

- A fresh read of the Keycloak master Login item obtained an `admin-cli` token (`200`) and read `/admin/realms/master` (`200`, realm `master`); no credential value was printed.
- `verify-post-link --phase post-login` passed against a fresh Infisical DB snapshot: one user, one organization, one Google alias, `superAdmin=true`, unchanged local password hash and encryption version `2`, `authMethods=[email,google]`, and signup still disabled.
- Infisical project and secret counts were unchanged from the pre-link baseline (`4` projects, `1` secret). Chrome rendered the `Homelab` Projects page for `Dũng Bùi`. The user's interactive local-login failure was reported before this Google cutover; an interactive local-login retest by the owner remains open even though the API recovery check above returned `200`.
- The deployed non-root Swarm secret-mount fix and replay/rotation repair are in ops [MR !267](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/267), merged into `ops/main` as `b5c2d013`. Earlier MR !221 contains the failing `root:root mode=0440` mount and must not be deployed unchanged. This receipt is proposed in homelab [MR !59](https://gitlab.dungxbuif.com/dungxbuif/homelab/-/merge_requests/59); keep source and live runtime reconciled before another deploy.

## 8. Owner-requested default-vault Login placement (historical move)

The owner clarified that both human administrator Logins belong in the account's
default personal vault for browser autofill, not the `Homelab` vault. The CLI
identifies `Private` as the only `PERSONAL` vault; `Homelab` is user-created.
The original Keycloak master and Infisical super-admin Login items were in
`Homelab Secret` as recorded in section 7.1. They were briefly moved to
`Homelab` before this clarification. Moving between vaults creates a new item
ID and deletes the source item, so all item-ID references must be reconciled.

Move only those two `LOGIN` items from `Homelab` to `Private`. Keep the Google OAuth API
credential items where they are. Verify the destination category, URL,
username, and presence of a concealed password field without printing its
value. Verify Keycloak master token plus admin readback and Infisical local
login plus super-admin readback using the moved items. Record the new item IDs
and vault location here. The previous items remain recoverable through
1Password Recently Deleted if a move fails. No app runtime identity or secret
projection changes in this step. This private Markdown record is the operator
and agent-readable mapping; public app docs do not change.

### 8.1 Actual destination and readback

| Login at time of move | Vault | Item ID at time of move | URL | Readback |
| --- | --- | --- | --- | --- |
| Keycloak master admin | `Private` | `74wlvw66hdskdkhvauumowzmom` | `https://identity.dungxbuif.com/admin/master/console/` | Destination `LOGIN`, username `homelab-admin` and concealed password field verified. A fresh 1Password read yielded master `admin-cli` token `200` and `/admin/realms/master` `200`. |
| Infisical super admin local recovery | `Private` | `r4ecb3kiwqtmeh2c3jehineoty` | `https://secrets.dungxbuif.com/login/admin` | Destination `LOGIN`, username `dungbui.dungbui.00@gmail.com` and concealed password field verified. The first post-move CLI read timed out; the next read from this `Private` item returned the credential in memory and `POST /api/v3/auth/login` returned `200`. The original account was verified `superAdmin=true` before the move; a fresh post-move `/api/v1/user` and interactive browser autofill are still pending. |

The intermediate `Homelab` item IDs were
`gu4jtazuxyb5za2s7j5yjuktky` and `5uugg6hss3xhzlndranucxqkgu`;
these were moved onward to `Private`. Do not use historical IDs for future
automation. No OAuth API credential or runtime identity was moved.

## 9. Current Keycloak master Login after bootstrap retirement

The `homelab-admin` Keycloak master user was temporary and was deleted after
the permanent admin and post-bootstrap startup passed a forced restart. Its
`Private` Login item `74wlvw66hdskdkhvauumowzmom` was archived; do not use
the section 8 row for future login or recovery. The active human Login is:

| Service | Vault | Active Login item ID | Username | URL |
| --- | --- | --- | --- | --- |
| Keycloak master administrator | `Private` | `libajnuf7sfgvieqn3t7wlmvny` | `dungbui.dungbui.00@gmail.com` | `https://identity.dungxbuif.com/admin/master/console/` |

The Infisical super-admin Login from section 8 remains active in `Private`.
Keycloak runtime automation must use a scoped short-lived token, not the human
Login. The verified user, role, Swarm and post-restart receipt is in
[`2027-01-02-keycloak-permanent-master-admin.md`](2027-01-02-keycloak-permanent-master-admin.md).
