# GitLab production verification — 2026-11-01

## Intended behavior

The new GitLab VM must preserve the old instance's operator paths: HTTPS,
Git-over-HTTPS, Git SSH on port `2222`, Registry authentication, and the
backup/restore path. The Pi5 LAN edge must proxy Git SSH to the active Swarm
GitLab service instead of accepting and closing the TCP connection.

## Technical decision

- Add the GitLab SSH TCP route to the declarative edge catalog and generated
  Pi5 Traefik file.
- Keep the existing HTTPS route and VPS Rathole tunnel unchanged.
- Verify the TCP route with a non-mutating SSH handshake before attempting a
  production write smoke test.
- Do not alter GitLab data or backup sets during route verification.

## Verification plan

- Route contract renders the `gitlab-ssh` TCP router and points it to
  `tasks.gitlab_gitlab:22`.
- Pi5 Traefik accepts `:2222` and the GitLab SSH endpoint reaches the active
  VM120 task.
- HTTPS sign-in, Git metadata read, Registry `/v2/`, and Git SSH handshake are
  checked from the operator workstation.
- A later write smoke test must use a throwaway project and an explicitly
  scoped, time-limited GitLab token; it must delete the project on every exit.

## Verification result

- GitLab `18.11.11` passed `gitlab:doctor:secrets` with zero failures and
  `gitlab:check` with exit code 0.
- The migrated repository `dungxbuif/99tech-code-challenge` was cloned over
  SSH from its existing HEAD (`1533ab4f…`); the clone contained 49 tracked
  files.
- A temporary branch based on that old HEAD was pushed and cloned back over
  SSH. The pushed and pulled commit matched (`38481bb4…`), and the temporary
  remote branch was deleted afterwards. No production default branch or old
  repository data was changed.
- This closes the Git SSH compatibility gate for old repository data. Browser
  sign-in, runner pipeline execution, and registry image push/pull remain
  separate gates.

## Follow-up audit: persistence and remaining production gates

Read-only checks on 2026-11-01 through the VM100 Swarm manager confirmed:

- `gitlab_gitlab` has one running task on node `gitlab`, constrained by
  `node.hostname == gitlab`.
- `/etc/gitlab`, `/var/opt/gitlab`, and `/var/log/gitlab` are bind-mounted
  from `/opt/apps/gitlab/{config,data,logs}`. The Omnibus config is separately
  mounted read-only. Restart policy is `on-failure`.
- These settings preserve data across container replacement on that host;
  they do not prove recovery from disk/host loss or a successful reboot drill.
- Git SSH was rechecked with strict host-key checking and a temporary pinned
  public host key matching the documented fingerprint
  `SHA256:D7mj+Hm0JPxoDAuOm08h/fzj2tcCgPKYOY9u9DAUjc4`.
- The actual test repository still reports main at
  `1533ab4f7e6c5f8871ebda8cd64e476e02e48684`, and branch
  `codex-olddata-ssh-20261031T173402Z` is absent. The earlier cleanup checker
  mistakenly queried the working directory's origin (homelab-ops); this
  follow-up queried the correct repository URL explicitly.

Source recovery is still open. All currently advertised homelab-ops branches
were fetched, without merging or changing the working tree. None contained
`automation/gitlab-backup/gitlab-backup-run.sh` or `gitlab-restore.py` in
their current trees; the all-ref path history query also returned no commits.
The old `run-gitlab-backup.sh` is present but is not the deployed release.
The restore/smoke commit IDs cited in the runbook therefore remain unverified
in this checkout; locate the other workstation's branch/repository before
claiming the deployed code is reproducible from Git.

| Gate | Evidence and remaining work |
|---|---|
| Old-data Git SSH read/write | Passed for the sampled repository; not an exhaustive check of all repositories. |
| Runtime persistence | Bind mounts and placement verified; restart/host-loss recovery still needs independent evidence. |
| Native remote backup | Earlier download comparison found four matching payload files and zero differences; remote COMPLETE exists. |
| Restore rehearsal | Existing runbook records two attempts with a successful rehearsal; original execution receipts and corresponding source have not been recovered in this audit. Do not describe it as never attempted or as independently reverified. |
| Failure cleanup | Earlier inspection found restore stages a raw archive without guaranteed failure cleanup/recovery, while backup retains two encrypted local sets. These do not establish the owner's zero-junk failure invariant. Fault injection must use an isolated target. |
| Registry recovery | Native set excludes registry; registry backup and restore remain a separate open gate. |
| User compatibility | Browser login, runner execution and actual registry image push/pull remain unverified. An HTTP 401 or tag listing alone is not an image round-trip. |
| SSH operator access | VM120 host identity mismatch must be resolved using a trusted console/source before more direct host operations. Git service host-key validation is a separate check. |

