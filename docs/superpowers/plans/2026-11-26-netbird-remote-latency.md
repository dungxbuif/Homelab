# NetBird Remote Latency Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Establish Linux-to-Mac NetBird P2P where possible and improve VPS relay fallback latency.

**Architecture:** Make the Mac WireGuard listener directly reachable through a narrowly scoped MikroTik UDP forward. Publish the relay's existing UDP 443 listener while retaining WebSocket/TCP 443 and STUN UDP 3478.

**Tech Stack:** NetBird, WireGuard/ICE, Docker Compose, RouterOS, RustDesk.

**Spec:** `docs/superpowers/specs/2026-11-26-netbird-remote-latency-design.md`

## Global Constraints

- Keep the active remote session until a replacement path is verified.
- Do not remove existing relay or STUN transports.
- Every runtime mutation must have an explicit rollback artifact.

## Review Focus

- UDP 443 must reach NetBird relay without disturbing Traefik TCP 443.
- RouterOS rule must target only UDP 51820 and `10.10.0.10`.
- A relayed but working session must remain available after each step.
- NetBird management and Signal must remain connected.
- Version skew must be recorded but not changed during the transport cutover.

---

### Task 1: Publish relay QUIC

**Files:**
- Modify runtime: VPS `/root/netbird-relay/docker-compose.yml`
- Modify: `docs/services/netbird.md`

- [x] Back up the live Compose file and record the relay container/image state.
- [x] Add host binding `443:443/udp` without changing TCP ingress or UDP 3478.
- [x] Validate Compose, recreate only the relay container, and verify UDP 443, UDP 3478, and TCP 443 listeners.
- [x] Confirm Mac and Linux clients still report management, signal, STUN, and relay available. Mac uses QUIC; the hotspot-bound Linux peer currently reaches fallback by WebSocket.

### Task 2: Publish the Mac NetBird listener

**Files:**
- Modify runtime: RouterOS firewall NAT/filter rules
- Modify: `docs/MIKROTIK.md`

- [x] Export the current matching NAT/filter rules and identify the WAN interface list.
- [x] Add a commented dst-nat rule for WAN UDP 51820 to `10.10.0.10:51820`.
- [x] Add only the forward-chain allowance required by the current firewall policy. No new rule was needed because the existing drop excludes destination-NATed flows.
- [x] Reconnect NetBird and verify Linux-to-Mac changes to `Connection type: P2P`.

### Task 3: Cut RustDesk to direct NetBird IP

**Files:**
- Modify: `docs/services/netbird.md`

- [x] Confirm Mac direct-IP listener TCP 21118 and NetBird ACL reachability.
- [x] Connect Linux RustDesk to `100.69.16.144:21118`.
- [x] Measure packet loss, RTT, jitter, and peer transfer counters.
- [x] Reconcile operations documentation with the observed final path and rollback.
