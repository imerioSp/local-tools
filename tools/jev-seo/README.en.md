# jev-seo

## What it does
Live SEO audit with 52 rules and Jev evaluations, reports in PDF/XLSX/Markdown. MIT license, 1146 stars, updated 24/12/2026.

## Benefits
- Runs complete SEO audits of websites.
- Generates reports in multiple formats (PDF, XLSX, Markdown).
- Already installed and verified: `jevseo doctor` OK and 38 offline tests passed.

## How to use
- CLI: `/data/.local/bin/jevseo`
- Test command: `jevseo doctor`
- Installed version: `4.1.2`
- Note: Jev evaluations require `TYPESAFE_API_KEY` (about 1 cent/site); without a key the audit is partial.

## Installation

```bash
git clone https://github.com/AgriciDaniel/jev-seo.git
cd jev-seo
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
bin/jevseo doctor
```

## Requirements

- Python 3.10 or newer and the Pango library (Debian/Ubuntu: `sudo apt install libpango-1.0-0 libpangoft2-1.0-0`).
- Optional: Playwright + Chromium for pages that rely on JavaScript.
- Optional: `TYPESAFE_API_KEY` only for the Jev ratings (about 1 cent per site); without it the audit is partial.

## Why integrate / Limits
Useful for anyone doing SEO. Some evaluations require a paid API key.

## Rating: 4/5
Complete SEO audit, already working partially offline. MIT license.
