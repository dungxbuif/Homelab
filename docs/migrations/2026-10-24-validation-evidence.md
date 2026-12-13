# H → O validation evidence (Task 2)

All commands below ran in `/home/dungxbuif/workspace/homelab-ops-task1` with
the H source left untouched. No install, network, Terraform/OpenTofu apply,
deployment, or push was performed.

## Migration gates

- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -p test_code_migration.py`: **13/13 pass**.
- `python3 scripts/check-code-migration.py verify --source ../vaults/homelab --manifest docs/migrations/2026-10-24-code-map.json`: **0 findings** across 444 mapped entries and 2 reviewed path edits.
- `find automation backup -type f -name '*.sh' -print0 | xargs -0 -r shellcheck --severity=error`: **pass**.
- `bash automation/scripts/check-secrets.sh .`: **pass**.
- CI shell contract discovery: **pass**.
- `git diff --cached --check` on authored migration/tooling/config/evidence paths: **pass**.
- The full staged diff check reports only whitespace already present in copied source files (historical IaC templates/fixtures and one active YAML EOF); those bytes were retained for parity and are listed by the command output rather than rewritten.

## Test results and baseline separation

- Automation Python tests: **140 tests, 1 baseline failure** in `test_policy_contract.PolicyContractTest.test_observed_application_and_monitoring_components_are_not_omitted`; the same failure occurs in H.
- Ansible Python tests: **28 tests, 1 environment error** because `ansible-inventory` is unavailable; the copied template tests pass.
- Semaphore Python tests: **2/2 pass**.
- Backup Python tests: **136 tests, 134 pass, 2 skipped**.
- OpenTofu Python tests: **15 tests, 1 environment error** because `tofu` is unavailable; the public CA fixture test passes.
- Route validation: the existing `router/service sets differ` failure reproduces in H and O.
- H-only baseline also has the existing `test_secret_scan.SecretScanTest.test_repository_itself_is_clean` failure for a classified `known-token-prefix` in historical documentation; O secret scan passes because that knowledge-vault document is not active O code.

## Not run because tools are unavailable

The following CI checks were explicitly not run, rather than installed or
replaced with a different tool:

- `ansible-lint` and `ansible-playbook --syntax-check`: executables unavailable.
- `tofu fmt -check` and `tofu validate`: `tofu` unavailable.
- Ruby contract tests: `ruby` unavailable.

These are environment gaps, not claims of passing validation. Production
deployment and Terraform/OpenTofu apply remain out of scope for Task 2.

## Task 3 consumer cutover preparation

All commands below ran from `/home/dungxbuif/workspace/homelab-ops-task1` with
the H source left untouched. No live system was changed, no push or delete was
run, and no credential was rotated.

- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest tests.test_consumer_cutover tests.test_code_migration`: **18/18 pass**.
- `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check-consumer-cutover.py inventory --source /home/dungxbuif/workspace/vaults/homelab --target . --live-check --remote origin`: local evidence generated; live result **`LIVE_CHECK_BLOCKED`** because verified host identity or network access was unavailable.
- `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check-consumer-cutover.py validate --no-op --source /home/dungxbuif/workspace/vaults/homelab --target . --evidence docs/migrations/2026-10-24-consumers-evidence.json`: **0 findings**, `noOp=true`; Git status was unchanged before and after the command.
- `python3 scripts/check-code-migration.py verify --source /home/dungxbuif/workspace/vaults/homelab --target . --manifest docs/migrations/2026-10-24-code-map.json`: reports **6 pre-existing parity findings** for `automation/routes/catalog.yml`, `automation/scripts/verify-routes.sh`, and `automation/tests/test_route_contract.py` (collision plus hash mismatch for each); no Task 3 file or live system was changed.
- Evidence inventory: **0** GitLab CI includes, **13** CI variable rows, **2** live Semaphore template files, **1** design-only Semaphore template, **8** design-only Semaphore specs, **4** backup service commands, **9** timer targets, **12** forced-command references, **1** source-only sudoers artifact, and **32** active documentation rows.
- Secret-safety review of `docs/migrations/2026-10-24-consumers-evidence.json`: no credential, private-key, or host-key payload was recorded; only paths, line numbers, safe references, and fixed blocked-status text are present.

Live acceptance remains pending until a separately authorized read-only GitLab
check has both usable batch authentication and verified host identity.
