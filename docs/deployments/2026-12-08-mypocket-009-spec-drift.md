# MyPocket 0.0.9 Swarm spec drift diagnostic

The protected app pipeline #169 passed and promoted immutable API and web
digests. Ops pipeline #170 migrated production from clean schema 61 to 63 after
verified backup and isolated restore. Its deploy job failed twice at the worker
runtime-spec comparison; both attempts restored the previous API and worker
service specs and reported them healthy/running. The web service was not
updated. A retry at schema 63 reported `already-current` and failed at the
same comparison.

A disposable clone of the current worker service on VM100, first with zero
replicas and then with one harmless sleeping replica, accepted an update to
the exact promoted API digest without any unexpected spec field difference.
Both disposable services were removed. This does not explain the production
worker mismatch; a change between preflight and update or a live-service-only
Docker difference remains possible.

The release helper now checks the live spec immediately before each update.
On a mismatch it stops before touching that service and records only changed
field paths in its private CI receipt. A mismatch after Docker update likewise
records only field paths and keeps the existing exact-spec rollback. No spec
values, environment strings or credentials are written to the receipt.

Verification: `python3 -m unittest automation.tests.test_mypocket_release`
passed 20 tests, including secret-redaction, pre-update abort and post-update
diagnostic cases. Releasing again requires a new immutable MyPocket source tag;
the failed `prod-0.0.9` and its ops receipt are not rewritten. The next
protected receipt and public verification decide whether production converges.

## Root cause found from the next receipt

The protected `prod-0.0.10` attempt again failed. Its private receipt showed
only `TaskTemplate.ContainerSpec.Image` differed after the worker update.
VM100 task history then showed the new worker task exited with code 1. Its
sanitized log said the Web Push sender was enabled without VAPID secrets.
Both the existing API and worker services had `WEB_PUSH_ENABLED=true` and no
`WEB_PUSH_VAPID_*` fields. The app intentionally fails closed in that state;
Swarm restored the old image. The original error was therefore an automatic
rollback after worker startup failure, not an unexplained image-digest change.

The follow-up release helper disables that exact legacy configuration for API
and worker with `--env-add WEB_PUSH_ENABLED=false` while updating their images.
It requires one true flag and no VAPID fields; a configured sender is left
alone. It verifies the full resulting spec, allowing only Docker's Env order
change when the values and keys match exactly, and retains exact-spec rollback.
The app's default-off reminder behavior and the blocked browser client remain
unchanged. The focused regression was red before the fix; the complete helper
suite passed 22/22 afterward. A new source tag is required for this ops change.

The new protected `prod-0.0.11` release subsequently passed app pipeline #173
and ops pipeline #174. The verified receipt and independent VM100 readback
show API/worker/web 1/1 at the promoted digests, clean schema 63, and
`WEB_PUSH_ENABLED=false` on API/worker. See the
[0.0.11 go-live receipt](2026-12-08-mypocket-011-golive.md).
