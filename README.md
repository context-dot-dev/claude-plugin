# [![Context.dev Claude Code Plugin](docs/assets/context-dev-claude-code.png)](https://www.context.dev/)

<p>
  <a href="https://link.context.dev/xgh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=x">
    <img alt="Follow us on X" src="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;logoColor=fff&amp;logo=x">
  </picture></a>
  <a href="https://link.context.dev/linkedingh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=ri:FaLinkedin">
    <img alt="Follow us on LinkedIn" src="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;logoColor=fff&amp;logo=ri:FaLinkedin">
  </picture></a>
  <a href="https://link.context.dev/contextgh"><picture>
    <source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Go_to_Context.dev-2563EB.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D">
    <img alt="Go to Context.dev" src="https://shieldcn.dev/badge/Go_to_Context.dev-2563EB.svg?size=xs&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D">
  </picture></a>
</p>

Use the official [Context.dev](https://context.dev) plugin to find sources, read pages and extract structured data. One search tool covers web, news, papers, companies and people.

## Install

Install **Context.dev** from Claude's plugin directory, then authenticate when Claude opens the Context.dev OAuth flow. No API key needs to be copied into Claude.

For local development:

```bash
git clone https://github.com/context-dot-dev/claude-plugin.git
claude plugin validate --strict ./claude-plugin
claude --plugin-dir ./claude-plugin
```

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
Use Context.dev to find recent papers on retrieval evaluation and cite the original publications.
```

## Included

The plugin keeps the existing `https://mcp.context.dev/mcp?profile=claude` connection. The default sign-in requests `api.read api.feedback` for six research and account tools plus approved reports.

| Tool | Use it for |
| --- | --- |
| `search` | Discover sources. Choose a specialized `index` when needed. |
| `scrape` | Read a URL or request passages, screenshots and JSON. |
| `enrich` | Match one person by work email, public profile URL or name with identifying details. |
| `map` | List URLs on a known domain. |
| `answer` | Get a researched answer with citations and optional source limits. |
| `usage` | Check balance and usage history for free. |
| `feedback` | Send a report to Context only after you approve its contents and reference. |

Direct clients may see just `search` and `scrape` before sign-in. The Claude directory connector starts with OAuth. After sign-in, refresh tools and try `usage`. For site crawls, brand lookup, request logs and webhook history, [configure the extended profile](https://docs.context.dev/install-mcp#authentication-and-usage) as a separate manual setup. Avoid duplicate connections.

## Upgrading

If a call returns `MCP_UPGRADE_REQUIRED`, update the plugin, reconnect Context, reload the tools and start a new chat. Update [saved tool filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection). Retired calls use no credits. Existing read-only grants keep six tools. To add reporting, reconnect and approve the feedback permission. For batches and monitors, see the optional [full MCP profile](https://docs.context.dev/install-mcp#batches-and-monitors).

## Grok Build

The [Grok Build plugin](grok/README.md) uses the read-only extended profile for site, brand and job inspection workflows and ships its own skills.

## People data

The people tools return professional information, including work emails, collected from public sources and licensed data providers under our legitimate interest in providing business data. To have your information removed, email [privacy@context.dev](mailto:privacy@context.dev); see our [privacy policy](https://www.context.dev/privacy).

## Links

- [Context.dev documentation](https://docs.context.dev)
- [Context.dev API reference](https://docs.context.dev/llms.txt)
- [Support](mailto:support@context.dev)

## License

MIT — see [LICENSE](LICENSE).
