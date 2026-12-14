# Context.dev for Claude

The official [Context.dev](https://context.dev) plugin for Claude. Search and research the live web, scrape and crawl sites, extract structured data, parse documents, find companies and people, retrieve brand intelligence, inspect account usage and API request logs, monitor website changes, and run large asynchronous batches.

## Install

Install **Context.dev** from Claude's plugin directory, then authenticate when Claude opens the Context.dev OAuth flow. No API key needs to be copied into Claude.

For local development, use a checkout of the `release/claude-directory` branch. Follow the [Claude Code plugin testing instructions](https://code.claude.com/docs/en/plugins/publish#prepare-your-plugin-for-release) to validate the checkout and load it for a single session.

In Claude Code, open `/mcp`, approve the `context` server, and complete the Context.dev OAuth flow in your browser. Then run one of the prompts below. Claude should call a `context` MCP tool and return a sourced result. Loading the plugin with `--plugin-dir` keeps the test isolated to that session.

## Try it

Ask Claude:

```text
Use Context.dev to find Stripe's latest official product announcements. Include the most relevant passage and source URL for each result.
```

```text
Use Context.dev to extract every pricing plan from https://www.context.dev/pricing as structured JSON.
```

```text
Use Context.dev to retrieve the brand profile for linear.app, including its logo, colors, fonts, and social profiles.
```

## Included

- The production Context.dev MCP server with 51 tools at `https://mcp.context.dev/mcp?profile=claude`
- OAuth authentication through Context.dev
- Guidance that routes each request to the smallest suitable Context.dev tool
- Search, sourced answers, news, scraping, crawling, extraction, parsing, brand, company, people, screenshot, usage, request-log, monitor, webhook, feedback, and batch workflows

## Releases

This branch contains only the Claude plugin. The existing Anthropic directory listing must track `release/claude-directory` with the plugin folder set to the repository root. Future Claude releases belong on this branch and must increment the manifest version.

The [Grok Build plugin](https://github.com/context-dot-dev/claude-plugin/tree/main/grok) remains on `main`. Keep its files outside this Claude release branch so the directory scans only Claude components.

## People data

The people tools return professional information, including work emails, collected from public sources and licensed data providers under our legitimate interest in providing business data. To have your information removed, email [privacy@context.dev](mailto:privacy@context.dev); see our [privacy policy](https://www.context.dev/privacy).

## Links

- [Context.dev documentation](https://docs.context.dev)
- [Context.dev API reference](https://docs.context.dev/llms.txt)
- [Support](mailto:support@context.dev)

## License

MIT — see [LICENSE](LICENSE).
