# Glasser SEO Audit

An SEO audit of your own website. Give it a domain and it checks technical
and on-page health, rankings and their trend, keyword opportunities,
competitors, backlinks, search results and AI search visibility, scores the
site, and turns the findings into a prioritised action plan. Give it a
previous report and it shows what changed.

Glasser manages the connections to third-party SEO data providers. Each data call
uses your Glasser Workspace balance. See the [Glasser documentation](https://glasser.ai/docs)
for per-call pricing.

## Install

Claude Code:

```
/plugin install glasser-seo-audit --marketplace glasser-ai/seo-audit
```

Then ask: *"Run an SEO audit of example.com for the US market."*

Authentication and the list of network endpoints are in the
[repository README](https://github.com/glasser-ai/seo-audit#readme).

| Component | File |
|---|---|
| Skill | `skills/seo-audit/SKILL.md` |
| MCP server | `.mcp.json` |

The MCP config points at `https://api.glasser.ai/mcp?toolset=seo` and carries no
credentials: the server speaks OAuth, so the client signs the user in on
first use. The plugin ships no executable code.

The service behind it is governed by Glasser's
[terms of service](https://glasser.ai/terms-of-service) and
[privacy policy](https://glasser.ai/privacy-policy).
