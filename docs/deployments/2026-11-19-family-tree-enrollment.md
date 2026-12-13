# Family Tree immutable delivery enrollment

Implementation plan: enroll tag-only delivery with a backup evidence gate,
dedicated `family-tree` bucket and app-only Swarm secrets. Preserve object keys
under `family-tree/` so existing database image URLs remain valid. Verify the
candidate locally and require actual backup restore evidence before release.

The app `homelab/my-family-tree` creates source `prod-<semver>` from current
main, pushes a digest and writes `environments/prod/my-family-tree.yaml` plus
the `family-tree` catalog image. Receipt `my-family-tree-prod-<semver>` selects
only Family Tree jobs on protected `cd-production`.

Runtime observed on VM100: service `family-tree`, networks `edge-http-net` and
`family-data-net`, source mount `/opt/apps/family-tree/src:/app`, uploads bind
`/opt/apps/family-tree/uploads:/app/uploads`. Database is PgBouncer6432/family_tree;
S3 endpoint storage.dungxbuif.com, bucket mac-ocr, prefix family-tree. Environment
already carries DB and S3 credentials and must be retained without printing.

The new delivery uses dedicated bucket `family-tree`, keeping object keys under
`family-tree/` to preserve stored `/api/storage/family-tree/...` URLs. Bootstrap
copies the legacy objects and compares SHA-256 content hashes. The old bucket
prefix remains available for rollback. The app-only credential permits bucket
location/list and object get/put/delete in `family-tree/family-tree/*`. Its
canonical record is in the single `Homelab Secret` 1Password vault. CI receives
only registry and app-specific ops promotion credentials.

Runtime secrets are `family_tree_s3_access_key_id` and
`family_tree_s3_secret_access_key`, mounted at matching `/run/secrets/` paths.
The same atomic service update adds `S3_ACCESS_KEY_ID_FILE` and
`S3_SECRET_ACCESS_KEY_FILE`, removes the two direct credential variables,
changes `S3_BUCKET`, removes the `/app` source bind, and changes the image.
It preserves DB configuration, upload bind and private networks. App source
must support file-backed credentials before the sole source release tag.

Intended rollout: validate exact manifest/digest/receipt; require recent backup
receipt for database isolated restore, mac-ocr/family-tree objects and legacy
uploads. Snapshot current service spec in memory; remove only `/app` source bind
and update immutable image plus Bun `/readyz` health. Preserve uploads, runtime
environment and networks. Verify convergence, HTTP200 `/readyz`, DB read and S3
HeadBucket. Restore prior service task on failure; never reverse DB data.

No automatic migration is declared. Existing schema read probe found three lunar
columns and DB authentication succeeded; S3 HeadBucket succeeded. The old source
bind masks image content and live `/readyz`404 causes health restarts; candidate
image `/readyz`200 passed locally. Public API/user documentation is unchanged;
this operator Markdown and manifest are the stable AI-readable contract.

Verification plan: fixture exact receipt/manifests, source-bind removal flags,
backup evidence rejection, state preservation and rollback; syntax/YAML checks.
Do not create source tag until protected app ops token, tags, runner assignment,
backup evidence and this ops change have all been verified.

Implementation contains strict manifest/catalog/receipt validation, guarded
source-bind removal, preserved uploads and networks, fresh evidence and secret
gates, immutable update, read-only DB probe, S3 bucket/object read and public
readiness. Failed delivery checks the current service against the last
acknowledged write, then verifies the restored spec and serving task.
Receipts contain hashes and status only; credential values never enter artifacts.
The app-scoped validate/deploy/verify jobs run only on protected
`my-family-tree-prod-*` receipt tags on `cd-production`. Main/MR pushes create
no pipeline. Placeholder manifest/digest fields are refused until app promotion.
Six focused fixtures, Python compilation and whitespace checks passed. No
release tag or production deployment is created by the enrollment commit.

## Family Tree TLS ingress enrollment

Family Tree accepts Bearer credentials behind the Pi5 file-provider TLS route.
Its final Swarm task has exactly two external overlays. On `family-ingress-net`
only `edge-traefik-pi5` and Family Tree may connect. On `family-data-net` only
PgBouncer and Family Tree may connect. Restrict Docker daemon access to trusted
operators on every node. The overlays are attachable because Traefik and
PgBouncer are standalone containers. Reserve both overlays for the named peers,
including during service creation and scaling. The release runner checks both
desired service memberships and the distributed overlay endpoint inventory.

1. On the Pi5 manager with its local Docker socket, run
   `python3 automation/swarm/family_tree_release.py prepare-ingress` with PyYAML
   installed. It creates the external overlay if needed and connects the running
   Traefik container without restarting it. Include `family-ingress-net` as an
   external network of Traefik in its host Compose definition for recreations.
   Retain Traefik's other networks for their existing routes. Keep the current
   Family file-provider backend during enrollment.
