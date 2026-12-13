# Private service routes

## Apply scope — 2026-11-05

The route catalog is the desired state for the current Pi5 file-provider edge.
This change removes the `llm` and `exam-desk` route declarations, keeps
`db-management`, `cloudbeaver`, and `databasus` on the same LAN-only policy,
and moves `k8s-syntax` to that policy. Existing service containers and their
data are unchanged. The wildcard DNS and AdGuard rewrites remain unchanged;
access control is enforced by the Pi5 Traefik middleware and the VPS public
HostSNI allow-list.

The generated artifact must retain the live OpenClaw private TLS backend,
Portainer LAN route, and GitLab SSH TCP route while these routes are adopted
into the catalog. Apply is accepted only after the Pi5 and VPS files are
backed up, the candidate starts Traefik cleanly, LAN probes pass, and the
public path for every LAN-only host is refused. Any failed probe restores the
two previous edge files from their timestamped backups.

## Intended configuration — 2026-11-01

K8s Syntax is private. Use the existing route catalog and its supported
`exposure: lan` profile, which renders `lan-only`. The current renderer does
not accept the conceptual `private` value used in the Homelab design doc.
Do not use `internal` as an alias: it omits the HTTP router entirely.

The existing profile permits 10.10.0.0/24, 10.66.66.0/24, 10.0.0.0/24 and
100.69.0.0/16. NetBird access still requires a verified source path permitted
by this profile; do not assume every NetBird peer is included.

For subsequent private apps, copy the K8s Syntax catalog entry and replace
the id, hostname, service DNS backend, port and health path. Retain `lan`
unless a separately configured NetBird-only profile is required.

Verification: validate and render the catalog; check the generated router
has `lan-only` and the expected backend. No live publication is part of this
configuration change.

## Apply on owner request

Remove the hostname from the VPS public HostSNI allow-list, then publish the
validated Pi5 route with the existing inode-preserving procedure and rollback
handling. Verify public access is refused and the permitted private path works.
Wildcard DNS remains in place; DNS resolution alone does not grant access.
Do not publish the complete generated catalog without reviewing unrelated
differences against the live routes. Record the apply receipt separately.

Status: applied on 2026-11-05; live exposure and rollback evidence are recorded below.

## Apply receipt — 2026-11-05

The catalog and generated artifact were applied to the Pi5 file provider after
the route, schema and renderer tests passed. The live Pi5 file hash changed
from `f45d68d1a18158f1424561135c5e7d567e93b6e69c37599d4b76c154a0afff72` to
`76bf2128373f631dad6b5f7136c6b801aa4f8c7176ac6f92167024366c2e6c23`; the
rollback copy is
`/home/dungxbuif/edge/traefik/dynamic.yml.bak-iac-20261105T162529Z`.
The Traefik container stayed running with restart count zero. LAN probes passed
for `k8s-syntax`, `db-management`, `cloudbeaver`, `databasus`, `portainer`,
and `openclaw`; GitLab HTTP and SSH remained reachable.

The VPS public HostSNI allow-list was then reduced for the private/retired
hosts (`k8s-syntax`, `llm`, `openclaw`, `pgadmin`, `couchdb`, `sync-db`). The
first in-place write exposed a file-watcher parse window and was immediately
rolled back. The valid candidate was re-applied with the same inode-preserving
guard and an immediate `gateway-traefik` restart. Final gateway hash is
`1090e084733b6823cbd1f478b2e7031f1f5498408d4b97c5f22f4b6c8709d542`, with
rollback copies at `/root/gateway/dynamic.yml.bak-iac-20261105T163323Z` and
`/root/gateway/dynamic.yml.bak-iac-retry-20261105T163640Z`.

Through the VPS/public address, all LAN-only and retired hosts returned 404:
`k8s-syntax`, `db-management`, `cloudbeaver`, `databasus`, `portainer`,
`openclaw`, `llm`, and `exam-desk`. GitLab continued to return its expected
302 sign-in redirect. Wildcard DNS and AdGuard were not changed. The
multi-host edit is now represented in `automation/scripts/vps-hostsni-edit.py`
and covered by `automation/tests/test_vps_hostsni_edit.py`.

## Future route changes

Route additions and exposure changes are now code-driven. Edit the catalog,
run the wrapper in check-only mode, review its derived public HostSNI set, then
run the same command with explicit `--apply --approve-apply` for production.
The wrapper applies only the selected route IDs but reconciles the complete
catalog-managed gateway host set, so a `public` route is admitted and a
`lan`/`netbird`/`internal` route is removed from the public HostSNI rule. The
Ansible playbook backs up both edges, uses expected hashes when supplied,
probes the selected route on LAN and public paths, and restores exact bytes on
failure. There is no manual live-file editing in the supported workflow.
