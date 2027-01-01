---
type: Plan
title: Tag-only CI normalization
status: complete
date: 2026-11-19
---

# Tag-only CI normalization

## Decision

All `lab-runtime` application pipelines are created only for an owner-created,
protected `prod-<semver>` tag whose commit is the current `main`. A branch push,
merge to `main`, merge request, schedule or Web/API request creates no app
pipeline. `homelab-ops` is also tag-only: a protected
`<app>-prod-<semver>` receipt starts only that app's delivery jobs.

## Checklist

- [x] Record the tag-only contract in the shared runner standard.
- [x] Inventory every live GitLab project and its current `workflow`/job rules.
- [x] Replace app workflow rules with protected `prod-<semver>` plus terminal
  `when: never`.
- [x] Remove branch/MR fallbacks from application workflow and affected release
  job rules.
- [x] Restrict the `homelab-ops` workflow to protected receipt tags so its
  branch-only maintenance jobs are unreachable from main/MR pushes.
- [x] Validate every resulting YAML file and CI rule graph.
- [x] Push changes without creating release tags or production deployments.
- [x] Verify a main push produces no pipeline and a valid protected tag produces
  the intended graph before resuming per-app delivery.

## Verification contract

For each project, CI lint must accept the file. A simulated `push` on `main`
and a merge-request event must be excluded by workflow. A protected matching
tag must be included. No `prod-*` or receipt tag is created as part of this
normalization, so this change cannot deploy production by itself.

## Rollout receipt

GitLab CI lint accepted all changed configurations. The following commits were
pushed to each project's current default branch:

| Project | Commit |
|---|---|
| `bds-ngoctinh` | `e3d9484` |
| `db-management` | `a24a1fe` |
| `homelab-ops` | `4ed1a86` |
| `homepage` | `a720eac` |
| `k8s-syntax` | `35ef6af` |
| `mac-ocr` | `583e091` |
| `mezonhook` | `9ddeb27` |
| `my-family-tree` | `4803dba` |
| `mypocket` | `378dcc9` |

`finance-assistant` was already compliant. `relayhub`, `devtool` and
`couchloom` currently have no `.gitlab-ci.yml`, so they create no branch jobs.
`homelab-automation` is empty. Comparing the latest pipeline IDs before and
after every push showed no new pipeline for any changed project. Existing
historical or already-running pipelines were not cancelled or rewritten.
