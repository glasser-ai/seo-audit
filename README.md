# Glasser SEO Audit

An SEO audit of your own website, with plugins for Claude and Grok Bot.

Give it a domain. It checks technical and on-page health, rankings and their
trend, keyword opportunities, organic competitors and the keywords they rank
for that you do not, backlinks, search results and AI search visibility,
scores the site, and writes a prioritised action plan. Give it a previous
report and it shows what was fixed, what is new and what moved.

## Where the data comes from

The plugin connects to Glasser's SEO tools (`https://api.glasser.ai/mcp?toolset=seo`).
Glasser manages the connections to third-party SEO data providers. Each data call
uses your Glasser Workspace balance. The report links to each call it used.
See the [Glasser documentation](https://glasser.ai/docs) for per-call pricing.

## Use in Claude

**Claude Code**

```
/plugin marketplace add glasser-ai/seo-audit
/plugin install glasser-seo-audit@glasser-seo-audit
```

**claude.ai, Claude Desktop** — install **Glasser SEO Audit** from
Claude's plugin directory once the listing is published.

Then ask, for example:

- *Run an SEO audit of example.com for the US market.*
- *What keywords do my competitors rank for that example.com does not?*
- *Is example.com cited in AI answers, and by which pages?*
- *Here is last month's audit — what has changed?*

## Use in Grok Bot

The Grok Bot package includes the SEO Audit Skill and the Glasser SEO connector.
The listing is pending. After installation, open **Connect apps** and authenticate
**SEO Audit By Glasser** when prompted. Attach the connector to a chat and try one of
these prompts.

- *Find relevant keywords for my business, compare search volume and difficulty, and recommend 5 to focus on.*
- *Check my website’s Google rankings, estimated organic traffic, and top-ranking keywords.*
- *Check a page on my website for SEO issues and tell me which 3 fixes to prioritize.*

## Authentication

When you first use the plugin, sign in to Glasser in your browser, choose the
Workspace whose balance the audit may spend, and click **Allow**. Glasser creates
a Key named `MCP · <client>` for that Workspace. To disconnect the client, revoke
the Key on the [Keys page](https://app.glasser.ai/keys).

## Network endpoints and credentials

For reviewers and anyone auditing what this plugin reaches.

| Endpoint | Used by | Credential |
|---|---|---|
| `https://api.glasser.ai/mcp?toolset=seo` | the MCP server config (the SEO toolset of Glasser's MCP server) | the OAuth access token the client obtains at sign-in |
| `https://app.glasser.ai/api/auth` | the client, at sign-in | OAuth authorization server: discovery, client registration, tokens |
| `https://app.glasser.ai` | sign-in and the Workspace consent page; Key management | your browser session |

Nothing in this repository executes. The plugin sends no telemetry of its
own. The service behind these endpoints is governed by Glasser's
[terms of service](https://glasser.ai/terms-of-service) and
[privacy policy](https://glasser.ai/privacy-policy).

## Repository layout

```
.claude-plugin/marketplace.json     Claude Code marketplace
plugins/glasser-seo-audit/
├── .claude-plugin/plugin.json      Claude manifest
├── .mcp.json                       the Glasser MCP server (type http)
├── assets/                         Claude listing icon
├── LICENSE
├── README.md
└── skills/seo-audit/               the audit workflow and report format
.cursor-plugin/plugin.json         Grok plugin manifest
plugins/glasser-seo-audit-grok/
├── .mcp.json                       the Glasser SEO connector
├── assets/                         Grok listing logo
└── skills/seo-audit/               the audit workflow for Grok Bot
scripts/                            consistency check and the version bump
```

Support: [Discord](https://discord.gg/kM5eyKzx5a). Releasing: see [DISTRIBUTION.md](DISTRIBUTION.md).

## License

MIT — see [LICENSE](LICENSE). The Glasser service has its own terms.
