---
name: context-dev
description: Look up a brand by domain, check Context.dev account usage or diagnose a connection problem in Grok Build.
license: MIT
metadata:
  author: Context.dev
---

# Brand and account lookups

- To find logos or colors, call `brand` with a bare domain such as `{"domain":"linear.app"}`. Return available assets and distinguish detected colors from official guidelines. If a name is ambiguous, use the `context-leads` skill to identify the company first.
- To check the account, call `usage` with `{}` for the balance and next refill or `{"since":"7d","by":"endpoint"}` for history. These checks cost no credits.
- If a call returns `USAGE_EXCEEDED`, explain the balance and wait for available credits. On a rate limit, respect the retry delay. Preserve the request ID for support.
- The hosted tools are read-only. Use the dashboard or API for recurring monitors, batch jobs and request logs.

The plugin requests the extended profile. If you only see `search` and `scrape`, sign in and refresh the tools.

Use the tools listed on the `context` server. For authentication, open `/mcps`, select `context` and press `i`. On `MCP_UPGRADE_REQUIRED`, stop the old call, refresh the list or reconnect and start a new session. Never request credentials in chat.
