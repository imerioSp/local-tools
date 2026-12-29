# epub_to_audiobook

## What it does
EPUB → audio/M4B converter with CLI and WebUI. Providers: Edge (free), Piper local, Azure, OpenAI, Gemini. MIT license, 2105 stars, updated 23/12/2026.

## Benefits
- Turns EPUB ebooks into M4B audiobooks.
- Free providers available (Edge, Piper local).
- Already installed and verified: `--doctor` OK (Python, ffmpeg, ffprobe) and `--preview` on example book (22 chapters, 621148 characters, estimated cost 0 with Edge) without synthesis.

## How to use
- Installed with `uv tool epub-to-audiobook 0.17.1` (Python 3.13).
- Test commands: `epub-to-audiobook --doctor` and `epub-to-audiobook --preview <book.epub>`
- Version indicated in inventory: `4.1.2`

## Installation

```bash
uv tool install "epub-to-audiobook==0.17.1"
```

Runs on Python 3.13. Check: `epub-to-audiobook --doctor`.

## Requirements

- Python 3.13 and [uv](https://docs.astral.sh/uv/).
- `ffmpeg` and `ffprobe`.
- Optional paid providers (Azure, OpenAI, Gemini); Edge and Piper are free.

## Why integrate / Limits
Useful for anyone publishing audiobooks. Some providers (Azure, OpenAI, Gemini) may have costs.

## Rating: 4/5
EPUB→audio converter already verified. MIT license.
