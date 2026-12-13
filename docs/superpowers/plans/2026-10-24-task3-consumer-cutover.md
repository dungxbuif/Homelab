# Migration Task 3 Consumer Cutover Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a focused active-consumer inventory and read-only no-op validator for the H → O migration.

**Architecture:** A standalone Python standard-library tool scans the O checkout using explicit consumer rules, optionally performs a batch read-only GitLab ref check, and writes deterministic JSON/Markdown evidence. Tests use temporary repositories and fixtures so no live system is required.

**Tech Stack:** Python 3 standard library, `unittest`, Markdown, JSON, Git CLI for optional read-only probe.

**Spec:** `docs/superpowers/specs/2026-10-24-task3-consumer-cutover-design.md`

## Global Constraints

- Do not change live systems, push, delete, or rotate credentials.
- No credential value, private key, or host-key payload may be written to evidence.
- Missing GitLab batch auth or verified host identity must be recorded as `LIVE_CHECK_BLOCKED`.
- `validate --no-op` must not write files or invoke mutating commands.

## Review Focus

- A missing `include:` block must be recorded as zero, not confused with an omitted scan.
- Semaphore design-only specs must not be reported as live templates.
- Source-only/private forced-command artifacts must remain visible without secret contents.
- Systemd unit command lines and timer targets must be captured exactly.
- Live probe failures must be sanitized and non-fatal to local evidence generation.

---

### Task 1: Focused consumer inventory tool

**Files:**
- Create: `scripts/check-consumer-cutover.py`
- Test: `tests/test_consumer_cutover.py`

**Interfaces:**
- Produces `inventory(source_root, target_root, live_status) -> dict`.
- Produces deterministic `render_markdown(evidence) -> str` and JSON-serializable evidence.
- Provides CLI subcommands `inventory` and `validate` with `--no-op`.

- [ ] **Step 1: Write failing tests** for active CI variable/include capture, live-vs-design-only Semaphore classification, systemd/forced-command/docs capture, redacted live-blocked status, and no-op validation.
- [ ] **Step 2: Run `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests.test_consumer_cutover -v` and confirm failure because the tool is absent.
- [ ] **Step 3: Implement the standard-library inventory and CLI with explicit path/pattern rules, stable ordering, safe snippets, and no-op validation.
- [ ] **Step 4: Re-run the focused tests and the existing migration tests; expect all to pass.
- [ ] **Step 5: Commit the tool and tests with `git commit -m "feat(migration): add consumer cutover inventory validator"`.

### Task 2: Refresh consumer evidence

**Files:**
- Create: `docs/migrations/2026-10-24-consumers-evidence.json`
- Modify: `docs/migrations/2026-10-24-consumers.md`

**Interfaces:**
- Consumes the Task 1 CLI and target checkout at `7e9e078`.
- Produces exact active consumer rows, local validation status, and live-check status.

- [ ] **Step 1: Run the inventory command against `/home/dungxbuif/workspace/vaults/homelab` and the current checkout, requesting the read-only GitLab probe with batch/no-prompt settings.
- [ ] **Step 2: Inspect evidence for exact CI variables/includes, Semaphore live/design-only refs, systemd/forced commands, documentation rows, and `LIVE_CHECK_BLOCKED` when applicable; confirm no secret payloads appear.
- [ ] **Step 3: Run `validate --no-op` against the committed evidence and confirm it reports zero findings without changing the worktree.
- [ ] **Step 4: Commit evidence with `git commit -m "docs(migration): record task3 consumer evidence"`.

### Task 3: Full verification and handoff

**Files:**
- Modify: `docs/migrations/2026-10-24-validation-evidence.md`

- [ ] **Step 1: Run the focused validator, existing migration tests, and repository checks relevant to the new script.
- [ ] **Step 2: Append the exact commands/results and live-blocked status to validation evidence, clearly separating local no-op validation from unavailable live acceptance.
- [ ] **Step 3: Run `git diff --check`, inspect the final diff, and commit with `git commit -m "docs(migration): capture task3 validation evidence"`.
