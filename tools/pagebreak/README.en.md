# pagebreak

## What it does
Lua filter for Pandoc that inserts page breaks in EPUB, DOCX, HTML, LaTeX and Typst. MIT license, lightweight (a single `.lua` file).

## Benefits
- Useful for paginating ebooks and PDFs (e.g. KDP publishers and e-commerce publishers).
- Already installed with the filter copy and Pandoc ready.

## How to use
- Lua filter: `/data/tools/pagebreak/pagebreak.lua` (copy also in `/data/.local/share/pandoc/filters/pagebreak.lua`)
- Pandoc: `/data/.local/bin/pandoc` (wrapper), environment `/data/tools/pandocenv`
- Installed version: `3.15` (Pandoc)
- Test: `pandoc --version` → OK

## Installation

```bash
mkdir -p ~/.local/share/pandoc/filters
cp pagebreak.lua ~/.local/share/pandoc/filters/
```

Filter already copied here: `/data/tools/pagebreak/pagebreak.lua` (also in `/data/.local/share/pandoc/filters/`); Pandoc 3.15 via `/data/.local/bin/pandoc`.

## Requirements

- Pandoc 3.x.

## Why integrate / Limits
Essential for anyone paginating ebooks or documents with Pandoc. Requires Pandoc installed.

## Rating: 4/5
Lightweight filter, already working with Pandoc 3.15.
