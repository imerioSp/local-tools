# headroom

## What it does
Compresses tool, log and RAG output before sending it to the language model. Apache-2.0 license.

## Benefits
- Reduces the amount of text reaching the LLM, saving context and tokens.
- Useful in long sessions with lots of output (logs, tests, large file reads).
- Already installed and verified (install test OK).

## How to use
- CLI: `/data/.local/bin/headroom`
- Installed version: `0.46.0` (installed with `uv tool headroom-ai`, also includes `headroom-cache-ttl`)

## Installation

```bash
uv tool install headroom-ai
```

Installed version: `0.46.0` (commands `headroom` and `headroom-cache-ttl`).

## Requirements

- Python 3 and [uv](https://docs.astral.sh/uv/).

## Why integrate / Limits
Recommended for long sessions and large output. Does not change the workflow, only shortens what the model reads.

## Rating: 4/5
Practical tool for saving tokens, already working. Apache-2.0 permissive license.
