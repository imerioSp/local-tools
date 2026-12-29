# google-maps-scraper

## What it does
Google Maps scraper with CLI, REST and MCP, with fast mode without browser. MIT license, 9037 stars, updated 27/12/2026.

## Benefits
- Extracts local business data from Google Maps (name, phone, website, rating, address).
- Fast mode that does not require a browser.
- Already installed and verified: test on "cafes in Athens" → 17 CSV rows.

## How to use
- CLI: `/data/.local/bin/google-maps-scraper`
- Installed version: `4.1.2` (release v1.33.0 linux-amd64, checksum verified)
- Example: `google-maps-scraper -input queries.txt -results out.csv -fast-mode -depth 1 -zoom 15 -radius 2000 -geo '37.98376,23.72784'`
- Use in compliance with Google's terms of service.

## Installation

Download release `v1.33.0` (linux-amd64), verify the checksum and copy the binary to `~/.local/bin`:

```bash
mv google-maps-scraper ~/.local/bin/ && chmod +x ~/.local/bin/google-maps-scraper
```

## Requirements

- None (static binary). Use it respecting Google's terms of service.

## Why integrate / Limits
Great for market research and local businesses. Requires compliance with Google's terms.

## Rating: 5/5
Powerful scraper, already verified. MIT license.
