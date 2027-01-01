---
type: Standard
title: Homelab CI Runner Pool
description: Shared GitLab CI runner topology and scheduling policy for every lab-runtime repository
status: stable
generated:
  by: codex
  at: "2026-11-01T00:00:00+07:00"
stale_after: "2027-01-30T00:00:00+07:00"
tags: [gitlab, ci, runners, delivery]
---

# Homelab CI Runner Pool

This is the default runner policy for every `lab-runtime` component in the
Homelab. It is not a native-app policy: all jobs run as Linux containers. A
Mac runner is used for its available compute capacity, not for Xcode,
macOS-native signing, or any other native build requirement.

## Pool

| Capacity | GitLab tag | Slots | Purpose | Runtime |
|---|---|---:|---|---|
| Mac workstation | `homelab-mac` | 2 concurrent | Heavy build, test, package and image jobs | Docker executor; container jobs only |
| VM100 Swarm host | `homelab-vm100` | 1 | Fallback build and delivery smoke | Rootless Docker CI daemon |
| VM100 Swarm manager | `homelab-vm100-deploy` | 1 | Migration, stack deploy, rollback and post-deploy checks | Dedicated Docker executor with rootful socket |

The Mac runner process is managed from `/Users/dungxbuif/dev-env` and keeps
`concurrent = 2`. VM100 is deliberately limited to one job so delivery work
cannot compete unpredictably with the host's production Swarm workloads. The
deploy runner is a separate protected runner: access to the rootful Docker
socket is equivalent to host administration and must never be shared with
untrusted build or merge-request jobs.

The two VM100 project registrations are intentionally hosted by the same
`homelab-gitlab-runner-deploy` container, with global `concurrent = 1`:

| Registration | GitLab tag | Scope |
|---|---|---|
| `homelab-vm100-k8s-syntax-deploy` | `homelab-vm100-deploy` | `k8s-syntax` deploy jobs |
| `homelab-vm100-homelab-ops-deploy` | `homelab-vm100-deploy` | `homelab-ops` deploy jobs |

The first entry is retained for app-specific compatibility; production
deployment is owned by `homelab-ops` and uses the second entry. There is no
VM110 runner in this standard.

## Job placement

- `build`, `test`, `package`, and image-build jobs use `homelab-mac`.
- registry delivery smoke and fallback jobs use `homelab-vm100`.
- Swarm update, migration and post-deploy verification jobs use
  `homelab-vm100-deploy` and are restricted to protected release tags.
- If Mac capacity is unavailable, an explicitly approved emergency pipeline may
  switch the build tag to `homelab-vm100`; this is a visible fallback, not an
  implicit scheduler decision.
- New jobs must not use the old generic `homelab-rootless` tag and must not
  run untagged.

GitLab does not provide priority ordering between eligible runners. Therefore
the Mac and VM100 tags remain separate. A shared tag would make GitLab choose
whichever runner is available first and would break the Mac-primary policy.

## Repository contract

Each lab-runtime repository documents its job class and uses the matching tag
in `.gitlab-ci.yml`. The project must not register a second private runner or
encode a host IP in the pipeline. Runner registration, tags, concurrency,
protected status, and runner-to-project assignment are managed in GitLab and
the runner host configuration.

The production release path is:

```text
app prod-semver tag
  -> Mac build/test/image push (immutable digest)
  -> app pipeline writes a direct promotion commit to homelab-ops/main
  -> app pipeline pushes homelab-ops tag k8s-syntax-<app-tag>
  -> protected homelab-ops deploy job on VM100 manager
  -> migration (if enabled), service update, health/rollback evidence
```

The app pipeline does not SSH into VM100 and does not receive a rootful Docker
socket. The promotion token is a protected, masked GitLab CI variable named
`HOMELAB_OPS_PUSH_TOKEN`; its recovery record is the 1Password item
`GitLab token - k8s-syntax release bot` in vault `Homelab Secret`. The VM100
runner registration recovery record is `GitLab runner - homelab-ops VM100 deploy`
in the same vault. Production image pulls use the separate protected, masked
`LAB_REGISTRY_PULL_USER` and `LAB_REGISTRY_PULL_PASSWORD` variables in
`homelab-ops`; their recovery record is the 1Password item
`GitLab registry - homelab full` in `Homelab Secret`. Secret values are never
stored in this document.

The repository mapping is:

| Concern | Repository path |
|---|---|
| app image build and promotion script | `k8s-syntax/.gitlab-ci.yml`, `k8s-syntax/scripts/promote-homelab-ops.sh` |
| desired production release metadata | `homelab-ops/environments/prod/k8s-syntax.yaml` |
| Swarm runtime contract | `homelab-ops/swarm/apps/k8s-syntax/prod/stack.yml` |
| safe update/migration/rollback helper | `homelab-ops/automation/swarm/deploy-service.sh` |
| protected deployment pipeline | `homelab-ops/.gitlab-ci.yml` |

Portainer is not part of the production deployment path. The GitLab deploy
runner applies the reviewed stack/manifest directly on the Swarm manager. A
future app may use a pull reconciler, but it must preserve the same protected
release, digest, migration and least-privilege gates.

Native Mac applications are `external-client` components under the
[Component Delivery Scope](./component-delivery-scope.md) standard. They keep
their own local release procedure and do not get added to this container CI
flow.

## Verification

For every runner-pool change, record:

1. GitLab runner names, tags, online state and project/group scope;
2. Mac concurrency is `2` and VM100 concurrency is `1`;
3. one container job on Mac, one delivery smoke job on the rootless VM100
   runner, and one protected deploy job on the deploy runner;
4. no job is accepted by an unintended runner or by an untagged runner;
5. the deploy runner cannot be selected by merge-request or unprotected jobs.

For this rollout, also verify that the app tag `prod-*` and the ops tag
`k8s-syntax-prod-*` are protected and that their allowed creator role is
`Developers + Maintainers`, so the release bot can create the promotion tag
while the protected variable and deploy runner remain gated by protected refs.
