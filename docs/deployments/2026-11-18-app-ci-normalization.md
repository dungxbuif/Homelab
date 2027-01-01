# App CI normalization

Normalize the first three release publishers on the role-based build runner. Use the LAN registry variables for image push, record the immutable digest, and send the desired-state commit and app receipt to `homelab/homelab-ops` together. A protected production tag must pass the source-branch guard before image publication.

Application CI publishes images and metadata. The ops repository owns deploy, health verification, migration and rollback. The first three apps have no declared active migration. Existing non-production image publication may retain its protected refs where applicable.

Verify the CI job graph, shell syntax, digest and namespace checks, and refusal to replace a conflicting receipt in a local Git fixture. Before release, check live runner assignment, the registry/promotion credentials, and protected refs on each GitLab project. This changes the internal release workflow without affecting user-facing behavior or APIs.

Prepare the Family Tree app publisher with the same runner role, rootless Docker service, protected source tag, explicit registry credentials and atomic receipt push. Its production release needs the matching ops manifest and delivery jobs before the protected tag can be created.

## Local verification

- Homepage, k8s-syntax, Mezonhook and Family Tree CI YAML parsed and their changed shell passed syntax and diff checks. The two k8s-syntax promotion contract assertions passed.
- Homepage, k8s-syntax and Mezonhook passed their image health checks using existing local `linux/amd64` images.
- The first three promotion scripts created the expected three receipts in an isolated Git fixture on the `alpine/git:2.47.2` runner image. All three replays succeeded after unrelated apps advanced ops `main`. Homepage rejected a conflicting receipt digest and preserved the prior `main`. Git may reject a concurrent promotion if another app advances ops `main` before the atomic push. In that case, retry the GitLab promotion job so it clones the updated branch.
- Family Tree delivery still depends on a production ops rollout contract and storage/rollback verification. The [remaining app matrix](2026-11-18-remaining-apps-release-readiness.md) tracks the source, migration and deployment prerequisites for each other project.

Live GitLab runner and token scope, registry push, and Swarm delivery are pending. Local code changes do not activate a production release.
