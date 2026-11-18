---
type: Plan
title: Homelab CI/CD audit và chuẩn build–delivery
status: proposed
description: Audit từng app, guideline token/repo/tag/migration và checklist triển khai để owner review.
generated:
  by: codex
  at: "2026-11-17T04:00:00+07:00"
tags: [homelab, ci, cd, migration, audit]
---

# Homelab Build and Delivery Implementation Plan

> **For agentic workers:** Khi được giao triển khai, dùng `superpowers:subagent-driven-development` hoặc `superpowers:executing-plans`, thực hiện từng task và cập nhật checkbox. Hiện chỉ lập plan; không có quyền phát hành suy ra từ việc lưu tài liệu này.

**Goal:** Mỗi app phát hành được qua một source tag, build immutable image, chuyển sang ops, migration có kiểm soát, deploy và xác nhận runtime.

**Architecture:** App repo sở hữu source, Dockerfile và migration. Mac build/push; app CI ghi promotion trực tiếp vào ops/main và tạo receipt. Chỉ protected ops runner thực hiện delivery production.

**Tech Stack:** GitLab CI, Docker/BuildKit, registry lab, Docker Swarm, migration tool hiện có của từng app, 1Password và Swarm secrets.

**Spec:** [Frozen runner/release contract](../../standards/ci-cd-runner-contract.md), [secret standard](../../standards/secrets-1password.md), và quyết định mới của owner ghi bên dưới.

## 1. Phạm vi và quyết định đã chốt

| Nội dung | Quyết định |
|---|---|
| CI | Chỉ build, push registry và delivery; không chạy lại unit/integration/E2E, lint, typecheck thành job riêng |
| Test local | Owner cho biết app đã có test local; audit này không xác minh chúng đã chạy trên đúng release SHA |
| Dockerfile | Nếu đang gọi test trong build, tách khỏi release build. Compile/bundle cần thiết để tạo artifact vẫn phải chạy và có thể phát hiện lỗi |
| Release | Một owner-created `prod-<semver>` từ current `main`; receipt ops do CI sinh |
| Delivery | Preflight metadata/quyền/secret, migration, deploy, health và rollback vẫn cần; đây là kiểm soát vận hành, không phải chạy lại test suite |
| Migration | Đề xuất mỗi delivery gọi apply-pending cho app khai báo migration; app không có khai báo `none` |
| Trạng thái | Thiết kế để review, chưa áp dụng cấu hình; không gọi hệ thống hiện tại là production-ready |
| Tài liệu chuẩn cũ | Yêu cầu test CI trong standard sẽ được cập nhật khi thực thi policy mới. Những ràng buộc single-tag, immutable digest và ops-only deploy vẫn giữ |

## 2. Audit: bằng chứng và giới hạn

- Audit ngày 17/11/2026, snapshot runtime khoảng 03:45–04:00 ICT. Hai subagent kiểm code/ref và parent kiểm runtime qua SSH read-only.
- GitLab remote refs được kiểm qua Git smart HTTP; một số file được đọc ở đúng ref remote. Checkout local có branch cũ/dirty, không tự coi checkout là production.
- VM100 service/container inventory và env **key names** được đọc trực tiếp. Không đọc ra hoặc lưu giá trị secret.
- GitLab API trả 401 với credential hiện có: **chưa xác minh** latest failed job, runner assignment, protected-tag rules, masked/protected/environment scope. Không đưa ra tỷ lệ pipeline fail hoặc gán nguyên nhân cho job chưa đọc.
- SSH tới GitLab host 10.10.0.33 gặp host-key mismatch; chưa sửa known_hosts hoặc bypass kiểm tra. GitLab HTTP sign-in vẫn trả 200 trong audit.
- `1/1` là trạng thái replica tại thời điểm đọc, không thay thế chứng nhận toàn bộ chức năng app.

### 2.1 Audit build, release và runtime theo app

