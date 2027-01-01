# Plans and design specs

## Plans

- [Homelab credential inventory and 1Password standardization](/docs/superpowers/plans/2026-11-17-homelab-secrets-standardization.md) — Source-only inventory, fixed vault/template/naming rules, safe local cache policy, per-app credential map and staged remediation checklist; no secret values recorded.
- [Homelab secrets and credential rollout](/docs/superpowers/plans/2026-11-17-homelab-secrets-rollout.md) — Implementation checklist for the single human-only `Homelab` vault, credential catalog, GitLab/registry/runner boundaries, Swarm/migration delivery, local cache, rotation and per-app rollout.
- [GitLab clean bootstrap repository map](/docs/deployments/2026-11-17-gitlab-bootstrap-repo-map.md) — Post-reset group, repository, app-wave and token bootstrap order; no projects or credentials created until `dungxbuif` is manually created.
- [CI/CD audit và chuẩn build–delivery toàn lab](/docs/superpowers/plans/2026-11-17-lab-cicd-build-delivery.md) — Audit từng app, token/repo/tag, migration pending và checklist triển khai; bỏ test CI theo quyết định owner; chờ review.
- [Compute Layout and Resource Sizing](/docs/superpowers/plans/2026-10-31-compute-layout-and-sizing.md) — Three-VM layout (prod, GitLab, backup) plus Pi5, sized from measured usage on 2026-10-31, with the re-allocation steps and capacity checks
- [GitLab Production Task: IaC VMs, Safe Migration, Verified Drive Backups](/docs/superpowers/plans/2026-10-31-gitlab-production-task.md) — Task spec to make GitLab production-grade: all VMs under OpenTofu, migrate GitLab to its own VM without losing data, native scheduled backups to Google Drive that verify themselves and leave no junk when they fail
- [GitLab Protection, Dedicated VM and Registry Consolidation](/docs/superpowers/plans/2026-10-31-gitlab-protection-and-registry-consolidation.md) — Make GitLab recoverable with verified off-site backups, move it to its own VM, keep the registry on the GitLab VM disk and delete the Pi5 registry
- [Lab-wide IaC Automation Rebuild](/docs/superpowers/plans/2026-10-31-lab-iac-automation-rebuild.md) — Fresh audit of the current lab and a from-scratch plan to manage every layer (network, hypervisor, hosts, edge, data, apps, secrets, CI/CD, DR) as code in homelab-ops
- [RelayHub Collaboration and Release Implementation Plan](/docs/superpowers/plans/2026-10-31-relayhub-centrifugo-collaboration.md) — 
- [RelayHub Centrifugo Foundation Implementation Plan](/docs/superpowers/plans/2026-10-31-relayhub-centrifugo-foundation.md) — 
- [RelayHub Durable Rooms Implementation Plan](/docs/superpowers/plans/2026-10-31-relayhub-centrifugo-rooms.md) — 
- [RelayHub Full Webhooks Implementation Plan](/docs/superpowers/plans/2026-10-31-relayhub-full-webhooks.md) — 
- [RelayHub Product Docs and Developer Kit Implementation Plan](/docs/superpowers/plans/2026-10-31-relayhub-product-docs.md) — 

## Design specs

- [RelayHub realtime: Centrifugo and SDK forks](/docs/superpowers/specs/2026-10-31-relayhub-centrifugo-fork-design.md) — 
- [RelayHub full webhook restoration](/docs/superpowers/specs/2026-10-31-relayhub-full-webhooks-design.md) — 
- [RelayHub product documentation and Developer Kit](/docs/superpowers/specs/2026-10-31-relayhub-product-docs-design.md) — 
