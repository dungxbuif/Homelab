# Project mirror backlog — 2026-11-01

## Intent

Keep each owned project checkout under `/Users/dungxbuif/workspace/projects/`
with two explicit remotes when both copies exist:

- `origin`: the existing GitHub remote;
- `gitlab`: the corresponding `dungxbuif/<project>.git` project on the new
  GitLab instance.

No default branch, working-tree file, or production deployment is changed by
adding a remote. A project is only considered mirrored after `git ls-remote`
works against both remotes and the local checkout's branch/history divergence
has been reviewed.

## Current inventory result

The workstation has 42 Git checkouts under `workspace/projects`. The following
owned GitHub checkouts have a reachable GitLab project with at least one branch
and are candidates for a second remote:

`BrowserBridge`, `Knowledgebase`, `MyPocket`, `PocketNode`, `RelayHub`,
`RuntimeRoasters`, `bds-ngoctinh`, `code-challenge`, `cortex`, `couchloom`,
`go-study`, `harness`, `k8s-syntax`, `llm-flashcard`, `mac-ocr`,
`mezon-desktop`, `mezon-sdk-go`, `mezonhook`, `my-cv`, and
`random-template-code`.

The following have no GitLab heads under the inferred path and need a path or
ownership decision before adding a remote: `GraphQL_Real-time-Digital-Auction-Hub`,
`datcom-clone` (GitHub project `komu-foward`), `devtool` (GitHub project
`whiteboard`), `donation` (GitHub project `donate`), `goclaw`,
`my_family_tree`, and `secondbrain_rag_server`.

The following are local-only and need an explicit publication decision:
`Flotsam`, `homelab-tunnel`, `learn`, and `n8n-nodes-mezon`.

External/upstream checkouts are not mirrored automatically: `QnOffice`,
`harness-experimental`, `mezon`, `obsidian-livesync`, and `urbanx-sample`.

## Per-project next gates

1. Add `gitlab` only for the confirmed candidates; keep `origin` unchanged.
2. Read-only compare `origin` and `gitlab` default heads and commit ancestry.
3. Protect dirty worktrees (`MyPocket`, `goclaw`, `my-cv`, `obsidian-livesync`,
   `selfhost`, and `urbanx-sample`) before any branch reconciliation.
4. For each deployed project, add/verify the project documentation stub, CI
   build/test gate, registry image path, and deployed revision.
5. Push a dedicated verification branch to both remotes before any default
   branch synchronization; delete the branch after the round-trip check.

## Verification plan

- `git remote -v` shows both `origin` and `gitlab` for each confirmed candidate.
- `git ls-remote --heads` succeeds on both URLs without printing credentials.
- A temporary branch round-trip is tested only on a selected project, then
  deleted remotely and locally.
- No source checkout is overwritten, reset, or force-pushed during inventory.
