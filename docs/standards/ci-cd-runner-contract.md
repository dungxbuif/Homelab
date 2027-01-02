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

`homepage`, `bds-ngoctinh`, `relayhub`, `couchloom`, `devtool`, `k8s-syntax`,
`mac-ocr`, `mezonhook`, `my-family-tree` và `mypocket`.

`finance-assistant` đã được owner đóng và không thuộc release scope.
`db-management`, `homelab-ops` và `homelab-automation` là platform/tooling;
chúng dùng runner theo công việc vận hành riêng nhưng không được coi là app
runtime thông thường trong ma trận rollout. `flotsam`, `doino` và các project
không còn deploy không được đưa vào runner scope. Client ngoài lab và
source-only dùng [Component Delivery Scope](./component-delivery-scope.md).

## Hợp đồng runner

- Build/image jobs: group Docker runner `homelab-ci-build`, tag `ci-build`,
  three concurrent slots. It currently runs on the Mac host and builds Linux
  containers; the role name deliberately does not encode a host name.
- Delivery/migration/deploy jobs: project-locked VM100 manager runner
  `homelab-cd-production`, tag `cd-production`, one concurrent slot and
  protected release refs only.
- General application test suites are not production-release gates in this
  rollout. Pipelines keep only compile/typecheck steps required to build the
  artifact plus image/runtime smoke and production health checks.
- Every application project must inherit the online group runner and must not
  disable it. A `tags:` entry in `.gitlab-ci.yml` only selects a compatible
  runner; it does not grant runner access to the project. Missing inheritance
  leaves the job pending even when the runner process itself is online.
- Không ghi runner token, password hay secret vào vault docs. Credential chỉ ở
  GitLab/1Password theo chuẩn secrets.

## Runner tag transition — 2 January 2027

The owner contract's target selector is `cd-production` on runner ID 10,
described as `homelab-cd-production`. The initial API readback found the legacy
`homelab-vm100-deploy` tag only; ops !157 had deliberately selected it. A
coordinated bridge now retains that tag and adds `cd-production`, preserving
protected refs, no untagged jobs, project locking and ops-only assignment.

Source selectors move through [ops !268](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/268).
Keep both tags until new-source scheduling and queued-job review pass. The
[current transition record](../deployments/2027-01-02-production-runner-tag-bridge.md)
contains actual metadata, merge gates and rollback. Do not infer that the
legacy tag has been removed or apps have been restored.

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

1. the app project inherits the online `homelab-ci-build` group runner with tag
   `ci-build`, and the runner reports three configured build slots;
2. app-specific `HOMELAB_OPS_PUSH_USER` and `HOMELAB_OPS_PUSH_TOKEN` exist in
   the app project as protected variables, with the token masked and limited
   to `write_repository` on `homelab-ops`;
3. the protected app and ops tag patterns allow the release bot to create the
   required tags; and
4. the app pipeline's promotion image clears any executable image entrypoint
   before invoking a shell script. For example, `alpine/git` must use
   `entrypoint: [""]`; otherwise `sh script.sh` is executed as `git sh ...`.

## Hợp đồng pipeline

Mỗi `lab-runtime` repository phải có `.gitlab-ci.yml` với các nguyên tắc sau:

1. Pipeline ứng dụng là **tag-only**. `workflow: rules` chỉ tạo pipeline khi
   ref là protected source tag `prod-<semver>`; push/merge vào `main`, branch
   khác, merge request, schedule và Web/API pipeline không được tạo pipeline.
   Rule cuối cùng bắt buộc là `when: never` để job mới không vô tình chạy trên
   branch. Có release-branch guard, build image và image/runtime smoke. Chỉ giữ
   lint/typecheck khi nó là điều kiện bắt buộc để tạo artifact; không chạy bộ
   test tổng quát trong production release path của đợt rollout này.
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

Mẫu `workflow` bắt buộc cho application repository:

```yaml
workflow:
  rules:
    - if: >-
        $CI_COMMIT_REF_PROTECTED == "true" &&
        $CI_COMMIT_TAG =~ /^prod-(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)(-[0-9A-Za-z.-]+)?(\+[0-9A-Za-z.-]+)?$/
    - when: never
```

`homelab-ops` cũng không chạy pipeline khi promotion bot ghi digest vào
`main`. Pipeline ops chỉ được tạo từ protected receipt tag đúng app
`<app>-prod-<semver>`, rồi mỗi job phải lặp lại rule tag đúng app của nó. Việc
commit desired state và push receipt tag là một promotion transaction; receipt
tag là ref duy nhất kích hoạt delivery.

### Pipeline isolation

