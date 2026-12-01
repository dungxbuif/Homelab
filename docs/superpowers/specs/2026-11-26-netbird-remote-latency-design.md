# NetBird Remote Latency Design

## Intent

Reduce interactive remote-desktop latency from the roaming Linux ThinkPad to
the Mac Mini while preserving the existing self-hosted NetBird control plane
and a working relay fallback.

## Current evidence

- Mac Mini (`100.69.16.144`) and VM100 (`100.69.183.252`) connect P2P on the
  LAN at roughly 1 ms.
- The ThinkPad (`100.69.32.183`) is on a Viettel-backed Wi-Fi hotspot behind
  `172.20.10.1` and connects to both home peers through the VPS relay.
- The current RustDesk stream traverses the VM100 subnet router rather than
  the direct Mac NetBird peer.
- The VPS relay is healthy but clients report `Available via ws`; the relay
  listens on UDP 443 inside the container while Docker publishes only STUN
  UDP 3478.

## Approaches

1. **Keep relay-only routing.** Lowest change risk, but retains WebSocket/TCP
   head-of-line blocking and the VM100 hop.
2. **Expose only the Mac WireGuard port.** Can enable P2P through difficult
   roaming NAT, but leaves fallback relay on WebSocket.
3. **Selected: direct P2P plus optimized fallback.** Forward public UDP 51820
   to Mac `10.10.0.10:51820`, publish VPS relay UDP 443 for QUIC, and connect
   RustDesk directly to `100.69.16.144:21118`.

## Constraints and safety

- Preserve TCP 443 relay and UDP 3478 STUN during rollout.
- Do not stop the active RustDesk session before the replacement path passes.
- Scope the RouterOS NAT rule to UDP 51820 and the exact Mac address.
- Keep a rollback copy of the VPS Compose file and record the RouterOS rule ID.
- Rotate the relay authentication secret after it was exposed during runtime
  inspection; update the matching server configuration atomically.

## Verification

1. VPS reports relay availability over QUIC/UDP as well as WebSocket fallback.
2. Linux-to-Mac `netbird status --detail` changes from `Relayed` to `P2P`.
3. Thirty pings have zero loss; report RTT and jitter.
4. RustDesk connects to `100.69.16.144:21118`; Mac-peer counters increase and
   VM100-router counters no longer carry the desktop stream.
5. Existing NetBird management, STUN, LAN P2P, and SSH paths remain healthy.

## Rollback

- Remove the RouterOS UDP 51820 dst-nat/forward rules.
- Restore the VPS Compose backup and recreate only `netbird-relay`.
- Return RustDesk to its prior ID-server connection.
