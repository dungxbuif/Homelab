# Project workspace audit - 2026-10-24

## Canonical layout

Application source checkouts now live under:

`/Users/dungxbuif/workspace/projects/`

The Homelab and second-brain vaults remain separate under
`/Users/dungxbuif/workspace/vaults/`. `NoteVault` and TOEIC study data remain
outside the application source directory.

## Worktree cleanup

- All registered Homelab worktrees were released.
- The only remaining Homelab checkout is the canonical vault on
  `codex/relayhub-source-foundation`.
- Empty `.worktrees` directories under RelayHub, devtool, and goclaw were
  removed.
- The recovered Knowledge Hub checkout was moved to
  `projects/knowledge-hub-recovered` and kept as a clean standalone branch.

## Local repository initialization

The following previously untracked code directories now have local Git
history:

- `projects/homelab-tunnel` - `cab24c0`
- `projects/n8n-nodes-mezon` - `ac4de56`

They do not have a remote yet, so no push was attempted.

## Credential audit

Two tracked credential-risk files require manual rotation and history review:

- `projects/mezon/apps/chat/.env`
- `projects/devtool/references/excalidraw/.env.development`

They were deliberately not edited, committed, or pushed. The source scan also
found synthetic token examples in GoClaw tests and documentation; these are
fixtures/placeholders, not live credentials. No high-confidence live token or
private-key block was found in the committed source scan.

## Push status

Local commits were preserved. GitHub and GitLab SSH pushes were attempted but
the SSH sessions hung, so repositories with local commits ahead of their
remotes remain pending network/SSH recovery. No force-push or history rewrite
was performed.

Repositories requiring manual review include MyPocket (large local lead),
Mezon Desktop (local branch far behind remote), speedydd, dirty devtool
references, upstream Docmost/LiveSync checkouts, and random-template-code
whose configured upstream branch was deleted.
