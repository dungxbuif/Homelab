---
type: Plan
title: Tag-only CI normalization
status: active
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
- [ ] Inventory every live GitLab project and its current `workflow`/job rules.
- [ ] Replace app workflow rules with protected `prod-<semver>` plus terminal
  `when: never`.
- [ ] Remove branch/MR fallbacks from job-level rules.
- [ ] Restrict `homelab-ops` workflow and jobs to app-specific protected receipt
  tags; remove main/MR/shared bare-tag execution.
- [ ] Validate every resulting YAML file and CI rule graph.
- [ ] Push changes without creating release tags or production deployments.
- [ ] Verify a main push produces no pipeline and a valid protected tag produces
  the intended graph before resuming per-app delivery.

## Verification contract

For each project, CI lint must accept the file. A simulated `push` on `main`
and a merge-request event must be excluded by workflow. A protected matching
tag must be included. No `prod-*` or receipt tag is created as part of this
normalization, so this change cannot deploy production by itself.
