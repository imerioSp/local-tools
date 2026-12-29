# geo-optimizer-skill

## What it does
GEO/AEO audit (readiness for ChatGPT, Perplexity, AI Overviews): score 0-100, 20 CLI commands, MCP server. MIT license, 1548 stars, very active (v4.34.1, 27/12/2026).

## Benefits
- Evaluates how visible a website is to AI-based answer engines.
- Provides prioritized fixes.
- Already installed and verified (test: `geo audit --url https://perkolo.com` → 77/100 Good).

## How to use
- CLI: `/data/.local/bin/geo` (also includes `geo-mcp`, `geo-web`)
- Test command: `geo audit --url https://example.com`
- Installed version: `4.1.2` (installed 27/12 with `uv tool geo-optimizer-skill`)
- Complements `seo-audit.mjs` and Lighthouse.

## Installation

```bash
uv tool install geo-optimizer-skill
```

Commands after install: `geo`, `geo-mcp`, `geo-web`.

## Requirements

- Python 3 and [uv](https://docs.astral.sh/uv/).

## Why integrate / Limits
Great for SEO Growth and GEO. MIT license.

## Rating: 5/5
GEO/AEO tool, already working and very active.
