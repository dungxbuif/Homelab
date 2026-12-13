# GitLab clean reset — 2026-11-17

## Scope

The GitLab application state was intentionally reset from the live Swarm
service. This was a destructive owner-approved operation. No GitLab backup was
used for restore.

## Actions completed

- Scaled `gitlab_gitlab` to `0/0` before deleting state.
- Removed the contents of the GitLab bind mounts on node `gitlab`
  (`10.10.0.33`), preserving the mount directories:
  `/opt/apps/gitlab/config`, `/opt/apps/gitlab/logs`, `/opt/apps/gitlab/data`.
- Dropped and recreated PostgreSQL database `gitlabhq_production` owned by
  role `gitlab`.
- Flushed Redis database `2`, the GitLab Redis database. GitLab repopulated
  runtime keys during first boot; those are not old application data.
- Corrected the stack placement from stale `vm100-prod` to node `gitlab` and
  attached `gitlab-net`, `pg-net` and `edge-http-net` so Redis/PostgreSQL and
  ingress resolve correctly.
- Raised PostgreSQL `max_locks_per_transaction` from `64` to `256` because a
  clean GitLab schema load exceeded the previous shared-memory lock limit.
- Deployed GitLab CE `18.11.14` and waited for a `1/1` running replica.

## Verification

Observed after reset:

| Check | Result |
|---|---|
| Swarm service | `gitlab_gitlab` `1/1` |
| Public sign-in endpoint | HTTP `200` |
| GitLab users | `1` bootstrap user only |
| GitLab projects | `0` |
| GitLab groups/namespaces | `0` groups, `1` root namespace |
| PostgreSQL database | Present; schema initialized |
| Redis DB 2 | GitLab runtime keys recreated on boot; old DB was flushed |

## Required follow-up before app CI/CD rollout

- Create the owner account `dungxbuif` and set its password manually.
- Recreate groups, projects, protected branches/tags, runners, variables,
  deploy tokens and registry credentials according to the approved plans.
- Rotate the Redis password: it was exposed during a metadata inspection and
  Redis is shared by GitLab, OCR and MyPocket. Update all consumers in one
  controlled change window; do not rotate only GitLab.
- Replace the current GitLab root/Redis/DB secrets with fresh values in the
  single `Homelab` vault and corresponding Swarm secrets.
- Do not restore any old repository, registry image, tag or variable unless the
  owner explicitly selects it.

## Source changes

- `migration/gitlab-stack.yml`: current node constraint and external network
  attachments.

