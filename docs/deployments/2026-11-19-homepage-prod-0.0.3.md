# Homepage `prod-0.0.3` release

Status: verified on 2026-11-19

Release `prod-0.0.2` reproduced a Docker API representation difference
between active and historical specifications. Expand the observed Docker
stop-grace and restart defaults when absent before comparing rollback specs
or fingerprinting them. Treat explicitly different values as drift.
[Previous release evidence](./2026-11-19-homepage-prod-0.0.2.md)

Run the regression fixtures, GitLab CI lint, and source-bound Linux amd64
image smoke before tagging. Confirm the app and ops pipelines, exact
running digest, healthy Swarm task, both public routes, and receipt's
rollback fingerprint against the live API after rollout.

## Production receipt

- Source tag `prod-0.0.3` points to
  `3929caacefe6420528f3e250683eae5e8e21ca94`. The Mac runner completed
  guard, build/smoke and promotion in
  [app pipeline #97](https://gitlab.dungxbuif.com/homelab/homepage/-/pipelines/97).
- The promotion commit on `homelab-ops/main` is
  `60be7b6f4e369ca85aa243daa0779dea79772b44`. Protected receipt
  `homepage-prod-0.0.3` selected only Homepage validation, deploy and
  verification in [ops pipeline #98](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/98).
- Desired state and the running Swarm task use
  `registry-gitlab.dungxbuif.com/homelab/homepage@sha256:9de118811ffaed799859b4c697611b0a4bb862a003f7a3749380fbb2bf8b6be0`.
  Task `mrweygf8bf6pyqti1ol3wcz80` was healthy on `vm100-prod` after
  the Swarm update completed.
- Both HTTPS aliases returned 200 through the public VPS. Their response
  bytes matched `index.html` and the image checksum
  `48fd6a7dfd4f3c67064072a811402723efa5b115d3acd219141d18dc7b888b63`.
- The artifact from [verify job #292](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/292)
  reports `verified` and `migration: disabled`. The live
  `PreviousSpec` has the same fingerprint as the receipt,
  `719f5d6bf742f0444eab53904383ebeafa43d7175fffb6fce1be6ecc98e0ef4b`,
  and points to the previously healthy digest
  `sha256:bd36a3472e4ee88599113af197b945b9968ea32ab630c223e6c684ab5c222c88`.
  The live active fingerprint also matches the artifact. Rollback was
  exercised with failing HTTP fixtures locally.
- Both CI lints passed. Main pushes generated zero pipelines. The app
  contract suite passed 7 tests, the ops Homepage suite passed 27 tests, and
  the Linux amd64 image smoke matched the source HTML byte-for-byte.
