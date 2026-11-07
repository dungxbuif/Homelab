# Finance context index

Read this index on a new session and after compaction. Context is imported once
at installation and can be refreshed; the model does not permanently memorize
the vault. Load detailed references on demand.

| Need | Reference |
| --- | --- |
| User preferences | `USER.md`, `memory/LEARNINGS.md` |
| Task workflow | `skills/mypocket-finance/SKILL.md` |
| MCP connection, writes, retry, async recovery | `references/mypocket/docs/ai/mcp-api-parity.md` |
| Complete API families and business semantics | `references/mypocket/docs/architecture/API.md` |
| Request/response shapes | `references/mypocket/backend/docs/swagger.json` and live `tools/list` |
| MCP exact operation definitions | `references/mypocket/backend/internal/controller/http/mcp_operation_catalog.go` |
| Existing MyPocket Assistant prompts | `references/mypocket/backend/internal/usecase/ai_advisor_context.go` |
| Existing MyPocket Assistant tool behavior | `references/mypocket/docs/architecture/AI_ADVISOR_TOOLS.md` |
| Authentication/key lifecycle | `references/mypocket/docs/architecture/AUTH_API.md`, `docs/guides/api-keys.md` under the same source root |
| Ledger/versions/receipts | `references/mypocket/docs/guides/transactions.md`, `offline-sync-api.md` |
| Budgets/recurrence/reporting | `references/mypocket/docs/guides/budget-report-api.md`, `budget-recurrence-api.md`, `savings-report-api.md` |
| Portfolio | `references/mypocket/docs/guides/portfolio-ios.md` |
| MyPocket built-in AI entry/Assistant | `references/mypocket/docs/guides/ai-entry.md`, `finance-assistant-ios.md` |
| OCR tools and exact resource lifecycle | `references/ocr/docs/api/MCP_INTEGRATION.md` |
| OCR confidence/page/coordinate semantics | `references/ocr/docs/api/OCR_RESPONSE.md` |
| Context freshness and source commits | `references/source-manifest.json` |

MyPocket functions cover account/key/device management; wallets; categories and
status/wallet mappings; income/expense/adjustment/transfer and attachments;
budgets and series; jars/month allocations and notes; recurring transactions;
credit purchase/payment/statement; travel; portfolio assets/prices/units/source
binding/trades/corrections; savings/insider/monthly/saved analyses; notifications;
feedback; AI entry; advisor messages/runs/entries/proposals; sync capabilities.

All current owner operations are intended to be available. The live MCP catalog
is authoritative for deployed names/input schemas. If deployment discovery
differs from imported source, record the mismatch and avoid inventing calls.
