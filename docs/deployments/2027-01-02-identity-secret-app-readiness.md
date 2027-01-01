# Identity, secret and app restoration handoff

Updated 2027-01-02 after source OIDC merges and secret-engine review: code is prepared; the secret migration and four personal app releases are **not** accepted in production. This page records the remaining gates without secret values.

### Live core and release checkpoint (2027-01-02)

Read-only checks after the source merges found VM100 GitLab, Keycloak,
Infisical, Grafana and DB-management services at `1/1`; RelayHub, Family,
MyPocket and Whiteboard/devtool services remain `0/0`. Pi5 PostgreSQL is
`17.12` and healthy, with PgBouncer running. The VPS has its Traefik,
Rathole and NetBird control containers running, and Pi5 has its edge Traefik
and Rathole containers running. Public Keycloak discovery still advertises
`https://identity.dungxbuif.com/realms/dungxbuif` as issuer. Container
running state is not a full client-path or login acceptance test.

The protected RelayHub capture [pipeline #224](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/224)
produced a metadata-only candidate at `2027-01-01T19:42:52Z`. Review confirmed
its old app service attaches `relayhub_v1_staging_db` and publishes host port
`18080`. The DSN target remains unverified. The candidate's 24-hour apply
gate means it must be recaptured near any eventual restore; it was not
enrolled on ops `main` or applied. All personal apps stay stopped.

The latest secret integration head `f6cf6cc` merged cleanly in a local
merge-tree against fetched ops `main`; its reference-only catalog validates
at 92 entries, 13 target projects, seven target machine identities, nine
coupled boundaries and seven execution gates. With the pinned PyYAML 6.0.2
environment, 96 focused migration tests passed (one optional skip) and
`git diff --check` passed. These are source checks, not a live Infisical
license, scope, secret projection or consumer acceptance. Live reconciliation
remains held at the license/effective-scope and credential-custody gates.

For the requested PostgreSQL 18.7 destination, the completed PG17.12 stage is
not enough: GitLab must first advance through its supported 19.x stops.
The scoped VM120 GitLab recovery set still needs independent host-key
attestation and a successful isolated restore receipt. This is a database and
application-data cutover safeguard, not a VM-wide backup requirement. See the
[PostgreSQL upgrade plan](2027-01-01-postgresql-18-7-upgrade.md).

## Verified or integrated

- Keycloak realm `dungxbuif` and its Google owner sign-in passed the earlier live check. The `master` local `homelab-admin` credential obtained an Admin API token, but **interactive master-console login**, its durable 1Password recovery item and temporary-admin cleanup are not yet verified.
- Infisical remains on human local-account login. A read-only DB metadata check confirmed one accepted, unlocked local super-admin account with a password hash; the public `/login` route returned HTTP 200. The account is `dungxbuif@gmail.com`, distinct from the Keycloak Google owner email. Authenticated Infisical login, organization/project access and 1Password recovery custody remain unverified; no password value was read. On 2027-01-02, Google Cloud Credentials showed the unused `Infisical Homelab Google Login` OAuth client in **Deleted credentials**, while `Keycloak Homelab Identity` remained in the active client list. Do not restore the Infisical client for this local-login decision.
- Grafana owner Google → Keycloak OIDC login and local admin recovery login passed live checks. GitLab's OIDC configuration and public route are active, but the existing owner account ID 2 has no linked OIDC identity; its Google login is **not** accepted yet. The four personal app OIDC source MRs have since merged into their `main` branches: [RelayHub !2](https://gitlab.dungxbuif.com/homelab/relayhub/-/merge_requests/2), [Family !2](https://gitlab.dungxbuif.com/homelab/my-family-tree/-/merge_requests/2), [MyPocket !44](https://gitlab.dungxbuif.com/homelab/mypocket/-/merge_requests/44), and [Whiteboard !6](https://gitlab.dungxbuif.com/homelab/devtool/-/merge_requests/6). No source `prod-*` tag was created. Their login release and end-to-end acceptance remain pending.
- Read-only Chrome review while signed in as GitLab `dungxbuif` confirmed profile user ID `2` and the **Service sign-in → Connect Homelab Keycloak** link under Access → Password and authentication. No Keycloak account is listed as connected. [GitLab's OmniAuth instructions](https://docs.gitlab.com/integration/omniauth/#link-an-omniauth-provider-through-profile-settings) call for linking from this signed-in profile so the existing account remains the target. Connecting it grants another login path into the owner account; action-time owner confirmation is pending. Do not use automatic email-based linking or sign out into a new-account flow. After a confirmed link, verify the same GitLab user ID, group ownership and existing access through a fresh Keycloak sign-in, while retaining local recovery.
- [Ops !222](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/222) put RelayHub's canonical OIDC release contract in `main`; [ops !232](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/232) added a disabled canonical client preparation that consumes an existing Infisical-projected secret. The old [ops !216](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/216) was closed: its branch included stale `sso.dungxbuif.com/realms/homelab` routes and would delete the newer release contract/tests. No client was provisioned live.
- [MyPocket !45](https://gitlab.dungxbuif.com/homelab/mypocket/-/merge_requests/45) corrected migration version 66 and human/agent login guidance before its source MR merged. [MyPocket !46](https://gitlab.dungxbuif.com/homelab/mypocket/-/merge_requests/46) added a protected-tag-only exact-digest API/web image smoke dependency before ops promotion; the first live tag pipeline has not run.
- The [secret migration integration MR !220](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/220) contains stacked [Family migration !226](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/226), [host-local file protection !227](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/227), [Whiteboard native CLI !228](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/228), [Infisical scope evidence !229](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/229), [engine checkpoint/scope gates !230](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/230), and [read-only policy fingerprints !231](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/231). These merges did not move live secret values or restart consumers. The three reproduced P1 engine defects were fixed in [!234](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/234); a wrong-host cleanup execution gate was added in [!242](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/242). On 2027-01-02, 108 focused migration tests passed on a clean merge of the feature head with ops `main` (one optional skip). MR !220 remains Draft pending catalog/consumer review and live prerequisites; test success does not prove production secret scope or rollback.
- [Homelab docs !13](https://gitlab.dungxbuif.com/dungxbuif/homelab/-/merge_requests/13) and [!14](https://gitlab.dungxbuif.com/dungxbuif/homelab/-/merge_requests/14) record the migration and Whiteboard recovery contracts.

## Gates before production mutation

1. Finish owner-controlled Keycloak identity steps: verify interactive `master` break-glass login and its durable 1Password recovery item; verify the existing GitLab owner account link and login only after explicit owner approval. Infisical Google/Keycloak SSO is **not** a gate: the owner chose its existing local account for now. See the [Infisical local-auth decision](2027-01-02-infisical-local-auth-decision.md). The old [Infisical Google MR !221](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/221) is closed and must not be deployed.
2. Review the secret migration catalog, machine identity, consumer and rollback contracts before merging Draft [ops !220](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/220). Of 35 restricted-file entries, 29 have a conditional host-local renderer and six remain blocked. The reproduced P1 engine defects have fixes and regressions, but live prerequisites remain. [Ops !250](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/250) added scoped VPS GitLab Rathole TOML projection; [!251](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/251) split Mac oMLX auth files; [!252](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/252) and [!253](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/253) inventoried and guarded six NetBird YAML secrets. [Ops !254](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/254) split runner auth files by host and [!255](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/255) added an exact-stanza TOML renderer.

   [Ops !257](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/257) corrected the VM110 runner contract after read-only current-GitLab Rails inspection showed only runner IDs 9, 10 and 11; ID 6 in VM110's root-owned 0600 config is no longer registered. The obsolete VM110 runner container was stopped reversibly; its config/token remain untouched for final credential cleanup. GitLab group readback then showed #9, #10 and #11 online, zero offline. VM110 is now a retirement candidate, not an Infisical token delivery. At that readback, the three registered runner file projections remained blocked pending parser/rehearsal/cutover acceptance. Catalog validation passed (92 entries, 13 projects, 7 identities, 9 coupled boundaries, 7 execution gates); 75 relevant migration tests passed with one optional skip and 15 secret-output scan tests passed. No runner token was read, rotated or migrated.

   On 2027-01-02, [ops !258](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/258) recorded VM100's missing system `tomli`; [!259](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/259) installed a dedicated, root-owned Python environment with pinned `tomli==2.2.1` and rehearsed the exact runner renderer with synthetic TOML on VM100. A second Ansible apply changed nothing, and a guarded rollback passed check mode. [Ops !260](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/260) placed the same applied playbook and requirement on protected ops `main`, independent of Draft !220. VM100's actual runner file remains `root:root` 0600; GitLab runner IDs 9, 10 and 11 were online after the apply. The VM100 parser/synthetic-render gates are met, but all three runner token deliveries remain blocked for credential custody and individual stop/recreate/online acceptance. No live runner token was inspected or changed.

   [Ops !261](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/261) verified both Mac runner config paths remain mode 0600, Mac Python 3.15.2 provides `tomllib`, and the reviewed renderer patches each selector correctly with synthetic two-runner fixtures. Both Mac runner containers were up; no live auth file was opened. Parser and synthetic-render checks have now passed for all three registered runners. Their catalog entries stay blocked until credential custody, predecessor recovery, and individual stop/recreate/online acceptance are completed.

   VPS server/client rotation still needs container recreation, rollback and HTTPS/SSH probes; oMLX requires both files staged while it and affected clients are stopped, exact subkey equality, restart and admin/inference probes. NetBird control and relay need one gated cutover with container recreation and peer/API probes. Follow the [oMLX cutover runbook](/docs/runbooks/omlx-secret-migration.md) and [NetBird secret cutover runbook](/docs/runbooks/netbird-secret-migration.md). No catalog declaration alone proves host enrollment or consumer health.
3. On the exact target host, enroll the root-owned host identity, provision private recovery storage, establish Infisical machine identity, and run live scope probes. A 404 on a nonexistent owner resource is inconclusive, never proof of a denied consumer. Read evidence alone does not verify write denial or effective policy; the receipt keeps `production_accepted=false` until those gates are independently resolved.

   Read-only production DB scope check on 2027-01-02: Infisical has one organization,
   four projects in total (only `homelab-acceptance` is a Secret Manager project),
   one `Instance Admin Identity`, zero Universal Auth registrations, and one
   `secrets_v2` record/version. The other three are product-specific projects
   for certificate management, PAM and secret scanning. The prepared
   [machine-identity catalog](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/220)
   declares 13 target projects and seven machine identities; those are not
   present in the live database. This count does not inspect or attest any
   secret value, effective scope or custody. Do not mark the migration
   accepted or start consumers until the actual projects/identities exist and
   the positive and negative access probes pass.

   A further read-only API review found that the running Infisical v0.167.32
   uses `GET /api/v2/organizations/{organizationId}/workspaces` and
   `GET /api/v1/identities?orgId=...`; the draft reconciler used older list
   calls. More critically, its identity membership API does not accept the
   catalog's `environment`/`paths` fields, and this instance has no custom-RBAC
   license configured. A project-wide `viewer` binding would not satisfy the
   declared folder boundary. [Ops !246](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/246)
   corrected the read routes and now blocks live reconciliation *before any
   project or identity mutation*. The fix passed 79 relevant tests (one optional
   native test skipped) and catalog validation; no live reconciliation ran.
   Keep Infisical human login local as decided. Before enabling machine
   identities, choose a supported scope model, implement it against the
   deployed API, and prove effective read/write access. The prepared catalog
   and successful dry-run are not production acceptance.

   The seven-machine-identity catalog assumes Infisical's **Homelab license**
   budget of ten total human/machine identities; it is a target, not a license
   observed on this instance. Infisical now offers that license free for
   self-hosted, personal **non-commercial** use, including custom roles and
   folder permissions. The owner must obtain it with their Community account,
   OpenPGP public key, open-book exam and license agreement; it expires after
   one year unless renewed. Because these apps may later be used in production,
   confirm their intended commercial status before requesting or applying this
   license. If eligible and issued, install it through the reviewed secret
   delivery path, then adapt the reconciler to the licensed API and prove
   positive and negative access. Otherwise redesign for an applicable plan or
   manager before migrating any live secret. See [Infisical's license terms](https://infisical.com/homelab)
   and [ops !256](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/256).

   [Ops !247](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/247)
   also corrected project setup: new projects request no default environments,
   and each declared `prod`/`shared` environment is read or created and
   verified before its folders. Existing environments are not removed. This
   remains source preparation only; the scope preflight still blocks live
   reconciliation and no project/environment was created on production.
4. Per consumer, stage one secret, verify exact target bytes/owner/mode or Swarm attachment, restart only the declared consumer, perform a real application health/login/data probe, and retain its predecessor snapshot until accepted. Remove the corresponding local credential only after that consumer's rollback and functional tests pass. The six blocked file entries are excluded from bulk cutover.
5. For each personal app, finish release prerequisites. Read-only GitLab review confirmed Mac runner #9 availability, protected `prod-*` source tags, masked/protected/hidden `HOMELAB_OPS_PUSH_TOKEN`, protected ops receipt tags, and app-specific ops CI rules; token validity and release bot tag capability remain unproven. Create exactly one owner source `prod-<semver>` tag from app `main`; the app Mac pipeline builds and promotes a digest, and the ops pipeline alone migrates, deploys, verifies and rolls back on VM100. No manual second tag or app-pipeline SSH deployment.
6. The protected stopped-baseline restoration workflow in [ops !225](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/225) is now merged into ops `main`. Runner verification and four capture-only jobs passed. A reviewed baseline still needs enrollment on protected `main`, and the first apply needs live acceptance before restoring any app. Last observed personal app runtime baseline was stopped (0/0); recheck live state before any restore or release.

### Stopped-app recovery source integration (2027-01-02)

Ops !225 merged as `c3bd1deb` after a clean merge-tree check against current
ops `main` and 14/14 focused tests. The protected web-pipeline jobs capture
metadata, then can restore an explicitly reviewed stopped service group at its
existing immutable digests with Docker version guards, health checks and
replica-only rollback. No baseline JSON was enrolled and no service was scaled
by this merge. This is internal recovery tooling; personal app login and
public API behavior remain unchanged.

Runner #10 was observed online, protected, assigned to ops and tagged
`homelab-vm100-deploy`. Capture-only pipelines on protected ops `main` passed:
[RelayHub #224](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/224),
[Family #225](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/225),
[MyPocket #226](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/226),
and [Whiteboard/devtool #227](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/227).
Each emitted a metadata-only `stopped-app-*-candidate.json` artifact. These
captures prove the read path and show the old digest/configuration, not that
the old runtime is safe to restore. The artifacts have a seven-day GitLab
retention setting; the baseline's capture-age guard is shorter and must be
rechecked before apply.

Review findings before any apply:

- RelayHub's app service still references `relayhub_v1_staging_db`. Check the
  actual secret target and database role against the intended production DB;
  the name alone is inconclusive. A read-only Pi5 query on 2027-01-02 confirmed
  two distinct databases: `relayhub` (owner `relayhub`, 30 public tables) and
  `relayhub_v1_staging_20261030` (owner `relayhub_v1_staging_app`, 33 public
  tables). Swarm metadata confirms the stopped app attaches the staging-named
  secret, but Docker does not reveal its value through `secret inspect`.
  Neither database should be inferred as the desired production target until
  the DSN is checked through an authorized secret path. Its API/admin images
  match the versioned RelayHub manifest digests.
- Family binds `/opt/apps/family-tree/uploads` on its placement host. Verify
  the host and upload directory contents, backup/restore path, S3 access and
  target database before reactivating it. Read-only inspection confirmed the
  service is constrained to `vm100-prod`, the bind directory exists as
  `ubuntu:ubuntu` mode `0700` and currently has zero files (4 KiB directory
  allocation). Runtime metadata points at the `family-tree` bucket/prefix on
  `https://storage.dungxbuif.com`; bucket contents and credentials were not
  read. An empty local directory does not prove that S3 data is present.
- MyPocket's old API/worker specs include credentials in environment keys,
  including Google, database, cookie/JWT, AI/OCR and S3 related keys. The
  capture contains key names only. Do not treat restoration of this old spec
  as the Infisical migration or the OIDC release. Review and migrate each
  credential before retiring its local predecessor.
- Whiteboard/devtool has separate backend, collaboration and worker Swarm
  secret references plus an MCP audit volume. Read-only inspection confirmed
  `devtool-mcp` is constrained to `vm100-prod`, attaches
  `whiteboard_mcp-audit` at `/var/lib/whiteboard-mcp`, and the named Docker
  volume exists on that host. Follow-up metadata inspection on 2027-01-02
  found one 11,412-byte audit file, mode 0600 and UID/GID 1001; the pinned MCP
  image runs as `pwuser` UID/GID 1001. The `whiteboard` database exists on Pi5
  with 59 public tables owned by role `whiteboard`. Backend, collaboration and
  feature worker still reference their three existing Swarm secrets, and all
  four services remain 0/0. No audit content or secret value was read. These
  checks clear the volume ownership and database-presence questions, but do
  not prove the DSN, secret contents, app data path or functional login; verify
  those before restarting the group.

No `RESTORE_ACTION=apply` pipeline has run. After resolving the above, enroll
reviewed baseline metadata on protected ops `main`, recheck Docker service
versions and capture age, apply one app at a time, and accept readiness/data
checks before starting the new OIDC release path.

## Keycloak source parity decision

Observed 2027-01-02: `identity_keycloak`, `gitlab_gitlab` and `monitoring_grafana` are each `1/1` on VM100; the canonical Keycloak discovery issuer is `https://identity.dungxbuif.com/realms/dungxbuif`. [Ops !239](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/239) merged the Keycloak identity source into ops `main` at `99f3d00`. The stack, route enrollment code and backup inventory are present in that branch.

The source reconciliation was code only. GitLab owner linking, master-console/1Password recovery and app sign-ins remain **open acceptance tasks** in [ops issue #66](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/work_items/66). Ops `.gitlab-ci.yml` creates deploy pipelines only for protected app receipt tags (or the separate explicit MyPocket recovery web rule); the branch merge did not initiate a normal production deploy. It did not change a realm user, OAuth client, Swarm service, secret or runtime route. Source parity does not constitute identity production acceptance.

Verification: the feature branch had no merge-tree conflict with ops `main`; 64 focused identity, GitLab, Grafana and route/cutover tests passed using the repo's pinned Python dependencies. After merge, `main` contains `swarm/platform/keycloak/stack.yml`, route enrollment code and `backup/inventory.yaml`; read-only VM100 probes again showed the three services at `1/1`, and public discovery returned the canonical issuer and JWKS URI. The acceptance tasks remain open in GitLab. This is an internal operations correction; public app login docs remain unchanged until user-facing login behavior is accepted.

## Current limits

No live secret values were migrated, no old local credentials were removed, and no personal app was tagged or restarted by the work recorded here. Infisical stays on local-account login; no Infisical SSO sign-in acceptance is pending. Personal app Google login paths still require live owner sign-in acceptance. Public app documentation only changed where user login behavior changed (MyPocket); this handoff describes internal operations.
