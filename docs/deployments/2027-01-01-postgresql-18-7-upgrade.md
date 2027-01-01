---
type: Deployment
title: "Pi5 PostgreSQL 16.15 → 18.7 Sequential Upgrade Plan, ADR, and Rehearsal Record"
date: 2027-01-01
status: stage1-pg17-live-pass-stage2-pending
prerequisites:
  - "Swarm Wave 1 D4a-minimal PASS (vault MR !2 commit d9bf0521c2c6f060c220c7dfbb81d4bb71492d56)"
  - "Owner downtime approved; Codex internal GO required before each live cutover stage"
---

# Pi5 PostgreSQL 16.15 → 18.7 Sequential Upgrade Plan & ADR — 2027-01-01

> **TRẠNG THÁI HIỆN TẠI (2027-01-02): Chặng 1 PG16.15 → PG17.12 LIVE PASS; 20 database đang chạy trên PG17.12. Chặng 2 GitLab 19 và Chặng 3 PG18.7 CHƯA CHẠY.**
> - Receipt live: `/ssd-data/infra/backup/receipts/pg16-to-pg17-cutover-20270101T190553Z.receipt.json`, SHA-256 `a8c521a501d5f7e5da7fbb418c685112eea75b7a52882572517b11715b75d007`; chi tiết nghiệm thu ở cuối tài liệu.
> - Chặng 2 preflight đã xác nhận SSH operator, `amcheck`, `gitlab:check` và zero batched background migrations. **Chưa đổi GitLab image**: xác minh host key bằng PVE console và bản sao pre-upgrade có thể khôi phục vẫn là gate bắt buộc; xem biên bản cuối tài liệu.
> - Các baseline 18DB và trạng thái chuẩn bị PG16 phía dưới là bằng chứng lịch sử, không phải trạng thái production hiện tại.

> - Mạng Wave 1 `D4a-minimal` đã **PASS** (`d9bf0521c2c6f060c220c7dfbb81d4bb71492d56`).
> - Lộ trình nâng trực tiếp `PG 16.15 → PG 18.7` bị **NO-GO** do `GitLab CE 18.11.14-ce.0` (chứng cứ trực tiếp ở Mục 1).
> - Owner đã duyệt **lộ trình tuần tự 3 chặng** đạt đích cuối **PostgreSQL 18.7** trong 100% ma trận hỗ trợ chính thức:
>   **Chặng 1:** `PG 16.15 → PG 17.12` → **Chặng 2:** `GitLab CE 18.11.14 → 19.2.11 → 19.5.11` (tùy chọn `19.6.4`) → **Chặng 3:** `PG 17.12 → PG 18.7`.
> - **Phạm vi retry:** bao gồm pause/resume Keycloak/Infisical đã tồn tại và phối hợp lịch backup của chúng; không cài mới hay đổi kiến trúc các app, không triển khai chương trình backup toàn lab, không rotate credential, không tắt `StrictHostKeyChecking`. Mỗi chặng cutover chỉ chạy sau khi bản xuất mã hóa off-host + restore cô lập + kiểm tra rollback đạt và có **Codex GO nội bộ**.

---

## 1. ADR — Chứng cứ NO-GO nâng thẳng PG 18.7 & Chọn lộ trình duy nhất hợp chuẩn

### 1.1. Chứng cứ trực tiếp NO-GO cho `PG 16.15 → PG 18.7` trực tiếp (kiểm chứng `2027-01-01`)

1. **Xác nhận runtime sống trên Swarm manager (`rpivn` `10.10.0.5`):**
   - Service `gitlab_gitlab`: `1/1 Running` trên node `gitlab` (`10.10.0.33`), giữ `41` kết nối tới Pi5 `gitlabhq_production` (`37` sidekiq + `4` puma).
   - Image digest bất biến:
     `gitlab/gitlab-ce:18.11.14-ce.0@sha256:bbfd0b2d484574ffd18fa71aa5023df39cb0c5e99f50f121ec68af52cb60dac8`
   - Swarm config đang gắn: `gitlab_gitlab_omnibus_registry_trial_20260916`.
2. **Kiểm chứng trực tiếp mã nguồn đúng tag `gitlab-org/gitlab@v18.11.14-ee` và `gitlab-org/omnibus-gitlab@18.11.14+ce.0`:**
   - `doc/install/requirements.md` (`v18.11.14-ee` L69–71 & `master` L146–150):
     - **GitLab `18.x`**: Minimum PostgreSQL **`16.5`**, Maximum Supported PostgreSQL **`17.x`**.
     - **GitLab `19.x`**: Minimum PostgreSQL **`17.x`**, Maximum Supported PostgreSQL **`18.x`**.
   - `omnibus-gitlab@18.11.14+ce.0`:
     - `config/software/postgresql.rb:19` → `default_version '16.14'`
     - `config/software/postgresql_new.rb:19` → `default_version '17.10'`
     - **Không có binary PostgreSQL 18 (`pg_dump` 18) trong image `18.11.14-ce.0`**. Nếu nâng Pi5 thẳng lên `18.7`, native `gitlab-backup create` sẽ hard-fail `server version mismatch` (`server 18.7` vs `pg_dump 16.14 / 17.10`).
   - `Gemfile.lock@v18.11.14-ee`: `rails 7.2.3.1`, `activerecord 7.2.3.1`, `pg 1.6.3`; `lib/gitlab/database.rb:20` chỉ chặn cận dưới `MINIMUM_POSTGRES_VERSION = 16`, nhưng PG 18 nằm ngoài ma trận hỗ trợ chính thức của GitLab 18.x.
   - `doc/install/requirements.md` (`master` L176): extension `amcheck` là **Required** từ GitLab `18.4`; kiểm kê SQL thực tế cho thấy `gitlabhq_production` hiện mới có `btree_gist 1.7`, `pg_trgm 1.6`, `plpgsql 1.0` (**chưa cài `amcheck`** — sẽ bổ sung trước Chặng 2).
3. **Blocker truy cập VM120 tại preflight ban đầu 2027-01-01 (lịch sử; trạng thái mới ở Mục 3 và cuối tài liệu):**
   - VM120 (`10.10.0.33`) không có trong `homelab-ops/automation/ansible/inventories/production/hosts.yml`, không nằm trong NetBird peer list (`netbird status -d` trên Pi5 chỉ có 4 peer ngoài Pi5: `.16.144`, `.32.183`, `.73.210`, VM100 `.183.252`).
   - SSH trực tiếp `10.10.0.33` fail-closed (`exit 255`): host trình bày `ED25519 SHA256:j7sBgIKPnZqtmCcBiomVMDF6LpMr1sMZ7OBfbWPvDN4`, lệch `known_hosts:53` (Mac) và `SHA256:Dm9nBYHUZCuUaSr7s2ggyMy30U3WNxo0XHztkHfMwxo` (Pi5); PVE `10.10.0.20` từ chối key auth (cần owner xác minh qua PVE console).

### 1.2. Chứng minh lộ trình 3 chặng là lộ trình hợp chuẩn tối thiểu duy nhất

- Miền PostgreSQL được hỗ trợ bởi **GitLab `18.11.14`**: `[16.5, 17.x]`.
- Miền PostgreSQL được hỗ trợ bởi **GitLab `19.x`**: `[17.x, 18.x]`.
- **Giao của hai miền hỗ trợ = duy nhất `PostgreSQL 17.x`**. Không thể nâng GitLab lên `19.x` khi Pi5 còn `PG 16.15` (vi phạm minimum PG 17 của 19.0), và không thể nâng Pi5 lên `PG 18.7` khi GitLab còn `18.11.14` (vi phạm maximum PG 17 + mất Omnibus `pg_dump 18`).
- Kiểm chứng trực tiếp `gitlab-org/gitlab@master:config/upgrade_path.yml` và `gitlab-org/omnibus-gitlab` các tag `19.x+ce.0`:
  - Required upgrade stops sau `18.11`: **`19.2`** → **`19.5`** (→ `19.8` chưa phát hành).
  - **`19.2.11+ce.0`**: chỉ đóng gói `postgresql 17.11` (không có `postgresql_new`).
  - **`19.5.11+ce.0`** (và `19.6.4+ce.0`, `19.7.0+ce.0`): đóng gói **cả `postgresql 17.12` lẫn `postgresql_new 18.7`**!
  - Do đó dừng Chặng 2 tại **`19.5.11-ce.0`** (bản patch cuối của required stop `19.5`, hoặc lên tiếp `19.6.4-ce.0`) vừa đúng required stops, vừa có sẵn Omnibus `pg_dump 18.7`.

### 1.3. So sánh các phương án đã cân nhắc

| Phương án | Hỗ trợ GitLab chính thức | Rủi ro vận hành & tài nguyên Pi5 | Kết luận |
|---|---|---|---|
| **A (Đã chọn): Tuần tự 3 chặng** `PG 16.15 → PG 17.12 → GitLab 18.11.14 → 19.2.11 → 19.5.11 → PG 18.7` | **100% mọi bước** (kể cả Omnibus `pg_dump`) | Một cụm PostgreSQL duy nhất trên Pi5 8 GiB RAM, rollback độc lập từng chặng giữ nguyên data cũ | **CHỌN** |
| **B (Loại): Nâng thẳng `PG 16.15 → PG 18.7` trên GitLab `18.11.14`** | Không (vượt max PG 17; gãy `gitlab-backup` PG 18) | Rủi ro runtime ActiveRecord chưa kiểm chứng + mất native GitLab DB dump | **NO-GO** |
| **C (Loại): Tách tạm GitLab sang container PG 17 riêng trên Pi5 để đưa các DB khác lên PG 18.7 trước** | Có | Tăng RAM/swap trên Pi5 8 GiB, nhân đôi PgBouncer/Databasus/network/compose rồi lại phải gộp về sau | **LOẠI** |

---

## 2. Kiểm kê thực tế trước nâng cấp (Read-Only Preflight — `2027-01-01`)

### 2.1. Pi5 Host, Storage, Runtime & `PGDATA`