The ops repository must not create branch or merge-request pipelines. An app
delivery tag must instantiate only the validate/migrate/deploy/verify jobs for
the app named by that tag. Shared `automation-ee` and `provisioner` jobs must
not use a bare `if: $CI_COMMIT_TAG` rule. Otherwise a Homepage release can
become pending or fail behind unrelated work and falsely appear to need a
second delivery tag.

## Thêm một app mới

1. Xác nhận app là `lab-runtime`, có repo GitLab và project doc trong vault.
2. Thêm project vào runner scope; không mở rộng quyền runner chung.
3. Kiểm tra toàn bộ image trong pipeline với allow-list trên VM100. Nếu thiếu,
   thêm đúng image/version rồi restart runner có backup config.
4. Validate YAML/rules và build local trên branch riêng; không tạo branch/MR
   pipeline. CI thật chỉ bắt đầu sau khi protected release tag được tạo.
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
| Ops delivery tag chạy job của app khác | Shared job dùng rule bare `CI_COMMIT_TAG` | Chỉ app-specific tag rule được chạy trên release tag; shared toolchain không chạy trên branch và chỉ được có tag riêng nếu contract định nghĩa rõ |
| Protected VM100 runner không nhận ops tag | Runner protected nhưng internal ops tag chưa nằm trong protected-tag pattern | Bảo vệ wildcard `*-prod-*` trên `homelab-ops`, cho release bot quyền tạo, rồi retry/tạo lại pipeline |
| `disallowed image` | Allow-list runner không có image job dùng | Thêm đúng image/version, không wildcard |
| Rollup native package lỗi trên Node Alpine | Binary glibc không chạy trên musl | Dùng `node:20-bookworm-slim` cho job đó |
| `git: not found` trong RelayHub | Script CI gọi `git diff` nhưng image thiếu git | Cài công cụ thật sự được script dùng trong image job |
| Next build bị `SIGKILL`, container `OOMKilled` | Job chỉ có 512MB | Chuẩn runner hiện tại là 2GB/job; vẫn phải đo trước khi tăng |
| Queue dài sau khi retry | Runner thiếu build slot | `homelab-ci-build` hiện dùng tối đa 3 slot; không tăng tiếp khi chưa có số liệu CPU/RAM |
| Promotion báo HTTP Basic denied dù token còn hạn | Token được phát hành bởi app project nên không có quyền sang repo ops | Phát hành một project access token riêng cho từng app từ chính `homelab-ops`, scope duy nhất `write_repository`, lưu recovery trong 1Password và truyền cả username lẫn token |
| Deploy job không kết nối được `/var/run/docker.sock` | Socket chỉ mount vào container GitLab Runner, chưa truyền tiếp vào Docker-executor job | Thêm `/var/run/docker.sock:/var/run/docker.sock` vào `runners.docker.volumes`, restart riêng deploy runner và xác nhận job thấy Swarm manager |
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

## Bằng chứng clean-instance rollout 2026-11-19

Ma trận authoritative sau rollout nằm tại [Application CI/CD rollout
completion](../deployments/2026-11-19-app-cicd-rollout-completion.md). Bằng
chứng bên dưới giữ lại các mốc trung gian và bài học lịch sử.

- Runner `homelab-ci-build` (tag `ci-build`) online, group-scoped, concurrency
  3; runner `homelab-cd-production` (tag `cd-production`) online, protected và
  locked vào `homelab-ops`.
- `homepage` source pipeline `#22` cho `prod-0.0.1` build/push/promote thành
  công. Ops pipeline `#24` validate, deploy và verify thành công; desired/live
  digest cùng là
  `sha256:acbcf29194238c8b014bdbb8c6d0b6dafbde01bcd63406c8d8551b9c301573c2`,
  public route trả HTTP 200.
- `homepage` `prod-0.0.3` đã chạy đủ ba job app và ba job ops. VM100
  chạy digest `sha256:9de118811ffaed799859b4c697611b0a4bb862a003f7a3749380fbb2bf8b6be0`
  và cả hai hostname trả HTTP 200 với nội dung khớp source.
  Docker có thể bỏ qua stop grace và restart policy mặc định trong
  `PreviousSpec`; khi đối chiếu toàn bộ spec, Homepage chỉ bổ sung hai giá
  trị mặc định nếu thiếu và vẫn kiểm tra mọi giá trị cấu hình tường minh.
  [Pipeline app #97](https://gitlab.dungxbuif.com/homelab/homepage/-/pipelines/97),
  [pipeline ops #98](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/98).
- Master PAT chỉ nằm trong 1Password ở item
  `credential - gitlab - bootstrap-api - master`; không phải CI variable.
  Registry credential dùng chung ở group scope. Mỗi app có ops-promotion bot
  riêng để audit và revoke độc lập.
