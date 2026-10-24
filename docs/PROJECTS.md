---
type: Reference
title: "Local Project Workspace Inventory"
description: "Source checkout map for projects kept outside the Homelab repository"
timestamp: 2026-10-24T00:00:00+07:00
---

# Local Project Workspace Inventory

Application source checkouts live under:

```text
/Users/dungxbuif/workspace/projects/
```

The Homelab and second-brain vaults remain under
`/Users/dungxbuif/workspace/vaults/`. `NoteVault` and TOEIC data remain outside
the application source directory.

## Layout Policy

- Keep infrastructure operations and Homelab documentation in this repo.
- Keep application source repositories under
  `/Users/dungxbuif/workspace/projects/<project>/`.
- Keep credentials out of Git. Tracked `.env` files require manual rotation
  and history review before any push.
- Do not force-push branches that diverge from their remotes.
- Upstream/reference checkouts are not personal release targets and must be
  reviewed separately.

## Top-level project directories

| Project | Local folder | Remote / status |
| --- | --- | --- |
| `99tech_code-challenge` | `projects/99tech_code-challenge/` | `harrybui-dev/99tech_code-challenge` |
| `BrowserBridge` | `projects/BrowserBridge/` | `dungxbuif/browserbridge` |
| `Flotsam` | `projects/Flotsam/` | local-only Git repository |
| `GraphQL_Real-time-Digital-Auction-Hub` | `projects/GraphQL_Real-time-Digital-Auction-Hub/` | `dungxbuif/GraphQL_Real-time-Digital-Auction-Hub` |
| `Knowledgebase` | `projects/Knowledgebase/` | `dungxbuif/Knowledgebase` |
| `MezonDong` | `projects/MezonDong/` | grouped projects; see nested repos |
| `MyPocket` | `projects/MyPocket/` | `dungxbuif/MyPocket`; local main is far ahead and needs reconciliation |
| `PocketNode` | `projects/PocketNode/` | `dungxbuif/PocketNode` |
| `QnOffice` | `projects/QnOffice/` | `tiennguyenvan-ncc/QnOffice` |
| `RelayHub` | `projects/RelayHub/` | `dungxbuif/RelayHub`; local main diverges from remote |
| `RuntimeRoasters` | `projects/RuntimeRoasters/` | `dungxbuif/RuntimeRoasters` |
| `bds-ngoctinh` | `projects/bds-ngoctinh/` | `dungxbuif/bds-ngoctinh`; local branch diverges |
| `code-challenge` | `projects/code-challenge/` | `dungxbuif/code-challenge` |
| `cortex` | `projects/cortex/` | `dungxbuif/cortex` |
| `couchloom` | `projects/couchloom/` | `dungxbuif/couchloom`; feature branch pushed |
| `datcom-clone` | `projects/datcom-clone/` | `dungxbuif/komu-foward` |
| `devtool` | `projects/devtool/` | `dungxbuif/whiteboard`; references are reviewed separately |
| `doino` | `projects/doino/` | `dungxbuif/mezon-doino` |
| `donation` | `projects/donation/` | `dungxbuif/donate` |
| `fox-spirit` | `projects/fox-spirit/` | grouped checkout; see nested repo |
| `go-study` | `projects/go-study/` | `dungxbuif/go-study` |
| `goclaw` | `projects/goclaw/` | `dungxbuif/goclaw` |
| `harness` | `projects/harness/` | `dungxbuif/harness`; references are upstream |
| `harness-experimental` | `projects/harness-experimental/` | `hoangnb24/harness-experimental` |
| `homelab-ops` | `projects/homelab-ops/` | internal GitLab remote |
| `homelab-tunnel` | `projects/homelab-tunnel/` | local-only Git repository |
| `homepage` | `projects/homepage/` | internal GitLab remote |
| `k8s-syntax` | `projects/k8s-syntax/` | `dungxbuif/k8s-syntax` |
| `learn` | `projects/learn/` | local checkout without origin |
| `llm-flashcard` | `projects/llm-flashcard/` | `dungxbuif/llm-flashcard`; workflow scope blocks push |
| `mac-ocr` | `projects/mac-ocr/` | `dungxbuif/mac-ocr` |
| `mezon` | `projects/mezon/` | upstream `mezonai/mezon`; tracked chat env requires review |
| `mezon-desktop` | `projects/mezon-desktop/` | `dungxbuif/mezon-desktop`; far behind remote |
| `mezon-sdk-go` | `projects/mezon-sdk-go/` | `dungxbuif/mezon-sdk-go` |
| `mezonhook` | `projects/mezonhook/` | `dungxbuif/mezonhook` |
| `my-cv` | `projects/my-cv/` | `dungxbuif/my-cv` |
| `my_family_tree` | `projects/my_family_tree/` | `dungxbuif/my_family_tree` |
| `n8n-nodes-mezon` | `projects/n8n-nodes-mezon/` | local-only Git repository |
| `obsidian-livesync` | `projects/obsidian-livesync/` | upstream checkout with local changes |
| `project-learn` | `projects/project-learn/` | grouped upstream checkouts |
| `random-template-code` | `projects/random-template-code/` | `dungxbuif/random-template-code`; branch recreated |
| `selfhost` | `projects/selfhost/` | `dungxbuif/selfhost`; local nested checkout pending review |
| `speedydd` | `projects/speedydd/` | grouped services; thousands of local changes |
| `test-clone` | `projects/test-clone/` | grouped/standalone checkout |
| `urbanx-sample` | `projects/urbanx-sample/` | external remote; local note uncommitted |

## Nested and recovered repositories

Nested repositories under `MezonDong`, `devtool`, `fox-spirit`, `harness`,
`project-learn`, `selfhost`, and `speedydd` keep their own Git history. The
recovered Knowledge Hub checkout is at
`projects/knowledge-hub-recovered/` on branch
`codex/knowledge-hub-runtime-crypto`.

## Migration note

On 2026-10-24, source checkouts were moved from the old workspace/vault
locations into `workspace/projects`. Empty worktree folders were removed and
registered Homelab worktrees were released. Historical documents may still
mention old paths; those references are retained as historical context unless
they are active runtime configuration.
