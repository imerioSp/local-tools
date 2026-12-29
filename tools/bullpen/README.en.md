# bullpen

## What it does
Markdown → HTML/EPUB/PDF/MOBI pipeline, with two-level packaging and output verification. MIT license, 9 stars, last push 09/04/2026 (8+ months): template for a single book, not a global CLI.

## Benefits
- Converts Markdown to various book formats and verifies the output.
- Tested on a minimal book: PDF, EPUB, MOBI and packages created, all spot-checks passed.

## How to use
- Used by copying the template per book (do not install globally).
- Build scripts: `build.sh`, `generate_final.py`, `package.sh`, `check-outputs.sh`
- Version: not specified (n/d)

## Installation

No global install: copy the per-book template and run its scripts.

```bash
./build.sh && ./generate_final.py && ./package.sh && ./check-outputs.sh
```

## Requirements

- Python 3; Pandoc for the output formats.

## Why integrate / Limits
Useful for KDP publishers and e-commerce publishers. Not a global CLI: copy it per book.

## Rating: 4/5
Ebook pipeline already tested. Template per book, not global installation.
