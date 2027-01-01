# Homepage `prod-0.0.2` release

Status: ops verification failed with healthy candidate

## Behavior and decision

The previous release, `prod-0.0.1`, is live. Its first ops deployment attempt
had a manager socket mounted into the runner container but not the job
container. The deploy executor now passes the socket through to its jobs.
The next release closes two gaps left by that rollout. The app's tag guard
must require the exact tip of `main`. Ops must verify container health and
HTTPS content, write a JSON receipt, and restore the exact prior service
specification if rollout verification fails.

Keep the existing Swarm service on VM100 with one replica on
`edge-http-net`. It has no published port, mounts, configs, runtime secrets,
or runtime environment overrides. The image owns the static HTML and
`migration.enabled: false` records its stateless delivery. The routes remain
`https://dungxbuif.com/` and `https://www.dungxbuif.com/`.

Use the dedicated GitLab build and deploy runner patterns exercised by
Family Tree. The ops job validates the manifest and catalog, pulls the
promoted digest, verifies the actual local Swarm task and both HTTPS
responses, and records evidence. The deploy job holds the Homepage
production resource group through its health check and any rollback.
Rollback uses Docker's captured previous specification only after comparing
it with the pre-deployment specification. A separate verify job rechecks the
active task and endpoints and publishes the JSON artifact.

## Verification plan

- Check protected source and receipt refs, runner assignments, and scoped
  CI variables against the existing 1Password credential.
- Run the app contract tests, Linux amd64 build, and isolated HTTP smoke.
- Test the rollout and rollback behavior locally with a fixture for Swarm.
  Lint both GitLab configurations and verify only Homepage jobs are selected.
- Confirm both GitLab pipelines, both HTTPS aliases, the exact live image,
  the healthy task and receipt artifact after the release.

## Outcome and root cause

Source pipeline [#94](https://gitlab.dungxbuif.com/homelab/homepage/-/pipelines/94)
built and promoted commit `8bd29a4e826f75754827380ccdf6d612c910037b` at
`sha256:bd36a3472e4ee88599113af197b945b9968ea32ab630c223e6c684ab5c222c88`.
Ops pipeline [#95](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/95)
ran only Homepage jobs from commit `59568d68084e37ed95c173dc4634e380b57390e1`.
Validation succeeded. Deploy job [#282](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/282)
confirmed the digest and HTTP content but refused rollback when the raw
`PreviousSpec` comparison differed. The verify job was skipped. The
candidate remained the healthy live image and both VPS-facing routes
returned HTTP 200 with the exact source content.

Docker exposes the default task restart policy and container stop grace
period in the active `Spec` and omits them from a historical `PreviousSpec`.
Expanding just those two defaults in the observed `PreviousSpec` reproduced
the job's recorded prior-spec SHA-256
`ad3603aabad1f646f98971bf5e92c6925d56bd13a234f7185a0904d2fa5e5805`
exactly. The next release will compare those representations with the two
missing defaults expanded and retain explicit values for comparison.