| App/component | Build hiện có | Delivery/runtime đã thấy | Khoảng thiếu cần xử lý |
|---|---|---|---|
| Homepage | Mac; Docker 27.5.1 CLI/rootless DinD; linux/amd64; Nginx static | Source main `8117364`; receipt `homepage-prod-0.1.3`; live digest `8030a5b…`, 1/1 | Branch/tag đều có thể publish qua CI_REGISTRY; thiếu current-main gate; push manifest/tag rời nhau, retry có thể thiếu receipt |
| K8s Syntax | Mac; Node 22 Bookworm job, Node 24 Dockerfile; npm build; Docker amd64 | Main `c393d1e`, prod-0.2.5; live digest `fbb2731…`, 1/1 | CI build-only, không gọi promotion script; chưa thấy receipt 0.2.5, receipt gần nhất 0.2.4-hotfix1; Dockerfile còn chạy test/typecheck |
| Mezonhook | Mac; Node 20 Bookworm; npm build workspace web; Docker amd64 | Default `codex/mvp-webhook-builder`; không thấy main/prod tag; live local tag 20260911, 1/1 | Smoke thay CMD Nginx bằng wget; alpine/git entrypoint chưa clear; ops manifest không khớp live; promotion retry chưa an toàn |
| Family Tree | Mac; Bun 1.3.5; bun build; Docker amd64 qua Docker Desktop socket | GitLab main `13cbf13`; prod/receipt 0.1.32; digest `aa96064…`; 0/1, lặp unhealthy exit143 | Chưa có kiểm tra container trước rollout; rollback_completed không đồng nghĩa đã phục hồi; promotion push rời nhau; credential fallback |
| Couchloom | Default không có CI; audit branch có Bun 1.3.14 Debian, Docker amd64 | Default `codex/workspace-unreleased-20261028`; không có main/prod tag; chỉ thấy Postgres/Ollama/anchor, không thấy app container | CI ở branch khác, legacy SSH/Compose deploy; thiếu ops promotion; cần xác nhận app active hay retired trước enrollment |
| Devtool/Whiteboard | Default không có CI; audit branch chỉ validate Node/Go; local Dockerfiles frontend/backend/collab/MCP/worker | Default `codex/workspace-unreleased-20261028`; Compose /opt/apps/whiteboard; collab restarting, các component còn lại healthy tại snapshot | Thiếu build/push/promotion/receipt; source/runtime mapping chưa đủ; lỗi build-order lịch sử không phải lỗi runner |
| MyPocket API/worker | Mac; Go backend; Docker buildx amd64+arm64 | prod-1.3.24 source `0a670004`, receipt ops `f995227`; digest `95433068…`; API/worker 1/1 | Tên REGISTRY_USERNAME/PASSWORD khác chuẩn; host hardcode; thiếu current-main guard; retry promotion khi manifest đã ghi có thể thất bại |
| Finance Assistant | Cùng release MyPocket; Python 3.13 slim; buildx amd64+arm64 | Digest `f1ed3802…`; API 1/1, worker 0/1 desired1 | Runbook 12/11 ghi đã dừng cả hai để dùng OpenClaw Mac; runtime drift. Phải chốt lifecycle trước khi sửa worker hoặc tự deploy lại |
| DB Management | Mac; Bun 1.4.4; ba image api/web/worker linux/amd64 | prod-0.2.3 source `c04ae7c`, receipt `792b4e2`; digest lần lượt `f96af5bd…`, `299284d9…`, `54cfdb7e…`; đều 1/1 | Ops dùng FAMILY_TREE_REGISTRY_USER/PASSWORD; host hardcode. Có current-main gate và promotion retry tốt hơn các app khác; cần bỏ test/scan gate ngoài phạm vi mới |
| BDS Ngọc Tình | Mac; Bun 1.3.14, Next build DB-free; Docker amd64 | GitLab main/tag prod-0.1.1 tại `1c0748b`; ops manifest placeholder 0.0.0/zero digest, không có receipt BDS; bds-app Exited255, public /api/health 502; UAT healthy | Chưa hoàn tất promotion; production khác UAT; còn đường break-glass. Không dùng UAT healthy làm chứng cứ prod |
| RelayHub | GitLab main Dockerfile Rust 1.99.1 Bookworm: cargo build --locked --release; admin Node/Nginx | Main `d2da7cb`, default `codex/centrifugo-upstream-baseline`; cả hai không có .gitlab-ci.yml; live v1 API/admin local tags, có canary riêng | Thiếu đường GitLab release hiện hành, digest và receipt; catalog còn mô tả Compose cũ |
| Mac OCR proxy | homelab-rootless; Go/Rust/Node multi-stage; Docker build chưa chốt platform | Default `codex/workspace-sync-20261023`; prod-0.1.9 tại `c534743`, không có main; live local tag scan-api-20261008 | App CI SSH migrate/deploy trực tiếp; không ops receipt; native macOS phải tách khỏi lab-runtime |
| Platform provisioner/toolchain | Ops có Docker build automation-ee/provisioner và validation riêng | Provisioner live bằng digest | Tách release app khỏi rebuild toolchain; chỉ build toolchain khi đường dẫn liên quan thay đổi |

GitLab, n8n, NetBird, Stirling PDF, database engines và Portainer là upstream/platform workloads, không giả lập app source build. Quản lý upgrade bằng version/digest và runbook riêng. OpenClaw trên Mac là lifecycle riêng, không tự đưa vào release Linux.

### 2.2 Env và secret theo app

Tên bên dưới là inventory từ source/runtime, **không chứng minh mọi giá trị đang đúng hoặc mọi biến đều bắt buộc**. Khi onboarding phải đánh dấu required/optional/feature-dependent trong descriptor.

