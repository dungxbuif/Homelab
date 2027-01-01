# NetBird control secret migration

Status: source renderer prepared; live VPS cutover has **not** run. This
runbook is an operator gate, not permission to replace credentials while the
mesh is active.

## Scope

The VPS NetBird control container reads one bind-mounted YAML file from
`/root/netbird-control/private/config.yaml`. Its six managed secret paths are
the relay authentication secret, the session cookie encryption key, the three
distinct PostgreSQL DSNs for store/activity/auth, and the datastore encryption
key. The relay container consumes the same relay credential separately. The
source contract and exact selectors are in
[`NETBIRD_CONTROL_YAML.md`](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/blob/feat/secret-migration-prep-20270101/automation/secret_migration/NETBIRD_CONTROL_YAML.md).

## Before cutover

1. Confirm Infisical project, machine identity, effective read and denied
   write scope, and owner recovery custody. A catalog key list alone is not a
   scope or backup proof.
2. Confirm the six current values are enrolled without changing them. The
   three DSNs and cookie key are separate; never substitute the primary DSN
   or datastore key for them.
3. Obtain a verified NetBird PostgreSQL recovery point and private predecessor
   copies of both the YAML and relay credential. Record owner/mode and hashes
   without emitting secret values.
4. Confirm maintenance window, alternate VPS access that does not depend on
   NetBird, and a rollback operator. Freeze changes to peer/policy settings.
5. Check the stopped-state execution gate and verify both the control and
   relay containers can be recreated from their pinned Compose source.

## Cutover and acceptance

1. Stop the coupled control/relay consumers. Stage both secret deliveries on
   their exact enrolled host, preserving predecessor receipts. The YAML
   renderer patches only its six literal paths and verifies all parsed
   nonsecret topology stayed equal.
2. Recreate, rather than merely restart, the control container because Docker
   retains the original inode for a single-file bind mount after atomic file
   replacement. Recreate the relay consumer with its matching credential.
3. Verify NetBird management API health and unauthorized-request denial;
   verify relay connectivity and Mac/Pi5 peers connected. Check DNS/route and
   remote access from an outside network before accepting.
4. On any failed probe, restore both predecessors, recreate both containers,
   and repeat the same probes. Keep receipts and the database recovery point.

Do not rotate `server.store.encryptionKey` without a separate reviewed data
reencryption procedure. Initial migration must preserve its current value.

## Current evidence

The source renderer passed 23 focused projection tests, 34 catalog and
secret-scan tests, and catalog validation. A read-only VPS check found exactly
six literal selector paths. These checks do not prove live delivery, container
recreation, or consumer acceptance.
