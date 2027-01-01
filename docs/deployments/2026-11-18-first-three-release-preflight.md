# First three application releases

Scope: `homepage`, `k8s-syntax`, and `mezonhook`. Run the steps in this order and capture each application's receipt before proceeding to the next.

| App | Manifest | Public checks | Migration | Catalog |
| --- | --- | --- | --- | --- |
| `homepage` | `environments/prod/homepage.yaml` | `/` on apex and `www` | Disabled | Match the `homepage` entry |
| `k8s-syntax` | `environments/prod/k8s-syntax.yaml` | `/healthz`, `/readyz` | Disabled in the current manifest. Keep the existing `k8s-syntax-data` volume and review backup/restore evidence before enabling migration. | Manifest only |
| `mezonhook` | `environments/prod/mezonhook.yaml` | `/` | Disabled | Match the `mezonhook` entry |

## Before creating a source tag

- [ ] Review the exact ops bootstrap ref and GitLab namespace. Local `main`, cached `origin/main`, and the current local branch differ. Confirm that existing app jobs remain on the chosen ref.
- [ ] Check the build runner is online, assigned to the app project, and has three build slots. The target tag is `ci-build`. Add it alongside `homelab-mac` before changing app CI rules and retain the legacy tag until the remaining consumers are migrated.
- [ ] Check the ops runner is online, protected, scoped to `homelab/homelab-ops`, and has one slot and the Swarm manager socket. The target tag is `cd-production`. Add it alongside `homelab-vm100-deploy` before switching ops jobs. Current validation jobs use `homelab-vm100`; move the three matching release checks together after confirming the new tag and image allow-list.
- [ ] Verify the protected source tag pattern `prod-*`, protected ops tag pattern `*-prod-*`, and masked, protected credentials. Use separate registry write and read scopes via `LAB_REGISTRY_*`. Confirm the application promotion credential can write to the ops repo and create its receipt tag.
- [ ] Confirm the app publishes to the actual GitLab project namespace via `LAB_REGISTRY_HOST`. Existing manifests refer to the previous `dungxbuif` namespace. Set the destination to `homelab/homelab-ops` in each app promotion. For Homepage and Mezonhook, promote the catalog repository along with the digest and source SHA. Retain the previous service image reference as recovery evidence.
- [ ] Confirm the receipt tag is tied to the manifest's source tag. Require matching service, environment, immutable image, full source SHA, and matching per-app catalog metadata where applicable. Compare digests on the exact release, not across catalog entries.
- [ ] Run CI lint for the selected ops ref and confirm each receipt tag enables only that app's validate, deploy, and verify jobs. Before the first delivery, use a sandbox image to check pull and health from the cluster.
- [ ] Verify the current Swarm service image is recoverable. Existing catalog `rollback_image` values are historical tags. Record the actual pre-update image by digest and confirm its availability, especially after registry cleanup.

## Delivery evidence

- [ ] Record source SHA, source tag, receipt tag, app and ops pipeline IDs, and registry digest. Check that Swarm reports `completed` and the active service spec matches the promoted digest. `Running` alone also matches a task surviving an automatic rollback.
- [ ] Confirm each route above succeeds and record the health result. Swarm container health can trigger automatic rollback. An external route verification failure occurs in a separate job and requires operator diagnosis and, where needed, recovery from the recorded previous deployment.
- [ ] For `k8s-syntax`, capture the migration decision and the service mount configuration. An enabled migration requires an explicit command, a reviewed backup, and the promoted image digest.

## Local verification

The three release jobs call `automation/swarm/validate-release.sh`. The three deploy paths call `automation/swarm/verify-service-rollout.sh` before reporting success. The six existing Swarm GitOps contract checks, shell syntax check, CI YAML/dependency parse, and `git diff --check` passed locally. Rollout verification accepted a mocked completed update and rejected both a rollback and a task with a mismatched digest. The historical Mezonhook manifest needs a full source SHA on its next promotion. Live GitLab lint, scheduling, and Swarm delivery remain pending.