| App | Secret/credential riêng | Config không bí mật và ghi chú |
|---|---|---|
| Homepage, Mezonhook | Không thấy runtime secret | Static frontend; credential build/promotion dùng chung |
| K8s Syntax | Không thấy service secret | HOST, PORT, DATA_DIR; DATABASE_PATH tùy chọn |
| Family Tree | DATABASE_URL, S3_ACCESS_KEY_ID, S3_SECRET_ACCESS_KEY | SITE_NAME, UPLOAD_DIR, S3_ENDPOINT/BUCKET/PREFIX/REGION; live secrets đang ở env, chưa Swarm secret |
| Couchloom | POSTGRES_PASSWORD, MCP_AUTH_TOKEN; EMBEDDING_API_KEY nếu provider yêu cầu | BASE_URL, VAULTS_CONFIG, EMBEDDING_BASE_URL/MODEL/DIMENSIONS, RAG_CHUNK_CHARS/OVERLAP |
| Devtool | DATABASE_URL, JWT_SECRET, SSO_ENCRYPTION_KEY, AI_API_KEY, S3_ACCESS_KEY/S3_SECRET_KEY, TURN_PASSWORD/TURN_AUTH_SECRET, COLLAB_JWT_SECRET/COLLAB_INTERNAL_SECRET, AUTHORITY_SERVICE_SECRET, MUTATION_GRANT_SECRET | AI model/base URL, S3 endpoint/bucket/region, TURN URLs, allowed origins; backend/collab/worker phải dùng đúng subset |
| MyPocket | DATABASE_URL, JWT_SECRET, COOKIE_SECRET, CSRF_SECRET, API_KEY_HASH_SECRET, AUDIT_HASH_SECRET, GOOGLE_CLIENT_SECRET; AI_API_KEY/OCR_API_KEY/S3 credentials/VAPID_PRIVATE_KEY/FEEDBACK_AGENT_TOKEN theo feature | Google client ID/redirect, AI/OCR endpoint/model, REDIS_URL có thể chứa credential, S3 config, VAPID_PUBLIC_KEY; xử lý SEED_USER_PASSWORD riêng, không seed mỗi release |
| Finance Assistant | finance_assistant_database_url, finance_assistant_assertion_secret, finance_assistant_credential_key, finance_assistant_model_api_key qua *_FILE | schema, data root, model name/base URL/timeout, MyPocket/public URL; giữ tách secret app và migration role |
| DB Management | session, provider, Redis, backup, Drive, RustFS, webhook credentials qua DB_MANAGEMENT_*_FILE | bootstrap/storage path, retention/schedule/lease config; API và worker nhận secret khác nhau |
| BDS | DATABASE_URL, AUTH_SECRET; crawler credential theo component | NEXT_PUBLIC_SITE_URL/GA_MEASUREMENT_ID/R2_PUBLIC_URL là public build config; BDS_CRAWLER_PI_SSH_KEY chỉ provisioning, không app build |
| RelayHub | relayhub_v1_secret_encryption_key, relayhub_v1_staging_db đang được service tham chiếu | HTTP_ADDR, NATS_URL, REDIS_URL, RELAYHUB_NAMESPACE; kiểm tra DB secret mang tên staging thực sự trỏ môi trường nào mà không in value |
| Mac OCR | DATABASE_URL, NATIVE_AUTH_SECRET, NOTIFICATION_ENCRYPTION_KEY, ADMIN_PASSWORD, S3 credentials; REDIS_URL nếu chứa auth | HTTP_ADDR, PUBLIC_API_BASE_URL/PUBLIC_DOCS_BASE_URL, NATIVE_TRANSPORT, WORKER_AUTH_MODE, S3 config |

## 3. Guideline repo, group và ownership

Đề xuất triển khai tối thiểu: giữ một private group `homelab`, không tạo thêm nhiều tầng subgroup trong đợt sửa delivery. Phân loại bằng project topics và catalog; tránh chuyển namespace hai lần. Project chưa vào group phải có migration/registry retention plan trước khi transfer.

### Trạng thái tổ chức GitLab đã kiểm tra (2026-11-17)

Group `homelab` hiện đã tồn tại và đang chứa `my_family_tree`, `mezonhook`,
`devtool`, `couchloom`, và `MyPocket`. Tôi đã mở Transfer project trên GitLab
cho `k8s-syntax`, `RelayHub`, và `homelab-ops`, chọn đích `homelab` và xác nhận
đúng canonical path. GitLab từ chối cả ba lần với cùng điều kiện:
`Project cannot be transferred, because image tags are present in its container registry`.
Đây là migration gate, không phải lỗi thao tác.

Không được xoá registry tags/images chỉ để ép transfer: các digest đó đang là
rollback evidence hoặc image đang được VM100 tham chiếu. Chỉ retry transfer sau
khi đã chuyển/copy digest sang registry canonical, cập nhật toàn bộ manifest và
pull credential, kiểm tra rollback retention, rồi mới dọn registry cũ theo
retention policy. Giữ nguyên project path hiện tại trong giai đoạn này để không
làm hỏng remote, image reference và receipt.

| Repo ngoài `homelab` | Trạng thái transfer | Cổng bắt buộc trước khi retry |
|---|---|---|
| `k8s-syntax` | BLOCKED — registry có image tags | Canonical registry + manifest/rollback đã đổi sang digest mới |
| `RelayHub` | BLOCKED — registry có image tags | Chuyển từ local mutable tag/Compose catalog sang release digest |
| `homelab-ops` | BLOCKED — registry có image tags | Giữ ops project ID/path hoặc hoàn tất registry migration có rollback |
| `homelab-automation` | Đã thử chọn `homelab` trong UI nhưng namespace chưa đổi; project vẫn ở `dungxbuif/homelab-automation` | Kiểm tra registry/permission bằng GitLab control-plane audit; không lặp transfer mù khi chưa biết kết quả server-side |
| `bds-ngoctinh`, `homepage`, `db-management`, `mac-ocr` và app tương tự | Chưa transfer | Dùng cùng gate; không suy luận “không có tag” từ Git refs |

