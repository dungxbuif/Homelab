# Services

Internal docs for platform and third-party services we run but do not develop, plus RelayHub/CouchLoom operator references.

## Services

- [CloudBeaver](/docs/services/cloudbeaver.md) — CloudBeaver web DB client in the db-management stack on VM110, LAN-only at cloudbeaver.dungxbuif.com
- [CouchLoom on VM100](/docs/services/couchloom.md) — Private MCP and local semantic index over the Obsidian CouchDB vault
- [Databasus](/docs/services/databasus.md) — Databasus runtime, verification agent, Drive storage, admin access and credential mapping
- [GitLab on VM100](/docs/services/gitlab.md) — GitLab CE runtime, temporary VPS routes, registry trial, backup boundary and rollback
- [Knowledge Hub Search](/docs/services/knowledge-hub-search.md) — Private SearXNG JSON search backend for n8n and CouchLoom on the knowledge-hub-net overlay; Compose on VM100
- [KubeKosh](/docs/services/kubekosh.md) — KubeKosh privileged K3s training lab, manual Compose on VM100, LAN-only at kubekosh.dungxbuif.com
- [n8n](/docs/services/n8n.md) — n8n workflow automation with external task runners, Swarm services on VM100 at n8n.dungxbuif.com
- [NetBird](/docs/services/netbird.md) — Self-hosted NetBird management server and dashboard (stack netbird) on VM100; relay/STUN on the VPS
- [OpenClaw](/docs/services/openclaw.md) — OpenClaw AI agent gateway (Telegram bot), locally built image as a Swarm service on VM100 at openclaw.dungxbuif.com
- [relayhub-internals](/docs/services/relayhub-internals.md) — 
- [relayhub-product-docs](/docs/services/relayhub-product-docs.md) — 
- [Semaphore](/docs/services/semaphore.md) — Semaphore UI (Ansible runner) on the Pi5 with a remote runner on VM100; retiring in IaC plan P1
- [Stirling PDF](/docs/services/stirling-pdf.md) — Stirling PDF toolkit, Swarm service on VM100 at stirling.dungxbuif.com
- [LocalStack](localstack.md) — AWS emulator for SAA-C03 labs, VM100 LAN `10.10.0.31:4566` (lab)
- [Exam Desk](exam-desk.md) — PSI-like XFCE desktop for CKAD mocks, VM100 LAN (lab)
