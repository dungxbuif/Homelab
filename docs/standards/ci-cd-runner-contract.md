---
type: Standard
title: CI/CD Runner Contract
description: "Chuẩn CI/CD dùng chung cho các workload chạy trong homelab"
status: stable
generated:
  by: codex
  at: "2026-11-01T00:00:00+07:00"
stale_after: "2027-01-29T00:00:00+07:00"
---

# CI/CD Runner Contract

> **Frozen release contract — 2026-11-01.** This section supersedes older
> per-project notes that describe a VM100-only build or a Portainer delivery
> path.

Đây là chuẩn tối thiểu cho mọi repository có component `lab-runtime`. Mục tiêu là
chỉnh sửa ở máy điều khiển, còn validate, build image và deploy đều chạy trên
GitLab Runner của lab. Không chạy build/test/deploy nặng trên máy điều khiển.

## Phạm vi hiện tại

Runner CI áp dụng cho các app đang chạy trong lab:

`homepage`, `db-management`, `homelab-ops`, `relayhub`, `couchloom`, `devtool`,
`k8s-syntax`, `mac-ocr`, `mezonhook`, `my-family-tree` và
`homelab-automation`.

`mypocket` không thuộc đợt này vì đang phát triển dở. `flotsam`, `doino` và
các project không còn deploy không được đưa vào runner scope. Client ngoài lab
và source-only dùng [Component Delivery Scope](./component-delivery-scope.md).

## Hợp đồng runner

- Build/test/image jobs: Mac Docker runner, tag `homelab-mac`, two concurrent
  slots. It runs Linux containers; it is not a native macOS/Xcode runner.
- Delivery/migration/deploy jobs: VM100 manager runner, tag
  `homelab-vm100-deploy`, one concurrent slot and protected release refs only.
- VM100 rootless runner, tag `homelab-vm100`, is the fallback/delivery-smoke
  capacity; it is not the default build runner.
- Every application project must be explicitly assigned to the online runner
  carrying the tag used by its jobs. A `tags:` entry in `.gitlab-ci.yml` does
  not assign a runner to a GitLab project. Missing assignment leaves the job
  pending even when the runner process itself is online.
- Không ghi runner token, password hay secret vào vault docs. Credential chỉ ở
  GitLab/1Password theo chuẩn secrets.

## Release contract (one user tag)

The owner creates exactly one source release tag in the application repository:

```text
app main
  -> prod-<semver>                         # the only user-created release tag
  -> Mac build/test/push immutable digest
  -> CI writes digest commit to homelab-ops/main
  -> CI creates <app>-prod-<semver> in homelab-ops  # internal receipt only
  -> homelab-ops validates/migrates/deploys on VM100
  -> health and rollback evidence
```

The owner must not create a second delivery tag manually. If the internal
`<app>-prod-<semver>` tag is absent, the app promotion job did not complete and
the VM100 deployment job is correctly not scheduled. Portainer is inspection or
manual recovery tooling, not part of the normal production path.

Before creating `prod-<semver>`, the release-readiness check must confirm:

1. the app project is assigned to an online `homelab-mac` runner and the runner
   reports two configured build slots;
2. `HOMELAB_OPS_PUSH_TOKEN` exists in the app project or its approved parent
   scope as masked and protected, and has write access only to the ops repo;
3. the protected app and ops tag patterns allow the release bot to create the
   required tags; and
4. the app pipeline's promotion image clears any executable image entrypoint
   before invoking a shell script. For example, `alpine/git` must use
   `entrypoint: [""]`; otherwise `sh script.sh` is executed as `git sh ...`.

## Hợp đồng pipeline

Mỗi `lab-runtime` repository phải có `.gitlab-ci.yml` với các nguyên tắc sau:

1. Có stage validate và chạy lint/test/typecheck phù hợp với project.
2. Nếu dùng image native, chọn base image tương thích runtime; ưu tiên Debian/
   Bookworm khi dependency cung cấp binary glibc. Không mặc định dùng Alpine.