Sau khi registry gate được xử lý, transfer theo thứ tự: `homelab-ops` (hoặc
giữ nguyên nếu ops đã được các app tham chiếu), toolchain/automation, rồi app
production từng repo một. Mỗi lần transfer phải cập nhật remote URLs, CI
project paths, allow-list/job-token, registry repository path, và catalog; sau
đó chạy một release canary và kiểm tra receipt trước khi chuyển repo kế tiếp.

### Cổng control-plane còn thiếu

Git smart HTTP và GitLab UI xác minh được repository/ref, nhưng credential API
hiện có trả `401`; vì vậy chưa thể chứng minh bằng server-side API rằng
`homelab-automation` transfer request đã được commit hoặc đọc danh sách image
tags/variables/protection một cách đầy đủ. Không dùng activity feed hoặc việc
UI quay về cùng trang làm bằng chứng transfer thành công. Cần một GitLab
read/admin token có scope tối thiểu phù hợp để kiểm tra project namespace,
registry repositories, protected refs, runner assignment và transfer audit log.

| Repo/nhóm | Sở hữu | Không sở hữu |
|---|---|---|
| homelab/<app> — topic lab-runtime | Source, Dockerfile, lockfile, migration files, app.yml, build job | Quyền Docker manager, SSH production, deploy runtime |
| homelab/homelab-ops — topic platform-delivery | Desired manifests, stack definitions, app registry, delivery/migration orchestration, receipts | Chỉnh source app hoặc rebuild image lúc deploy |
| homelab/homelab-automation — topic platform-toolchain | Runner/IaC/toolchain bootstrap theo ranh giới repo đã xác nhận | Chạy toolchain jobs trên mọi app tag |
| homelab/ci-templates — đề xuất repo mới | Template build/publish/promotion pin bằng immutable commit SHA | Tự thay đổi template của tất cả app bằng floating main |
| Homelab vault | Policy, audit, runbook, checklist, receipt links | Secret values hoặc source production trùng lặp |
| external-client/source-only/retired | Khai báo class/lifecycle trong catalog | Fake production deployment |

Mỗi app có app_id ổn định độc lập tên repo: ví dụ repo my-family-tree → app_id family-tree. Catalog ghi project ID, canonical path, main branch, runtime components, registry repositories, health, migration và owner. Không suy app_id bằng cách cắt chuỗi tùy tiện.

## 4. Token và key: tạo ở đâu, dùng làm gì

1Password là nguồn lưu giữ credential; GitLab variables/Swarm secrets là nơi phân phối. Global nghĩa là danh mục và cấu hình chung trong group lab, không cấp toàn bộ quyền cho mọi job.

| Key/identity | Loại và quyền đề xuất | Lưu/cấp | Consumer |
|---|---|---|---|
| LAB_REGISTRY_HOST | Config canonical hostname | Group homelab | Build/publish/ops |
| HOMELAB_OPS_PROJECT | Config project path, không hardcode namespace | Group homelab | Promotion |
| LAB_REGISTRY_PUSH_USER/PASSWORD | Nếu registry GitLab: deploy token read_registry + write_registry; giới hạn group/repo cần publish | 1Password; group release scope, masked/protected cho secret | Publish job |
| LAB_REGISTRY_PULL_USER/PASSWORD | Registry token chỉ read_registry | 1Password; ops project production scope | Deploy và runtime pull |
| HOMELAB_OPS_PUSH_TOKEN | Project access token tạo tại ops, write_repository; role/quy tắc branch cho phép push main và tạo receipt protected | 1Password; approved parent group, masked/protected, promotion scope | App promotion |
| HOMELAB_OPS_READ_TOKEN — đề xuất | Project access token ops, read_api, role đủ đọc pipeline | 1Password; protected observe scope | Theo dõi đúng ops pipeline đến terminal state |
| CI_JOB_TOKEN | GitLab cấp tự động, ngắn hạn; target allowlist khi đọc cross-project | Không tạo/lưu thủ công | Checkout/artifact theo API GitLab hỗ trợ |
| Runner authentication token | Một registration identity | Chỉ runner config, không app CI variable | Runner kết nối GitLab |
| App migration credential | DB role riêng đủ DDL trên DB/schema của app | App-specific Swarm secret, chỉ migration task | Apply pending migrations |
| App runtime credential | Quyền runtime tối thiểu | App-specific Swarm secrets; *_FILE nếu app hỗ trợ | API/worker |

