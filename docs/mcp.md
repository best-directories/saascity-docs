# Keyless MCP Server Reference

The **[SaaSCity MCP Server](https://saascity.io/mcp)** lets AI coding agents and assistants audit any landing page for launch readiness, filter 1,600+ SaaS and AI launch directories by Domain Rating and link attributes, compute SaaS unit-economics metrics, and prepare claimable product drafts on [SaaSCity](https://saascity.io/).

- **Hosted Streamable HTTP Endpoint:** `https://saascity.io/api/mcp` (keyless — no API key, account, or cookies required)
- **Local Stdio Bridge:** `npx -y saascity-mcp`
- **Supported MCP Versions:** `2026-07-28` (stateless) as well as `2025-11-25`, `2025-06-18`, `2025-03-26`, and `2024-11-05`
- **Interactive Guide:** [https://saascity.io/mcp](https://saascity.io/mcp)

## Client Configuration

### Claude Code

```bash
claude mcp add --transport http saascity https://saascity.io/api/mcp
```

### Cursor, Windsurf, Claude Desktop & VS Code (`mcpServers`)

```json
{
  "mcpServers": {
    "saascity": {
      "type": "http",
      "url": "https://saascity.io/api/mcp"
    }
  }
}
```

### Stdio-Only MCP Clients

```json
{
  "mcpServers": {
    "saascity": {
      "command": "npx",
      "args": ["-y", "saascity-mcp"]
    }
  }
}
```

## Available Tools

| Tool Name | Purpose |
| --- | --- |
| `check_launch_readiness` | Runs a 16-point static HTML & metadata audit (HTTPS, `noindex`, `<title>`, meta description, `og:image` reachability, X card, favicon, canonical URL, viewport, `<h1>`, JSON-LD, `robots.txt`, `sitemap.xml`, response latency, and empty-JS shells) and returns a `0–100` score with concrete fixes. |
| `recommend_launch_directories` | Curated directory picks for SaaS, AI, or developer tools grouped by launch stage with editorial notes. |
| `find_launch_directories` | Queries 1,600+ directories from [saascity.io/best-saas-directories](https://saascity.io/best-saas-directories) by category, minimum DR, `dofollow` status, free/paid pricing, and badge requirements. |
| `get_launch_directory` | Inspects a single directory domain before you spend time or budget submitting. |
| `check_backlink` | Verifies static HTML on an external page to confirm whether a link to your domain is present, indexable, and free of `rel="nofollow"`, `ugc`, or redirect wrappers. |
| `submit_project` | Creates an inert, claimable listing draft on [SaaSCity](https://saascity.io/) and returns a human claim URL. Nothing goes live until a founder claims and submits it. |
| `check_badge` | Confirms whether the Featured on SaaSCity badge is live on a product homepage. |
| `get_submission_status` | Checks draft or listing review status by claim token or product slug. |
| `get_launch_weeks` / `get_offers` | Lists upcoming weekly launch cohorts and current free/paid listing options. |
| `search_listings` / `get_listing` / `get_leaderboard` / `find_alternatives` | Explores live SaaS & AI products on the SaaSCity city map. |
| `calculate_arr`, `calculate_churn`, `calculate_nrr`, `rule_of_40`, `ab_test_significance` | Deterministic SaaS finance and growth calculators matching [saascity.io/free-tools](https://saascity.io/free-tools). |

## Direct JSON-RPC Self-Check

```bash
curl -s https://saascity.io/api/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

For terminal and CI/CD usage without an MCP client, see the [SaaSCity CLI Guide](cli.md) or visit [saascity.io/integrations/cli](https://saascity.io/integrations/cli).