| Hạng mục | Giá trị đo trực tiếp trên `rpivn` (`10.10.0.5`, `aarch64`) |
|---|---|
| OS / Kernel / Arch | `aarch64`, Debian 12 (`bookworm`) trong container PG, `glibc 2.36` |
| NVMe `/` & `/ssd-data` | `/dev/nvme0n1p2` `469 GiB` tổng, dùng `151 GiB` (`34%`), **trống `300 GiB`** |
| RAM / Swap | RAM `7.7 GiB` (`4.3 GiB` available), Swap `4.0 GiB` (`3.9 GiB` free) |
| Container `postgres` | `pgvector/pgvector:pg16@sha256:7b822b0aac60967beb1ea5e576b8602c94c300a157d187f385ae3e0da199b90a` |
| Server version | `PostgreSQL 16.15 (Debian 16.15-1.pgdg12+2)` |
| Superuser | `admin` (không dùng role `postgres`) |
| `PGDATA` host bind | `/ssd-data/infra/postgres/data` → `/var/lib/postgresql/data` (mode `0700`, UID `999` = `postgres`, kích thước **`1022 MiB`**) |
| Networks & aliases | `pg-net` (`postgres`, `postgres-pg`), `proxy_net` (`postgres`); portless (không expose host port) |
| Resource cap | Memory `2 GiB`, CPU `1.5`, `RestartPolicy: always` |
| `pg_controldata` & settings | `data_checksums=off` (`version 0`), `password_encryption=scram-sha-256`, `UTF8`, `en_US.utf8`, `coll_ver=2.36`, `max_connections=250`, `shared_buffers=512MB`, `work_mem=16MB`, `maintenance_work_mem=128MB`, `wal_level=replica`, `shared_preload_libraries=''`, `ssl=off` |
| Tablespaces / Slots / 2PC / Subs | Chỉ `pg_default`/`pg_global`; `0` replication slots; `0` prepared xacts; `0` logical subscriptions |
| Config hashes (pre-cutover) | `/ssd-data/infra/docker-compose.yml` (`0600`, SHA-256 `5541cad6b2d12fdc7e68e2edc6301712b6e09113adde977334f0b48c97fea743`); `postgresql.conf` (`5dcc151b…`); `postgresql.auto.conf` (`8c3632f3…`, 0 active params); `pg_hba.conf` (`af0fdb73…`, `trust:6`, `scram-sha-256:1`) |

### 2.2. Kiểm kê Databases, Extensions, Collation & Roles

- **Roles (`46` tổng):** `32` login roles — **100% `scram-sha-256`, `0` role `md5`** (không bị ảnh hưởng bởi việc PG 18 deprecate MD5); `14` built-in `pg_*` roles (`none`).
- **Collation:** toàn bộ `20` DB đều `UTF8`, provider `c` (libc), `en_US.utf8`, `datcollversion = 2.36`, `0` custom non-default collations.
- **Databases (`18` user/system DB kết nối được + `template1` + `template0`, tổng `1022 MiB`):**

| Database | Owner | Size | Tables | Extensions (ngoài `plpgsql`) |
|---|---|---:|---:|---|
| `n8n` | `n8n` | `431 MB` | 190 | `uuid-ossp 1.1` |
| `gitlabhq_production` | `gitlab` | `207 MB` | 1723 | `btree_gist 1.7`, `pg_trgm 1.6` *(cần thêm `amcheck` trước Chặng 2)* |
| `goclaw` | `goclaw_user` | `117 MB` | 98 | `pgcrypto 1.3`, `vector 0.8.3` |
| `mypocket` | `mypocket` | `23 MB` | 89 | — |
| `video_factory` | `video_factory` | `18 MB` | 69 | — |
| `video_factory_test` | `video_factory` | `12 MB` | 65 | — |
| `whiteboard` | `whiteboard` | `12 MB` | 59 | `pg_trgm 1.6`, `pgcrypto 1.3` |
| `homelab` | `admin` | `11 MB` | 63 | `uuid-ossp 1.1`, `vector 0.8.3` |
| `macocr` | `admin` | `10 MB` | 10 | — |
| `relayhub_v1_staging_20261030` | `relayhub_v1_staging_app` | `10 MB` | 33 | — |
| `netbird` | `netbird` | `10 MB` | 39 | — |
| `relayhub` | `relayhub` | `9.9 MB` | 30 | — |
| `bds_prod` | `bds_user` | `9.4 MB` | 19 | — |
| `family_tree` | `family_tree_app` | `9.0 MB` | 16 | `pgcrypto 1.3` |
| `netbird_idp` | `netbird` | `8.1 MB` | 13 | — |
| `omniscan` | `admin` | `8.1 MB` | 5 | — |
| `netbird_activity` | `netbird` | `7.8 MB` | 2 | — |
| `postgres` | `admin` | `7.5 MB` | 0 | — |

### 2.3. Ma trận tương thích Consumer (xác minh trực tiếp)

| Consumer | Host / Replicas | Version / Client đã kiểm chứng | Chặng 1 (PG 17.12) | Chặng 3 (PG 18.7) |
|---|---|---|---|---|
| **PgBouncer** | Pi5 (`Up`) | `edoburu/pgbouncer:latest@sha256:8638aa56…` (`PgBouncer 1.26.1`, `scram-sha-256`, `session`, OpenSSL `3.5.8`) | **PASS** | **PASS** |
| **GitLab CE** | VM120 (`1/1`) | `18.11.14-ce.0` (Omnibus PG `16.14` + `17.10`) → lên `19.5.11-ce.0` ở Chặng 2 (Omnibus PG `17.12` + `18.7`) | **PASS** (18.11.14 hỗ trợ PG 17) | **PASS sau Chặng 2** (19.5.11 hỗ trợ PG 18) |
| **Databasus** | VM110 (`1/1`) + Pi5 verifier | `databasus/databasus:v3.64.0`: có sẵn `postgresql-17/bin/pg_dump` (`17.10`) & `postgresql-18/bin/pg_dump` (`18.4`); `verification-postgres:{17,18}` có ARM64 | **PASS** | **PASS** |
| **`db-management-worker` / `api` / `web`** | VM110 (`1/1`) | Worker có sẵn `pg_dump`/`psql` **`18.6`** | **PASS** | **PASS** |
| **CloudBeaver** | VM110 (`1/1`) | `dbeaver/cloudbeaver:26.2.3`, JDBC `postgresql-42.7.13.jar` | **PASS** | **PASS** |
| **`postgres-exporter`** | Pi5 (`Up`) | `quay.io/prometheuscommunity/postgres-exporter:v0.18.1` (hỗ trợ PG 13–18, gồm `pg_stat_checkpointer`) | **PASS** | **PASS** |
| **Apps `0/0`** (`n8n`, `mypocket`, `family-tree`, `bds`, `devtool`, `relayhub-v1`, `macocr-proxy`, `netbird`) | VM100 (`0/0`) | Đang `0/0` trong cửa sổ bảo trì; không giữ kết nối sống | Không ảnh hưởng | Kiểm chứng khi scale ở M7 |

### 2.4. Ảnh mục tiêu đã xác minh qua OCI Registry Read-Only (ARM64 / Bookworm glibc `2.36` Parity)

> **Lưu ý glibc & `PGDATA`:** Chọn biến thể **`-bookworm`** (Debian 12, glibc `2.36`) thay vì tag trôi nổi (`trixie`, glibc `2.41`) để **giữ đồng nhất tuyệt đối glibc `2.36` xuyên suốt `16.15 → 17.12 → 18.7`**, loại bỏ rủi ro hỏng chỉ mục B-tree collation `en_US.utf8`. Lưu ý từ **PG 18**, `PGDATA` mặc định đổi sang `/var/lib/postgresql/18/docker` (mount host vào `/var/lib/postgresql`).

| Vai trò | Image + Immutable Index Digest | ARM64 / Platform Manifest Digest | Exact `PG_VERSION` / `PGDATA` |
|---|---|---|---|
| **Baseline (PG 16.15)** | `pgvector/pgvector:pg16@sha256:7b822b0aac60967beb1ea5e576b8602c94c300a157d187f385ae3e0da199b90a` | live on `rpivn` (`aarch64`) | `16.15-1.pgdg12+2` · `/var/lib/postgresql/data` |
| **Chặng 1 (PG 17.12)** | `pgvector/pgvector:pg17-bookworm@sha256:0a878d7e36210c23fc5a08d526a399a0c27726ac33e739e3dbfc78f5dea106ba` | `arm64=sha256:3820517787f8a8828126a76dca540367b25a2ff4e9610ffc69f8bd8275737c2a` | `17.12-1.pgdg12+1` · `/var/lib/postgresql/data` |
| **Chặng 2A (GitLab 19.2 stop)** | `gitlab/gitlab-ce:19.2.11-ce.0@sha256:ea8dabbb94bba5e845bf156e1c08ea8cf82eeb29f641ab1fc30628480674335f` | `amd64` (VM120) | Omnibus PG `17.11` |
| **Chặng 2B (GitLab 19.5 stop)** | `gitlab/gitlab-ce:19.5.11-ce.0@sha256:dc89bd4f5c7f1fa2061d1865f7b5c57d0bef06639646ef82f87b47f33aa36b1a` | `amd64` (VM120) | Omnibus PG `17.12` + `18.7` |
| **Chặng 2C (Tùy chọn 19.6.4)** | `gitlab/gitlab-ce:19.6.4-ce.0@sha256:1479c25f46fd57b3aee2f4075180b8d12545f4675c160f5f2d30ca07f8e027ed` | `amd64` (VM120) | Omnibus PG `17.12` + `18.7` |
| **Chặng 3 (PG 18.7 đích cuối)** | `pgvector/pgvector:pg18-bookworm@sha256:a4ef0e037c156e06c65a59e5633ef42cb70bf7c4008a48b2d36ebad76aa34784` | `arm64=sha256:2f85844676dce7a95c731cb05df5392691d3695029f364282c2f34791e561315` | `18.7-1.pgdg12+5` · **`/var/lib/postgresql/18/docker`** |
| **Databasus Verifier PG 17/18** | `databasus/verification-postgres:17@sha256:507ff797…` / `:18@sha256:f06b6c8f…` | `arm64=sha256:2596586a…` / `sha256:d7d50abc…` | `17.12` / `18.7` |

---

## 3. Quy trình xử lý tin cậy SSH VM120 (Tuyệt đối không tắt `StrictHostKeyChecking`)

- **Hiện trạng kiểm chứng (phân tách rõ nguồn chứng cứ — không dùng `ssh-keyscan` làm xác minh độc lập):**
  - **Chứng cứ từ PVE console (`10.10.0.20`): CHƯA CÓ (OPEN — Owner-only).** Cả Mac lẫn Pi5 đều nhận `Permission denied (publickey,password)` khi SSH `root@10.10.0.20` (PVE API trả `401` nếu không có phiên 1Password/Owner), nên agent không thể đọc PVE console trực tiếp.
  - **Chứng cứ trung gian đã có trong [2027-01-01-controlled-homelab-shutdown-and-rebuild.md](2027-01-01-controlled-homelab-shutdown-and-rebuild.md) (Step 3a):** Swarm manager đọc chỉ-đọc public key `/etc/ssh/ssh_host_ed25519_key.pub` trên node `m0o9lcmr7mv0bzxcmgw6qa0xh` (`gitlab`, `10.10.0.33`) trả `SHA256:j7sBgIKPnZqtmCcBiomVMDF6LpMr1sMZ7OBfbWPvDN4`, đã ghim riêng vào `/Users/dungxbuif/.ssh/known_hosts_vm120_20270101` (`0600`, không ghi đè `known_hosts` cũ). Lần thử ban đầu thiếu đúng operator identity nên trả `Permission denied (publickey)`; lần thử mới với `-i /Users/dungxbuif/.ssh/id_homelab_k8s -o IdentitiesOnly=yes -o IdentityAgent=none` đăng nhập `ubuntu` thành công, `sudo -n true` PASS. Đây vẫn chưa thay thế xác minh độc lập bằng PVE console.