- Không dùng personal admin PAT, registry token để Git push, hoặc deploy credential trong app builder.
- Không dùng CI_JOB_TOKEN thay ops push token trong flow dựa vào push tag: GitLab job-token push không kích hoạt pipeline theo tài liệu hiện hành.
- write_repository không giới hạn theo thư mục. Shared ops push token là trust boundary giữa các app được phép phát hành; app không đáng tin không được kế thừa token này. Masked không ngăn code cố tình lấy secret.
- Role cụ thể phải khớp GitLab edition và protected-ref rules thực tế; không mặc định chọn riêng bot được hỗ trợ trên mọi tier. Không cấp scope api chỉ để Git push.
- Cấu hình environment scope khớp job khai báo; protected variable chỉ có trên protected ref. Dọn project override cũ sau khi chứng minh group inheritance hoạt động.
- Hiện có hai registry hostname trong runtime. Chọn canonical sau khi xác minh registry/ACL và khả năng copy digest; giữ pull đường cũ đến khi rollback retention kết thúc, không xóa image để ép transfer project.
- Rotation: ghi owner, consumer, expiry; đề xuất token 90 ngày, nhắc trước 14 ngày; cấp token mới → cập nhật consumer → xác nhận auth → thu hồi token cũ. Không lưu token trong report/log.

## 5. Runner và trust boundary

| Pool | Quan sát live | Target |
|---|---|---|
| Mac | Một config concurrent=2, ba registrations; Docker executor | Hai slot build/push; tag homelab-mac; không production socket/DB credential |
| VM110/db-ops | concurrent=1, limit=1, memory=2g | Build/validation nhẹ hoặc smoke được khai báo; không mặc định nhận release build thay Mac |
| VM100 deploy | concurrent=1, hai registrations; host Docker socket mounted | Chỉ ops protected delivery; tag homelab-vm100-deploy |

Registration không bằng slot hoặc máy. Runner tag không tự gán runner vào project. Protected runner có thể không nhận branch không protected. Không dùng tag chung để kỳ vọng GitLab ưu tiên Mac rồi mới VM; GitLab không có cơ chế priority đó.

## 6. Tag và release identity

| Đối tượng | Chuẩn | Ai tạo |
|---|---|---|
| Source release | prod-MAJOR.MINOR.PATCH; ví dụ prod-1.4.2 | Owner, trên current main |
| Ops receipt | <app_id>-prod-MAJOR.MINOR.PATCH | Promotion bot |
| Image lookup tag | sha-<full-source-sha> hoặc nhãn release để tra cứu | Build job |
| Runtime image | repository@sha256:<digest> | Ops manifest |

Đề xuất release production mới chỉ dùng ba số, không leading zero, không prerelease/build metadata. Receipt cũ được giữ nguyên; không sửa/xóa tag lịch sử. Nếu muốn prerelease phải có policy môi trường riêng trước khi mở rule.

- Bảo vệ app prod-* và ops *-prod-*; kiểm regex chính xác trong CI, không chỉ wildcard protection.
- Ghi nhận source tag bằng main tip tại lần admit release; nếu main đã tiến lên trước khi admission thì dừng. Receipt đã admit có identity cố định; retry cùng identity không yêu cầu đổi tag vì main tiến lên.
- Identity gồm project_id, app_id, source_tag, source_sha, image digests và ops commit SHA.
- Sửa code thì tạo version mới. Retry hạ tầng cùng artifact không rebuild/tag overwrite. Không force-push release refs.
- Rollback automatic dùng previous known-good digest/config dưới cùng giao dịch delivery; không cần owner tạo tag thứ hai.

## 7. Luồng chung cần đạt

| Bước | Thực thi | Điều kiện qua |
|---|---|---|
| 1. Release admission | App CI | Tag hợp lệ/current main, app mapping, runner/secret/registry sẵn sàng |
| 2. Build | Mac | Docker build thành công đúng platform, dependency lock, không production secret trong build |
| 3. Push | Mac | Image tồn tại tại registry, digest lấy từ kết quả publish được xác nhận |
| 4. Promote | App CI | Chỉ update manifest app, source metadata; push ops main + internal receipt atomic nếu server hỗ trợ |
| 5. Ops select | Ops | Receipt chọn đúng app, manifest SHA/digest khớp; không chạy toolchain app khác |
| 6. Delivery lock | Ops VM100 | Chặn release lỗi thời; lưu previous known-good, lấy khóa xuyên suốt migrate/deploy/verify/rollback |
| 7. Migration | One-shot task | none hoặc apply-pending thành công; lỗi thì không deploy |
| 8. Deploy | Ops VM100 | Dùng digest đã build; update đúng services, không rebuild |
| 9. Verify/recover | Ops VM100 | Replica/health và public readiness đạt; lỗi xử lý theo rollback policy |
| 10. Receipt/status | Ops + app observer | Link pipeline, source, digest, migration và health; source không báo deploy thành công chỉ vì push image thành công |

App observer tìm pipeline đã được tạo bởi receipt tag + ops SHA; không trigger thêm bản deploy. Timeout quan sát ghi unknown, không tự suy thành công/thất bại runtime. Ops main promotion commit chỉ chạy kiểm tra manifest/path liên quan, không rebuild tất cả toolchain.

