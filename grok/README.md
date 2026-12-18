# Context.dev for Grok Build

The official [Context.dev](https://context.dev) plugin for [Grok Build](https://docs.x.ai/build/overview) connects to the extended Context.dev MCP profile. Use it for current sources, structured page reads, site research, companies and people.

## Install

1. In Grok Build, open `/marketplace`, find **context-dev**, and press `i` to install it. From a shell:

   ```bash
   grok plugin install context-dev
   ```

2. Open `/mcps`, select **context**, and press `i` to sign in. Your browser opens the Context.dev sign-in page, and no API key needs to be pasted.

3. When `context` shows as ready, ask Grok anything that needs the web.

To try the plugin from a local checkout:

```bash
git clone https://github.com/context-dot-dev/claude-plugin.git
grok plugin validate ./claude-plugin/grok
grok plugin install ./claude-plugin/grok --trust
```

## Try it

```text
Find the latest funding news for Ramp and cite the sources.
```

```text
Find companies working on commercial solar installations in Ontario. Include source URLs and flag uncertain matches.
```

```text
Extract every pricing plan from https://www.context.dev/pricing as JSON.
```

## Skills

| Skill | Use it for |
| --- | --- |
| `context-search` | `search` for sources, reporting and papers, `answer` for sourced research |
| `context-scrape` | `scrape` to read pages, `map` for URLs and `crawl` for linked pages |
| `context-leads` | `search` for companies or professionals, `enrich` for one supplied professional identity |
| `context-dev` | `brand` for assets by domain, `usage` for credits and history |

For posts on X, use `x_search`. Inspect work with `batch` or `monitor`. Use `logs` to diagnose a request and `webhooks` to check delivery history. The bundled connection blocks writes. To opt into `manage_batch`, `manage_monitor`, `feedback`, `retry_webhook` and `interact`, use a manual connection at `https://mcp.context.dev/mcp?profile=full&auth=required` with `api.read` and `api.write` instead of the bundled server. Review every change before it runs. See [job examples](https://docs.context.dev/install-mcp#batches-and-monitors).

## Upgrading

If you receive `MCP_UPGRADE_REQUIRED`, update the plugin, refresh the tool list or reconnect Context and open a new session. Check [saved filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection). Before sign-in, direct clients may only list `search` and `scrape`. After sign-in, check `usage` for free. The bundled connection includes request logs and webhook delivery history. It blocks changes even with a previously granted write token.

## Network and credentials

- **Endpoint:** the plugin's only network connection is the hosted MCP server at `https://mcp.context.dev/mcp?profile=full&read_only=true`, declared in `.mcp.json`. Context.dev fetches the pages and data your requests ask for.
- **Credentials:** OAuth through Context.dev. Grok Build stores the token in `~/.grok/mcp_credentials.json`. The plugin reads no files, environment variables, or secrets on your machine, and it ships no hooks, scripts, or binaries.
- **Cost:** keyless calls are rate limited and free. Signed-in operations can use account credits.

## People data

The people tools return professional information, including work emails, collected from public sources and licensed data providers under our legitimate interest in providing business data. To have your information removed, email [privacy@context.dev](mailto:privacy@context.dev); see our [privacy policy](https://www.context.dev/privacy).

## Links

- [Context.dev documentation](https://docs.context.dev)
- [Support](mailto:support@context.dev)

## License

MIT. See [LICENSE](LICENSE).
