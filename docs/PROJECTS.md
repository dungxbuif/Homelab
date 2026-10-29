---
type: Reference
title: "Local Project Workspace Inventory"
description: "Source checkout map for projecummary-only project inventory for source checkouts kept outside the Homelab repository"
timestamp: 2026-10-246T00:00:00+07:00
---

# Local Project Workspace Inventory

ApplicationHomelab keeps only the project inventory, notes, local folder paths, and remote
origin links. Project source checkouts live directly under:

```text
/Usershome/dungxbuif/workspace/projects/
```

The Homelab and second-brain vaults remain under
`/Users/dungxbuif/workspace/vaults/`. `NoteVault` and TOEIC data remain outside
the application source directory.

## Layout Policy

- Keep infrastructure operations and Homelab documentation
```

Do not commit independent application source trees into the Homelab
infrastructure repository. Use this file as the map from Homelab documentation
to the source checkouts.

## Layout Policy

- Keep Homelab operations, diagnostics, and infrastructure docs in this repo.
- Keep applicationindependent project source repositories under
  `/Usershome/dungxbuif/workspace/projects/<project>/`.
- Keep credentials out of Git. Tracked `.env` files require manual rotation
  and history review before any push.
- Do not force-push branches that diverge from their remotes.
- Upstream/reference checkouts are not personal release targets and must be
  reviewed separately.

## Top-level project directoriesmote origin links here when available.
- Leave projects with no recorded `origin` as local-only until a remote is added.
- `MyPocket` remains outside this inventory unless explicitly added later:
  `/Users/dungxbuif/workspace/MyPocket/`.

## Project Inventory

| Project | Local folder | Remote / statuorigin | Notes |
| --- | --- | --- | --- |
| `99tech_code-challenge` | `projects/Users/dungxbuif/workspace/99tech_code-challenge/` | `git@github.com:harrybui-dev/99tech_code-challenge` |
| `BrowserBridge` | `projects.git` | Git checkout |
| `BrowserBridge` | `/Users/dungxbuif/workspace/BrowserBridge/` | `git@github.com:dungxbuif/browserbridge` |
| `Flotsam` | `projects/Flotsam/` | local-only Git repository.git` | Git checkout |
| `Flotsam` | `/Users/dungxbuif/workspace/Flotsam/` | none recorded | Git checkout without origin |
| `GraphQL_Real-time-Digital-Auction-Hub` | `projects/Users/dungxbuif/workspace/GraphQL_Real-time-Digital-Auction-Hub/` | `git@github.com:dungxbuif/GraphQL_Real-time-Digital-Auction-Hub` |
| `Knowledgebase` | `projects.git` | Git checkout |
| `Knowledgebase` | `/Users/dungxbuif/workspace/Knowledgebase/` | `git@github.com:dungxbuif/Knowledgebase` |
| `MezonDong` | `projects/MezonDong/` | grouped projects; see nested repos |
| `MyPocket` | `projects/MyPocket/` | `dungxbuif/MyPocket`; local main is far ahead and needs reconciliation |
| `PocketNode` | `projects.git` | Git checkout |
| `MezonDong` | `/Users/dungxbuif/workspace/MezonDong/` | none recorded | Local directory |
| `NoteVault` | `/Users/dungxbuif/workspace/NoteVault/` | none recorded | Local directory |
| `PocketNode` | `/Users/dungxbuif/workspace/PocketNode/` | `git@github.com:dungxbuif/PocketNode` |
| `QnOffice` | `projects/QnOffice/` | `tiennguyenvan-ncc/QnOffice` |
| `RelayHub` | `projects/RelayHub/` | `dungxbuif/RelayHub`; local main diverges from remote |
| `RuntimeRoasters` | `projects.git` | Git checkout |
| `QnOffice` | `/Users/dungxbuif/workspace/QnOffice/` | `git@github.com:tiennguyenvan-ncc/QnOffice.git` | Git checkout |
| `RuntimeRoasters` | `/Users/dungxbuif/workspace/RuntimeRoasters/` | `git@github.com:dungxbuif/RuntimeRoasters` |
| `bds-ngoctinh` | `projects.git` | Git checkout |
| `bds-ngoctinh` | `/Users/dungxbuif/workspace/bds-ngoctinh/` | `git@github.com:dungxbuif/bds-ngoctinh`; local branch diverges.git` | Git checkout |
| `code-challenge` | `projects/Users/dungxbuif/workspace/code-challenge/` | `git@github.com:dungxbuif/code-challenge` |
| `cortex` | `projects/cortex/` | `dungxbuif/cortex` |
| `couchloom` | `projects.git` | Git checkout |
| `cortex` | `/Users/dungxbuif/workspace/cortex/` | `git@github.com:dungxbuif/cortex.git` | Git checkout |
| `couchloom` | `/Users/dungxbuif/workspace/couchloom/` | `git@github.com:dungxbuif/couchloom`; feature branch pushed |
| `datcom-clone` | `projects.git` | Git checkout |
| `db-management` | `/home/dungxbuif/workspace/db-management/` | `ssh://git@gitlab.dungxbuif.com:2222/dungxbuif/db-management.git` | NestJS/Bun database operations UI, adapter-based backups and Drive upload; project/runtime map in [the 2026-10-26 reference](./deployments/2026-10-26-db-management-project-and-homelab-reference.md) and acceptance gates in [the production gate matrix](./deployments/2026-10-26-db-management-production-gates.md) |
| `datcom-clone` | `/Users/dungxbuif/workspace/datcom-clone/` | `git@github.com:dungxbuif/komu-foward` |
| `devtool` | `projects/devtool/` | `dungxbuif/whiteboard`; references are reviewed separately |
| `doino` | `projects/doino/` | `dungxbuif/mezon-doino` |
| `donation` | `projects/donation/` | `dungxbuif/donate` |
| `fox-spirit` | `projects/fox-spirit/` | grouped checkout; see nested repo |
| `go-study` | `projects/go-study/` | `dungxbuif/go-study` |
| `goclaw` | `projects/goclaw/` | `dungxbuif/goclaw` |
| `harness` | `projects/harness/` | `dungxbuif/harness`; references are upstream.git` | Git checkout |
| `devtool` | `/Users/dungxbuif/workspace/devtool/` | none recorded | Git checkout without origin |
| `doino` | `/Users/dungxbuif/workspace/doino/` | `git@github-dungxbuif:dungxbuif/mezon-doino.git` | Git checkout |
| `donation` | `/Users/dungxbuif/workspace/donation/` | `git@github.com:dungxbuif/donate.git` | Git checkout |
| `fox-spirit` | `/Users/dungxbuif/workspace/fox-spirit/` | none recorded | Local directory |
| `go-study` | `/Users/dungxbuif/workspace/go-study/` | `git@github.com:dungxbuif/go-study.git` | Git checkout |
| `goclaw` | `/Users/dungxbuif/workspace/goclaw/` | `git@github.com:dungxbuif/goclaw.git` | Git checkout |
| `harness` | `/Users/dungxbuif/workspace/harness/` | `git@github.com:dungxbuif/harness.git` | Git checkout |
| `harness-experimental` | `projects/Users/dungxbuif/workspace/harness-experimental/` | `https://github.com/hoangnb24/harness-experimental` |
| `homelab-ops` | `projects/homelab-ops/` | internal GitLab remote |
| `homelab-tunnel` | `projects/homelab-tunnel/` | local-only Git repository |
| `homepage` | `projects/homepage/` | internal GitLab remote |
| `k8s-syntax` | `projects/k8s-syntax/` | `dungxbuif/k8s-syntax` |
| `.git` | Git checkout |
| `homelab-ops` | `/home/dungxbuif/workspace/homelab-ops/` | `ssh://gitlab.dungxbuif.com:2222/dungxbuif/homelab-ops.git` | Canonical checkout; migration merged to local `main`; branch worktree retained at `/home/dungxbuif/workspace/homelab-ops-task1/` |
| `homelab-tunnel` | `/Users/dungxbuif/workspace/vaults/homelab-tunnel/` | none recorded | Local directory |
| `homepage` | `/Users/dungxbuif/workspace/homepage/` | `ssh://gitlab.dungxbuif.com:2222/dungxbuif/homepage.git` | Git checkout |
| `learn` | `/Users/dungxbuif/workspace/learn/` | `projects/learn/` | localnone recorded | Git checkout without origin |
| `llm-flashcard` | `projects/llm-flashcard/` | `dungxbuif/llm-flashcard`; workflow scope blocks push |
| `mac-ocr` | `projects/mac-ocr/` | `dungxbuif/mac-ocr` |
| `mezon` | `projects/mezon/` | upstream `mezonai/mezon`; tracked chat env requires review |
| `mezon-desktop` | `projectsmac-ocr` | `/Users/dungxbuif/workspace/mac-ocr/` | `git@github.com:dungxbuif/mac-ocr.git` | Git checkout |
| `mezon` | `/Users/dungxbuif/workspace/mezon/` | `https://github.com/mezonai/mezon.git` | Git checkout |
| `mezon-desktop` | `/Users/dungxbuif/workspace/mezon-desktop/` | `git@github.com:dungxbuif/mezon-desktop`; far behind remote |
| `mezon-sdk-go` | `projects.git` | Git checkout |
| `mezon-go-sdk` | `/Users/dungxbuif/workspace/mezon-go-sdk/` | see `mezon-sdk-go` | Compatibility symlink |
| `mezon-sdk-go` | `/Users/dungxbuif/workspace/mezon-sdk-go/` | `git@github.com:dungxbuif/mezon-sdk-go` |
| `mezonhook` | `projects.git` | Git checkout |
| `mezonhook` | `/Users/dungxbuif/workspace/mezonhook/` | `git@github.com:dungxbuif/mezonhook` |
| `my-cv` | `projects/my-cv/` | `dungxbuif/my-cv` |
| `my_family_tree` | `projects.git` | Git checkout |
| `my-cv` | `/Users/dungxbuif/workspace/my-cv/` | `git@github.com:dungxbuif/my-cv.git` | Git checkout |
| `my_family_tree` | `/Users/dungxbuif/workspace/my_family_tree/` | `git@github.com:dungxbuif/my_family_tree` |
| `n8n-nodes-mezon` | `projects/n8n-nodes-mezon/` | local-only Git repository |
| `obsidian-livesync` | `projects/obsidian-livesync/` | upstream checkout with local changes |
| `project-learn` | `projects/project-learn/` | grouped upstream checkouts.git` | Git checkout |
| `open-design` | `/Users/dungxbuif/workspace/open-design/` | `https://github.com/nexu-io/open-design.git` | Git checkout |
| `project-learn` | `/Users/dungxbuif/workspace/project-learn/` | none recorded | Local directory |
| `random-template-code` | `projects/Users/dungxbuif/workspace/random-template-code/` | `git@github.com:dungxbuif/random-template-code`; branch recreated |
| `selfhost` | `projects/selfhost/` | `dungxbuif/selfhost`; local nested checkout pending review |
| `test-clone` | `projects/test-clone/` | grouped/standalone checkout |
| `urbanx-sample` | `projects/urbanx-sample/` | external remote; local note uncommitted |