Promotion retry: nếu main cập nhật nhưng tag thiếu, phục hồi đúng tag; nếu identity đã hoàn tất, no-op success; nếu tag trỏ khác identity, fail. Khi concurrent push xung đột, fetch/reapply app-only delta và retry giới hạn, không force push. Có resource_group trong từng app project chưa đủ khóa cross-project ops main; phải xử lý compare-and-swap Git.

## 8. Migration pattern chung cho toàn lab

**Thống nhất contract và orchestration; không bắt tất cả app đổi sang cùng framework.** Mỗi app giữ Prisma/golang-migrate/Python tool đang dùng. App khai báo argv, image component và secret reference. Chỉ cần wrapper nhỏ khi đọc *_FILE, chuẩn hóa no-change exit code hoặc bổ sung lock/history còn thiếu.

| Quy tắc | Cách làm |
|---|---|
| Khi chạy | Mỗi delivery của app migration.mode=pending gọi apply-pending; không toggle RUN_MIGRATION bằng tay cho từng release |
| Không có migration | Khai báo mode=none; không tạo dummy SQL |
| Không chạy lại SQL cũ | Migration tool có history/version table. SQL không tự nhiên idempotent; không dựa vào CREATE IF NOT EXISTS để thay history |
| Artifact | Migration files/tool nằm trong cùng release image digest hoặc migration image digest được manifest khóa cùng source SHA |
| Executor | One-shot task do ops tạo trên đúng network/placement; không chạy migration mỗi khi API/worker khởi động |
| Lock | Delivery lock + DB advisory/native lock theo DB/schema. Shared schema giữa app phải dùng cùng lock identity |
| Secret | Migration DB role đủ DDL, runtime role riêng; đọc secret file, không đưa credential vào argv/log |
| Exit/result | 0 = applied hoặc no_change; lỗi/dirty/checksum mismatch/lock timeout = block deploy. Không dùng `|| true` |
| Timeout | Đề xuất 10 phút cho schema migration, override có lý do; timeout là cần kiểm tra trạng thái, không tự rerun SQL có thể còn chạy |
| Lỗi một phần | Giữ receipt, xác định transaction/dirty state; không auto force/resolve/reset. Retry chỉ sau khi biết trạng thái thực |
| Rollback | Rollback app không tự gọi migration down; chỉ rollback app nếu schema còn tương thích |
| Destructive change | Expand → deploy tương thích → backfill → verify → contract ở release sau; có backup/restore evidence trước phá hủy dữ liệu |
| Backfill lớn | Job riêng resumable theo batch/checkpoint; không giữ rollout chờ hàng giờ |
| Seeder | Tách khỏi schema migration; không tạo lại admin/user/default data mỗi deploy |

Descriptor đề xuất, chưa phải parser đã tồn tại:

```yaml
app_id: mypocket
delivery_scope: lab-runtime
release_branch: main
platforms: [linux/amd64, linux/arm64]
migration:
  mode: pending
  image_component: api
  command: ["/app/migrate", "up"]
  database_secret_ref: mypocket_migration_database_url
  lock_key: production/mypocket/public
  timeout_seconds: 600
  rollback_compatible: true
health:
  readiness_path: /api/v1/health
  timeout_seconds: 180
```

`rollback_compatible` là declaration phải có bằng chứng về schema transition, không phải cờ tự chứng nhận an toàn. Khai báo của app được validate trong ops. Với multi-component MyPocket/assistant: migration từng schema theo thứ tự khai báo, chỉ deploy khi tất cả thành công; ghi riêng kết quả từng component.

| App/tool | Adapter cần có |
|---|---|
| MyPocket | Kiểm `/app/migrate up` và history/lock/no-change; giữ command nếu đáp ứng |
| Finance Assistant | Kiểm `python -m finance_assistant.migrate` có history, lock và error semantics trước khi cho auto-run; chốt lifecycle trước |
| BDS/Prisma | Dùng Prisma CLI pinned trong image, `prisma migrate deploy`; không dùng migrate dev/db push/reset ở production |
| Family Tree | Chưa có migration enabled trong receipt; xác định schema tool và baseline DB hiện hữu trước khi đổi thành pending |
| Mac OCR | Chuyển `macocr-admin migrate` từ SSH app CI sang ops one-shot; kiểm history/lock |
| DB Management | Receipt hiện schema-v4/no-op; khai báo none nếu thực sự không có migration, không giả định mọi release vĩnh viễn no-op |
| Devtool/Couchloom/RelayHub | Audit migration engine tại source release sẽ chọn; baseline database đang tồn tại, không apply lịch sử tạo bảng như DB mới |

## 9. Checklist triển khai từng bước

Các mục đều chưa triển khai. Owner có thể thực hiện từng task; hoàn tất phải điền evidence trước khi tick. Không thêm test suite vào pipeline vì plan này. Kiểm chứng contract/retry/migration dùng fixture hoặc môi trường disposable trước khi tác động production.

