# Homepage `prod-0.0.1` first GitOps release

Status: complete

## Intended behavior

The protected `homepage` source tag `prod-0.0.1` builds and pushes one
immutable image on `homelab-ci-build`. The promotion job writes that digest to
`homelab-ops/main` and creates the protected receipt tag
`homepage-prod-0.0.1`. Only the receipt pipeline may deploy the image to the
VM100 Swarm through `homelab-cd-production`.

## Credential decision

- `homepage` uses a dedicated project access token issued by
  `homelab-ops`, not a token issued by the application project.
- The token has only `write_repository`, is stored in the single
  `Homelab Secret` vault, and is exposed to the protected source tag as
  `HOMELAB_OPS_PUSH_USER` plus masked `HOMELAB_OPS_PUSH_TOKEN`.
- Registry credentials remain separate from repository promotion credentials.

## Runner incident and repair plan

App pipeline `22` and ops validation job `63` succeeded. Ops deploy job `64`
failed before changing the Swarm because the Docker executor created its job
container without `/var/run/docker.sock`. The runner container itself already
has the VM100 rootful socket, but its `runners.docker.volumes` contained only
`/cache`.

Repair the dedicated deploy runner configuration so job containers receive
`/var/run/docker.sock:/var/run/docker.sock`, restart only
`homelab-gitlab-runner-deploy`, verify the runner is online and sees
`Swarm.ControlAvailable=true`, then retry the existing ops pipeline. Do not
rebuild the image, create a second source tag, or bypass GitOps.

## Verification checklist

- [x] Source tag is protected and points at `homepage/main`.
- [x] App pipeline builds, pushes, records an immutable digest, and succeeds.
- [x] `homelab-ops/main` contains the promotion commit.
- [x] Receipt tag `homepage-prod-0.0.1` exists and is protected.
- [x] Ops validation runs on the protected production runner.
- [x] Deploy job sees the rootful VM100 Swarm manager socket.
- [x] Swarm service runs the promoted digest
  `sha256:acbcf29194238c8b014bdbb8c6d0b6dafbde01bcd63406c8d8551b9c301573c2`.
- [x] Production health verification succeeds; `https://dungxbuif.com/`
  returned HTTP 200 after rollout.
- [x] Temporary and stale bootstrap credentials are revoked after setup
  evidence is collected.

The manifest declares `migration.enabled: false`, so this release correctly
performed no migration job. Ops pipeline `24` finished successfully after the
runner repair; both deploy job `66` and verification job `65` ran on
`homelab-cd-production`.

One replacement break-glass PAT remains in the `Homelab Secret` vault as
`credential - gitlab - bootstrap-api - master`. It is not a CI variable. The
server-enforced expiry is `2027-11-18`; rotate it before that date. The prior
unknown-value master and the temporary setup PAT were revoked.
