---
type: Service
title: OpenClaw
description: OpenClaw AI agent gateway (Telegram bot), locally built image as a Swarm service on VM100 at openclaw.dungxbuif.com
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T15:00:00+07:00"
stale_after: "2027-01-29T15:00:00+07:00"
lifecycle: active
class: internal
owner: dungxbuif
deployed_revision: "homelab/openclaw:vm100-20260912"
---

# OpenClaw

## Summary

Personal AI agent gateway reachable through Telegram and a web gateway.
Third-party app; class `internal` (unverified intake), status `active`.

## Operator workstation configuration (Mac — verified 2026-11-05)

This section records the separate OpenClaw desktop setup used to operate the
homelab. It is not evidence that the VM100 Swarm service below has been
upgraded.

| Field | Value |
|---|---|
| OpenClaw version | `2026.10.10` (`d48be80`) |
| Local config | `~/.openclaw/openclaw.json` |
| Agents | `main` (default), `researcher`, `newsdesk`, `reviewer` |
| Main agent model | `openai/gpt-6.1-sol` via native Codex runtime (existing ChatGPT/Codex login) |
| Researcher agent model | `fpt/DeepSeek-V4.1-Flash` |
| Newsdesk agent model | `fpt/DeepSeek-V4.1-Flash` |
| Reviewer agent model | `openai/gpt-6.1-sol` via Codex |
| FPT base URL | `https://token-api.fpt.ai` |
| API mode | `openai-completions` |
| Main fallbacks, in order | `openai/gpt-5.6-sol`, `fpt/DeepSeek-V4.1-Flash` |
| Delegation | `main` targets `researcher`, `newsdesk`, or `reviewer`; specialists cannot delegate further |

Operational notes:

- Keep the FPT API key in OpenClaw's credential store only. Never put the key
  in this vault, git, screenshots, or chat messages.
- The main agent uses the existing native Codex login, so it consumes the
  ChatGPT/Codex plan allowance rather than an OpenAI API key. The researcher
  agent uses FPT for high-volume source gathering.
- The FPT base URL is stored without `/v1`; the OpenAI-compatible client adds
  the chat-completions route. Re-test after any OpenClaw or FPT model update.
- Do not confuse this Mac operator setup with the VM100 deployment revision;
  verify the VM100 service independently before changing its runbook.
- The first secondary agent is `researcher`, intended for automated research,
  synthesis, and insight analysis. Other workflow-specific agents are deferred
  until the workflow is defined.

Earlier two-agent setup verification on 2026-11-05 (superseded by the team migration below):

- Applied the model/runtime and explicit delegation configuration through the
  Gateway revision-checked `config.patch` API; the acknowledgment reported no
  restart required. Existing identity, channel bindings, credentials, decision
  model and scheduled-job payloads were preserved.
- A separate Gateway session used `gpt-6.1-sol`, harness `codex`, to read a local
  probe file successfully. The terminal receipt recorded the requested and
  effective model as Sol 6.1, no reroute, and two successful tools with zero
  failures. This verifies basic authentication/tool execution, not research
  quality or the subscription's exact billing/remaining allowance.
- The `main` delegation probe called `sessions_spawn` and `sessions_yield`
  successfully. The child session completed under provider `fpt`, model
  `DeepSeek-V4.1-Flash`, and returned the exact marker read from the probe file.
- Agent workspace instructions now define bounded research handoffs,
  claim-to-source evidence, isolated review, explicit model selection for spawned
  sessions, and evaluation before applying proposed behavioral improvements.
- Gateway RPC was healthy, config valid, and Telegram connected/ready after
  the change. No Telegram test message was sent.
- At this earlier checkpoint, daily/weekly research and quality-gate jobs had
  not been migrated. The later migration below supersedes that job assignment.
  No new research skill or n8n connection was installed.
- A headless `agent exec` test with a minimal temporary config did not inherit
  the native login and returned HTTP 401. The Gateway-backed test above passed;
  use Gateway sessions for this setup rather than assuming an ephemeral exec
  environment inherits the same authentication.

### Four-agent team migration — 2026-11-05

The owner's approved DeepSeek-first roster is now configured. `main` coordinates
and keeps the existing Telegram binding; `researcher` owns investigations/video
research; `newsdesk` owns six news/GitHub jobs; `reviewer` owns the two video
quality gates. All ten background jobs now use isolated agent-turn sessions.
Their existing schedules and Telegram destinations are preserved. The two
disabled jobs and main heartbeat are unchanged.

`TEAM.md` in the main workspace is the shared assignment/handoff contract, linked
from all four agent instruction files. It defines task ownership, artifact paths,
evidence, review and bounded correction loops, failure handling, and future task
routing. A task topic alone does not justify creating another persistent agent.
Ordinary child-spawn defaults are explicit: two running children per controller
session, three active children admitted, maxSpawnDepth 1 and runTimeoutSeconds
900. These do not cap all cron sessions or the Codex-native scheduler. Team
routing instructions are at the beginning of main/researcher AGENTS.md for
compaction recovery. The verified 07:00 job has a revision-guarded scratch
checkpoint; scratch is not assumed to be injected automatically into arbitrary
isolated turns. No embedding/extraPaths or Memory Dreaming was enabled.