| Task | Deliverable/files | Phụ thuộc | Tiêu chí nghiệm thu |
|---|---|---|---|
| T0 — Chốt inventory | ops `catalog/apps.yaml` mới; vault project docs | Không | Mỗi runtime có repo/ref/component/lifecycle/owner rõ ràng |
| T1 — Baseline runtime lỗi | Receipt trong vault `docs/deployments/` | T0 | Family/BDS/Whiteboard có nguyên nhân riêng; lifecycle assistant được xác nhận |
| T2 — Group và access | GitLab settings; ops `docs/standards/gitlab-swarm-gitops.md` | T0 | App nhận đúng runner/key; protected refs đúng; token quyền tối thiểu |
| T3 — Shared build/promotion | ci-templates `templates/build.yml`, `templates/promote.yml`, `scripts/promote.py` mới | T2 | Publish digest đúng; retry partial promotion và concurrent push không mất receipt |
| T4 — App descriptor | ops `schemas/app.schema.json`, app `app.yml` mới | T0 | Catalog/descriptor có component image/migration/health/secret names và validate được |
| T5 — Shared delivery | ops `automation/release/deliver.py`, `automation/release/migrate.py` mới hoặc adapter quanh script đã có | T3,T4 | Lock xuyên suốt; migration fail không update service; health fail không báo success |
| T6 — Pilot | Homepage rồi một app stateful đang có flow tốt, ưu tiên DB Management/MyPocket theo scope dữ liệu | T5 | Source→digest→receipt→ops→health và recovery evidence đầy đủ |
| T7 — Rollout từng app | `.gitlab-ci.yml`, Dockerfile, promotion adapters, ops manifest tương ứng | T6 | Checklist per-app bên dưới hoàn tất |
| T8 — Docs/cleanup | Vault standard/runbook; app release docs và llms.txt nếu có | T7 | Docs phản ánh shipped flow; legacy deploy bị vô hiệu, rollback artifacts còn được giữ |

### T0–T2: inventory, hạ tầng, quyền

- [ ] Ghi app_id ↔ GitLab numeric project_id ↔ canonical repo ↔ runtime service/container.
- [ ] Chốt lifecycle Couchloom và Finance Assistant; không tự bật dịch vụ đã dự định retired.
- [ ] Đọc latest failed job + failure_reason khi có API credential read được; phân loại build/publish/promotion/migration/deploy/health.
- [ ] Xác minh host identity GitLab qua kênh tin cậy trước khi cập nhật known_hosts.
- [ ] Xác nhận main chứa source/CI được chọn; merge thay đổi từ branch audit, không ghi đè branch hiện hữu.
- [ ] Lập bảng transfer registry/project còn ngoài homelab; bảo toàn project IDs, image và rollback.
- [ ] Kiểm project-runner assignment, online, tags, protection, concurrency, DNS, allow-list/toolchain.
- [ ] Lập bảng variable key/scope/protected/masked/expiry; không xuất values; bỏ alias/override sau khi chứng minh consumer đã chuyển.
- [ ] Kiểm protected source prod-* và ops *-prod-*; owner tạo source tag, bot tạo receipt.

### T3–T5: build, promotion, migration và delivery

- [ ] Pin template SHA/toolchain; bỏ test/lint/typecheck riêng và test command nằm trong Dockerfile release.
- [ ] Chọn platform theo runtime; registry host lấy từ global config, credential cùng registry đó.
- [ ] Build không nhận DB production/SSH/manager socket; log không chứa secret.
- [ ] Định nghĩa `ReleaseIdentity` với project_id, app_id, source_tag, source_sha, images và ops_sha; app/ops dùng cùng field names.
- [ ] `promote(identity)` chỉ ghi manifest app; kiểm idempotency với trạng thái chưa push, main-only, main+tag, conflicting-tag và concurrent-main-update.
- [ ] `deliver(identity)` từ ops validate identity, stale-release guard và lưu previous known-good.
- [ ] Khóa cả transaction migration/deploy/verify/rollback; không chỉ đặt resource_group ở một job rời rạc.
- [ ] `migrate(descriptor, digest)` trả applied/no_change/failed và version trước/sau; one-shot task không tự restart vô hạn.
- [ ] Xác nhận no-change thành công, pending chỉ chạy một lần, khóa đồng thời, dirty failure và timeout; không dùng DB production để fault-inject.
- [ ] Migration không tương thích rollback phải chặn auto rollback và có recovery plan được owner biết trước release.
- [ ] Health check có timeout; kiểm desired/running replica, readiness và public route cần thiết; không chỉ HTTP container nội bộ.
- [ ] Observer chỉ theo dõi receipt pipeline hiện có; trạng thái rolled_back vẫn là release failed.

### T6–T7: checklist lặp lại cho từng app

