# H → O copy and parity evidence (Task 2)

This record covers the lossless copy from the H vault into this O worktree.
It is metadata-only: private credentials, state, cache, and editor payloads
are excluded by the manifest and are not copied or recorded here.

## Copy result

- Source: `/home/dungxbuif/workspace/vaults/homelab`, commit `b7e99deba2d94cd9ac0544d656b3e8afcb9f2662`.
- Destination: `/home/dungxbuif/workspace/homelab-ops-task1`.
- Manifest entries copied: 444.
- Existing mapped destinations: none on the first copy pass; the later Python discovery pass created only missing destinations.
- Collision resolutions: none; the copy command refuses to overwrite.
- Source retained: yes; no H path was deleted or modified.
- Reviewed destination edits: `.gitlab-ci.yml` (deployment gate) and `automation/tests/test_sync_obsidian_vault.py` (the `goclaw/` → `tools/goclaw/` remap); final destination hashes are recorded in `2026-10-24-copy-evidence.json`.

## Parity contract

`scripts/check-code-migration.py verify` checks every mapped destination for
existence, content hash, Git file mode, file type, and symlink target. Symlink
targets must remain inside the corresponding repository root. A reviewed path
edit must identify its source, destination, final hash, and reason.

The H source remains the rollback reference until Task 3 accepts each live
consumer. Archive paths are not active deployment inventory.
