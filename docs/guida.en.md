# Local tools guide

## Introduction

This folder contains documentation for the **25 locally adopted tools** in the project. Each tool has a dedicated sheet in Italian (`<nome-tool>.it.md`) and in English (`<nome-tool>.en.md`), with the same sections: what it does, benefits, how to use it, why integrate it (or limits) and rating 1-5 with motivation.

The tools are installed or available in local paths (under `/data/.local/bin`, `/data/tools`, `/data/OpenBot/Shared`) and require no additional expense. None has been published or pushed to remote repositories.

## Table of adopted tools

| Tool | What it does | Rating | How to use (path/command) | When to use it | Main benefit |
|------|--------------|--------|---------------------------|----------------|--------------|
| anydoc | Office/EPUB/PDF → Markdown | 4/5 | `/data/.local/bin/anydoc-py` | Convert documents to Markdown | Texts ready to publish |
| headroom | Compresses tool/log/RAG output for LLM | 4/5 | `/data/.local/bin/headroom` | Long sessions with lots of output | Saves tokens and context |
| italia-mcp-servers | Catalog of Italian MCP servers | 5/5 | Consultation only (no installation) | Find Italian MCPs | Reference for PA services |
| kdp-scout | Keyword and competitor research for KDP | 5/5 | `/data/tools/venvs/kdp-scout` | Publish ebooks on Amazon KDP | Targeted keyword research |
| calibre | Ebook management and conversion | 5/5 | `/data/tools` | Work with ebooks | Book format conversion |
| awesome-mcp-servers | Catalog of MCP servers | 4/5 | Consultation only (no installation) | Discover MCP servers | Curated MCP list |
| gov-it-legal-mcp | Italian legislation and case law | 5/5 | `/data/OpenBot/Shared/gov-it-legal-mcp-fork` | Consult Italian laws | Laws and Italian case law |
| tools (Standard Ebooks) | EPUB toolset `se` CLI | 4/5 | `/data/.local/bin/se` | Create professional EPUBs | Standard Ebooks |
| piper1-gpl | Fast local TTS | 5/5 | `/data/.local/bin` (piper-it) | Local speech synthesis | Audio from text without cloud |
| python-sdk (MCP) | Official Python SDK for MCP servers/clients | 5/5 | `/data/tools/venvs/mcp-sdk` | Develop MCP servers | Official MCP standard |
| servers (MCP reference) | Reference collection of MCP servers | 4/5 | Consultation only (no installation) | Examples for writing MCP | MCP server examples |
| pagebreak | Pandoc Lua filter for page breaks | 4/5 | `/data/.local/bin/pandoc`, `/data/tools/pagebreak/pagebreak.lua` | Paginate ebooks/PDFs with Pandoc | Document pagination |
| mcp-doctor | Diagnose and repair MCP servers | 4/5 | `/data/.local/bin/mcp-doctor` | Check/fix MCP configurations | MCP checkup |
| awesome-free-llm-apis | Catalog of free LLM tiers | 4/5 | Consultation only (no installation) | Find free LLMs | List of free LLM providers |
| geo-optimizer-skill | GEO/AEO audit (score 0-100) | 5/5 | `/data/.local/bin/geo` | Evaluate site visibility on AI | Prioritized SEO/GEO fixes |
| bullpen | Markdown → HTML/EPUB/PDF/MOBI | 4/5 | Template per book (copy, do not install globally) | Produce books from Markdown | Ebook conversion and verification |
| jev-seo | SEO audit with 52 rules, PDF/XLSX/MD reports | 4/5 | `/data/.local/bin/jevseo` | SEO audit of websites | Multi-format SEO reports |
| linkinator | Broken link checker for HTML/URL | 5/5 | `/data/.local/bin/linkinator` | Check links in sites/documentation | QA and CI on links |
| google-maps-scraper | Google Maps scraper (CLI/REST/MCP) | 5/5 | `/data/.local/bin/google-maps-scraper` | Local market research | Local business data from Maps |
| design-extract | Extracts design system (tokens, colors, components) | 5/5 | `/data/.local/bin/designlang` | Analyze web page design | CSS/FIGMA/Tailwind tokens |
| renderlint | Lint of rendered UI (contrast, overflow, a11y) | 4/5 | `/data/.local/bin/renderlint` | Verify UIs before delivery | Suggested fixes and screenshots |
| epub_to_audiobook | EPUB → audio/M4B (Edge/Piper/Azure/OpenAI/Gemini) | 4/5 | `epub-to-audiobook --doctor / --preview` | Produce audiobooks from EPUB | Free providers included |
| rtk | Proxy that shortens command output for the agent | 5/5 | `/data/.local/bin/rtk` | Long sessions with large output | Saves tokens (up to ~72%) |
| context-mode | Keeps large output out of context | 5/5 | `setup --agents opencode` | Long sessions with many turns | Zero telemetry, reduces context |
| paroleitaliane | Italian word lists (1000 common, 280k, 660k, surnames) | 3/5 | `/data/OpenBot/Shared/risorse-lingua/` | Keywords, vocabulary, text filters | Italian language resource |

## How and when to use the tools

- **Command-line tools** (`/data/.local/bin`): anydoc, linkinator, geo-optimizer-skill, design-extract, renderlint, rtk, piper1-gpl, mcp-doctor, pandoc/pagebreak. Use them directly in the terminal.
- **Python virtual environments** (`/data/tools/venvs/...`): anydoc, kdp-scout, python-sdk. Activate the venv before using the module or wrapper.
- **Catalogs to consult** (no installation): italia-mcp-servers, awesome-mcp-servers, awesome-free-llm-apis, servers. Read them as reference when looking for an MCP or a free LLM.
- **Fork already in use**: gov-it-legal-mcp is located in `/data/OpenBot/Shared/gov-it-legal-mcp-fork`, no new installation needed.
- **Language resources**: paroleitaliane is read directly from `/data/OpenBot/Shared/risorse-lingua/`.

## Practical tips

1. **Save tokens in long sessions**: use `rtk` or `context-mode` before running commands with very large output (logs, tests, crawlers).
2. **Check links before publishing**: run `linkinator` on HTML files to avoid broken links.
3. **Verify interfaces**: use `renderlint` before delivering UIs, for contrast, accessibility and overflow.
4. **Convert documents**: `anydoc` and `calibre` cover Office/EPUB/PDF → Markdown and ebook management.
5. **Italian TTS**: `piper1-gpl` is already available as `piper-it`, with no cloud costs.
6. **SEO and GEO**: `jev-seo` for classic SEO audits, `geo-optimizer-skill` for visibility on AI answer engines.
7. **Italian laws**: `gov-it-legal-mcp` is the fork already ready for Normattiva and administrative case law.
8. **Do not install twice**: catalog tools (italia-mcp-servers, awesome-mcp-servers, awesome-free-llm-apis, servers) are not installed, they are consulted.
