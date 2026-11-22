---
type: Plan
title: "Homelab automation and code-control audit"
status: proposed
date: 2026-11-18
tags: [automation, gitlab, registry, runners, swarm, drift, audit]
---

# Homelab automation and code-control audit

## Mục tiêu

Đo được phần nào của Homelab đang được điều khiển bằng code, phần nào còn
manual, và phát hiện drift mà không cần đọc giá trị secret. Mọi mutation phải
đi qua reviewed GitLab source hoặc một bootstrap script được owner phê duyệt;
portal chỉ dùng để tạo owner account/credential ban đầu.

## Boundary và nguồn sự thật

| Boundary | Desired state | Evidence tự động |
|---|---|---|
| GitLab group/project | Namespace `homelab`, project map, visibility, default branch, protected refs | GitLab API metadata snapshot |
| CI runners | 2 Mac build slots, 1 protected VM100 deploy runner; tag/assignment đúng | `/runners`, project runner API, host config checksum |
| Container Registry | GitLab registry LAN-only; image path `registry-gitlab.dungxbuif.com/homelab/<project>`; deploy bằng digest | registry/API repository listing, LAN/private route probe |
| Pipeline policy | Source tag `prod-<semver>`; app promotion commit; ops-only deploy; no bare tag rules | YAML parser + policy tests |
| Swarm | Stack/secret/config/service spec khớp ops repo; migration authority tách runtime | `docker service/secret/config` metadata snapshot |
| Network/routes | Hostnames resolve private (`10.10.0.5`) from VM100/runner/job; public exposure allowlist | DNS + HTTPS route probes |
| Credentials | 1Password metadata catalog, GitLab variable flags, expiry/scope; no values | metadata-only inventory and diff |
| Source/build | Local build receipts, pushed branch SHA, remote tag count | git/API comparison |

## Luồng audit bằng code

1. `inventory`: lấy metadata từ GitLab, runner hosts, registry và Swarm; redact
   token/value ngay tại collector.
2. `normalize`: map mọi object về stable ID (`namespace/project`, runner ID,
   image repository, service, credential ID), không dựa numeric ID cũ.
3. `compare`: so với catalog YAML/JSON đã review; phân loại `missing`,
   `unexpected`, `wrong_scope`, `unprotected`, `expired`, `route_drift`.
4. `gate`: fail closed nếu drift ảnh hưởng production release, registry
   isolation, protected runner hoặc secret boundary; chỉ cảnh báo cho legacy
   item có owner-approved exception.
5. `receipt`: ghi counts, IDs, SHA/digest, timestamps và remediation link;
   tuyệt đối không ghi secret, token, DSN, auth URL hoặc Docker config.
6. `remediate`: chỉ chạy qua reviewed GitLab job/Ansible/Terraform change;
   không cho audit job tự ý xoá production state. Destructive cleanup như
   registry purge phải là explicit owner-approved runbook.

## Mức độ tự động hóa

| Mức | Ý nghĩa | Cho phép |
|---|---|---|
| L0 | Manual | Portal/SSH trực tiếp; chỉ break-glass và bootstrap owner |
| L1 | Scripted read-only | Inventory, lint, drift report |
| L2 | Reviewed apply | GitLab pipeline áp dụng IaC/stack/runner change |
| L3 | Guarded continuous delivery | Protected tag + digest + migration/health/rollback |
| L4 | Self-healing | Chỉ dùng cho non-production; production không tự sửa ngoài desired state |

Mục tiêu production là L3. L4 không được tự xoá image, secret hoặc database;
mọi hành động destructive cần job riêng, approval và receipt.

## Gates bắt buộc trước CI project đầu tiên

- [ ] GitLab/registry private route từ VM100 và job container đã hoạt động.
- [ ] Runner Mac và VM100 đăng ký mới, verify thành công, tag/slot đúng.
- [ ] Registry purge hoàn tất và xác nhận zero repository/tag trong scope.
- [ ] Catalog image path thống nhất dưới `/homelab/<project>`.
- [ ] Không còn token runner cũ trong workspace/config backup.
- [ ] App đầu tiên được owner chọn; khi đó mới tạo pipeline, variables và
  project token cho đúng app.

