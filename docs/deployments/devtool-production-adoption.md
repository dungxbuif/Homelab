# Devtool production adoption

Devtool is the source project for the Whiteboard service at `https://whiteboard.dungxbuif.com`. The first protected GitOps receipt adopts the five existing Compose roles as single-replica Swarm services on VM100. It preserves the frontend alias used by Pi5, PostgreSQL on `pg-net`, the existing RustFS bucket on `s3-net`, and the `whiteboard_mcp-audit` volume.

The production promotion manifest records the exact source ref and four immutable image references. The protected ops receipt validates them and starts the VM100 job for Devtool alone. Before the Compose cutover, the job requires an isolated candidate rehearsal, covers backups and restoration, and confirms the expected database schema. Migration 29 is already applied. A fresh migration must be explicitly declared and safe with the previous runtime. Production checks verify all five tasks and the Whiteboard endpoint, API denial, MCP challenge, and data state. On failure the job restores the original container and startup state or previous effective Swarm service specs.

See the Devtool source repository's `docs/work/verification/2026-11-19-production-gitops.md` for the detailed design and release evidence.

Preflight recorded an invalid legacy application S3 signature. The backend
uses a dedicated Whiteboard service account with access to
`whiteboard/workspaces/*`. Keep the shared VM100 backup credential confined
to the read-only backup adapter. The original Compose spec and credentials
remain in the private backup and can be restored if adoption fails.

The backend signs client capabilities at the existing HTTPS RustFS origin
`https://storage.dungxbuif.com`. The backup helper accesses the same bucket
through `http://rustfs:9000` on `s3-net`. The export remains available to
operators at the private path recorded in the release receipt.

The ops source tag check uses an isolated Git process with an ephemeral
askpass helper. Verify both credential variables are present and keep this
process separate from the ops checkout's Git authentication. The
`devtool-prod-0.0.2` receipt reached the VM100 validation job, but its
source-repository Git command failed under the job checkout configuration.
An independently isolated check with the same scoped credential resolved the
expected annotated tag and peeled source commit.

## Verified delivery — prod-0.0.3

Source commit `8138b57eaecebb9d3830416805a2f0831cd7a47d` passed the exact
main guard, build, smoke and promotion in
[app pipeline 116](https://gitlab.dungxbuif.com/homelab/devtool/-/pipelines/116).
Automated receipt `devtool-prod-0.0.3` points to ops commit
`8f697bb9db5d143691ce381fc2eca09637552a89`.
[Ops pipeline 117](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/pipelines/117)
passed only the Devtool validate, deploy and verify jobs.

All five pinned Swarm tasks are healthy at one replica on VM100.
The release verified existing database rows, clean unchanged schema 29,
scoped RustFS access, restored data backups and real MCP SVG rendering.
The public health and SPA returned HTTP 200, collaboration upgraded to
WebSocket, the API and MCP authenticated routes returned HTTP 401 to
anonymous requests, and the private route returned HTTP 404.
The original Compose containers are retained stopped, with the startup
unit disabled. The private backup, original configuration fingerprint,
exact live image digests and task IDs are in the
[redacted verification artifact](https://gitlab.dungxbuif.com/homelab/homelab-ops/-/jobs/352/artifacts/file/release-receipts/devtool.json).
