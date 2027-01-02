# Keycloak permanent master administrator

Status: planned; temporary administrator still active. No permanent account has
been created by this record.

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
VM100 Swarm service health/spec, and a browser autofill check form the
acceptance receipt. Update this record with new item ID, user ID, exact source
commit, deployment receipt and post-delete checks. This Markdown page is the
private human and agent-readable runbook; no public app docs need changing.

References: [Keycloak bootstrap and recovery](https://www.keycloak.org/server/bootstrap-admin-recovery),
[Keycloak admin roles](https://www.keycloak.org/docs/latest/server_admin/#_per_realm_admin_permissions).
