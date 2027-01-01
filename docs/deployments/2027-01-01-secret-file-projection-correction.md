# Secret file projection correction

Status: [ops MR !227](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/227) merged into the secret-migration integration branch; no production mutations.

## Intended behavior and decision

The generic file adapter currently ignores host/owner declarations and can replace structured configuration with a raw token. Replace it with a host-local materializer gated by a root-owned `/etc/homelab/host-id`, strict catalog format, declared ownership/mode, private predecessor snapshots, atomic replacement and compare-before-rollback. Reject multi-host entries, unverified structured selectors and missing parent directories before writes. Host-specific agents invoke the same engine locally; no implicit remote path writes.

Supported renderers will preserve unrelated dotenv keys and Redis config lines, and patch only an existing reviewed TOML string selector. Whole TOML payloads need syntax and nonsecret structural equality checks. NetBird YAML and multi-host runner entries stay explicitly blocked until their exact schemas/host splits are reviewed. New directory provisioning, service restart, host enrollment and consumer health remain separate deployment gates.

## Verification plan

Synthetic fixtures prove wrong-host and unsupported-format refusal without filesystem changes, owner/mode readback, unchanged parent permissions, dotenv/Redis/TOML syntax preservation, concurrent drift refusal, exact predecessor/absence rollback, symlink rejection, and recovery after readback failure. Run existing migration tests and secret-output scanner.

## Documentation audience

Update the module README and catalog/schema/validator contracts, plus this operational note. Public app APIs and login behavior are unaffected, so public application docs need no change.

## Implementation evidence

- Replaced the generic file writer with a host-local materializer. `/etc/homelab/host-id` must be root-owned and protected through its real directory ancestry; no environment assertion or implicit SSH transport substitutes for it.
- 32 file catalog entries now declare status/next action: 24 conditionally supported locally and 8 explicitly blocked. Existing dotenv consumer names and reviewed TOML selectors must match before any write; these are capability declarations, not proof of live host readiness. Mac paths are absolute to avoid root-home tilde expansion under sudo.
- Format-aware dotenv, Redis requirepass, reviewed TOML string and complete inference TOML rendering preserve unrelated operational settings. Owner/mode and exact predecessor/absence recovery are read back; observed concurrent drift refuses rollback. Existing parent permissions remain unchanged.
- 54 focused migration/file/native-contract tests PASS, including actual native Whiteboard binary flag parsing. Catalog validator PASS (89 entries). No service restart, host enrollment, remote delivery or live secret read/write occurred.
- File receipts stay staged-only (`consumer_migrated=false`, `service_attached=false`). The adapter verifies staged bytes/owner/mode, and separate real consumer acceptance remains mandatory before local cleanup. Private predecessor payloads contain old secret bytes and require restricted storage and later cleanup under the accepted migration policy.

Blocked entries: `backup-runtime-restic-password`, `backup-runtime-rclone-config`, `backup-runtime-mezon-webhook`, `gitlab-runner-registration-tokens`, `vps-netbird-control-config`, `vps-vm120-gitlab-https-tunnel-token`, `vps-vm120-gitlab-ssh-tunnel-token`, `mac-omlx-main-and-inference-keys`. Each catalog note states its exact host split, renderer or consumer contract prerequisite.

Review correction: target and backup path ancestry now reject group/other-writable directories (except root-owned sticky system temporary ancestors above a private child) and recheck symlink/permissions before atomic writes and rename. Regression tests cover shared writable paths and a backup directory swapped to a symlink before writing. Trusted directory-owner writers must still be serialized.
