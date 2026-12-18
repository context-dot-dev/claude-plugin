---
name: context-leads
description: Find companies or professionals, look up supplied work emails and research a company's current news with Context.dev.
license: MIT
metadata:
  author: Context.dev
---

# Research companies and people

Sign in for the specialized indexes.

- Companies by market or location. Use `search` with `{"query":"solar startups in California","index":"companies"}`.
- Professionals by role or employer. Use `search` with `{"query":"VPs of sales at solar companies in California","index":"people"}`.
- A specific work email provided for lookup. Call `enrich` with `email`. For an explicit profile URL use `social_urls`. A name lookup requires company, education or location. Preserve the original rows when handling several requested lookups. Explain call volume before a large job.
- A company domain and its visual assets. Call `brand` with `domain`.
- Recent coverage. Call `search` with `index` set to `news` and include the company in `query`.

Verify hard criteria from the returned evidence. Only choose `mode: "ultra"` on people or company searches if requested and the cost is acceptable. To continue, reuse the same query and index with `next_cursor` as `cursor`.

Use professional information only for the user's stated purpose. Cite sources, retain uncertainty, mark missing matches and never infer email addresses or invent details.

Use the tools listed on the `context` server. For authentication, open `/mcps`, select `context` and press `i`. On `MCP_UPGRADE_REQUIRED`, stop the old call, refresh the list or reconnect and start a new session. Never request credentials in chat.