This update changes internal verification evidence only. No public app API or
configuration changed, so public/user-facing documentation needs no update.

## Runner smoke verification plan

The existing runner is inside the homelab-ci rootless Docker daemon on VM100,
not the host Docker daemon. `gitlab-runner verify` returned exit 0 against the
migrated GitLab. This proves registration/connectivity, not job execution.

Use a temporary `codex/` branch in its existing homelab-automation project,
replacing only that branch's CI definition with a bounded checkout test using
the runner's permitted docker CLI image. Verify checked-out commit and an
existing repository file. No deploy jobs, migrations or registry writes are
part of this test. Record job completion from the runner and remove the test
branch after it terminates. The default branch remains unchanged.

### Runner result

- Temporary commit `ac2f697` was pushed to
  `codex/gitlab-migration-runner-smoke-20261101` in homelab-automation.
- Existing project runner ID 1 received job **2052**, project **2**. The
  bounded job asserted checkout HEAD equals CI_COMMIT_SHA and verified the
  pre-existing runner playbook was present.
- Runner output recorded `Job succeeded` and then `Submitting job`,
  `job-status=success`, `code=200`, `bytesize=3930`. GitLab accepted the result.
- Receipt: https://gitlab.dungxbuif.com/dungxbuif/homelab-automation/-/jobs/2052
- The temporary remote branch was deleted after completion and its absence
  checked against the same repository. Main remained
  `b7dbfce72921675e6d96b6adb3e6b05f0aa38551`.
- This closes basic runner checkout/execution compatibility. It does not
  prove Docker-in-Docker builds, registry image push/pull, protected production
  deployment, or behavior of every application pipeline.
- Inventory correction: VM100 has a GitLab Runner in homelab-ci's rootless
  Docker daemon; inspecting only host Docker or a system gitlab-runner unit
  misses it. No runner was created, re-enrolled or restarted.

## Registry round-trip plan

Use a second temporary CI branch, existing runner and project-scoped CI registry
credentials. Before writing, obtain pull/push/delete scope and check that the
test tag is absent. Build a tiny scratch image with a unique job marker, push,
remove its local copy, pull by digest and verify its marker. Delete only the
unique test tag using the GitLab registry tag-reference endpoint, then verify
404. No shared image digest or production tag is deleted. All secret handling
stays in process memory/temporary Docker auth storage with cleanup.

The job fails if required scope or cleanup support is missing, or if any
verification fails. Untagged registry blobs may still require the registry's
normal garbage collection; tag deletion alone is not physical reclamation.
Reference: https://docs.gitlab.com/api/container_registry/#delete-image-tags-by-reference

### Registry round-trip result

Job **2055**, pipeline **635**, commit `453e87a`, passed on the existing runner:
https://gitlab.dungxbuif.com/dungxbuif/homelab-automation/-/jobs/2055

- Pulled the pre-migration automation-ee image with `pull_policy: always`
  and CI registry authentication, then executed inside it.
- Scoped registry token included delete, pull and push. Docker info/login,
  scratch image build, push, local image removal, pull by digest, and marker
  comparison all passed.
- Verified digest:
  `sha256:3d06ff7468786ebb52f6adc2a5fd818699ae112aeff5a3553483cb047b4ba6cc`.
- Exact repository: `dungxbuif/homelab-automation/migration-smoke`.
- Test tag `job-2055` was deleted by reference and HEAD returned 404.
  The pulled local image was removed. Do not infer physical blob reclamation
  from this; untagged blobs are left to normal registry GC.
- Jobs 2053/2054 failed before push because the test passed `--provenance`
  to the existing legacy builder. Removing that unsupported test flag fixed
  the smoke test. No production runner/image configuration was changed.
- Temporary branch `codex/gitlab-registry-smoke-20261101` was deleted after
  success and checked absent; main still points to
  `b7dbfce72921675e6d96b6adb3e6b05f0aa38551`.

### Authenticated browser result and remaining boundaries

The existing Chrome session opened the GitLab dashboard as Dũng, showed 38
personal/member projects and accessed the protected job pages including 2055.
This verifies authenticated web access and project/job navigation with the
current session. It does not independently test entering a password, 2FA or
account recovery; no logout/password reset was performed.

Functional evidence now covers sampled old-data Git SSH read/write, real CI
checkout/execution, old registry image access and a new image push/pull round
trip. Durability remains open: locate the deployed backup source, prove the
failure-cleanup invariant and registry recovery, and verify scheduled backup
freshness/restore evidence. Do not equate the functional smoke pass with full
production/DR completion.
