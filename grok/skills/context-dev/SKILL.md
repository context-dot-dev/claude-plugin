---
name: context-dev
description: Use Context.dev for document parsing, brand data, website monitoring, and the user's Context.dev account. Use when the user wants to turn a PDF, Office file, spreadsheet, or image into Markdown, get a company's logo, colors, fonts, or style guide, watch a page or topic for changes over time, check Context.dev credits or usage, or debug a Context.dev API request from its logs. For web search use context-search, for reading pages use context-scrape, and for companies and people use context-leads.
license: MIT
metadata:
  author: Context.dev
---

# Other Context.dev tools

Use the `context` MCP server's tools. Read a tool's descriptor before its first call so the arguments match its schema.

## Choose the tool

- **A local file to Markdown:** `parse-document`, with the file's bytes. For a PDF, `includeNumberedPages` starts each page with a `<!-- page N -->` marker. For a file at a URL, use `web-scrape` instead.
- **A company's visual brand by domain:** `get-brand`. For raw structured brand data, or a lookup by name, email, ticker, or ISIN, use `brand-retrieve-unified`. For a site's design system and fonts, use `web-styleguide`.
- **Watching for changes:** the monitor tools (`create-monitor`, `list-monitors`, `get-monitor`, `update-monitor`, `run-monitor-now`, `list-monitor-changes`). A monitor watches a page, a sitemap, extracted fields, or a search query on a schedule. Monitors cost credits on every check, so confirm the target, the schedule, and what counts as a change before creating or changing one.
- **Account:** `get-usage` for the credit balance and next refill, and `get-usage-history` for usage over time.
- **Debugging a request:** `list-logs` to find recent Context.dev API requests, and `get-log` for one request's input, response, timing, credits, and error.

## Rules

1. Creating, changing, running, or deleting monitors, batches, webhooks, and access policies changes the user's account. Do it only when the user asked, and confirm before deleting anything.
2. If the `context` server is not connected or returns an authentication error, tell the user to open `/mcps`, select `context`, and press `i` to sign in. Never ask the user to paste an API key into the chat.
3. On `USAGE_EXCEEDED`, stop and tell the user what the error says about their balance. Do not retry.
4. Report an unexpected error or a wrong result once with `submit-feedback`, including the `request_id`.
