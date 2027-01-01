# MyPocket web go-live — 2026-12-08

The protected `prod-0.0.8` source tag points to MyPocket commit
`9ae267a524272e22f44bb37609247ea71c91499d`. The matching protected ops
receipt is `mypocket-prod-0.0.8` at
`43df8f7eb9687d84cdfdb571a90546e089aa4ab6`.

| Check | Result |
| --- | --- |
| Source pipeline | [#167](https://gitlab.dungxbuif.com/homelab/mypocket/-/pipelines/167) passed release guard, backend, web, Chromium browser, image builds and promotion. The browser job retried once after a Portfolio settlement assertion failed; the same commit then passed all 125 browser tests. |
| Ops pipeline | [#168](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/168) passed validate, [deploy #551](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/551) and [verify #552](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/552). The [receipt](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/552/artifacts/file/release-receipts/mypocket.json) reports `verified`, clean schema 61, read-only database check, healthy API and web, running worker, and internal web HTML/asset checks. |
| API and worker | `1/1` each on `registry-gitlab.dungxbuif.com/homelab/mypocket@sha256:a75a908c9ff1c640c383cceda256f1dc8d69934a7df313d3049b2a54de5d3f11`. |
| Web | `1/1`, healthy, on `registry-gitlab.dungxbuif.com/homelab/mypocket/web@sha256:cbedd313120a15af6c67089c04a15a0ecfc2855afa4d1d74351642967c846791`. |
| Edge publication | The guarded `mypocket-web-route-publish.yml` playbook changed only the `money` and `money-web` routers/services on Pi5. Run recap: 24 OK, 3 changed, 0 failed, 0 rescued. Exact previous edge bytes are retained at `/home/dungxbuif/edge/traefik/mypocket-route.0arvx70c/previous.yml`. |
| Public checks | `/`, `/account/wallets`, `/account/wallets/example`, `/transactions`, the referenced JS bundle, `/pwa-icon.svg`, `/api/v1/health`, and `/api/v1/docs/doc.json` returned 200. Chromium rendered the login screen at 375px and 1440px with zero console warnings/errors; the 375px page had no horizontal overflow. |

The previous [ops pipeline #166](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/166)
failed after Swarm omitted default-valued fields from web `PreviousSpec`.
Its API and worker rollback completed, and the web service was restored to
the exact pre-release spec at zero replicas before this release. [Ops MR
!10](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/10)
normalizes only those known defaults while retaining configuration drift
checks. The Mac build runner Docker executor now carries DNS servers
`10.10.0.5` and `1.1.1.1`; a retry of the previously failing nested web image
build passed before the new tag was created.

Authenticated production UAT remains open: no dedicated UAT account was
available for read-only wallet, notification, import and owner-isolation
checks on the deployed host. The live browser checks above cover the public
shell and unauthenticated deep links. Whole-app parity rows still marked open
in the source plan have not been reclassified as complete by this go-live.