The reproduced FPT web-tool failure was a missing `url` argument through deferred
`dispatch_action`. Disabling OpenClaw Tool Search restores direct schemas; a narrow
seven-tool FPT policy prevents the full direct catalog from overflowing the current
32K configured context. The Codex-native tool surface is unchanged. After the fix,
the FPT researcher fetched the probe page with one web_fetch call and zero failures.
The separate Sol reviewer read a fixture and correctly rejected a false claim,
using one read call and zero failures. These are capability checks, not a research
quality benchmark or proof of every future automation.

FPT jobs explicitly select the existing `fpt:manual` profile after migration;
plain model updates could not retain the old agent's inference authorization.
The profile was adopted through the supported automation API, without credential
replacement or database mutation. FPT reasoning/context/output declarations stay
conservative pending actual endpoint capability evidence.

Research summaries and review alerts now use runner announce delivery instead of
specialist message-tool calls. PASS-STRONG reviews return NO_REPLY. No delivery job
was manually rerun. The 07:00 research job passed its full verification rerun on
newsdesk/FPT: start 2026-11-05 20:57:24 Asia/Ho_Chi_Minh, duration 256741 ms,
status ok, provider fpt, model DeepSeek-V4.1-Flash, no repeated-invalid-tool
terminal error. Its existing technology note was updated, reopened and checked
for eight items, eight source-register entries and matching source-count
frontmatter. Research deliveryStatus is not-requested, as designed; no duplicate
digest was sent. This verifies execution and artifact structure, not every claim.
The FPT model now explicitly records compat.supportsTools=true from these live
tests; unverified reasoning and larger context limits remain unchanged.

Pre-migration enabled-job snapshot: main workspace
`artifacts/team-setup-2026-11-05-jobs-before.json`. It contains job configuration,
not provider credentials. Roll back job assignments through supported cron update
operations using that snapshot; do not replace the running scheduler database.

Model rollback: restore the main/default primary to `openai/gpt-5.6-sol` through the
Gateway config API. For a full rollback, also remove only the added Sol 6.1
runtime entries, delegation policy and dated role-contract sections. Preserve
unrelated workspace content and existing agent identities/credentials.

## Source

| Field | Value |
|---|---|
| Upstream | OpenClaw, https://github.com/openclaw/openclaw (unverified exact upstream ref) |
| Pinned version | **`homelab/openclaw:vm100-20260912`, built locally on VM100** — no registry, no digest, upstream commit not recorded |
| Deploy source | none: `docker service create`, no stack in `homelab-ops`; build recipe location (unverified) |

## Internal architecture

Gateway on `:18789`. LLM provider `fpt-deepseek` (OpenAI-compatible
`https://token-api.fpt.ai/v1`, model `DeepSeek-V4.1-Flash`); Telegram in
polling mode; `trustedProxies` include the Pi5 edge. It no longer uses LM
Studio. Possible CouchLoom MCP client (not verified, see [CouchLoom](./couchloom.md)).

## Runtime

| Field | Value |
|---|---|
| Host / placement | VM100 (`node.hostname==vm100-prod`); local image pins it there |
| Service | `openclaw` |
| Domain / exposure | `openclaw.dungxbuif.com` → `tasks.openclaw:18789` (exposure unverified) |
| Networks | `edge-http-net` |
| Limits | 1 CPU / 2 GiB; no reservations |
| Healthcheck | `node dist/docker-healthcheck.js` |
| Update | `failure_action: rollback` |

## Data

| Store | Name | Backup class | Last restore evidence | RPO / RTO |
|---|---|---|---|---|
| Bind mounts | `/opt/apps/openclaw/{state,workspace,auth-profile-secrets}` (VM100) | none | none | not stated |

## Secrets

Plain env vars, not Swarm secrets: `OPENCLAW_GATEWAY_TOKEN`,
`TELEGRAM_BOT_TOKEN`, `OPENAI_API_KEY`. Auth profiles in the bind-mounted
`auth-profile-secrets` dir. 1Password paths (unverified).

## Delivery

- Manual: build on VM100, tag `vm100-<date>`, `docker service update --image`.
- Rollback: `docker service rollback openclaw` (only works while the old
  local image still exists on VM100).

## Operations

- Health: container healthcheck; URL `https://openclaw.dungxbuif.com/`
- Logs: `docker service logs openclaw` (Pi5)
- Known issue: if VM100 image cache is pruned, the service cannot restart.

## Gate status

| Gate | State | Evidence / exception (expiry) |
|---|---|---|
| G0 Intake | fail | no `app.yml` |
| G1 Build | fail | local-only image, no registry/digest ([registry standard](../standards/registry.md)) |
| G2 Security | fail | tokens and API key in env vars |
| G3 Runtime | fail | `docker service create`, no stack |
| G4 Data | fail | state not backed up |
| G5 Observability | not assessed | |
| G6 Release | not assessed | |
| G7 Docs | partial | this doc |
| G8 Operate | not assessed | |
