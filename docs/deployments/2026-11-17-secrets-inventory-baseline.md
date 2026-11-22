---
type: Deployment
title: "Homelab secrets inventory baseline"
status: in-progress
date: 2026-11-17
tags: [security, secrets, inventory, 1password, gitlab, swarm]
---

# Homelab secrets inventory baseline

## Scope

Task 0 của [Homelab secrets rollout plan](../superpowers/plans/2026-11-17-homelab-secrets-rollout.md).
Đây là inventory metadata-only. Không đọc, export hoặc ghi lại secret value.
Không có thay đổi nào được thực hiện trên 1Password, GitLab, runner, registry,
Swarm hoặc production runtime trong baseline này.

## Sources đã kiểm tra

- Source-only audit ngày 2026-11-17 trên app repositories, `homelab-ops`, Git tracked files, ignored dotenv paths và release/deploy docs.
- `docs/standards/secrets-1password.md` và `docs/superpowers/plans/2026-11-17-homelab-secrets-standardization.md`.
- `docs/standards/ci-cd-runner-contract.md` và `docs/superpowers/plans/2026-11-17-lab-cicd-build-delivery.md`.
- Agent audit findings về runtime authority, credential persistence, enrollment và recovery.

Local probe: 1Password CLI `op` đã cài và account đã được nhận diện. Lệnh liệt
kê vault không hoàn tất trong non-interactive session; chưa có vault/item
metadata từ control plane. Không retry bằng cách bypass MFA hoặc đọc item fields.

## Inventory status

| Domain | Current status | Classification | Next evidence |
|---|---|---|---|
| 1Password vaults/items | Đã chốt thiết kế một vault `Homelab`; item/grant live chưa xác minh | `needs-owner-evidence` | Metadata-only vault/item export; không export fields |
| GitLab variables/tokens | Chưa xác minh đầy đủ masked/protected/scope/expiry/revocation | `needs-control-plane-evidence` | Project/group variable metadata và token metadata |
| GitLab protected refs | Contract yêu cầu `prod-*` và `*-prod-*`; live rules chưa xác minh đầy đủ | `needs-control-plane-evidence` | Protected branch/tag/rule metadata |
| Runner pool | Contract yêu cầu hai Mac build slots và một VM100 deploy agent; assignment live chưa đủ evidence | `needs-control-plane-evidence` | Runner ID, tags, online/protected, project assignment, concurrency |
| Registry identities | Source có nhiều hostname/alias và push-pull fallback | `p0` | Canonical host, writer/reader scope, expiry, repository mapping |
| Local dotenv/cache | Audit thấy ít nhất 8 ignored dotenv paths, một số mode `0644` | `p0` | Owner/purpose classification; rotate nếu production; mode/path evidence |
| Runtime secret delivery | Nhiều app còn env/`env_file`; một số dùng `/run/secrets` | `p1` | Service secret attachment metadata và consumer map |
| Migration authority | Một số one-shot path clone rộng env/mounts hoặc dùng DB principal rộng | `p0` | Redacted attachment/role metadata; không đọc DSN/value |
| Backup/recovery | Off-host enrollment của Restic/rclone/age material chưa chứng minh | `p0` | Human-only recovery presence và restore receipt |
| History/log/argv | Có credential-like history leads; revoke status chưa chứng minh | `p0` | Issuer token status, cache/workspace metadata; không replay value |

## Credential classes to map

Mỗi dòng cần được map vào một `credential_id` duy nhất trong catalog Task 2:

- `automation`: GitLab promotion, registry push, runner/bootstrap, provider/API enrollment.
- `runtime`: per-app DB, storage, signing, encryption, OAuth/provider, webhook.
- `infra`: Proxmox, DNS, host/network and provisioning access.
- `backup`: Restic, rclone/Drive, age keys and restore material.
- `access`: human/break-glass/SSH enrollment.

Không ghi secret value vào inventory. Chỉ ghi: owner, issuer, consumer, scope,
environment, current location, target location, expiry, rotation state và
reference tới item sau khi vault migration hoàn tất.

## Known P0/P1 leads requiring validation

| ID | Lead | Required action |
|---|---|---|
| `PAT-REVOCATION-UNVERIFIED` | PAT từng xuất hiện trong incident record, revocation chưa có receipt | Owner kiểm issuer-side status; rotate/revoke nếu còn active |
| `MYP-ASSISTANT-DB-PRINCIPAL` | Finance Assistant bootstrap có thể reuse MyPocket DB identity | So sánh identity/grant metadata; tạo role riêng nếu trùng |
| `MYP-MAINTENANCE-FULL-ATTACHMENTS` | Repair/migration/version tasks có thể clone toàn bộ API env/secrets/configs | Liệt kê attachment names; thay bằng migration-only set |
| `MYP-BACKUP-ARGV` | Backup path có thể truyền database URL trong process argv | Chuyển sang file/FD/native secret mechanism |
| `BDS-RECOVERY-DIR-MOUNT` | Preflight image có thể mount cả recovery directory | Mount exact evidence file hoặc host-side metadata check |
| `BDS-SIGNING-CONSUMER-REUSE` | Customer/admin signing consumers có thể dùng chung key | Xác minh mapping; tách key/rotation boundary nếu cần |
| `RECOVERY-OFFHOST-INCOMPLETE` | Restic/rclone/age recovery material ngoài VM100 chưa có bằng chứng | Enroll và chạy human-only restore drill |
| `RESTORE-MULTI-AGE-IDENTITY` | Restore helper cần hỗ trợ retained age identities sau key rotation | Kiểm parser bằng dummy fixture, không dùng production key |

## Task 0 checklist

- [x] Chốt một vault đích `Homelab` trong design docs.
- [x] Ghi nhận inventory source-only của app/runtime/local files.
- [x] Ghi nhận các P0/P1 leads mà không lưu secret value.
- [ ] Owner cung cấp metadata-only 1Password vault/item export.
- [ ] Owner cung cấp GitLab variable/token/protected-ref/runner metadata.
- [ ] Owner xác nhận classification dev/dummy/prod cho 8 dotenv paths.
- [ ] Hoàn tất mapping `credential_id` cho mọi key trong app matrix.
- [ ] Xác nhận PAT revocation/rotation status.
- [ ] Đóng hoặc chấp nhận bằng chứng cho từng P0 trước Task 1 migration.

## Gate sang Task 1

Chỉ chuyển sang consolidate/migrate item khi:

1. Không còn `credential_id` chưa có owner hoặc consumer.
2. Mọi P0 exposure đã được revoke/rotate hoặc có explicit owner exception.
3. Có metadata-only evidence cho vault hiện tại, GitLab protected variables và runner assignment.
4. Có rollback/restore plan cho credential và backup item đang migrate.

## Evidence policy

Receipt chỉ được chứa ID/title/path/scope/status/timestamp và hash/short identifier
nếu cần đối chiếu. Không ghi token prefix, DSN, private key, password, cookie,
JWT, full URL credential hoặc command line có secret.