- **Hành động Owner bắt buộc trên PVE console (trước khi cập nhật `known_hosts` chính thức và trước Chặng 2):**
  1. Owner mở **Proxmox VE console** của VM120 (`gitlab`) và chạy:
     ```bash
     ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
     ```
  2. Đối chiếu trực tiếp từng ký tự với `SHA256:j7sBgIKPnZqtmCcBiomVMDF6LpMr1sMZ7OBfbWPvDN4` (không dùng `ssh-keyscan` làm bằng chứng độc lập).
  3. Chỉ sau khi đối chiếu PVE console khớp 100%, cập nhật `known_hosts` có kiểm soát (giữ `StrictHostKeyChecking=yes`). Operator identity đã hoạt động; tiếp tục dùng key ghim riêng cho các phép đọc trước cutover.
- **Phân tách gate (Codex đã chốt):**
  - **Chặng 1 (`PG 16.15 → 17.12`):** **KHÔNG bị block** bởi SSH/PVE console VM120 vì Chặng 1 chỉ thao tác trên Pi5 và Swarm manager (`rpivn`), không dùng SSH VM120.
  - **Chặng 2 (`GitLab CE 18.11.14 → 19.2.11 → 19.5.11`):** **BLOCKER CỨNG** — operator SSH VM120 đã PASS; fingerprint vẫn phải được xác minh từ PVE console trước khi thực thi Chặng 2.

---

## 4. Kế hoạch thực thi, Rehearsal, Nghiệm thu & Rollback từng chặng

### Nguyên tắc dữ liệu & rollback bất biến cho cả Chặng 1 và Chặng 3

1. **Giữ nguyên thư mục dữ liệu phiên bản cũ 100% bất biến:**
   - Chặng 1: giữ nguyên `/ssd-data/infra/postgres/data` (PG 16.15); tạo thư mục mới `/ssd-data/infra/postgres/data-pg17` (PG 17.12).
   - Chặng 3: giữ nguyên `/ssd-data/infra/postgres/data-pg17` (PG 17.12) và `/ssd-data/infra/postgres/data` (PG 16.15); tạo thư mục mới `/ssd-data/infra/postgres/data-pg18` (mount vào `/var/lib/postgresql`, cluster ở `/var/lib/postgresql/18/docker`).
2. **Bản xuất logic mã hóa off-host bắt buộc cho chính cutover (scoped, không mở rộng chương trình backup toàn lab):**
   - Xuất `globals.sql` (bao gồm `SCRAM-SHA-256` password hashes — giữ mode `0600` trong thư mục `0700`, tuyệt đối không in ra stdout/Git) + `pg_dump --format=custom` cho đủ `18` database + `SHA256SUMS` + `manifest.json`.
   - Đẩy bản xuất lên repository Restic mã hóa sẵn có trên Drive (`rclone:homelab1:homelab-backups/databases`, dùng `/ssd-data/infra/backup/secrets/{rclone.conf,restic-password}` không rotate credential), ghi nhận `snapshot_id`.
   - **Tải ngược (restore) snapshot từ Drive** về scratch cô lập trên Pi5, kiểm tra toàn bộ SHA-256, rồi **khôi phục thử toàn bộ `globals.sql` + 18 DB vào container đích cô lập (`--network none`)**!
3. **Phương pháp chuyển đổi dữ liệu live (Logical Clean Rebuild vs `pg_upgrade`):**
   - Cụm chỉ nặng **`1022 MiB`** (`~1 GiB`), hiện đang có `data_checksums=off`.
   - **Chạy cả `pg_upgrade --check`** (trong container scratch cô lập có binary cũ + mới để chứng minh 0 lỗi catalog/extension/type) **VÀ thực thi cutover bằng bản xuất logic sạch (khi ứng dụng đã quiesce) nạp vào `data-pg17` / `data-pg18` mới khởi tạo (`--data-checksums`)**:
     - Giữ PGDATA cũ nguyên vẹn 100% (không đụng 1 byte, không dùng `--link`).
     - Bật sạch `data_checksums=on` ngay từ Chặng 1 (khớp mặc định PG 18 ở Chặng 3!).
     - Tái tạo toàn bộ B-tree indexes sạch sẽ và chạy `ANALYZE` toàn cụm (**thời lượng chưa đo** — sẽ ghi số đo thực tế từ rehearsal).
4. **Ranh giới RPO & Rollback theo 2 pha nghiệm thu (bắt buộc):**
   - **Pha A — Pre-Traffic Gate (ghi đang quiesce, `RPO = 0`):** giữ toàn bộ consumer có khả năng ghi (`gitlab_gitlab`, `db-management-worker`, `db-management-api`, `databasus`) ở trạng thái dừng cho tới khi xong nghiệm thu mức DB (`version()`, `data_checksums`, đủ `32` roles + `18` DB + table counts + extensions + `ANALYZE`), kiểm tra read-only qua `PgBouncer` và `postgres-exporter`. Rollback ở Pha A bằng cách trỏ lại PGDATA cũ bảo toàn **`RPO = 0`** (không mất bất kỳ write nào).
   - **Pha B — Post-Traffic Gate (sau khi mở lại consumer, có phát sinh ghi mới):** khi consumer đã bật lại và bắt đầu ghi vào PG mới, việc rollback nhị phân về PGDATA cũ sẽ **mất toàn bộ các bản ghi phát sinh kể từ thời điểm quiesce cutover (`RPO = thời điểm quiesce trước cắt`)**. Nếu gặp lỗi ở Pha B, chỉ chọn một trong hai hướng có phê duyệt owner: (i) chấp nhận mất delta sau cutover và rollback ngay về PGDATA cũ, hoặc (ii) dừng ghi, xuất logic delta bằng `pg_dump` trước khi rollback/khắc phục tiến (lưu ý `pg_dump` phiên bản mới không bảo đảm tương thích ngược 100% về major cũ mà cần rà soát thủ công).
   - **RTO rollback:** **chưa đo** (không cam kết mốc giây trước khi đo thực tế trên rehearsal).

---

### Chặng 1 — Pi5 PostgreSQL `16.15 → 17.12` (GitLab `18.11.14` 100% supported)

#### 1A. Rehearsal trước Codex GO (Zero Live Impact)
1. Pull đúng digest `pgvector/pgvector:pg17-bookworm@sha256:0a878d7e36210c23fc5a08d526a399a0c27726ac33e739e3dbfc78f5dea106ba`, xác nhận `postgres --version == 17.12`, `ldd == 2.36`, extension `vector 0.8.7` + `btree_gist` + `pg_trgm` + `pgcrypto` + `uuid-ossp` + `amcheck`.
2. Xuất logic `globals.sql` (kèm SCRAM hashes, mode `0600`) + 18 DB (`-Fc`) bằng `pg_dump` PG 17 (từ container client kết nối read-only hoặc `docker exec`), tạo `SHA256SUMS`, upload mã hóa lên Restic Drive `rclone:homelab1:homelab-backups/databases` với tag `purpose=pg16-to-pg17-rehearsal`.
3. Tải ngược từ Restic Drive về thư mục scratch cô lập, xác minh 100% SHA-256.
4. Khởi chạy container PG 17.12 cô lập (`--network none`, `--data-checksums`), nạp `globals.sql` + đủ 18 DB, đối chiếu:
   - `version()` = `PostgreSQL 17.12`, `data_checksums = on`, `coll_ver = 2.36`.
   - Đủ `32/32` login roles với `auth_scheme = scram-sha-256` (0 MD5).
   - Đủ `18/18` user DB, khớp `table count` và extensions trên từng DB so với PG 16.15 sống.
5. Chạy `pg_upgrade --check` (cô lập, không chạm PG16 live data) để xác nhận 0 incompatibility catalog/extension.
6. Dọn scratch local (giữ snapshot mã hóa trên Drive + receipt SHA-256), cập nhật biên bản vào file này, commit/push và **dừng chờ Codex GO nội bộ**.

#### 1B. Live Cutover Chặng 1 (Chỉ sau khi Codex phát lệnh GO)
1. **Quiesce consumers** (cửa sổ downtime đã được owner duyệt):
   - Scale tạm `0`: `gitlab_gitlab`, `db-management_db-management-worker`, `db-management_db-management-api`, `db-management_databasus`, `db-management_cloudbeaver`; dừng `pgbouncer` và `postgres-exporter` trên Pi5.
   - Xác nhận `pg_stat_activity` trên PG 16.15 còn `0` kết nối ứng dụng.
2. **Bản xuất cuối trước cắt (clean quiesced dump):** xuất lại `globals.sql` + 18 DB tại trạng thái 0 ghi, tính SHA-256, upload mã hóa lên Restic Drive (`purpose=pg16-to-pg17-cutover-pre`).
3. **Dừng container `postgres` (PG 16.15)** — giữ nguyên `/ssd-data/infra/postgres/data` bất biến (đánh dấu quyền chỉ đọc tham chiếu hoặc giữ nguyên `0700` không xóa/không sửa).
4. **Khởi tạo & nạp `/ssd-data/infra/postgres/data-pg17`** bằng `pgvector/pgvector:pg17-bookworm@sha256:0a878d7e36210c23fc5a08d526a399a0c27726ac33e739e3dbfc78f5dea106ba` (`--data-checksums`, giữ nguyên `postgresql.conf`/`pg_hba.conf` parameters tương đương: `max_connections=250`, `shared_buffers=512MB`, `work_mem=16MB`, `maintenance_work_mem=128MB`, `scram-sha-256`).
5. Nạp `globals.sql` + 18 DB, chạy `ANALYZE` toàn cụm, xác nhận `vector` trên `goclaw` & `homelab` ở phiên bản `1.0.0` của image `pg17-bookworm` (đã smoke-test thành công trong rehearsal), và cài `CREATE EXTENSION IF NOT EXISTS amcheck;` (`1.4`) trên `gitlabhq_production` (chuẩn bị cho Chặng 2).
6. **Cập nhật scoped `/ssd-data/infra/docker-compose.yml`** (sao lưu file cũ với SHA-256 `5541cad6…` trước khi sửa): chỉ đổi duy nhất service `postgres` sang image digest `pg17-bookworm` và bind mount `/ssd-data/infra/postgres/data-pg17:/var/lib/postgresql/data`; khởi chạy `postgres` + `pgbouncer` + `postgres-exporter`.
7. **Nghiệm thu theo 2 pha (giữ quiesce ghi cho tới khi Pha A đạt):**
   - **Pha A (chưa mở traffic ghi — `RPO = 0` nếu rollback):**
     - `postgres`: `SELECT version()` = `17.12`, `data_checksums=on`, networks `pg-net` (`postgres`, `postgres-pg`) + `proxy_net` (`postgres`), đủ `32` roles + `18` DB + table counts khớp baseline.
     - `pgbouncer`: kết nối read-only qua `pgbouncer:6432` / `10.10.0.5:5432` (`SELECT 1`, `SHOW POOLS`).
     - `postgres-exporter`: scrape `/metrics` trả `pg_up 1` & phiên bản `17`.
     - Chụp baseline sống thực tế (LAN và public/VPS) cho các route trước khi mở consumer — đặc biệt không mặc định `registry-gitlab.dungxbuif.com` phải trả `401` (trên 4G/public đã được owner xác nhận trả `404`; đối chiếu theo baseline đo thực tế trên từng đường LAN vs public/VPS).
   - **Pha B (mở từng consumer sau khi Pha A PASS — ghi nhận ngưỡng RPO khi bắt đầu có ghi mới):**
     - `gitlab_gitlab` (scale `1`): `https://gitlab.dungxbuif.com/users/sign_in` (`200` LAN & VPS), `registry-gitlab.dungxbuif.com/v2/` **khớp baseline đo thực tế** (LAN vs public/VPS, không mặc định `401` trên public/4G), SSH `:2222`, `git ls-remote`, logs không lỗi PG.
     - `db-management` (`api`/`worker`/`cloudbeaver`/`databasus` scale `1`): `/health/ready` (`200`), CloudBeaver `/status` (`200`), Databasus `/api/v1/system/version` (`200`) + chạy thử 1 probe đọc DB không đổi credential.
     - Core routes không đổi (`portainer` `200` LAN, `registry.dungxbuif.com/v2/` khớp baseline LAN & VPS, VPS admin deny fail-closed).

