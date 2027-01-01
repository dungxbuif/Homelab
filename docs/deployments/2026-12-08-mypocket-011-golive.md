# MyPocket 0.0.11 protected release — 2026-12-08

The source tag `prod-0.0.11` points to MyPocket commit
`3dd020109c8d63b775894d34290a2671a3bb727c`. The protected ops receipt
`mypocket-prod-0.0.11` was promoted from the ops main revision containing
[MR !14](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/14).

| Check | Result |
| --- | --- |
| Source pipeline | [#173](https://gitlab.dungxbuif.com/homelab/mypocket/-/pipelines/173) passed release guard, backend/web/browser tests, both image builds and promotion. |
| Ops pipeline | [#174](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/174) passed validate, [deploy #586](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/586) and [verify #587](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/587). The [verified receipt](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/587/artifacts/file/release-receipts/mypocket.json) reports clean schema 63, healthy API and web, running worker, and exact service-spec hashes. Schema 63 was already current after the failed 0.0.9 rollout's verified backup, isolated restore and migration. |
| API and worker | `1/1` each on immutable digest `sha256:206f78d6c1e09958482c2d2fa0198000b1191337b8532550d65c35a8a3af99c4`. Receipt and independent VM100 service-spec readback agree. Both have `WEB_PUSH_ENABLED=false`; the browser client and VAPID configuration remain gated. |
| Web | `1/1`, healthy, on immutable digest `sha256:b9df3e114669499418e02e18db0f2b9144c319b9ca3f3f6f4ea110f223557f33`. |
| Public checks | Canonical `money.dungxbuif.com` returned 200 for `/`, `/transactions`, `/account`, `/assistant`, referenced JS/CSS, `/api/v1/health`, Swagger UI and its `doc.json`; health was `ok` and OpenAPI includes the daily reminder route. Public manifest and service worker returned 200. Chromium at 375 px had an active worker, no overflow or console errors, and retained the login shell after offline reload. This proves only the unauthenticated app shell, not offline financial operations. |

The earlier [0.0.9/0.0.10 diagnostic](2026-12-08-mypocket-009-spec-drift.md)
identified the actual failure: live API/worker service specs had
`WEB_PUSH_ENABLED=true` without VAPID fields. The new worker intentionally
exited, and Swarm rolled its image back. MR !14 corrected only that invalid
legacy state during the protected image rollout and retained exact-spec
verification and rollback.

The `money-web` router ID in the [route catalog](../../automation/routes/catalog.yml)
is the lower-priority catch-all for the canonical `money.dungxbuif.com` host.
The separate hostname `money-web.dungxbuif.com` is not declared.

Authenticated deployed-host UAT and whole-app native-to-web/offline parity
remain open. This receipt is runtime verification, not a human product signoff.