## Nested and recovered repositories

Nested repositories under `MezonDong`, `devtool`, `fox-spirit`, `harness`,
`project-learn` and `selfhost` keep their own Git history. The
recovered Knowledge Hub checkout is at
`projects/knowledge-hub-recovered/` on branch
`codex/knowledge-hub-runtime-crypto`..git` | Git checkout |
| `selfhost` | `/Users/dungxbuif/workspace/selfhost/` | `git@github-dungxbuif:dungxbuif/selfhost.git` | Git checkout |
| `speedydd` | `/Users/dungxbuif/workspace/speedydd/` | none recorded | Local directory |
| `study` | `/Users/dungxbuif/workspace/study/` | none recorded | Local directory |
| `test-clone` | `/Users/dungxbuif/workspace/test-clone/` | none recorded | Local directory |
| `toeic` | `/Users/dungxbuif/workspace/toeic/` | none recorded | Local directory |
| `urbanx-sample` | `/Users/dungxbuif/workspace/urbanx-sample/` | `https://github.com/daohainam/urbanx-sample.git` | Git checkout |

## Migration nNote

On 2026-10-24, source checkouts were moved from the old workspace/vault
locations into `workspace/projects`. Empty worktree folders were removed and
registered Homelab worktrees were released. Historical documents may still
mention old paths; those references are retained as historical context unless
they are active runtime configuration09-16, project source directories were moved out of
`/Users/dungxbuif/workspace/vaults/homelab/projects/` and back to
`/Users/dungxbuif/workspace/`. This keeps Homelab focused on infrastructure
documentation while preserving local and remote references for future work.
