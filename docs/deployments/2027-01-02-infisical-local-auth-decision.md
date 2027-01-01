# Infisical local-account authentication decision

Status: owner decision accepted 2027-01-02; no Infisical authentication cutover performed.

## Decision and intended behavior

- Keep the existing Infisical local owner account at `https://secrets.dungxbuif.com/login` for human administration. Do not configure Google or Keycloak SSO for Infisical in this wave.
- Keep Infisical's machine identities and its runtime-secret role separate from the human login method. This decision does not approve secret migration, local credential removal, or application deployment; each retains its own acceptance gate.
- Keep the canonical hostname **`secrets.dungxbuif.com`** (plural). The older singular `secret.dungxbuif.com` is not the active login URL.

## Observed baseline and cleanup

- The observed VM100 Swarm service `infisical_server` was `1/1` on image `infisical/infisical:v0.167.32`; `/login` and `/api/status` responded. The local login form was visible, but an authenticated local sign-in was **not** retested during this decision.
- The UI displayed a Google button, but its callback endpoint returned HTTP 500 and no Google OAuth client was mounted in the live service. That button is not evidence of usable Google login.
- The dedicated Google OAuth client briefly created for this pilot was deleted before any Infisical deployment or secret import. Its one-time secret appeared in a tool response, so that credential must remain unused and must not be restored. Google Cloud described deletion as recoverable for 30 days; deletion from the active credentials list was verified, while any separate revocation state was not independently verified.
- [Infisical Google ops MR !221](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/221) and [preflight MR !233](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/233) were closed. The !221 branch had unresolved deployment, rollback and value-verification risks and must not be executed as a shortcut.

## Next acceptance gates

1. Prove the existing local owner can sign in and reach the expected organization and four projects, without exposing password, tokens or secret values in logs or receipts.
2. Verify local-account recovery custody in 1Password. This is distinct from the Keycloak `master` break-glass item, which has its own gate.
3. Continue the reviewed Infisical machine-identity and consumer-secret migration plan independently. For each consumer, prove its runtime read, health and rollback before removing its old local credential.

No application API, schema or user-facing behavior changed here. Revisit Infisical SSO only through a new reviewed proposal if the owner requests it.
