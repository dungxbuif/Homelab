# oMLX auth secret migration on the Mac

Status: source preparation only. No live key has been migrated or rotated.
Use the [secret migration readiness record](/docs/deployments/2027-01-02-identity-secret-app-readiness.md) for global gates and [ops !251](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/251) for the exact source contract.

## What the two files do

| File | Consumer | Managed values |
| --- | --- | --- |
| `~/.omlx/settings.json` | oMLX 0.8.7 | Admin API key, persistent session signing key, named `inference.dungxbuif.com` subkey |
| `~/.config/homelab/inference/inference-api-key` | OpenClaw, OpenCode and other inference clients | The same inference subkey, with a final newline |

Both files were observed as user-owned mode `0600` on 2027-01-02. The settings file has unrelated server, model and UI configuration, which the renderer must preserve. The `secret_key` in settings signs dashboard sessions; it is a separate secret from the admin API key. The two file entries are `mac-omlx-settings-auth` and `mac-omlx-inference-client-key` in the ops migration catalog.

## Change procedure after global gates pass

1. Confirm Infisical scope, Mac host enrollment, 1Password recovery custody and the wave-6 stopped-state gate. Review one change window and both private predecessor paths. Do not copy secret values into GitLab issues or logs.
2. Stop oMLX and affected Mac inference clients. Confirm their stopped state before changing either file. Keep unrelated network and database services running unless their own change requires downtime.
3. Materialize both catalog entries from the same reviewed Infisical key version. The JSON renderer changes only the three auth values; the raw renderer retains the client file's final newline. Verify owner, mode, target hash and private predecessor receipt for **both** files.
4. Compare the named subkey in `settings.json` with the client file locally without printing either value. Start oMLX, then the clients. Probe `/health`, inference with the subkey, admin API with the main key, and denial of admin API access with the subkey. Check OpenClaw and OpenCode individually. n8n has an independent encrypted credential store: verify its existing oMLX HTTP Request credential separately. Changing the Mac file does not update n8n.
5. If any materialization, equality or consumer check fails, stop affected consumers, restore **both** predecessor files, restart and repeat the same probes. Record a metadata-only receipt. Keep old credentials until the full cutover is accepted.

The generic migration plan requires both entries together, but sequential file writes are not a transaction. The operator owns the stopped-state and coupled rollback. A successful file write alone does not prove the application or clients have switched.

For the first migration, import the **existing** inference subkey into both declared Infisical locations; do not rotate it implicitly. A later rotation must update oMLX settings, the Mac client file and n8n's encrypted credential together, then prove all consumers before revoking the predecessor.