#### 1C. Rollback Chặng 1 (RTO chưa đo; giữ nguyên PG 16.15 data)
- **Nếu fail ở Pha A (chưa mở consumer ghi):** `RPO = 0`. Dừng `postgres` (PG 17.12) & `pgbouncer`, khôi phục `/ssd-data/infra/docker-compose.yml` từ bản backup (SHA-256 `5541cad6…`, image `pgvector/pgvector:pg16@sha256:7b822b0a…`, mount `/ssd-data/infra/postgres/data:/var/lib/postgresql/data`), khởi chạy `postgres` (PG 16.15) + `pgbouncer` + `postgres-exporter` rồi mở lại consumer.
- **Nếu fail ở Pha B (consumer đã ghi mới vào PG 17.12):** dừng ngay các consumer ghi để đóng băng delta; xác nhận với owner phương án (i) rollback nhị phân về `/ssd-data/infra/postgres/data` (chấp nhận **RPO = thời điểm quiesce cutover**, mất các write mới trên PG 17), hoặc (ii) giữ nguyên `data-pg17` và xuất logic delta (`pg_dump`) để đồng bộ ngược có kiểm soát trước khi chuyển lại. Thư mục `data-pg17` luôn được giữ nguyên phục vụ điều tra/khôi phục delta, không xóa.

---

### Chặng 2 — GitLab CE `18.11.14 → 19.2.11 → 19.5.11` (tùy chọn `19.6.4`)

> **Gate bắt buộc trước khi chạy Chặng 2:**
> 1. Chặng 1 (`PG 17.12`) đã PASS và ổn định.
> 2. **VM120 SSH host key đã được Owner xác minh qua PVE console** và cập nhật `known_hosts` đúng chuẩn (không tắt `StrictHostKeyChecking`).
> 3. Đã cài `amcheck` trên `gitlabhq_production`, chạy `gitlab-rake gitlab:check SANITIZE=true` PASS và `batched_background_migrations` = `0` pending.
> 4. Đã chụp bản backup pre-upgrade của `gitlabhq_production` (PG 17.12) + `/opt/apps/gitlab/config` (kèm `gitlab-secrets.json` mã hóa).
> 5. Có **Codex GO nội bộ** cho Chặng 2.
> 6. Bản Drive GitLab cùng phiên bản đã có receipt `full_restore_verified` từ
>    [rehearsal cô lập trên VM100](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/blob/main/automation/gitlab-backup/ISOLATED_RESTORE.md).
>    MR ops [!249](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/249)
>    mới cung cấp mã nguồn và kiểm thử; **chưa có receipt chạy thật** cho set
>    `20270101T020515Z`. Không diễn giải kiểm tra checksum ciphertext thành
>    bằng chứng restore thành công.

- **Bước 2A (`18.11.14-ce.0 → 19.2.11-ce.0`):** scale `gitlab_gitlab` về `0`, chờ container thoát sạch (tránh trùng socket Gitaly), cập nhật digest `sha256:ea8dabbb94bba5e845bf156e1c08ea8cf82eeb29f641ab1fc30628480674335f` (giữ healthcheck start period 15m), chờ hội tụ `1/1`, xác minh `db:migrate:status`, background migrations hoàn tất 100%, `gitlab:check`, sign-in `200`, `git ls-remote`, `registry-gitlab` khớp baseline sống đo trước cắt (LAN vs public/VPS).
- **Bước 2B (`19.2.11-ce.0 → 19.5.11-ce.0`):** lặp quy trình scale `0` → deploy digest `sha256:dc89bd4f5c7f1fa2061d1865f7b5c57d0bef06639646ef82f87b47f33aa36b1a` → chờ migrations + background migrations hoàn tất → xác nhận trực tiếp bên trong container `/opt/gitlab/embedded/postgresql/18/bin/pg_dump --version` trả **`18.7`** → nghiệm thu toàn bộ tuyến LAN/VPS/SSH/Registry khớp baseline sống.
- **Rollback Chặng 2 (RTO chưa đo; RPO = bản chụp trước cắt nếu đã phát sinh commit/issue mới sau khi mở traffic):** scale `gitlab_gitlab` về `0`, khôi phục DB `gitlabhq_production` từ snapshot PG 17.12 pre-upgrade + bản sao `/opt/apps/gitlab/{config,data}`, redeploy đúng digest trước đó (`18.11.14-ce.0` hoặc `19.2.11-ce.0`).

---

### Chặng 3 — Pi5 PostgreSQL `17.12 → 18.7` (Đích cuối)

> **Gate bắt buộc trước khi chạy Chặng 3:**
> 1. Chặng 2 PASS trên GitLab `19.5.11-ce.0` (hoặc `19.6.4-ce.0`) và đã xác nhận Omnibus PG 18.7 client có mặt trong container.
> 2. Hoàn tất rehearsal riêng cho Chặng 3: xuất mã hóa off-host từ PG 17.12 → tải ngược từ Restic Drive → restore cô lập vào `pgvector/pgvector:pg18-bookworm@sha256:a4ef0e037c156e06c65a59e5633ef42cb70bf7c4008a48b2d36ebad76aa34784` (`--network none`) + `pg_upgrade --check` (`17.12 → 18.7`) PASS.
> 3. Có **Codex GO nội bộ** cho Chặng 3.

- **Điểm kỹ thuật bắt buộc của PG 18.7 Docker:**
  - Volume bind mount đổi thành `/ssd-data/infra/postgres/data-pg18:/var/lib/postgresql` (để `PGDATA=/var/lib/postgresql/18/docker` nằm sạch tại `/ssd-data/infra/postgres/data-pg18/18/docker`).
  - Thư mục `/ssd-data/infra/postgres/data-pg17` (PG 17.12) được giữ nguyên **100% bất biến**.
- **Nghiệm thu cuối Chặng 3 (áp dụng đúng 2 pha Pre-Traffic `RPO=0` / Post-Traffic như Chặng 1):**
  - **Pha A (chưa mở traffic ghi):** `SELECT version()` = `PostgreSQL 18.7 (Debian 18.7-1.pgdg12+5)`, `data_checksums=on`, `coll_ver=2.36`, đủ `32` login roles `scram-sha-256`, đủ `18` DB + extensions (`vector 0.8.7`, `amcheck`, `btree_gist`, `pg_trgm`, `pgcrypto`, `uuid-ossp`), read-only `PgBouncer 1.26.1` + `postgres-exporter v0.18.1`.
  - **Pha B (mở từng consumer sau khi Pha A PASS):** `GitLab 19.5.11` (gồm `gitlab:check` + test kết nối DB + `pg_dump 18.7`), `db-management` (`api`/`worker`/`web`), `CloudBeaver 26.2.3`, `Databasus v3.64.0`, và đối chiếu các tuyến LAN/public/VPS khớp baseline đo thực tế trước cắt (gồm `registry-gitlab` không mặc định `401` trên public/4G) + VPS admin deny fail-closed.
- **Rollback Chặng 3 (RTO chưa đo):**
  - **Nếu fail ở Pha A (`RPO = 0`):** dừng PG 18.7, hoàn nguyên `/ssd-data/infra/docker-compose.yml` về digest `pg17-bookworm` + mount `/ssd-data/infra/postgres/data-pg17:/var/lib/postgresql/data`, khởi chạy lại `postgres` + `pgbouncer` + consumers.
  - **Nếu fail ở Pha B (sau khi consumer đã ghi mới vào PG 18.7):** dừng ngay các consumer ghi; chỉ rollback nhị phân về `data-pg17` khi owner chấp nhận mất delta sau cutover (`RPO = thời điểm quiesce`), hoặc giữ `data-pg18` và xuất logic delta có rà soát trước khi đồng bộ ngược. Không xóa `data-pg18` hay `data-pg17`.

---

## 5. Nhật ký Rehearsal & Nghiệm thu từng mốc (Cập nhật dần theo từng chặng)

- **Mốc 0 — Preflight Inventory + NO-GO Direct PG 18.7 + ADR/Plan (`2027-01-01`):** **PASS** — Vault MR `!3` (`docs/postgresql-18-7-upgrade-20270101`, commit `9bd1cbfb1d33c17dfea0181b7fb36aeb8234e5b0`).
- **Mốc 1 — Rehearsal Chặng 1 (`PG 16.15 → 17.12`, Run ID `pg16-to-pg17-rehearsal-20270101T103453Z`):** **PASS (100% fail-closed, zero live mutation)**
  - **Pre-cutover HTTP baseline đo sống (`LAN` vs `VPS 103.82.21.202`):**
    - `gitlab.dungxbuif.com/users/sign_in`: `LAN=200`, `VPS=200`
    - `registry-gitlab.dungxbuif.com/v2/`: `LAN=401`, `VPS=404` *(khớp xác nhận owner về 4G/public)*
    - `registry.dungxbuif.com/v2/`: `LAN=401`, `VPS=401`
    - `portainer`, `db-management/health/ready`, `cloudbeaver/status`, `databasus/api/v1/system/version`: `LAN=200`, `VPS=000ERR` (TLS fail-closed deny)
  - **Pinned target image verified:** `pgvector/pgvector:pg17-bookworm@sha256:0a878d7e36210c23fc5a08d526a399a0c27726ac33e739e3dbfc78f5dea106ba` → `PostgreSQL 17.12 (Debian 17.12-1.pgdg12+1)`, `glibc 2.36` (khớp tuyệt đối PG 16.15), `pgvector 1.0.0`, `btree_gist 1.7`, `pg_trgm 1.6`, `pgcrypto 1.3`, `uuid-ossp 1.1`, `amcheck 1.4`.
  - **Scoped logical export (`globals.sql` kèm SCRAM-SHA-256 hashes + `18` DB `-Fc`):** `duration=64s`, `size=266M`, `22` files, `SHA256SUMS` hash `0550afee51a0bde1d21f7f4bea0ba212a645af11eaf671538442c5fa6f3a3c17`.
  - **Encrypted off-host Restic upload + download readback (`rclone:homelab1:homelab-backups/databases`):**
    - `snapshot_id = 21b4c6cdb977044bfda330097fe3b478fbd6b21a1b422068142b64d04445ac20`
    - `upload=78s`, `download=31s`, kiểm tra SHA-256 sau tải về: **PASS (`22/22` files)**.
  - **Isolated `--network none` PG 17.12 restore từ bản tải về:**
    - `init+restore=103s`, cluster-wide `ANALYZE=4s`, isolated container stop+start `1s`.
    - `PostgreSQL 17.12`, `data_checksums=on`, `coll_ver=2.36`.
    - Login roles: **PASS (`32/32` roles đều `scram-sha-256`, `0` MD5)**.
    - Databases: **PASS (`18/18` DB khớp tuyệt đối tên, owner, table count, extension set)**; `pgvector` nâng `0.8.3 → 1.0.0` trên `goclaw` (`8` cột `vector`, `vector_op_ok=1`) & `homelab` (`0` cột `vector`, `vector_op_ok=1`); `amcheck 1.4` cài thành công trên `gitlabhq_production`.
  - **Isolated `pg_upgrade --check` (`16.15 → 17.12` trên bản clone `pg_basebackup` cô lập, không chạm live PGDATA):** **PASS (`*Clusters are compatible*`, `duration=4s`)**.
  - **Secret-free receipt trên Pi5:** `/ssd-data/infra/backup/receipts/pg16-to-pg17-rehearsal-20270101T103453Z.receipt.json` (`0600`, SHA-256 `6ae3917de9b37c1c42a0cb8594ea7a18f04f4459b9dcdd85d3f8aeaa13777a02`). Dump nhạy cảm local và scratch volumes đã dọn sạch sau PASS; snapshot mã hóa trên Drive được giữ nguyên.
  - **Ghi chú RTO đo từ rehearsal:** thời lượng `export + init/restore + analyze` đo thực tế là `64s + 103s + 4s = 171s` (không tính thời gian dừng/khởi động lại Swarm consumers như GitLab ~60–120s); thời lượng đổi lại container PG16 trên bản clone cô lập là ~`1s` (RTO rollback thực tế bao gồm dừng/bật consumers sẽ ghi nhận trong live cutover).
