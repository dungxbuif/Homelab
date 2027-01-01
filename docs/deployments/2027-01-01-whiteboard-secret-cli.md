# Whiteboard SSO secret CLI integration

Status: [ops MR !228](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/228) merged into the secret-migration integration branch; production remains blocked until native recovery image acceptance.

## Intended behavior and decision

Expose a dedicated `python3 -m automation.secret_migration.whiteboard_cli` command for the single catalog entry `devtool-whiteboard-sso-provider-secret`. Generic migration continues to refuse database encrypted settings. The dedicated path authenticates the declared Infisical reader, performs its negative scope probes, fetches the one provider secret, and invokes the native Whiteboard reconciler with the original SSO encryption key. Database URL and encryption key enter through private mounted files, never command arguments or receipts. Rollback uses the native encrypted predecessor snapshot.

Use a reviewed secret-free contract containing workspace UUID, exact canonical issuer/client, optional SSO mode, and public-link setting. Apply requires a matching contract SHA, passing migration gates and a native acceptance receipt binding the deployed image digest to the exact local executable SHA. Default is native database dry-run. The command runs inside an approved maintenance runtime with the accepted native binary and private data network; it does not create a Docker/SSH transport or deploy an app. Explicit rollback has the same capability and contract gates.

## Verification plan

Synthetic tests exercise CLI parse/dispatch, source authentication and scope denial, contract SHA and gate failures before source/native access, private file permissions/symlinks, native binary hash mismatch, default dry-run, apply/rollback paths, and zero secret output. Existing native wrapper tests remain required. Production login and local cleanup remain pending independent app acceptance.

## Documentation surfaces

Update the module-local README with contract fields and concrete commands; reconcile this record with final tests/MR. Public app/API docs need no change because the command is internal operations and changes no user-facing interface.

## Implementation evidence

Implemented dedicated `whiteboard_cli.py`, exact optional-login contract, private input checks, executable SHA pin, gate + deployed-image acceptance binding, Infisical health/auth/negative probes, reconcile and encrypted snapshot rollback dispatch. Child processes receive only PATH, DATABASE_URL and the exact original SSO_ENCRYPTION_KEY. Receipts explicitly withhold application-login and local-cleanup acceptance.

Verification: 12 CLI tests plus 35 existing secret migration/native wrapper tests passed (47 total), including actual native Go flag parsing using the MR !7 binary. After resolving a README merge conflict with the file projection change, 66 combined tests passed. Synthetic native apply verifies snapshot creation, post-apply decrypt/readback sequencing, and temporary secret-file cleanup. No production access or mutation. The protected operator must still supply reviewed workspace/binary hash and deploy the native recovery image before live apply.
