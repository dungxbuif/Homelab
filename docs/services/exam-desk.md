---
type: Service
title: Exam Desk
description: XFCE remote desktop in a browser tab (linuxserver/webtop) to rehearse the PSI CKAD exam environment; LAN-only on VM100
generated:
  by: claude-code/fable-5.1
  at: "2026-11-02T15:40:00+07:00"
stale_after: "2027-01-31T00:00:00+07:00"
lifecycle: lab
class: lab
owner: dungxbuif
deployed_revision: "lscr.io/linuxserver/webtop:ubuntu-xfce@sha256:432475b977d9ff06f8f8adfb9608541bbde51a566ac0cbe62af44f33265e1a37"
---

# Exam Desk

## Summary

The CKAD exam runs as an XFCE remote desktop inside PSI Secure Browser. This
container gives the same shape: one browser tab, a Linux desktop with a
terminal and Firefox, `kubectl` 1.37 (exam version), `helm`, `yq`, `vim`,
and the exam dotfiles (`alias k`, `$do`, `$now`, `.vimrc`). Use it for every
Sunday mock and both killer.sh sessions. Class `lab`.

## Source

| Field | Value |
|---|---|
| Upstream | https://github.com/linuxserver/docker-webtop |
| Pinned version | `lscr.io/linuxserver/webtop:ubuntu-xfce@sha256:432475b9…` (2026-10-27 build) |
| Deploy source | `homelab-ops/automation/stacks/exam-desk/` (compose + `custom-cont-init.d/10-k8s-tools.sh`) → `/opt/apps/exam-desk/` on VM100. **Deployed by hand on 2026-11-02 (rsync + `docker compose up`); not enrolled in the stacks catalog / CI apply yet — see `docs/research/2026-11-02-iac-route-and-stack-apply.md`** |

## Runtime

| Field | Value |
|---|---|
| Host | VM100, Compose project `exam-desk`, container `exam-desk` |
| Exposure | LAN only. **Interim:** `http://10.10.0.31:3000` (published port). **Target:** `https://exam-desk.dungxbuif.com` via Pi5 Traefik (`lan-only`), catalog entry added in `homelab-ops/automation/routes/catalog.yml`, **not yet published** (Pi5 SSH key not available from the authoring session) |
| Login | HTTP basic auth; user and password in vault `credentials/exam-desk-webtop-login` (= `/opt/apps/exam-desk/.env` on VM100). Not in 1Password yet |
| Limits | 2 CPU / 2 GiB, `shm_size` 1 GiB |
| Privileged | no |
| Network | `edge-http-net` alias `exam-desk` (reaches `kubekosh:6443`) |
| Kubeconfig | `/config/.kube/config` with two contexts: **`ckad`** (default; kind on the Mac, `https://10.10.0.10:6443`, `tls-server-name: localhost`, K8s v1.37.0, 3 nodes) and `kubekosh` (K3s v1.36.2, `tls-server-name: k8s-lab`). The kind cluster must be running on the Mac (`kind get clusters`) and the Mac Ethernet IP must stay `10.10.0.10` |

## Operations

- First start installs tools (~1 min); watch `docker logs exam-desk | grep exam-desk`.
- Inside: terminal → `k get nodes` must list `k8s-lab Ready`. Copy/paste from the host browser uses the KasmVNC clipboard side panel; over plain HTTP the browser clipboard API is restricted, which is one reason to publish the HTTPS route.
- Verified 2026-11-02: HTTP 200 with basic auth; `kubectl v1.37.0`, helm, yq, vim present; `get nodes` OK on both contexts (kind 3 nodes v1.37.0, KubeKosh).
- Reset desktop state: `docker compose down && rm -rf config/* && docker compose --env-file .env up -d` (keep `config/.kube/config`).

## Publish the HTTPS route

Must go through homelab-ops automation, not a hand edit on Pi5 (owner rule,
2026-11-02; a manual publish attempt was stopped before writing). The catalog
entry exists; the apply path is analysed in
`docs/research/2026-11-02-iac-route-and-stack-apply.md`. Once published,
`curl -k --resolve exam-desk.dungxbuif.com:443:10.10.0.5 https://exam-desk.dungxbuif.com/` from the LAN expects 401 (basic auth).

## Gate status

| Gate | State | Evidence / exception |
|---|---|---|
| G1 Build | pass | digest pinned |
| G2 Security | pass | unprivileged, LAN only, basic auth |
| G3 Runtime | pass | Compose in homelab-ops |
| G4 Data | pass | lab |
| G7 Docs | pass | this doc; route publish pending |
