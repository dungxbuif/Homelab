---
type: Reference
title: MikroTik hEX S Configuration Guide
description: Operational guidelines for PPPoE dialing, local network DHCP, WireGuard routing tables, and security hardening on MikroTik
generated:
  by: claude-code/opus-5.5
  at: "2026-10-31T00:00:00+07:00"
stale_after: "2026-11-30T00:00:00+07:00"
---

# 🛜 MikroTik Router Configuration & Network Guide

This document outlines the configuration, network architecture, and security hardening for the core router in the homelab.

> [!WARNING]
> **Verify urgently — router not audited live.** This guide was last checked
> against the router in July 2026; the 2026-10-31 audit did not reach it.
> It says DHCP advertises the **Orange Pi Zero 3 (`10.10.0.2`) as primary DNS**.
> The Orange Pi is dead, so LAN clients would silently fall back to `1.1.1.1`
> and lose split-horizon DNS (lab names resolving to the VPS instead of the
> Pi5 edge). Check with `/ip dhcp-server network print` and, if confirmed,
> point the primary DNS at Pi5 AdGuard `10.10.0.5`. Treat every other value in
> this file as (unverified) until a fresh export is reviewed.

---

## 🛠️ Hardware Specification & Role

*   **Model:** MikroTik hEX S (RB760iGS)
*   **Architecture:** mmips (MediaTek MT7621A, 2-Core / 4-Threads)
*   **Operating System:** RouterOS v7.24.4 (stable, live-verified 2026-11-26)
*   **Memory:** 256 MB RAM (typical free: ~196-206 MiB)
*   **Static LAN IP:** `<MIKROTIK_IP>`
*   **Core Role:** Primary Router & Local Gateway. Handles PPPoE dialing, NAT/firewall configurations, local subnet routing, and DHCP leases.

---

## 📐 Network Topography & Interfaces

```text
       Viettel ONT (Bridge Mode, VLAN 35)
                     |
                     | PPPoE WAN (103.82.x.x / Dynamic Public IP)
                     v
             +---------------+
             | MikroTik hEXS | <---> Netbird/Wireguard Admin clients (10.66.66.x)
             |  (<MIKROTIK_IP>)  |
             +-------+-------+
                     |
         +-----------+-----------+
         |                       |
         v                       v
Raspberry Pi 5 (Datastore)  Local LAN & Mesh WiFi
     (<PI_IP>)            (<LAN_SUBNET> subnet)
```

### 1. Port Mapping & Interface Status
*   **`ether1`**: WAN Interface (connected to the Viettel Bridge modem).
*   **`ether2` - `ether5`**: Configured as part of the primary LAN `bridge`. Hardware Offload is enabled on all ports to optimize performance.
*   **Link Speeds:** All active ports negotiate at `1Gbps` full-duplex.

### 2. PPPoE WAN Configuration
PPPoE dialing is managed via the `pppoe-out1` interface on top of `ether1`.
*   **MTU/MRU:** `1492`
*   **VLAN Tag:** `35` (required by Viettel ISP).

### 3. IP Allocation & DHCP Server
*   **Primary Subnet:** `<LAN_SUBNET>` (Gateway: `<MIKROTIK_IP>`).
*   **DHCP Server:** Managed by MikroTik. Hands out leases within the `10.10.0.x` range.
*   **DHCP DNS Server Options:** As of July 2026, advertises `<ORANGE_PI_IP>` (Orange Pi Zero 3, **now dead**) as primary DNS and `1.1.1.1` as secondary — see the warning above. Intended primary: Pi5 AdGuard `10.10.0.5`.
*   **Reserved Ranges:** The former Kubernetes range (`<K8S_VIP>-33`) is excluded from the dynamic pool; it now covers static guests such as VM100 `10.10.0.31` and VM110 `10.10.0.32` (unverified).

---

## 🔒 Routing & Transit Forwarding (Admin VPN Access)

To access and manage the router (`<MIKROTIK_IP>`) and other LAN devices remotely through the WireGuard VPN subnet (`10.66.66.x`), the Raspberry Pi 5 (`<PI_IP>`) acts as a gateway proxy. Remote admin now primarily uses NetBird; whether this WireGuard path and its masquerade rule are still active is (unverified).

### Return Path Routing (NAT Masquerade)
Because the MikroTik router does not maintain a return route config for `10.66.66.x` traffic, packets would normally be discarded. To bypass this, the Pi 5 applies an **iptables NAT Masquerade** rule:
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```
This masks the source IP of incoming VPN packets to look like they originate from the Pi 5's native IP (`<PI_IP>`), resolving the missing return path.

### NetBird Mac P2P ingress

RouterOS has one narrowly scoped destination NAT rule that makes the Mac
NetBird WireGuard listener reachable from the WAN:

```routeros
/ip firewall nat add chain=dstnat action=dst-nat in-interface-list=WAN protocol=udp dst-port=51820 to-addresses=10.10.0.10 to-ports=51820 comment=netbird-mac-p2p-20261126
```

No additional forward rule is required with the live 2026-11-26 policy. Its
last forward-chain rule drops only new WAN traffic with
`connection-nat-state=!dstnat`, so this destination-NATed flow is allowed.
The rule was verified to change the Linux-to-Mac NetBird path from relayed to
P2P. Remove it by comment if rollback is required:

```routeros
/ip firewall nat remove [find comment=netbird-mac-p2p-20261126]
```

---

## 🛡️ Hardening & Security Actions

### 1. Management Services Status
MikroTik runs several administration services by default. The recommended baseline is:
*   **Telnet / FTP**: ❌ **Disabled** (high security risk).
*   **SSH / WWW / API / WinBox**: Enabled but should be restricted by address lists to prevent exposure.
*   **SNMP**: Disabled by default; if enabled, it must be restricted to localhost or specific admin subnets.

### 2. Restricting API & WebFig Access
To lock down management endpoints to the local LAN and the VPN subnet only, configure matching IP address restrictions:
```routeros
/ip service
set winbox address=<LAN_SUBNET>,<WIREGUARD_SUBNET>
set www address=<LAN_SUBNET>,<WIREGUARD_SUBNET>
set ssh address=<LAN_SUBNET>,<WIREGUARD_SUBNET>
set api address=<LAN_SUBNET>,<WIREGUARD_SUBNET>
```

### 3. Password Modification Bypass on SSH
Logging into RouterOS SSH using default credentials may prompt for password change:
```text
Change your password
new password>
```
Pressing `Ctrl+C` at this prompt bypasses the check, landing on `[admin@MikroTik] >`. For long-term automated scripting, it is recommended to create a dedicated read-only operational user with a custom password.
