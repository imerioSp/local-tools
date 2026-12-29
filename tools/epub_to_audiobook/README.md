# epub_to_audiobook

## Cosa fa
Convertitore EPUB → audio/M4B con CLI e WebUI. Provider: Edge (gratis), Piper locale, Azure, OpenAI, Gemini. Licenza MIT, 2105 stelle, aggiornato il 23/12/2026.

## Benefici
- Trasforma ebook EPUB in audiolibri M4B.
- Provider gratuiti disponibili (Edge, Piper locale).
- Già installato e verificato: `--doctor` OK (Python, ffmpeg, ffprobe) e `--preview` su libro di esempio (22 capitoli, 621148 caratteri, costo stimato 0 con Edge) senza sintesi.

## Come usarlo
- Installato con `uv tool epub-to-audiobook 0.17.1` (Python 3.13).
- Comandi di prova: `epub-to-audiobook --doctor` e `epub-to-audiobook --preview <libro.epub>`
- Versione indicata nell'inventario: `4.1.2`

## Installazione

```bash
uv tool install epub-to-audiobook
```

Qui installato in versione 0.17.1 (comando `epub-to-audiobook`).

## Requisiti

- Python 3.13.
- `uv`.
- `ffmpeg` e `ffprobe`.

## Perché integrarlo / Limiti
Utile per chi pubblica audiolibri. Alcuni provider (Azure, OpenAI, Gemini) possono avere costi.

## Voto: 4/5
Convertitore EPUB→audio già verificato. Licenza MIT libera.