3. Chỉ dùng image nền đã được runner allow-list; không dùng wildcard để chữa
   lỗi nhanh. Image mới phải được thêm theo đúng version và ghi lý do.
4. Image ứng dụng phải build/push vào registry chung qua `LAB_REGISTRY_HOST` và
   credential `LAB_REGISTRY_PUSH_*`/`LAB_REGISTRY_PULL_*`; không dùng
   `CI_REGISTRY` cho registry vận hành của lab.
5. Release job phải kiểm tra tag có ancestry từ protected production branch
   trước khi push image, migrate hoặc deploy.
6. Deploy production tự động sau khi owner tạo đúng một source tag
   `prod-<semver>` trên app `main`; pipeline promotion tạo internal tag
   `<app>-prod-<semver>`, rồi `homelab-ops` chạy validate/migration/deploy/health
   trên protected VM100 runner bằng image immutable. Không tạo delivery tag thủ
   công và không chờ một job deploy manual riêng.
7. Agent/CI không tự sửa app source branch. Owner chịu trách nhiệm commit/tag
   release; CI chỉ được ghi promotion digest vào `homelab-ops/main` và deploy
   qua protected ops pipeline. Không mở MR cho promotion commit theo policy lab.

### Pipeline isolation

The ops repository contains shared automation validation for branch pipelines,
but an app delivery tag must instantiate only the validate/deploy/verify jobs
for the app named by that tag. Shared `automation-ee` and `provisioner` jobs
must not use a bare `if: $CI_COMMIT_TAG` rule. Otherwise a Homepage release can
become pending or fail behind unrelated work and falsely appear to need a
second delivery tag.

## Thêm một app mới

1. Xác nhận app là `lab-runtime`, có repo GitLab và project doc trong vault.
2. Thêm project vào runner scope; không mở rộng quyền runner chung.
3. Kiểm tra toàn bộ image trong pipeline với allow-list trên VM100. Nếu thiếu,
   thêm đúng image/version rồi restart runner có backup config.
4. Chạy pipeline trên branch riêng, sửa đến khi validate xanh.
5. Chỉ sau khi protected branch có commit hợp lệ và release-readiness pass mới
   tạo release tag; build, promotion, deploy và verify health chạy theo flow
   tự động đã chốt.
6. Ghi receipt vào project doc: commit, pipeline/job, image digest, deploy,
   health check, rollback và backup/restore evidence nếu app có data.

## Bài học đã ghi nhận

| Hiện tượng | Nguyên nhân gốc | Chuẩn xử lý |
|---|---|---|
| Job pending dù runner online | Project chưa được gán runner có đúng tag | Gán đúng project vào runner, kiểm tra online/idle và retry pipeline cũ; không đổi flow tag |
| Promotion fail với `git: 'sh' is not a git command` | Image `alpine/git` giữ entrypoint mặc định là `git` | Khai báo image dạng mapping và `entrypoint: [""]` trước khi chạy shell script |
| Promotion fail với `HOMELAB_OPS_PUSH_TOKEN is required` | Secret chưa được truyền vào project app | Tạo masked/protected CI variable theo 1Password; không hard-code hoặc dùng token registry |
| Ops delivery tag chạy job của app khác | Shared job dùng rule bare `CI_COMMIT_TAG` | Chỉ app-specific tag rule được chạy trên release tag; shared toolchain chỉ chạy branch hoặc tag riêng của chính nó |
| Protected VM100 runner không nhận ops tag | Runner protected nhưng internal ops tag chưa nằm trong protected-tag pattern | Bảo vệ wildcard `*-prod-*` trên `homelab-ops`, cho release bot quyền tạo, rồi retry/tạo lại pipeline |
| `disallowed image` | Allow-list runner không có image job dùng | Thêm đúng image/version, không wildcard |
| Rollup native package lỗi trên Node Alpine | Binary glibc không chạy trên musl | Dùng `node:20-bookworm-slim` cho job đó |
| `git: not found` trong RelayHub | Script CI gọi `git diff` nhưng image thiếu git | Cài công cụ thật sự được script dùng trong image job |
| Next build bị `SIGKILL`, container `OOMKilled` | Job chỉ có 512MB | Chuẩn runner hiện tại là 2GB/job; vẫn phải đo trước khi tăng |
| Queue dài sau khi retry | Runner chỉ có một slot và job build lâu | Dùng tối đa 2 slot với giới hạn 2GB/job; chỉ tăng tiếp khi có số liệu chứng minh an toàn |
| `devtool` không build được `@collab/runtime` | Workspace `collab` build trước `packages/diagram-kit`, nhưng script của nó không build dependency này trước khi chạy `tsc` | Giữ pipeline đỏ; sửa dependency/build order ở app trước khi release, không nới gate để che lỗi |
| RelayHub Rust connector test báo `Docker Compose is required` | Job dùng `rust:1.99.1-bookworm`, có Rust nhưng không có Docker CLI/Compose để dựng test stack | Dùng image có Docker Compose, rootless DinD service được allow-list, cài đúng Rust toolchain và chạy `docker info` trước test |

