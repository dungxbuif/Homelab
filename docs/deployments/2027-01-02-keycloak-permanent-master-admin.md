# Keycloak permanent master administrator

Status: complete on 2027-01-02. The permanent administrator and
post-bootstrap startup were verified after a forced restart; the temporary
administrator and unused bootstrap secret were removed.

## Decision and observed state

The owner saw Keycloak's temporary-admin warning and wants a permanent human
administrator that can log in through a `LOGIN` item in the default 1Password
`Private` vault. The current `master` realm has one user, `homelab-admin`
(`b3b54c76-cb59-440b-84a6-a1d3ac71020a`), with the
`is_temporary_admin` attribute. A fresh login using the moved `Private` item
returned a master `admin-cli` token and `/admin/realms/master` returned `200`.

VM100 Swarm service `identity_keycloak` runs Keycloak 26.8.4 with
`KC_BOOTSTRAP_ADMIN_USERNAME`, `keycloak_bootstrap_password_v1`, and startup
config `identity_startup`. Its script unconditionally reads the bootstrap
password file. Detaching that secret without replacing the startup config
would break the next start. Existing realm, Google, GitLab and Grafana
provisioners also refer to this temporary credential.

The permanent human admin should use the owner's
`dungbui.dungbui.00@gmail.com` email and have the `master` realm `admin`
role. Its Login belongs in 1Password `Private`; runtime automation should use
an explicit scoped credential interface, not implicitly reuse the human Login.
No app or public API behavior changes in this phase.

On 2027-01-02, the permanent `master` user was created with ID
`76b777be-02f6-477b-9b4c-e0e10bc6a411`, username and email
`dungbui.dungbui.00@gmail.com`. Its 1Password `Private` Login item ID is
`libajnuf7sfgvieqn3t7wlmvny`. A fresh token issued using the vault item
passed `GET /admin/realms/master`, `GET /admin/realms/dungxbuif`, and
`GET /admin/serverinfo` (all HTTP 200). The user is enabled, has the
`master` realm `admin` role, and has no `is_temporary_admin` attribute.

## Production receipt (2027-01-02)

The source change was merged in homelab-ops MR
[!271](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/271)
at `c415d8c37ee50e7a9cb6cc30a79ab5289f48e107`. Its startup script no
longer reads the bootstrap password, the stack points to immutable config
`identity_startup_postbootstrap_v1`, and active admin helpers require a
short-lived admin token file.

The previous `identity_keycloak` service spec version was `2243475`. The new
config was created on VM100 and verified byte-for-byte against the merged
script. One Swarm update replaced the startup config and removed both
`KC_BOOTSTRAP_ADMIN_USERNAME` and the bootstrap secret mount. All other
service spec fields were compared with the previous spec and matched.
The service converged to `1/1`, and canonical OIDC discovery returned HTTP
200. After the exact temporary user ID was deleted by the permanent admin,
an independent forced service restart converged to `1/1` with discovery 200;
the final service spec version was `2243548`.

A fresh token from the permanent `Private` Login reached master and
`dungxbuif` Admin API, server info and the permanent user after restart.
The temporary user ID is absent from the master user list; its old Login
credentials were rejected with HTTP 400. No Swarm service references
`keycloak_bootstrap_password_v1`; that secret was removed. The old
`homelab-admin` Login item (`74wlvw66hdskdkhvauumowzmom`) was archived
in 1Password. The permanent Login item above is the active human credential.

The mode-0600 predecessor service spec is at
`/private/tmp/keycloak-service-pre-retirement-20270102.json` on the operator
Mac for bounded incident review. Since the temporary user and secret are
gone, restoring the old service spec is not a normal recovery path. Use the
verified permanent admin or a separately reviewed Keycloak recovery procedure.

## Guarded sequence

1. Inspect the master realm role mapping and active bootstrap consumers. Save
   sanitized user ID, service spec version, config/secret reference names and
   rollback source. Do not print passwords or access tokens.
2. Create one enabled ordinary user in `master` with the owner email, no
   `is_temporary_admin` attribute, and a strong non-temporary password.
   Assign the `master` realm role `admin` through Keycloak Admin REST. Keep
   `homelab-admin` active during this step.
3. Save the new Login directly into 1Password `Private` through stdin. Read it
   back in memory and prove `admin-cli` token, master and `dungxbuif` realm
   administration, server info and exact role mapping. Verify a new browser
   session autofills and does not show the temporary-admin warning.
4. Review and merge source changes that remove hard-coded bootstrap credential
   use from future provisioners. Then deploy one coordinated Swarm update that
   replaces `identity_startup`, removes `KC_BOOTSTRAP_ADMIN_USERNAME`, and
   detaches the bootstrap password secret. Preserve DB password, image digest,
   ports, networks, rollout and health settings. Check health and both admin
   paths after restart. Retain the old secret for bounded rollback.
5. Only after step 4 passes, delete the exact temporary user ID while logged
   in as the new admin. Prove old credentials fail, new admin still works,
   master has no temporary-admin user, and restart does not recreate one.
   Remove the unreferenced bootstrap secret and retire its old 1Password Login
   after rollback gates close.

If new-admin login or role checks fail, keep the existing temporary admin and
do not change the Swarm service. If the coordinated startup change fails,
restore the previous service spec/config/secret references while the temporary
admin still exists. Do not delete either account based only on a `200` login;
role and post-restart checks are mandatory.

## Verification surfaces

Keycloak Admin REST API readbacks, the protected 1Password Login metadata,
VM100 Swarm service health/spec and a fresh token form the acceptance receipt.
The new Login's browser autofill and interactive console session are a useful
owner check; the API and role checks above already establish administration.
This Markdown page is the private human and agent-readable runbook; no public
app docs need changing because OIDC application behavior did not change.

References: [Keycloak bootstrap and recovery](https://www.keycloak.org/server/bootstrap-admin-recovery),
[Keycloak admin roles](https://www.keycloak.org/docs/latest/server_admin/#_per_realm_admin_permissions).
