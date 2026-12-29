# anydoc

## What it does
Converts Office, EPUB and PDF documents to Markdown. Written in Rust with bindings, MIT license.

## Benefits
- Turns Office/EPUB/PDF files into ready-to-use Markdown text.
- Already installed and verified (import and conversion OK).
- Useful for anyone working with texts to publish or reuse.

## How to use
- Wrapper: `/data/.local/bin/anydoc-py`
- Python environment: `/data/tools/venvs/markitdown` (module `anydoc`)
- C toolchain (if needed for builds): `/data/tools/pandocenv` (gcc)
- Installed version: `0.2.5` (Python package `firecrawl-anydoc`)

## Installation

```bash
python3 -m venv ~/.local/venvs/anydoc
~/.local/venvs/anydoc/bin/pip install firecrawl-anydoc
```

Installed version: `0.2.5` (wrapper `/data/.local/bin/anydoc-py`).

## Requirements

- Python 3 with a dedicated venv.
- A C toolchain (gcc) only if builds are needed.

## Why integrate / Limits
Ideal for converting documents to Markdown without heavy tools. Does not cover formats outside Office/EPUB/PDF.

## Rating: 4/5
Excellent document converter, already verified in environment. MIT license.
