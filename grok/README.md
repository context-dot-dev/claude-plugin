# Context.dev for Grok Build

The official [Context.dev](https://context.dev) plugin for [Grok Build](https://docs.x.ai/build/overview). It connects Grok Build to the hosted Context.dev MCP server and adds skills that route web work to it: searching the web, news, and research papers; reading any page as clean Markdown or structured JSON; mapping and crawling sites; finding and enriching companies and people; parsing documents; brand data; and website monitoring.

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
Enrich these leads with each person's current title, company size, and company headquarters: jane@acme.com, john@globex.com
```

```text
Extract every pricing plan from https://www.context.dev/pricing as JSON.
```

## Skills

| Skill | Use it for |
| --- | --- |
| `context-search` | Web search, news, sourced JSON answers, and research papers |
| `context-scrape` | Reading one page, mapping a site's URLs, crawling linked pages, and large batches |
| `context-leads` | Finding companies and people, enriching leads and contacts, and company news |
| `context-dev` | Document parsing, brand data, monitors, credit usage, and API request logs |

While the plugin is enabled, its skills tell Grok to use Context.dev instead of the built-in `web_search` and `web_fetch` tools for web work. Posts on X still go to `x_search`.

## Network and credentials

- **Endpoint:** the plugin's only network connection is the hosted MCP server at `https://mcp.context.dev/mcp`, declared in `.mcp.json`. Context.dev fetches the pages and data your requests ask for.
- **Credentials:** OAuth through Context.dev. Grok Build stores the token in `~/.grok/mcp_credentials.json`. The plugin reads no files, environment variables, or secrets on your machine, and it ships no hooks, scripts, or binaries.
- **Cost:** tool calls use the Context.dev credits on your account. Company and people searches that find no matches are free.

## People data

The people tools return professional information, including work emails, collected from public sources and licensed data providers under our legitimate interest in providing business data. To have your information removed, email [privacy@context.dev](mailto:privacy@context.dev); see our [privacy policy](https://www.context.dev/privacy).

## Links

- [Context.dev documentation](https://docs.context.dev)
- [Support](mailto:support@context.dev)

## License

MIT. See [LICENSE](LICENSE).
