# Identity, secret and app restoration handoff

Status at 2027-01-02 00:00 ICT: code is prepared; the secret migration and four personal app releases are **not** accepted in production. This page records the remaining gates without secret values.

## Verified or integrated

- Keycloak realm `dungxbuif` and its Google owner sign-in passed the earlier live check. The `master` local break-glass login passed, but its durable 1Password recovery item and temporary-admin cleanup still need verification.
- GitLab and Grafana OIDC pilots passed earlier live checks. The four personal apps have reviewed feature branches; their login release and end-to-end acceptance remain pending.
- [Ops !222](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/222) put RelayHub's canonical OIDC release contract in `main`. [MyPocket !45](https://gitlab.dungxbuif.com/homelab/mypocket/-/merge_requests/45) corrected migration version 66 and human/agent login guidance on its OIDC feature branch.
- The [secret migration integration MR !220](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/220) contains stacked [Family migration !226](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/226), [host-local file protection !227](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/227), [Whiteboard native CLI !228](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/228), and [Infisical scope evidence !229](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/229). These merges did not move live secret values or restart consumers.
- [Homelab docs !13](https://gitlab.dungxbuif.com/dungxbuif/homelab/-/merge_requests/13) and [!14](https://gitlab.dungxbuif.com/dungxbuif/homelab/-/merge_requests/14) record the migration and Whiteboard recovery contracts.

## Gates before production mutation

1. Finish owner-controlled identity steps: create the separate Infisical Google OAuth client, store it in 1Password, complete its guarded owner account link, prove Google and local-admin login, and reconcile the `master` break-glass recovery item. The OAuth creation and 1Password access were waiting for the owner's action-time confirmation or unlocked Mac at this checkpoint.
2. Review and merge the secret migration MR only after its catalog, machine identity, consumer and rollback contracts are internally consistent. Of 32 file entries, 24 have a conditional host-local renderer and eight remain explicitly blocked pending host split or schema/consumer review. No catalog declaration alone proves host enrollment or consumer health.
3. On the exact target host, enroll the root-owned host identity, provision private recovery storage, establish Infisical machine identity, and run live scope probes. A 404 on a nonexistent owner resource is inconclusive, never proof of a denied consumer. Read evidence alone does not verify write denial or effective policy; the receipt keeps `production_accepted=false` until those gates are independently resolved.
4. Per consumer, stage one secret, verify exact target bytes/owner/mode or Swarm attachment, restart only the declared consumer, perform a real application health/login/data probe, and retain its predecessor snapshot until accepted. Remove the corresponding local credential only after that consumer's rollback and functional tests pass. The eight blocked file entries are excluded from bulk cutover.
5. For each personal app, complete source MR review and release prerequisites (runner assignment, protected `prod-*` source tag, masked/protected `HOMELAB_OPS_PUSH_TOKEN`, protected ops receipt tag, app-specific CI rules). Create exactly one owner source `prod-<semver>` tag from app `main`; the app Mac pipeline builds and promotes a digest, and the ops pipeline alone migrates, deploys, verifies and rolls back on VM100. No manual second tag or app-pipeline SSH deployment.
6. Use the protected stopped-baseline restoration workflow in [ops !225](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/225) only after its merge and first capture/apply acceptance. Last observed personal app runtime baseline was stopped (0/0); recheck live state before any restore or release.

## Current limits

No live secret values were migrated, no old local credentials were removed, and no personal app was tagged or restarted by the work recorded here. Infisical direct Google login and the personal app Google login paths still require live owner sign-in acceptance. Public app documentation only changed where user login behavior changed (MyPocket); this handoff describes internal operations.
