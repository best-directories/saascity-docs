# SaaSCity CLI Guide (`saascity`)

The **[SaaSCity CLI](https://saascity.io/integrations/cli)** is a zero-dependency Node.js 18+ command-line interface for [SaaSCity](https://saascity.io/). It brings homepage launch-readiness checks, directory filtering, live listing search, badge verification, and Maker API status into local terminals and CI workflows.

- **Documentation & Downloads:** [https://saascity.io/integrations/cli](https://saascity.io/integrations/cli)
- **Runtime Requirements:** Node.js `>= 18.0.0` (0 external npm dependencies)
- **License:** MIT

## Installation

### Linux (Snap Store)

```bash
sudo snap install saascity
```

### Windows (Chocolatey)

```powershell
choco install saascity-cli
```

### Direct Tarball / Zip Archive

Download [`saascity-cli-1.0.0.tar.gz`](https://saascity.io/downloads/saascity-cli-1.0.0.tar.gz) or [`saascity-cli-1.0.0.zip`](https://saascity.io/downloads/saascity-cli-1.0.0.zip):

```bash
curl -sLO https://saascity.io/downloads/saascity-cli-1.0.0.tar.gz
tar -xzf saascity-cli-1.0.0.tar.gz
node bin/saascity.mjs --help
```

## Core Commands

### 1. Audit Homepage Launch Readiness

Runs the 16-point pre-launch scraper & social-card audit via SaaSCity's [Keyless MCP Server](https://saascity.io/mcp):

```bash
saascity check https://example.com
saascity check https://example.com --strict --json
```

Use `--strict` in GitHub Actions or pre-deploy hooks to exit non-zero if critical SEO or Open Graph tags are missing.

### 2. Filter 1,600+ Startup & AI Directories

```bash
# Editorial picks by product vertical
saascity directories --type saas --free

# Filter full dataset by Domain Rating and pure dofollow links
saascity directories --category "Developer Tools" --free --dofollow --min-dr 50
```

### 3. Search Live SaaSCity Listings

```bash
saascity search "observability"
saascity search "open source billing" --nlweb
```

### 4. Verify Your Featured on SaaSCity Badge

```bash
saascity badge https://example.com
```

### 5. Inspect Maker API Listings & Upvotes

Generate a `scm_live_...` key in your founder dashboard on [https://saascity.io/](https://saascity.io/):

```bash
export SAASCITY_API_KEY="scm_live_..."
saascity status
saascity status --json
```

## Environment Variables

- `SAASCITY_API_KEY` — Maker API key (`scm_live_...`) for authenticated `saascity status` queries.
- `SAASCITY_API_URL` — Custom API base URL (defaults to `https://saascity.io`).
- `NO_COLOR` — Disables ANSI terminal color formatting when set.
