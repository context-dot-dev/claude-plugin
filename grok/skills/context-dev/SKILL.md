---
name: context-dev
description: Looks up a brand by domain, checks usage and manages Context.dev jobs. Use when checking a connection, inspecting batches or scheduling monitors in Grok Build.
license: MIT
metadata:
  author: Context.dev
---

# Brand, account and job tools

- To find logos or colors, call `brand` with a bare domain such as `{"domain":"linear.app"}`. Return available assets and distinguish detected colors from official guidelines. If a name is ambiguous, use the `context-leads` skill to identify the company first.
- To check the account, call `usage` with `{}` for the balance and next refill or `{"since":"7d","by":"endpoint"}` for history. These checks cost no credits.
- If a call returns `USAGE_EXCEEDED`, explain the balance and wait for available credits. On a rate limit, respect the retry delay. Preserve the request ID for support.
- Inspect individual requests with `logs`. Check delivery history with `webhooks`. Never send feedback, replay a webhook or run interactive browser steps on the bundled connection.
- On a user-configured write connection require approval for `feedback`, `retry_webhook` and `interact`. Review the note and request ID or public URL before submitting a problem report. Leave out secrets and personal details. Keep the receipt and never resubmit automatically.
- Inspect async jobs with `batch` and recurring checks with `monitor`. The bundled connection is read-only. Never change its permissions. Only use `manage_batch` or `manage_monitor` on a user-configured write connection for an explicitly approved action. Confirm the target, costs and schedule first. Keep the `idempotency_key` with the exact batch payload. On `OUTCOME_UNKNOWN` check existing work before taking any further action. See [job examples](https://docs.context.dev/install-mcp#batches-and-monitors).

The plugin requests the extended profile. If you only see `search` and `scrape`, sign in and refresh the tools.

Use the tools listed on the `context` server. For authentication, open `/mcps`, select `context` and press `i`. On `MCP_UPGRADE_REQUIRED`, stop the old call, refresh the list or reconnect and start a new session. Never request credentials in chat.