## Receipt bắt buộc sau mỗi bài/pipeline

Sau mỗi lần học, sửa hoặc rollout CI phải note lại trong project doc hoặc
deployment receipt:

- repo, branch/tag, commit SHA và pipeline/job URL hoặc ID;
- trạng thái từng stage và kết quả cuối cùng;
- lỗi thật và root cause, không chỉ copy message bề mặt;
- thay đổi runner/image/resource đã thực hiện;
- bằng chứng verify: test, image push, deploy, health check hoặc rollback;
- việc còn lại, owner và điều kiện để release.

Không ghi “đã xong” khi chỉ pipeline cũ xanh; phải chỉ rõ pipeline của commit
đã sửa. Job fail cũ được giữ làm lịch sử và phải có root cause.

## Bằng chứng rollout 2026-11-01

- `k8s-syntax` pipeline #653: validate xanh.
- `couchloom` pipeline #655: validate xanh.
- `relayhub` job #2133: xanh sau khi bổ sung `git` cho image job.
- `mac-ocr` pipeline #659: `go_test` #2139, `admin_ui_build` #2140 và
  `docs_site_build` #2141 đều xanh.
- `mezonhook` job #2157: xanh sau khi chuyển validate sang
  `node:20-bookworm-slim`.
- `my-family-tree` job cũ #2128 đã OOM; retry #2165 chạy sau khi nâng giới hạn
  runner lên 2GB và phải được kiểm tra riêng.
- `mezonhook` job cũ #2130 lỗi do Alpine/musl; commit sửa dùng Bookworm đã push
  và được xác nhận bằng job #2157.
- `devtool` job #2142 phát hiện lỗi workspace/build order: `@collab/runtime`
  không resolve được `@collab/diagram-kit`; đây là lỗi app đang chờ owner sửa,
  không phải lỗi runner.
- `homepage` pipeline #657 cũ fail ở runner system trước khi allow-list được
  bổ sung; đã retry trên cùng commit `97aaf190`, kết quả mới còn pending.
- `homelab-ops` main pipeline #469 cũ có validation job stuck/timeout; đã retry
  trên commit `871cfd5`, còn chờ runner xác nhận, các build job vẫn manual.
- RelayHub pipeline #671 của commit `c93f052f` fail ở `rust_v1` vì thiếu Docker
  Compose; không bỏ connector tests. Commit `784e53f7` chuyển job sang
  `docker:28.5.1` + `docker:27.5.1-dind-rootless`, cài Rust `1.99.1`, và tạo
  pipeline #672 đang pending để xác nhận. Pipeline #671 đã bị hủy vì bị thay thế.

Các mục pending không được coi là release evidence cho đến khi job mới xanh.