| App | main/CI | Env + secret | Build/push | Promotion | Migration policy | Deploy/health | Recovery receipt |
|---|---|---|---|---|---|---|---|
| Homepage | [ ] | [ ] | [ ] | [ ] | [ ] none | [ ] | [ ] |
| DB Management | [ ] | [ ] | [ ] | [ ] | [ ] none/pending xác minh | [ ] | [ ] |
| K8s Syntax | [ ] | [ ] | [ ] | [ ] | [ ] xác minh | [ ] | [ ] |
| Family Tree | [ ] | [ ] | [ ] | [ ] | [ ] baseline | [ ] | [ ] |
| Mezonhook | [ ] | [ ] | [ ] | [ ] | [ ] none | [ ] | [ ] |
| MyPocket | [ ] | [ ] | [ ] | [ ] | [ ] pending | [ ] | [ ] |
| Finance Assistant | [ ] lifecycle | [ ] | [ ] | [ ] | [ ] pending nếu active | [ ] | [ ] |
| BDS | [ ] | [ ] | [ ] | [ ] | [ ] app/crawler | [ ] | [ ] |
| Mac OCR proxy | [ ] | [ ] | [ ] | [ ] | [ ] pending | [ ] | [ ] |
| RelayHub | [ ] | [ ] | [ ] | [ ] | [ ] baseline | [ ] | [ ] |
| Devtool | [ ] | [ ] | [ ] | [ ] | [ ] baseline | [ ] | [ ] |
| Couchloom | [ ] lifecycle | [ ] | [ ] | [ ] | [ ] baseline nếu active | [ ] | [ ] |

### T8: tài liệu và kết thúc

- [ ] Cập nhật ci-cd-runner-contract.md với scope no-CI-tests do owner yêu cầu, migration pending và policy exact release identity.
- [ ] Cập nhật component-delivery-scope.md: loại bỏ nội dung cũ mâu thuẫn release main/single-tag.
- [ ] Mỗi app có release-runbook: tên env, secret reference, migration, health, rollback và ví dụ source tag.
- [ ] Đồng bộ human docs và Markdown/llms.txt/OpenAPI nếu API/config công khai thay đổi. Nếu không đổi API, ghi rõ chỉ release/operations docs cần đổi.
- [ ] Cập nhật catalog từ observed runtime; không xóa lịch sử thất bại hoặc receipt cũ.
- [ ] Gỡ quyền deploy trực tiếp khỏi app builder sau khi ops flow đã có chứng cứ hoạt động.
- [ ] Không xóa image/backup/secret version cũ trước khi hết rollback window đã ghi nhận.

## 10. Review focus và định nghĩa hoàn thành

| Failure mode | Task chịu trách nhiệm | Kết quả mong đợi |
|---|---|---|
| Wrong branch/tag hoặc tag bị thay | T2,T3 | Dừng trước push/promotion |
| main push thành công, tag push lỗi | T3 | Retry hoàn tất đúng receipt, không rebuild |
| Hai release/app cạnh tranh | T3,T5 | Không mất manifest, không interleave migration/rollback |
| Migration partial/timeout/dirty | T5 | Dừng, ghi trạng thái cần xử lý, không auto force/down |
| Container running nhưng public route lỗi | T5,T6 | Release không xanh; recovery theo policy |

Hoàn thành per-app khi có source tag/SHA, app pipeline URL, image digest(s), ops commit/receipt/pipeline URL, migration result/version, observed runtime digest, health result và rollback pointer. Kết quả build local hoặc pipeline lịch sử không thay cho receipt release mới.

## 11. Nguồn bằng chứng

- [Frozen contract và root causes lịch sử](../../standards/ci-cd-runner-contract.md).
- [Homepage repair receipt](../../deployments/homepage-ci-cd-repair-2026-11-01.md).
- [BDS break-glass restore](../../deployments/2026-11-09-bds-break-glass-restore.md).
- Local source: `/Users/dungxbuif/workspace/projects/{homepage,k8s-syntax,mezonhook,my_family_tree,MyPocket,db-management,mac-ocr}/.gitlab-ci.yml`; variant BDS `bds-ngoctinh-uat-seo-analytics`; ops remote main audited `62d52e4`.
- [Ops CI audited ref](https://gitlab.dungxbuif.com/dungxbuif/homelab-ops/-/blob/62d52e4f33ed3948d8fca620c956559fce48bad5/.gitlab-ci.yml).
- [Couchloom audit branch](https://gitlab.dungxbuif.com/dungxbuif/couchloom/-/blob/f1b1864f7733aef5c8dac729e4c6dd869d394822/.gitlab-ci.yml), [Devtool audit branch](https://gitlab.dungxbuif.com/dungxbuif/devtool/-/blob/af4dd172c1c98fa5a0b022b4f9f30864dc986c67/.gitlab-ci.yml).
- OpenClaw lifecycle receipt: `/Users/dungxbuif/Documents/ChatGPT/Homelab/docs/deployments/2026-11-12-openclaw-finance-restoration.md`.
- [GitLab variables](https://docs.gitlab.com/ci/variables/), [project tokens](https://docs.gitlab.com/user/project/settings/project_access_tokens/), [deploy tokens](https://docs.gitlab.com/user/project/deploy_tokens/), [job token limitations](https://docs.gitlab.com/ci/jobs/ci_job_token/), [deployment safety](https://docs.gitlab.com/ci/environments/deployment_safety/).
- [Prisma production migrations](https://www.prisma.io/docs/orm/v7/prisma-migrate/workflows/development-and-production), [golang-migrate history/dirty/locking](https://github.com/golang-migrate/migrate/blob/master/FAQ.md). Kiểm version engine thực tế từng app trước triển khai; không suy framework tự viết đã có các bảo đảm tương đương.
