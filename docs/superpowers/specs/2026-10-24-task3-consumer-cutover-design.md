# Migration Task 3 Consumer Cutover Preparation

## Intent

Prepare the H → O migration for consumer acceptance by producing an exact,
repeatable inventory of active GitLab CI, Semaphore, systemd/forced-command,
and documentation consumers. Add a read-only no-op validator so the evidence
can be checked without changing live systems, pushing, deleting, or rotating
credentials.

## Goals

- Inventory exact active consumer paths, line numbers, references, variables,
  templates, units, and commands from the O checkout.
- Distinguish live/template candidates from design-only Semaphore specs and
  source-only/private artifacts without recording secret values.
- Record `LIVE_CHECK_BLOCKED` when GitLab batch authentication or verified host
  identity is unavailable.
- Refresh migration evidence and prove the validator is read-only.

## Non-goals and anti-goals

- Do not change GitLab, Semaphore, systemd, SSH, DNS, credentials, or hosts.
- Do not run deployment, cutover, push, delete, or credential rotation.
- Do not claim live consumer acceptance from local scans.

## Approaches

1. Extend the broad Task 1 scanner: rejected because its generic line matcher
   cannot reliably separate active consumers from historical/design-only text.
2. Add a focused consumer inventory/validator beside the Task 1 tool:
   selected. It keeps the migration workflow local and testable while making
   active-vs-design-only classification explicit and supporting a no-op mode.
3. Update markdown only: rejected because the exact inventory would drift and
   there would be no machine-checkable no-op validation.

## Design

`scripts/check-consumer-cutover.py` reads the source and target checkouts,
emits JSON evidence plus the human-readable consumer report, and has a
read-only `validate --no-op` command that recomputes the inventory and checks
the committed evidence. A separately requested live probe performs only a
batch, read-only GitLab ref lookup; failures are recorded as blocked with
sanitized diagnostics. The default path never contacts a live service.