2. The protected VM100 release first adds the dedicated overlay to an untrusted
   replacement while retaining its shared route. Swarm's start-first update keeps the previous task
   on the shared route until the replacement passes its readiness health check.
   The runner checks the actual running task, container, endpoint inventory,
   effective network attachments, published ports and public HTTPS readiness.
   A second start-first update removes the shared overlay, keeping trust off.
   The runner verifies the isolated task and public readiness before running
   migrations and rechecking private membership. A separate start-first
   update enables proxy trust on the promoted image and sets
   `MCP_ALLOWED_ORIGINS` to the validated manifest route
   `https://family.dungxbuif.com`. This origin is public configuration derived
   from `route`. Activation replaces any existing assignments with one exact
   value after checking the private topology. Activation and standalone
   verification both check the local serving task and reject missing,
   mismatched, or duplicate assignments. An absent Swarm update state or
   `rollback_completed` can pass once the task identity, digest, network
   attachments, origin, healthcheck and source mounts agree with the service
   specification and the container confirms its health. Recovery can serve the
   legacy `/app` bind or a task without a healthcheck when the recovered spec
   calls for it. The public probe remains `GET /readyz` throughout write
   quiescence. A retry reconciles an interrupted
   private task even when the desired spec already names the private networks.
   An identical activation spec skips the service update and still runs
   verification. A failed cutover restores the captured prior service specification and its MCP origin
   environment. Shared-route recovery explicitly disables proxy trust. Recovery
   requires the current full spec to match the last acknowledged release write.
   The runner reads the manager's API version from `/version`, inspects service
   JSON with `insertDefaults=false`, and submits the complete desired spec through that
   API with the inspected `Version.Index`. A concurrent service edit or rejected
   version stops automatic recovery. The failed receipt records observed public
   readiness and flags manual action. Successful recovery verifies the serving
   task and public readiness.
   A release starting on an established private topology can restore that
   isolated release. Docker uses nonempty `Spec.TaskTemplate.Networks` first,
   then `Spec.Networks`. Operators must reserve both overlays in both forms,
   including for services scaled to zero.
3. After the protected release passes its public HTTPS readiness check, probe
   `docker exec edge-traefik-pi5 wget -qO- http://tasks.family-tree.family-ingress-net:3000/readyz`
   on Pi5. Confirm the JSON status is `ready`. Publish the Family backend from
   the generated route catalog through the existing inode-preserving edge file
   publisher, retaining a copy of the active configuration and preserving other
   routes. Check `https://family.dungxbuif.com/readyz` after publication. The
   old `tasks.family-tree` backend also resolves over the dedicated network
   after the shared network is detached, so the route can be switched back
   independently of the app. Keep production HTTP publication in ops.

### Disposable Swarm verification

The integration fixture requires Docker 27 DinD, BusyBox 1.37.0, curlimages/curl 8.14.1, and Python
with PyYAML. It checks allocation and health failures while the shared task
serves, public readiness failures at all three cutover stages, exact restoration
of a previous task with an omitted stop grace period, a paused same-state retry, concurrent operator edits at activation and recovery, and
legacy network membership before and after scaling.
Use a fresh private test network and daemon. The fixture checks the daemon's
explicit container label and empty service inventory before creating resources.

```sh
docker network create --internal family-ingress-lab
docker run -d --privileged --name family-ingress-lab --network family-ingress-lab \
  --label family.ingress.lab=true -e DOCKER_TLS_CERTDIR= docker:27.5.1-dind
until docker exec family-ingress-lab docker info >/dev/null 2>&1; do sleep 1; done
docker exec family-ingress-lab docker swarm init >/dev/null
docker image save busybox:1.37.0 curlimages/curl:8.14.1 | docker exec -i family-ingress-lab docker load
python3 automation/tests/family_ingress_swarm.py family-ingress-lab
docker rm -vf family-ingress-lab
docker network rm family-ingress-lab
```

### MCP origin verification

The local release suite passed 94 tests, including 26 Family Tree tests. The
route contract passed 16 tests. The disposable Docker 27 fixture passed all
cutover phases, verified the canonical origin in the activation update, and
confirmed that recovering the previous task restored its origin environment.
The broader automation suite reproduced the same six failures on the change
and its pre-change baseline `6053e9b`. These cover legacy catalog, runtime
policy and runner expectations plus a scanner match in a MyPocket test fixture.

The standalone verification and retry regressions ran before and after the fix
with the same command.

```sh
rtk proxy python3.12 -m unittest discover -s automation/tests -p test_family_tree_release.py -k standalone_verify -k identical_deploy
```

RED reported one failure because standalone verification accepted the stale
task origin and two errors because no-op deploys with absent update state or
`rollback_completed` failed. The unstable state test passed. GREEN passed all
three tests. All 29 Family Tree release tests, 97 release tests, and 16 route
contract tests passed. The offline Docker 27 fixture passed cutover and restore
cases, paused retry, both concurrent operator edits, and legacy overlay checks.
The broader suite ran 237 tests and reproduced the same six baseline failures.

The stale healthcheck and source bind regressions ran before and after the fix
with the same command.

```sh
rtk proxy python3.12 -m unittest discover -s automation/tests -p test_family_tree_release.py -k test_stable_verify
```

RED ran two tests and reported `FAILED (failures=8)`. Standalone
verification accepted a missing, disabled, or changed task healthcheck and
a stale `/app` source bind with either an absent update state or
`rollback_completed`. GREEN ran both tests and reported `OK`. All 31 Family
Tree tests, 99 release tests, and 16 route contract tests passed. The offline
Docker 27 fixture passed with a legacy source bind and verified its removal
on activation and restoration on recovery. The broader suite ran 239 tests
and reproduced the same six baseline failures.
