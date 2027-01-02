# GitLab-to-Swarm GitOps standard

Status: approved for the 2026-11-01 homelab rollout.

## Decision

Application repositories own source, tests, and image builds. A release tag
matching `<env>-<semantic-version>` (for example `prod-0.2.2`) is created from
the application `main` branch. The two-slot Mac runner builds and pushes the
image. The application pipeline then writes one promotion commit directly to
`homelab-ops/main`, pins the application to the immutable registry digest, and
pushes an application-scoped promotion tag such as
`k8s-syntax-prod-0.2.2`.

The `homelab-ops` pipeline is the only production deployer. Its protected
`homelab-cd-production` runner (ID 10, target selectable tag `cd-production`)
runs on the Swarm manager VM100, performs the
release and migration gates, updates the existing service with rollback
settings, and verifies the public health endpoints. Portainer remains
available for inspection and manual operations, but is not in the production
release path.

The 2 January 2027 runner bridge temporarily retains both `homelab-vm100-deploy`
and `cd-production`. Merge the selector update only after dual-tag metadata
readback; retain the legacy tag for rollback and queued jobs. See the
[transition record](../deployments/2027-01-02-production-runner-tag-bridge.md).
Runner description, selectable tag and VM100 deployment role are distinct.

This is an explicit lab policy exception to the normal merge-request flow:
machine-generated promotion commits do not open an MR. The release bot is
restricted to repository write access, protected release tags, and immutable
digest updates; the app release guard still requires the source tag to be an
ancestor of application `main`.

## Repository layout

```text
environments/prod/<app>.yaml       # desired release, digest, service, gates
swarm/apps/<app>/prod/stack.yml   # service topology and runtime contract
swarm/platform/<tool>/stack.yml   # platform/manual-management stacks
automation/swarm/                  # shared deploy and verification helpers
automation/ansible/                # host and runner provisioning
automation/gitlab/                 # GitLab runner/bootstrap helpers
```

The first rollout keeps the existing Swarm service name and route intact. The
desired-state manifest is therefore applied with `docker service update` by a
shared helper; a later migration may adopt a stack name only when the route,
volume, and rollback plan are explicitly verified.

## Release flow

1. Create `prod-<semver>` on an application commit reachable from application
   `main`.
2. Validate and build on `homelab-mac`; push both the release tag and commit
   tag, then record the resulting digest.
3. Run the VM100 rootless `homelab-vm100` delivery smoke to prove that the
   registry image can be pulled from the lab.
4. Commit the digest and release metadata to `homelab-ops/main` and push the
   `k8s-syntax-prod-<semver>` promotion tag.
5. Let the ops pipeline validate the changed desired state and deploy on the
   protected VM100 manager runner.
6. If a migration is declared, run it as a one-shot container from the exact
   promoted digest, wait for success, and remove only that exited container.
   The migration must never write a backup or temporary payload into the
   application data volume unless the app contract explicitly requires it.
7. Update the service with health checks, rolling/rollback policy, and
   `--with-registry-auth`; verify `/healthz`, `/readyz`, and the running digest.

Before creating the source release tag, confirm that the application project is
assigned to the online Mac runner with the `homelab-mac` tag. The CI tag in a
project file does not enroll a runner; an unassigned project leaves the build
pending. Promotion jobs that use `alpine/git` must clear that image's default
`git` entrypoint before invoking shell scripts.

When adopting a named data volume, the deploy helper first checks whether the
running legacy task actually has `/data`. If it exists, the contents are
streamed directly from the container into the named volume; no archive or raw
payload is written to the VM filesystem. If the legacy image has no `/data`,
the helper creates or reuses the declared empty volume and attaches it without
attempting a copy. This is the safe fallback for stateless legacy images and
prevents a missing source path from aborting an otherwise valid deployment.

The deploy runner uses the VM100 rootful Unix socket mounted at
`/var/run/docker.sock`. The deploy job explicitly sets
`DOCKER_HOST=unix:///var/run/docker.sock` and clears Docker TLS variables before
the manager check. This prevents an inherited Docker-in-Docker setting such as
`tcp://docker:2376` from sending a production job to a nonexistent service.

The ops project protects the internal delivery-tag wildcard `*-prod-*` and the
VM100 deploy runner is protected. This is intentional: an internal tag created
by the app promotion job must be a protected ref before the deploy runner can
accept it. Shared automation validation/build jobs are branch-only; app release
tags select only the matching app's validate, migration, deploy, and verify
jobs. A bare `CI_COMMIT_TAG` rule on a shared job is prohibited because it makes
unrelated toolchain work block an otherwise valid app delivery.

Registry authentication is separate from the `homelab-ops` project registry
identity. Production pull jobs require the protected and masked variables
`LAB_REGISTRY_PULL_USER` and `LAB_REGISTRY_PULL_PASSWORD`; they must not fall
back to `CI_REGISTRY_USER` or `CI_REGISTRY_PASSWORD`, because those credentials
are scoped to the ops project rather than to every application image. The
current lab credential is the `homelab-registry-full` GitLab token with
`read_registry` and `write_registry`, recorded in 1Password under `Homelab
Secret`. The deploy job uses it only for registry login and Swarm image auth.

## Verification plan

- Parse both GitLab CI files and all deployment YAML.
- Shell-check every shared deployment/promotion helper.
- Run the application test, typecheck, build, and high-severity audit gates.
- Run a registry pull smoke on the rootless VM100 runner.
- Confirm the promotion commit and tag land on `homelab-ops/main`.
- Confirm the protected VM100 deployment runner reports Swarm manager access,
  the service converges, and both health endpoints return success.
- Record rollback and migration evidence in the deployment note before applying
  this standard to the next application.