- **Mốc 1B — Chuẩn bị Script Live Cutover & Rollback Chặng 1 (`homelab-ops` branch `feat/pi5-pg17-cutover-20270101`, Draft MR `!209`, commit `afeac4f3bfa144ce76df50c2371c64da2675baa6`):** **VERIFIED & `DRY_RUN=PASS` ON Pi5 (CHƯA CHẠY `--execute`)**
  - **Các tệp script & test (`check-secrets.sh` PASS `0` findings; `17/17` unit + fault-injection tests PASS, gồm cả tiêm lỗi `docker ps` fail-closed và `systemctl is-active` error/unknown fail-closed):**
    - `automation/scripts/postgres-upgrade/compose_pg_swap.py` (SHA-256 `82e076e454bba4462e91ce6f58078bea8ea116020ec42f9251131ce209cc7d0c`)
    - `automation/scripts/postgres-upgrade/stage1-pg16-to-pg17-cutover.sh` (SHA-256 `5f19d937ae35d4169e13293cff8e17c9e10ae13e15ff808c348d6e4cb9d3af6f`)
    - `automation/scripts/postgres-upgrade/stage1-pg16-to-pg17-rollback.sh` (SHA-256 `30336a0f68bae7979a41bc289965a308763a50f63da466c1903d4d295ed42f18`)
    - `automation/tests/test_pg17_cutover_scripts.py` (SHA-256 `c8862f18568295e7f7d0532f4a7ec66533717ec5b562a1895904df52371cea9c`)
  - **Chứng cứ trace trực tiếp `databasus-verification-agent.service` trên Pi5 (read-only, không dùng Docker root-equivalent, không in secret):**
    - Unit `/etc/systemd/system/databasus-verification-agent.service`: `ActiveState=active`, `UnitFileState=enabled`, `User=dungxbuif`, `Restart=on-failure`, `ExecStart=/ssd-data/infra/services/databasus-verification/run-agent.sh` → `exec verification-agent run --skip-update` (`MainPID=3916`).
    - Thư mục `/ssd-data/infra/services/databasus-verification/`: chỉ có `.json` (`299 B`), `.lock` (`5 B`), `.log`/`.log.old`, `run-agent.sh`, `verification-agent` — **0 queue/sqlite/spool cục bộ**.
    - Schema `databasus-verification.json`: chỉ có `databasusHost=https://databasus.dungxbuif.com`, `agentId`, `allowInsecureHttp=False`, `maxConcurrentJobs=1`, `maxCpu=2`, `maxDiskGb=20`, `maxRamMb=2048`, `token (<REDACTED>)`, `verificationPgImageRepo=''` — **0 host/port/DSN PostgreSQL**.
    - Live sockets `PID 3916` (`ss -tnp`): chỉ 2 kết nối HTTPS tới `10.10.0.5:443` (Pi5 Traefik → `db-management_databasus`), **0 socket `:5432`/`:6432`**; log poll mỗi `10s`. Kết luận: **không có đường DB live trong cấu hình và hành vi đã kiểm tra** — khi `db-management_databasus=0` thì nguồn phát job đã tắt và không quan sát thấy backlog cục bộ.
  - **Kết quả triển khai commit `afeac4f` lên Pi5 (`/home/dungxbuif/ops/postgres-upgrade-afeac4f/`, khớp SHA-256 100%) & `--dry-run` (user `uid=1004(dungxbuif)`, zero `sudo`):**
    - Test 1 — mặc định `--dry-run` (không cờ): fail-closed đúng thiết kế (`rc=1`, `PREFLIGHT`, zero live mutation).
    - Test 2 — `--dry-run --allow-passive-verifier-with-databasus-quiesced`: **`DRY_RUN=PASS` (`rc=0`)** — compose diff đúng 2 dòng (`5541cad6…` → `81fadb53…`), PG `17.12` / glibc `2.36`, `Writer inventory gate (pre-quiesce): PASS`, `Verifier container gate (preflight): PASS (0 active verification-postgres containers)`, `Passive verifier config check: PASS (databasusHost=https://databasus.dungxbuif.com, 0 direct PG endpoints)`, HTTP baseline khớp `gitlab 200/200`, `registry-gitlab 401/404`, `registry 401/401`, admin routes `200/000ERR`. Trong live `--execute`, script áp dụng **sáu gate tại các mốc cutover** kiểm tra `0` container `databasus/verification-postgres` (`preflight`, `post-quiesce`, `pre-stop-pg16`, `pre-pg17-load`, `pre-compose-swap`, `phase-a-gate`), mọi lỗi `docker ps` hoặc `systemctl is-active` đều fail-closed.
- **Mốc 2A — Live Cutover Chặng 1 Lần 1 (`pg16-to-pg17-cutover-20270101T112323Z`, commit `afeac4f`):** **FAIL-CLOSED TẠI `QUIESCED_PG16_UP` & TỰ KHÔI PHỤC PG 16.15 PASS 100%**
  - Cửa sổ ổn định phát hiện `xact_commit + xact_rollback` tăng `+5` (`263741576 → 263741581`) dù `0` client backend đang kết nối. State machine tự khôi phục `pgbouncer`, `postgres-exporter`, toàn bộ Swarm consumers (`gitlab_gitlab`, `db-management_*`) về `1/1`, xác nhận `databasus-verification-agent.service` còn `active` (`STATE_RECOVERY_DONE=PG16_UP_CONSUMERS_RESTORED`, `"recovery_ok": true`). PG 16.15 và `docker-compose.yml` không bị chạm. Failure receipt: `/ssd-data/infra/backup/receipts/pg16-to-pg17-cutover-20270101T112323Z.receipt.json` (SHA-256 `3a0fe82768c98761fdfd5a2d164a395659334061d53a8e00f86eb17a4fd18559`).
  - **Đo thực nghiệm nguyên nhân gốc trên live PG 16.15 (16 idle DBs, `autovacuum=on`, `autovacuum_naptime=1min`, `backends=0`, 4 polls x 5s):** `xact_commit + xact_rollback` tăng `+8` (`215646267 → 215646275`) do `autovacuum` read-only catalog checks, trong khi `sum(tup_inserted + tup_updated + tup_deleted)` giữ nguyên tuyệt đối `2388235` (`0` delta qua cả 4 polls).
  - **Bản vá hẹp (`homelab-ops` MR `!209`, commit `d9fda6e4d0911b82ddf3e2d93cc989f1783d3ab2`, `stage1-pg16-to-pg17-cutover.sh` SHA-256 `1847b0f432caf02a76b760760a306bc042ffedf7ca79c8cf62e5b6400a73c7e7`, `18/18` tests PASS):** đổi gate cửa sổ ổn định sang `0` `client backend` + `0` delta trên `tup_inserted + tup_updated + tup_deleted` (ghi `xact_obs` chỉ để quan sát, không dùng `nextXid` làm gate cứng vì `autovacuum` analyze/freeze nền có thể làm dịch `nextXid`). **Giới hạn ghi nhận rõ:** tuple metric chỉ phát hiện DML row writes, không tự bắt zero-row DDL/`TRUNCATE` — phần này được chặn bởi các gate cô lập nguồn ghi (`0` Swarm DB writers, đóng `pgbouncer` `:5432`, `0` local `pg-net` clients, `0` verifier containers, và `0` `client backend` xuyên suốt 3 vòng đo).
