---
type: Deployment
title: "Admin logins in 1Password (Keycloak master + Infisical superAdmin) and Infisical CE direct Google login"
date: 2027-01-02
status: planned-pending-1password-unlock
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

## 7. Active Blocker

- **1Password Mac CLI locked (`2027-01-02`):** `op account list` sees
  `my.1password.com` (`dungbui.dungbui.00@gmail.com`), and `1Password.app` is
  running, but `op whoami` returns `account is not signed in` and `op vault list`
  blocks waiting for macOS 1Password Desktop unlock / CLI biometric approval.
  No live mutations, Google OAuth client creation, or 1Password writes have been
  performed pending unlock.
