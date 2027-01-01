# Local credential cleanup host gate

Status: code prepared for the draft secret-migration integration branch; no credential deletion authorized by this note.

## Decision and observed risk

The draft secret-migration CLI's `cleanup-local --execute` takes a catalog `host` such as `vm100` but only copies that label into its receipt. It does not compare the machine running the command with the declared host. On a wrong machine where the declared paths are absent, it can report an execute receipt with `already-absent` actions while the real files remain on VM100. This would falsely satisfy the final local-credential cleanup target.

The current VM100 hostname was read with a read-only SSH `hostname` command: `vm100-prod`. The repo's Ansible and Swarm inventory also uses `vm100-prod` for that node. All eight current `local_cleanup_targets` declare `host=vm100`.

## Intended technical change

- Keep `cleanup-local` dry-run usable from a planning workstation.
- Before any `--execute` deletion, require the local OS hostname to match a reviewed exact mapping `vm100 -> vm100-prod`. Refuse unknown catalog hosts and mismatches, including when a test filesystem override is used. Do not accept an environment variable or receipt claim as hostname evidence.
- Include the observed hostname in a successful cleanup receipt. Preserve the existing one-app-at-a-time acceptance, forbidden-path and 1Password recovery gates. A match proves only that the command is on the intended node; it does not prove the application migration succeeded.
- Do not create or alter a production credential, Swarm secret, service or user as part of this code change.

Verification: a read-only SSH `hostname` on VM100 returned `vm100-prod`. Focused tests prove a wrong host cannot remove dummy files or write a success receipt, a correct host can remove them and records its hostname, and a dry-run from another host remains available. Catalog validation passed with 88 entries; the combined secret-migration suite passed 98 tests with one optional binary test skipped. `git diff --check` passed. The CLI has no hostname override. The draft integration MR remains gated on actual secret custody, effective scope, consumer health and rollback evidence.

This is an internal operator CLI behavior; no public application login, API or user-facing page changes.
