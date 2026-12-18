# Context.dev for Claude

Find a source, read the relevant passage, and cite it. The [Context.dev](https://www.context.dev) plugin pairs a Claude skill with the standard MCP server at `https://mcp.context.dev/mcp`.

## Connect

Install **Context.dev** from Claude’s plugin directory. Follow the Context.dev sign-in prompt and review the requested permissions. In Claude Code, open `/mcp` and select `context` to sign in. You don’t need to paste an API key into chat or add a second server.

Start a new chat and ask **“How many Context.dev credits do I have left?”** This checks the connection without spending credits. Research calls can use workspace credits.

## Try it

- **Verify a fact:** “Find SQLite’s default host parameter limit before and after 3.32.0. Quote the relevant line and cite sqlite.org.”
- **Compare pages:** “Find the pricing and plan limits on context.dev. Return JSON with plan, price, billing interval and source URL. Leave unpublished prices null.”
- **Find papers:** “Find three papers on retrieval evaluation published since January 2025. Link each paper and explain what it measures.”

## What’s included

| Tool | When to use it |
| --- | --- |
| `search` | Find web pages, news, papers, companies or professionals. |
| `map` | Find relevant URLs on a known domain. |
| `scrape` | Read public pages, extract JSON or capture a screenshot. |
| `answer` | Get a researched answer with citations. |
| `enrich` | Look up a professional using a supplied email, profile URL or identifying details. |
| `usage` | Check remaining credits, limits and usage history for free. |
| `feedback` | Send an issue or feature request to Context.dev after you approve the report. |

Standard sign-in requests `api.read` and `api.feedback`. Read-only connections have six tools without `feedback`. Some direct clients show only `search` and `scrape` before sign-in.

## Upgrading from v1

Update the plugin, refresh the tool list and start a new conversation. If you see `MCP_UPGRADE_REQUIRED`, reconnect Context.dev and [update saved tool filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection). The plugin uses the standard URL without a Claude-specific profile.

## Test the directory package

```sh
git clone --branch release/claude-directory --single-branch https://github.com/context-dot-dev/claude-plugin.git
claude plugin validate --strict ./claude-plugin
claude --plugin-dir ./claude-plugin
```

The directory tracks the root of `release/claude-directory`. Increment the version in `.claude-plugin/plugin.json` for each release. Keep the [Grok Build plugin](https://github.com/context-dot-dev/claude-plugin/tree/main/grok) on `main`, outside this package.

## People data

The people tools return professional information, including work emails, collected from public sources and licensed data providers under our legitimate interest in providing business data. To have your information removed, email [privacy@context.dev](mailto:privacy@context.dev); see our [privacy policy](https://www.context.dev/privacy).

## Links

- [Context.dev documentation](https://docs.context.dev)
- [Context.dev API reference](https://docs.context.dev/llms.txt)
- [Support](mailto:support@context.dev)

## License

MIT. See [LICENSE](LICENSE).