- **Mốc 2B — Live Cutover Chặng 1 Lần 2 (`pg16-to-pg17-cutover-20270101T113834Z`, commit `d9fda6e`):** **FAIL-CLOSED TẠI `PG16_STOPPED_LOADING_PG17` · KHÔI PHỤC PG 16.15 + TOÀN BỘ CONSUMERS PASS (RPO=0)**
  - **Các bước đã PASS trước khi dừng:**
    - Bước 0–1 (preflight, compose diff, writer inventory, `databasus-verification-agent.service=active`, HTTP baseline LAN/VPS): **PASS**.
    - Bước 2 (quiesce 5 Swarm consumers + `pgbouncer` + `postgres-exporter`, stability gate 3 polls): **PASS** (`client_backends=0`, `tup_writes=2929080` delta=`0` trong suốt 3 polls dù `autovacuum` vẫn làm `xact_obs` dịch `263756323 → 263756325 → 263756330`; duration=`31s`).
    - Bước 3 (final quiesced logical export `RPO=0` + encrypted off-host Restic upload + remote content & SHA-256 readback trước khi dừng PG 16.15): **PASS** — `export=62s`, `size=267M`, `sha256sums_hash=f5701895701f77e80503f2f9f181a979375672e55ff3e0fb84c85e039ac00370`, **`snapshot_id=79e3ee9412270b15ab96d4edbf14de79aee6cc3036079258c3d3186d99bc6582`**, `upload=32s`, `remote_readback=34s` (content + SHA-256 PASS). Snapshot mã hóa bất biến này được giữ nguyên trên Google Drive cùng snapshot rehearsal `21b4c6cd…`.
    - Bước 4 (dừng PG 16.15 sạch, đóng băng `/ssd-data/infra/postgres/data` nguyên vẹn, kiểm tra verifier container check #3/#4): **PASS**.
  - **Chẩn đoán 2 lỗi gốc rễ:**
    1. **Lỗi init PG 17 `pg_hba.conf` (`ERROR: unexpected TCP trust rule remains in pg_hba.conf`):** chạy container loader `--network none` với `POSTGRES_HOST_AUTH_METHOD=trust` khiến `initdb` tạo 4 dòng TCP loopback `trust` (`127.0.0.1/32` và `::1/128` cho `all` và `replication`) ngoài dòng `host all all all trust`. Lệnh `sed` cũ chỉ đổi dòng `host all all all trust`, giữ nguyên 4 dòng loopback TCP `trust` nên bị chính guard fail-closed `! grep -Eq "^host.*trust$"` chặn đúng thiết kế (trước khi nạp `globals.sql` hay bất kỳ DB nào).
    2. **Lỗi auto-rollback (`could not find a network matching network mode pg-net: network pg-net not found`):** trên Pi5, `postgres` có `HostConfig.NetworkMode=pg-net` (`pg-net-anchor` chỉ chạy trên `vm100-prod`, không có task trên `rpivn`), còn `pgbouncer` có `HostConfig.NetworkMode=data-net` và gắn `pg-net` như mạng phụ. Khi cả `pgbouncer` và `postgres` đều dừng (`0` local container trên `pg-net`), lệnh `docker compose up -d --no-deps postgres pgbouncer postgres-exporter` (có mặt ở cả `rollback.sh` Bước 3 và `cutover.sh` Bước 5) tạo/khởi chạy `postgres` song song trước khi `pgbouncer` hoàn tất materialize `pg-net` cục bộ trên Pi5, làm `postgres` kẹt ở trạng thái `Created` với `NetworkID/EndpointID` rỗng. Failure receipt: `/ssd-data/infra/backup/receipts/pg16-to-pg17-cutover-20270101T113834Z.receipt.json` (SHA-256 `0b509e5d9bc9de25fc80d9eae489e192ebdaf3780e85de4a886fff5b0b406e3a`, `"recovery_ok": false`).
  - **Khôi phục production có kiểm soát (PG 16.15 nguyên vẹn, `RPO=0`):** sau khi `pgbouncer` đã chạy và materialize `pg-net` cục bộ (`10.0.30.43`, `Attachable=true`), xác minh `/ssd-data/infra/docker-compose.yml` đúng SHA-256 tiền nhiệm `5541cad6…` và mount `./postgres/data:/var/lib/postgresql/data`, chạy `docker compose -f /ssd-data/infra/docker-compose.yml up -d --no-deps --force-recreate postgres` → `PostgreSQL 16.15` lên `running (healthy)` (`PgNetIP=10.0.30.45`, `18/18` DBs), PgBouncer SCRAM SQL `16.15` PASS, `postgres-exporter` `pg_up 1`, sau đó scale lại 5 Swarm consumers về `1/1`. Toàn bộ LAN/VPS HTTP (`gitlab 200/200`, `registry-gitlab 401/404`, `registry 401/401`, admin routes `200`/TLS deny), `gitlabhq_production` (`34` backends), và `databasus-verification-agent.service=active` đã nghiệm thu PASS.
- **Mốc 2C — Bản vá `pg_hba.conf` + Thứ tự materialize `pg-net` (`homelab-ops` MR `!209`, commit `3518ca0ff1f953cb7b1f35b408a4cfbe049fa28e`):** **22/22 TESTS PASS · CHỜ CODEX REVIEW TRƯỚC KHI STAGE & RETRY**
  - **Thay đổi mã nguồn:**
    - `automation/scripts/postgres-upgrade/stage1-pg16-to-pg17-cutover.sh` (SHA-256 `58497704ef922df6d627a0567d74ad1a4739a7a2639c37b2070d04fdd7673748`): chuẩn hóa nguyên tử (`sed -E` → temp file `0600` → `mv`) mọi dòng `^host ... trust$` (`127.0.0.1/32`, `::1/128`, `all` cho `all`/`replication`) sang `scram-sha-256`, giữ `local ... trust` cho Unix socket healthcheck (`pg_isready -U admin -d homelab`), fail-closed với bất kỳ dòng `^host[^[:space:]]* ... trust` còn sót; bổ sung `start_pg_stack_ordered()` cho Bước 5 (`up -d --no-deps pgbouncer` → chờ `pgbouncer` có IP `pg-net` + `docker network inspect pg-net` `Attachable=true` & `Containers>=1` → `up -d --no-deps --force-recreate postgres` + kiểm IP `pg-net` → `up -d --no-deps postgres-exporter`) và retry có giới hạn (`5x2s`, fail-closed) cho kiểm tra SCRAM SQL qua `pgbouncer`.
    - `automation/scripts/postgres-upgrade/stage1-pg16-to-pg17-rollback.sh` (SHA-256 `d92843a9e58f886dc3fe9c66a519f39757f5a0fbdf6bbe0e0bc55528fda874d3`): áp dụng cùng `start_pg_stack_ordered()` + kiểm tra `pgbouncer` SCRAM SQL `16.15` có retry `5x2s` (fail-closed).
    - `automation/scripts/postgres-upgrade/compose_pg_swap.py` (không đổi, SHA-256 `82e076e454bba4462e91ce6f58078bea8ea116020ec42f9251131ce209cc7d0c`).
    - `automation/tests/test_pg17_cutover_scripts.py` (SHA-256 `378c95156af69c0bd2fa5d94329f54222540c1330af307761c4587283cf893b1`): nâng mock thực thi trực tiếp `sh -c` trên mẫu `pg_hba.conf` chuẩn của `pgvector/pgvector:pg17-bookworm` và mô phỏng đúng lỗi `network pg-net not found` nếu `postgres` khởi động trước khi `pgbouncer` materialize `pg-net`.
  - **Kết quả kiểm chứng sạch (không `|| true`):** `python3 -m unittest -v automation/tests/test_pg17_cutover_scripts.py && bash -n ...` → **`exit 0` (`22/22` tests PASS, `109.365s`)**; `bash ./automation/scripts/check-secrets.sh .` → **`exit 0` (`Tracked-file credential-pattern check passed.`)**.
  - **Điều kiện trước khi stage & retry Lần 3:** đã hoàn tất (lưu trữ bất biến `data-pg17` Lần 2 tại `/ssd-data/infra/postgres/data-pg17-failed-20270101T113834Z` [`0500`] + `/ssd-data/infra/backup/archives/data-pg17-failed-20270101T113834Z.tar.gz` [`0400`, SHA-256 `7d5b1483e1c6642fbc9e566c3ac62b330de53c8c36fd06e25931683e6a2b8f18`], receipt SHA-256 `c29f539a8d31734299e270ceda096b4900d3d9a4abf7046eb1354f8817368617`; stage `3518ca0` và `DRY_RUN=PASS` + `ROLLBACK_DRY_RUN=PASS`).
- **Mốc 2D — Live Cutover Chặng 1 Lần 3 (`pg16-to-pg17-cutover-20270101T120501Z`, commit `3518ca0`):** **FAIL-CLOSED TẠI `PG17_STARTED_PRE_TRAFFIC` · KHÔI PHỤC PG 16.15 + TOÀN BỘ CONSUMERS PASS (RPO=0)**
  - **Các bước đã PASS trước khi dừng:**
    - Bước 0–2 (preflight, writer inventory, stability gate 3 polls `client_backends=0`, `tup_writes=2929277` delta=`0`, `xact_obs` dịch `+7`, `29s`): **PASS**.
    - Bước 3 (final quiesced export `267M`, `62s`, `sha256sums_hash=727e6add75d803923af6c36f8e0724e28a7653d4727e872923c3b8ee2f78c515` + Restic off-host **`snapshot_id=f06e684093003516a442299aa7ace63645b14e163dcc2b01608bb6cae2c0a7f6`**, `upload=35s`, `remote_readback=33s` content + SHA-256 PASS): **PASS**.
    - Bước 4 (`pg_hba.conf` hardening + nạp sạch `/ssd-data/infra/postgres/data-pg17` từ bản tải ngược remote-verified, `load+analyze=118s`, `analyze=3s`; `/ssd-data/infra/postgres/data` PG 16.15 đóng băng nguyên vẹn): **PASS**.
    - Bước 5 compose swap (`5541cad6… → 81fadb53…`) và rollback khôi phục compose (`81fadb53… → 5541cad6…`): **PASS**.
  - **Nguyên nhân gốc rễ (`could not find a network matching network mode data-net: network data-net not found`):** sau ~4–5 phút `pgbouncer` và `postgres` đều dừng trong khi `0` container cục bộ khác trên Pi5 bám vào 3 external Swarm overlay (`data-net`, `pg-net`, `family-data-net`), Docker Engine trên Pi5 thu hồi thể hiện cục bộ của cả 3 overlay (`docker network inspect` trả `Peers=0`, `Containers=nil`; chỉ còn `homelab-net` có `Containers=6`). Cả Bước 5 (`cutover.sh`) lẫn Bước 3 (`rollback.sh`) gọi `docker compose up -d --no-deps pgbouncer` bị lỗi `network data-net not found`. Failure receipt: `/ssd-data/infra/backup/receipts/pg16-to-pg17-cutover-20270101T120501Z.receipt.json` (SHA-256 `ab7954a333847fa654b7887d63bd079639048dd8471aa01b683c4eb29865f43e`, `"verdict": "FAIL"`, `"recovery_ok": false`).
  - **Khôi phục production có kiểm soát (PG 16.15 nguyên vẹn, `RPO=0`):** tạo Swarm overlay anchor `pg-overlay-anchor-rpivn` (`node.hostname==rpivn`, `busybox:1.37@sha256:bdf57e52…`, gắn `data-net`, `pg-net`, `family-data-net`) → cả 3 overlay materialize cục bộ (`Containers=2`) → `docker compose up -d --no-deps --force-recreate pgbouncer` → `--force-recreate postgres` (`PG 16.15`, `/ssd-data/infra/postgres/data`, `PgNetIP=10.0.30.56`, `18/18` DBs) → `postgres-exporter` (`pg_up 1`) → scale 5 Swarm consumers về `1/1`. Nghiệm thu sau phục hồi: `PgBouncer` SCRAM SQL `16.15` PASS, `gitlabhq_production` `23` active backends, toàn bộ `6/6` Swarm services `1/1`, HTTP LAN/VPS (`gitlab 200/200`, `registry-gitlab 401/404`, `registry 401/401`, admin routes `200`/TLS deny) PASS, `databasus-verification-agent.service=active`, compose SHA `5541cad6…`. Không xóa `/ssd-data/infra/postgres/data-pg17` hay network nào.
- **Mốc 2E — Bản vá vòng đời Swarm Overlay Anchor (`homelab-ops` MR `!209`, commit `bbde51be2fc6b418175cf845f312586415658468`):** **25/25 TESTS PASS · CHẶNG 1 RETRY TẠM DỪNG THEO ƯU TIÊN MỚI CỦA OWNER**
  - **Thay đổi mã nguồn:**
    - `automation/scripts/postgres-upgrade/stage1-pg16-to-pg17-cutover.sh` (SHA-256 `95536eac26aba496866964f5a1117bc696b2ef7c94402486e78eab5f73f1320c`): thêm `check_required_overlays_preflight()` (Go template an toàn khi `.Containers` là `nil`), `ensure_pi5_overlays_materialized()` tự đảm bảo Swarm anchor `pg-overlay-anchor-rpivn` (pinned `busybox:1.37@sha256:bdf57e52…`, `node.hostname==rpivn`) materialize đủ `data-net`, `pg-net`, `family-data-net`, `homelab-net` **trước khi quiesce** và trong `start_pg_stack_ordered()` (`--force-recreate pgbouncer` kiểm đủ 3 IP overlay → `--force-recreate postgres` → `postgres-exporter`), allowlist có kiểm tra đúng digest ảnh trong `audit_potential_writers`, và tự dọn `pg-overlay-anchor-rpivn` sau khi Phase B/khôi phục PASS để bảo toàn topology Wave 1 D4a (`46` services / `25` overlays, zero drift).
    - `automation/scripts/postgres-upgrade/stage1-pg16-to-pg17-rollback.sh` (SHA-256 `17a3d31f58ec242e09463e41cb1db22ccfbf6c4c1d2e6f974c856efdeb01bc83`): áp dụng cùng `ensure_pi5_overlays_materialized()` + `start_pg_stack_ordered()` + `cleanup_pi5_overlay_anchor()` khi rollback PASS.
    - `automation/tests/test_pg17_cutover_scripts.py` (SHA-256 `54a41c98aa7ad9bb874550f3bb366c6073e919af996924c7953bbf866e8fcadc`): nâng mock thực thi kiểm soát `data-net`/`family-data-net`/`pg-net` `Containers=0`, bổ sung fault-injection tests cho overlay absent trước quiesce (fail-closed), standalone rollback khi cả 3 overlay absent, và từ chối anchor giả mạo ảnh không khớp digest.
    - `automation/scripts/postgres-upgrade/compose_pg_swap.py` (không đổi, SHA-256 `82e076e454bba4462e91ce6f58078bea8ea116020ec42f9251131ce209cc7d0c`).
  - **Kết quả kiểm chứng sạch (không `|| true`):** `python3 -m unittest -v automation/tests/test_pg17_cutover_scripts.py && bash -n ...` → **`exit 0` (`25/25` tests PASS, `134.690s`)**; `bash ./automation/scripts/check-secrets.sh .` → **`exit 0` (`Tracked-file credential-pattern check passed.`)**.
  - **Trạng thái lịch sử tại Mốc 2E, đã được thay thế bởi receipt live bên dưới:** lúc này owner tạm dừng retry PG 17 để ưu tiên Grafana / Keycloak / Infisical, và production còn chạy PG 16.15. Chặng 1 sau đó đã chạy và PASS trên PG 17.12; không dùng đoạn lịch sử này để quyết định cutover hoặc rollback hiện tại.
- **Mốc 3 — VM120 PVE Console Host Key + Operator SSH + Chặng 2 (`GitLab 18.11.14 → 19.2.11 → 19.5.11`):** *Chặng 1 đã PASS. Chặng 2 còn blocker cứng: Owner cần xác minh `SHA256:j7sBgIKPnZqtmCcBiomVMDF6LpMr1sMZ7OBfbWPvDN4` từ PVE console, chuẩn bị operator SSH VM120 hợp lệ, rồi mới có Codex GO.*
- **Mốc 4 — Rehearsal & Live Cutover Chặng 3 (`PG 17.12 → 18.7`):** *Blocked until Chặng 2 PASS + Chặng 3 Rehearsal PASS + Codex GO.*


## Stage 1 retry preparation — current 20-database baseline (2027-01-01)

Status: **NO-GO for execution**; preparation only. PG16.15 remains production.
Historical 18-database receipts above remain historical evidence and cannot approve the next retry.
Keycloak and Infisical now increase the non-template database baseline to **20**.

Before implementation, the retry decision is to preserve `bbde51b` overlay fixes and extend
both cutover and rollback to the current consumers. Quiesce includes Keycloak, Infisical app,
Redis and its dedicated PgBouncer; recovery restores exact saved replicas with pooler → Redis
→ app ordering. The isolated PG17 restore must match current source DB names, owners, roles,
extensions and table counts (including Infisical's current 811 tables, or verified source parity).
No engine change, `--execute`, app release or owner identity change is authorized in this step.

New scheduled-job contract (coordinated with Infisical reliability worker; not enrolled at note creation):
- VM100 units: `homelab-infisical-backup.timer/.service`, `homelab-infisical-health.timer/.service`,
  `homelab-infisical-certificate.timer/.service`.
- Pi inhibit marker: `/ssd-data/infra/backup/infisical-maintenance.inhibit`.
- VM100 lock: `/opt/apps/homelab-backup/infisical/state/job.lock`.
- Capture exact enabled/active state; preserve a pre-existing inhibit marker; inhibit and stop
  timers/services before quiesce; verify no backup helper/pg_dump remains. Restore only prior
  timer state after database and consumers recover. An interrupted in-flight backup must not
  be blindly restarted as if it were a timer.

Verification plan: current source inventory; archive unused Attempt3 PG17 data read-only with
hash/receipt while preserving PG16; new encrypted off-host snapshot plus full remote SHA
readback; isolated 20-DB restore rehearsal; fault-injection tests and unmasked secret scanner;
cutover/rollback dry-runs. HTTP gates include GitLab sign-in/registry, SSO discovery/JWKS and
public admin403, Infisical private authenticated secret read, Grafana health; SQL PgBouncer
SCRAM and exporter `pg_up`. Codex must issue a separate GO after reviewing the exact staged
script hashes and fresh receipts. Public docs are unaffected: these are internal maintenance
procedures, not a changed application interface.


### Retry preparation progress receipt

- Current read-only inventory confirms20DB; Keycloak101 tables, Infisical811 tables.
- Attempt3 stale18DB PG17 directory preserved as `/ssd-data/infra/postgres/data-pg17-attempt3-stale18-20270101T133052Z`, no-write recursively/top0500. Archive mode0400:
  `/ssd-data/infra/backup/archives/data-pg17-attempt3-stale18-20270101T133052Z.tar.gz`, SHA256 `7b383a2796a4d680e4aca994fa00a3f1030588491786aaa8d8510ad715317a31`.
  Secret-free receipt under `/ssd-data/infra/backup/receipts/attempt3-stale18-preservation-20270101T133052Z.json`. No container (including stopped) mounted this stale path; active PG16 mount checked separately and untouched.
- Fresh online20DB export272MiB, encrypted Restic snapshot `a2dd370af41dc38f167451be3ab77b9e5765926dd6abab525cfeea1aaa736aff`, full remote272MiB readback SHA verified. First isolated restore failed closed at final count because default `POSTGRES_USER=admin` implicitly created an extra `admin` DB (21 vs20); corrected explicit `POSTGRES_DB=postgres`, then retry isolated restore from the same verified readback. No production engine switch or writer pause occurred.
- Scheduler protocol refined after coordination: **no new Pi→VM100 credential, no timer-state mutation**. Pi exclusive inhibit marker is acknowledged via existing VM100→Pi forced status action. Fresh acknowledgement≤90s must match marker SHA, show VM boot ID, idle job lock and inactive backup/certificate services, with exact enabled/active timer metadata retained in the receipt. Marker blocks new jobs; existing work must finish before acknowledgement. Unknown/busy/stale status fails closed. Successful recovery removes only its owned marker, allowing prior timers to continue unchanged; existing foreign markers are preserved/refused.
- HTTPS baseline observed without insecureTLS: GitLab sign-in200LAN/200VPS; registry-gitlab401/404; SSO discovery/JWKS200/200; `/admin/`302/403; Infisical status200/privateTLSdeny; Grafana health200/privateTLSdeny. Authenticated Infisical synthetic secret read PASS with values withheld.
- New cutover dry-run PASS: zero unexpected writers, all four Pi overlay attachments materialized, exact current private secret-read probe hash checked. This is **not** final live GO: scheduler live acknowledgement and successful current20DB isolated restore receipt remain mandatory.


#### Current credential and consumer ownership (values excluded)

| Consumer | DB/role | Runtime reference / route | Maintenance responsibility |
|---|---|---|---|
| Keycloak26.8.4 | `keycloak` / `keycloak` | `keycloak_database_password_v1`; shared PgBouncer6432/session | quiesce/resume `identity_keycloak`; preserve SCRAM verifier in shared userlist |
| Infisical0.167.32 | `infisical` / `infisical` | `infisical_database_uri_v2`; TLS dedicated `infisical-db_pooler`; `infisical_db_scram_v1` and `infisical_db_tls_key_v1` | app→Redis→pooler pause; reverse dependency restore; no URI/key rotation during PG upgrade |
| GitLab18.11.14 | `gitlabhq_production` / `gitlab` | current config `gitlab_omnibus_keycloak_oidc_20270101_v1`; existing DB and OIDC secret references | preserve current ServiceSpec/config/secrets; only restore exact replica count |

Read-only authentication inventory:48 total roles,34 login roles, all34 SCRAM,
zero passwordless login roles. Authenticated shared PgBouncer reports16.15;
exporter `pg_up1`. Stale18DB snapshots cannot replace the fresh20DB restore proof.
The final secret-custody migration remains later work; maintenance does not copy
recovery secrets to CI, rotate credentials or widen machine identities.


### Current20 restore acceptance (PASS)

Receipt `/ssd-data/infra/backup/pg20-online-rehearsal-20270101T133523Z/receipt.json`
records successful retry run `pg20-online-rehearsal-20270101T134504Z` from encrypted
snapshot `a2dd370af41dc38f167451be3ab77b9e5765926dd6abab525cfeea1aaa736aff`.
Full remote SHA verification PASS, PG17.12, exactly20 DB, source table counts and
owners preserved; Keycloak101 tables, Infisical811. All source role privileges
match; exact additional predefined non-login `pg_maintain` is the only allowed
PG17 role delta. Dedicated metadata probe proved `source_only=[]`, and target-only
`pg_maintain|false|true|false|false|false|false|false|-1`; tests reject altered app
privileges or any other new role. Extensions differ only by intended vector0.8.3
→1.0.0 in `goclaw`/`homelab`. Source role baseline48 becomes49 with the predefined
role;34 login roles remain34. Disposable PG17 container/volume and local dump/readback
material removed after success; encrypted off-host snapshot retained.

First restore failed on implicit extra admin DB; second failed on overly strict
predefined-role equality; both were confined to disposable containers. The final
live loader must explicitly set `POSTGRES_DB=postgres`, enforce target count20 and
full role flags, so these findings cannot silently pass a production cutover.
This remains online/per-DB proof, not final quiesced RPO0 backup. A fresh RPO0
snapshot is mandatory inside the separately approved live execution.


#### Exact compatibility and rollback gate

Vector version movement is **not generic parity**: only `goclaw` and `homelab`
may change vector0.8.3→1.0.0; all other extension names/versions must match source
(except the previously declared GitLab amcheck addition in live PhaseA). The
existing full20DB receipt passes this exact gate. Same pinned PG17 image isolated
smoke created vector1.0.0 separately in both DB names and passed `vector_dims` and
L2-distance queries; receipt `/ssd-data/infra/backup/receipts/pg17-vector-smoke-20270101.json`.
The live PhaseA repeats vector queries before writers resume. This proves basic
type/operator operation, not every application query, embedding search quality
or ANN-index performance. Application-specific verification remains needed when
personal workloads are restored.

Once any writer resumes on PG17, PG16's preserved data is only the original
quiesce-time baseline. Automatic rollback is forbidden; on PhaseB failure freeze
all writers, retain the PG17 data, then explicitly export/reconcile delta or obtain
an owner-reviewed data-loss decision. A role/extension check is not permission to
discard post-cutover data.

Source implementation `homelab-ops` commit `f551739` (preserves predecessor
`bbde51b`) staged on Pi5 under `/home/dungxbuif/ops/`; dry-run PASS with9 consumers
at prior replica1 and complete HTTPS matrix. Source hashes:
- cutover `75700c5ac63605f86d8ae9b14dba02fb5eb8e9b6e09613def40ef85a0cc73b11`
- rollback `27f3e9a1a8e0793c747ff8125b63a29ca355f2efa8248d4d620525ae30e6f6a6`
- scheduler guard `70dc441e682bbe209a0c7b0efc96557ae6e3e40f3cfc802de190fb28ce8d4bc8`
- online rehearsal `93a69f36b4257407433246b960032e88bc268cad3e5029c794bd3c70cd5132b1`

Validation: full mocked cutover/rollback+lease suite30/30PASS235.657s; after final
count20/roleflags/vector controls, targeted happy-path and pre-traffic rollback
fault-injection2/2PASS53.193s; separate exactrole/extension and lease unit6/6PASS.
Shell syntax and unmasked tracked-file secret scanner PASS. No `--execute` or
production PG engine change occurred in this preparation.


### Scheduler lease proof and final preparation disposition

Live scheduler lease proof PASS: receipt
`/ssd-data/infra/backup/receipts/pg17-scheduler-prep-20270101.json` and `.ack.json`.
Acknowledgement timestamp1798811514.212467 matches exclusive marker SHA
`60f59966eb536921020ed3272b5b7dad482c9190658a386575d835e9e732cad2`;
VM boot ID`bb0930df-525b-4c78-8cb8-ee425cf39ce9`, job lock idle, backup/certificate
services inactive, all3 timers active/enabled. Owned marker released immediately
following the proof. No app/DB was stopped, no timer states changed. Final staged
hashes match source commit `f551739` exactly. Both dry-runs PASS.

**Disposition: preparation PASS; execution still NOT AUTHORIZED until separate
Codex GO.** At actual execution, acquire a new lease/fresh ack, capture exact
current replicas, repeat writer-zero stability and create a new encrypted final
quiesced RPO0 snapshot/readback; the online rehearsal is not that final snapshot.
No new owner action or credential grant is required for this preparation.

### 2027-01-02 canonical identity probe correction — live cutover HOLD

Before implementation: the staged Stage1 dry-run still probes
`sso.dungxbuif.com/realms/homelab`, which now returns HTTP `301` on LAN and
VPS. Its Phase B gate demands `200` there after writers resume. The live
Keycloak issuer is `https://identity.dungxbuif.com/realms/dungxbuif`; direct
read-only Pi5 probes returned `200/200` (LAN/VPS) for its discovery and JWKS,
and `302/403` for `/admin/`. The rollback script also uses the old paths.
This is a live cutover blocker despite the existing dry-run PASS.

Intended change: update only the cutover and rollback HTTP targets and test
fixtures to the canonical identity host/realm, preserving the private admin
deny gate. Fail closed in preflight if any canonical discovery, JWKS or admin
route has the wrong LAN/VPS code. Require a regression that rejects a `301` and
passes on the exact current HTTP matrix. Rerun the focused tests with GNU
coreutils, shell syntax checks, staged SHA comparison and Pi5 dry-run before
issuing any separate execution GO. The PG16 engine and all data stay untouched
during this correction. Public app docs are unchanged because login behavior
does not change.

Correction verified: [ops !243](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/243)
merged into the Stage1 feature branch. The cutover script now rejects an
identity redirect before downtime and checks the canonical host during Phase B;
rollback checks the same discovery and JWKS. Full mock fault-injection suite
`33/33` passed with GNU coreutils; targeted preflight redirect, successful
cutover and standalone rollback `3/3` passed; shell syntax and tracked-secret
scan passed. Staged Pi5 script SHA-256 values are `57831cc05eefbbfb5bdff2dd861ca437415cf20ca9637676024a4cfd24b04f1e`
(cutover) and `606fdb05613cc9cc8fd6ed91c45bda1021c7c7935463f73e2784271c3a9aa1b8`
(rollback), both matching GitLab feature source. Pi5 dry-run after staging
passed: 20 DB, zero unexpected writers, four local overlays, nine consumers at
replica 1, private Infisical read, canonical identity `200/200` discovery/JWKS
and admin `302/403`. No production engine change occurred. The separate live
execution GO still requires a fresh preflight and final quiesced encrypted
RPO0 export with full remote readback inside the cutover.

### 2027-01-02 Stage1 live cutover — PASS

The authorized run `pg16-to-pg17-cutover-20270101T190553Z` completed at
`2027-01-01T19:33:31Z` (02:33 ICT) with
`STAGE1_LIVE_CUTOVER=PASS`. Its secret-free receipt is
`/ssd-data/infra/backup/receipts/pg16-to-pg17-cutover-20270101T190553Z.receipt.json`
(SHA-256 `a8c521a501d5f7e5da7fbb418c685112eea75b7a52882572517b11715b75d007`).

- Final quiesce proved zero write delta for 84 seconds. The new 20-database
  export took 66 seconds and was uploaded as encrypted off-host Restic
  snapshot `d73d703393b34eeffcfba5ff539f469b92c1f4f061c2abccc3a41386f682d21f`.
  Full remote readback and SHA check passed. The PG16 data directory was
  cleanly stopped and preserved at `/ssd-data/infra/postgres/data`.
- PG17.12 loaded into `/ssd-data/infra/postgres/data-pg17`; Phase A passed
  20-database parity, roles, extensions (`amcheck 1.4` in GitLab,
  `vector 1.0.0` in `goclaw` and `homelab`), PgBouncer SCRAM SQL and exporter.
  Independent post-run SQL returned server `17.12` and 20 non-template DBs.
- Phase B restored all nine saved consumers to `1/1`: GitLab, db-management
  API/worker, CloudBeaver, Databasus, Infisical pooler/Redis/server and
  Keycloak. Infisical authenticated private read passed. Identity discovery
  and JWKS were `200/200` LAN/VPS; admin was `302/403`; GitLab sign-in was
  `200/200`. Private service routes remained denied at the VPS baseline.
- The scheduler inhibit marker and temporary Swarm overlay anchor were
  absent after completion; the Databasus verifier remained in its recorded
  passive mode. Total cutover time was 1,655 seconds, including Swarm service
  stability windows. Sensitive local export/readback directories were removed
  by the success path.

One live recovery was necessary: the script initially scaled
`db-management-api` before `db-management-worker`. API readiness returned 503
because its worker heartbeat was absent. The operator restored the worker to
its saved replica count of one, after which API returned 200 and the cutover
continued to PASS. [Ops !244](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/merge_requests/244)
merged the corrected dependency order and a regression test into `main`.
The running process used the previous script plus this recorded intervention.

**Next gate:** Stage2 remains pending. Verify VM120 SSH host key through a
trusted PVE console and prove the scoped pre-upgrade recovery set before
changing its image. Operator SSH, `gitlab:check`, `amcheck` and the current
background-migration count have passed read-only preflight. PG18.7 remains
blocked until GitLab 19 is accepted.

### 2027-01-02 Stage2 read-only preflight — partial PASS, cutover HOLD

Operator SSH to VM120 `10.10.0.33` succeeded as `ubuntu` using the existing
`id_homelab_k8s` private key, a separate pinned host-key file and
`StrictHostKeyChecking=yes`; `sudo -n true` passed. The presented ED25519
fingerprint matches the earlier Swarm manager observation
`SHA256:j7sBgIKPnZqtmCcBiomVMDF6LpMr1sMZ7OBfbWPvDN4`. This is **not** an
independent PVE console attestation; do not edit the normal `known_hosts` or
start Stage2 until that gate is met.

Read-only checks on the running `gitlab/gitlab-ce:18.11.14-ce.0` container:

- `gitlab-rake gitlab:check SANITIZE=true` exited `0`; GitLab Shell, Gitaly,
  Sidekiq, Redis, project namespaces, storage and migrations passed.
- `gitlab-rails runner` trả danh sách repository storage đúng một mục:
  `default`. Docker mount của service đang chạy là
  `/opt/apps/gitlab/config → /etc/gitlab`,
  `/opt/apps/gitlab/data → /var/opt/gitlab`,
  `/opt/apps/gitlab/logs → /var/log/gitlab`; `du -sh` lần lượt là `216K`,
  `7.7G`, `1.7G`. Cả ba nằm trên filesystem `/`, còn `61G` trống. Bản copy
  config/data cùng VM120 có đủ headroom hiện tại cho rollback tại chỗ nhưng
  không thay thế bản backup mã hóa ngoài máy hoặc receipt restore cô lập.
- On live Pi5 PostgreSQL `17.12`, `gitlabhq_production` has extension
  `amcheck|1.4`; `SELECT count(*) FROM batched_background_migrations` returned
  `0`. This confirms the pre-upgrade query result, not post-upgrade completion.
- VM120 `/` has 61 GiB free of 97 GiB. The installed native backup producer
  and sweep tools have SHA-256
  `3325714308d87ed1482fb2fdd0f811c5c21dfa15b575f9a924ce2cb678d9b732`
  and `e0730cbd0d0f848f0bfa929b1a25ef5a27d035ae06d6869619b1e7d8490f9b43`,
  exactly matching recovered `homelab-ops` source. Both daily timers are
  active. The latest producer run started `2027-01-01 02:05:15 UTC`, exited
  with status `0`, and recorded local set `20270101T020515Z`; the separate
  sweep also exited `0`. A read-only Drive check found `COMPLETE` with that
  run ID and the expected four payload/manifest/checksum filenames. An earlier
  [full ciphertext stream readback](2027-01-01-gitlab-drive-20270101T020515Z-ciphertext-readback.md)
  matched all stored SHA-256 digests. No secret environment values were printed.

The scheduled set is evidence of a recent producer and ciphertext-integrity
checked recovery point; this preflight did **not** decrypt it, restore it, or prove the scoped pre-upgrade
PG17 database/config/data rollback set. Before changing the GitLab image,
finish PVE console fingerprint verification, create and verify the declared
pre-upgrade recovery set (including GitLab config/secrets under encryption),
then issue a separate Codex GO. No backup timer, Drive object, GitLab image,
database or credential was changed in this preflight.
