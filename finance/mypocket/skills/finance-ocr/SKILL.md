---
name: finance-ocr
description: Use when the finance owner supplies a receipt, image or PDF requiring text extraction before reviewing MyPocket transactions.
metadata: {"openclaw":{"primaryEnv":"FINANCE_OCR_API_KEY","requires":{"env":["FINANCE_OCR_API_KEY"]}}}
---

# Finance OCR

Use the existing OCR server at the configured `FINANCE_OCR_MCP_URL`. OpenClaw
resolves `FINANCE_OCR_API_KEY` through `skills.entries.finance-ocr.apiKey` and
the MCP Authorization header environment reference; never print its value.

Read `references/ocr/docs/api/MCP_INTEGRATION.md` and the live tool schema before
submission. OCR's MCP tools are `submit_ocr_document`, `submit_ocr_batch` and
`get_ocr_document`. Submit JSON with exactly one `input.base64` or `input.url`;
local Telegram attachments need Base64 or an OCR-owned presigned upload. Do not
use multipart or a token-bearing Telegram URL. Current Base64 decoded ceiling
is 25 MiB; account quotas and service limits remain authoritative.

Submission returns server-created document IDs. Persist each ID against the
source Telegram file/message and original file order. Poll only known IDs while
queued/processing, respecting server retry guidance. Submission idempotency is
not implemented, so an ambiguous timeout must not trigger blind resubmission.

Preserve complete text/page evidence before `resultExpiresAt`. Empty completed
text differs from failed extraction; expired results cannot be treated as fresh
evidence. Vision blocks/coordinates/confidence are observations, not guaranteed
financial rows or calibrated accuracy. Use `OCR_RESPONSE.md` for exact semantics.

Return extracted evidence to the `mypocket-finance` review workflow. OCR output
never authorizes writes. User confirmation must bind an exact draft revision.
