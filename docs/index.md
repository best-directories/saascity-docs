# SaaSCity Developer Overview

**[SaaSCity](https://saascity.io/)** is a curated launch directory for SaaS and AI products rendered on a live isometric city map, where every submitted product is reviewed by a human editor.

Alongside the interactive city map, SaaSCity provides keyless public protocols and authenticated founder APIs so engineering teams, CI pipelines, and AI coding agents can audit launch readiness, benchmark startup directories, and monitor launch metrics programmatically.

## Core Developer Surfaces

| Surface | Endpoint / Package | Authentication | Documentation |
| --- | --- | --- | --- |
| **SaaSCity Platform** | [https://saascity.io/](https://saascity.io/) | Public Web | Main isometric launch map & directory |
| **Remote MCP Server** | `POST https://saascity.io/api/mcp` | Keyless (Open) | [saascity.io/mcp](https://saascity.io/mcp) |
| **NLWeb Discovery** | `GET https://saascity.io/ask` | Keyless (Open) | Natural-language listing search (JSON & SSE) |
| **SaaSCity CLI** | `saascity` (Snap, Chocolatey, Tarball) | Keyless + Optional Maker Key | [saascity.io/integrations/cli](https://saascity.io/integrations/cli) |
| **Free Founder Tools** | [https://saascity.io/free-tools](https://saascity.io/free-tools) | Keyless (Open) | Launch readiness auditor, SaaS calculators & badges |
| **Maker API v1** | `https://saascity.io/api/maker/v1/*` | Bearer `scm_live_...` | Manage listings, anonymous upvotes & claimable drafts |

## Pre-Launch Workflow in 60 Seconds

1. **Audit your landing page** before submitting to directories or posting on social channels. Run `saascity check https://yourproduct.com` via the [SaaSCity CLI](cli.md) or invoke `check_launch_readiness` through the [Keyless MCP Server](mcp.md) to validate HTTPS, `robots` directives, canonical URLs, Open Graph social cards, JSON-LD structured data, and static HTML rendering.
2. **Filter verified launch directories** out of 1,600+ startup and AI directories tracked in the [Best SaaS Directories](https://saascity.io/best-saas-directories) and [Best AI Directories](https://saascity.io/best-ai-directories) benchmarks by Ahrefs Domain Rating, `dofollow` vs `nofollow` link attributes, and free vs paid plans.
3. **Create a claimable SaaSCity draft** from your terminal or AI assistant (`submit_project`), then open the returned human claim URL to pick an open free badge slot or launch week on [SaaSCity](https://saascity.io/).

## Natural-Language Search (`GET /ask`)

SaaSCity implements the open NLWeb query interface at `https://saascity.io/ask`:

```bash
curl -s "https://saascity.io/ask?query=developer+analytics+tools&mode=list"
```

Pass `streaming=true` to receive Server-Sent Events (`start`, `result`, `complete`) suitable for real-time agent streaming.

## Support & Contact

- **Website:** [https://saascity.io/](https://saascity.io/)
- **MCP Reference:** [https://saascity.io/mcp](https://saascity.io/mcp)
- **CLI Guide:** [https://saascity.io/integrations/cli](https://saascity.io/integrations/cli)
- **Support Email:** `support@saascity.io`
