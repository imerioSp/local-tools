# anydoc

## Cosa fa
Converte documenti Office, EPUB e PDF in Markdown. È scritto in Rust con binding, licenza MIT.

## Benefici
- Trasforma file Office/EPUB/PDF in testo Markdown pronto per l'uso.
- Già installato e verificato (import e conversione OK).
- Utile per chi lavora con testi da pubblicare o riutilizzare.

## Come usarlo
- Wrapper: `/data/.local/bin/anydoc-py`
- Ambiente Python: `/data/tools/venvs/markitdown` (modulo `anydoc`)
- Toolchain C (se serve per build): `/data/tools/pandocenv` (gcc)
- Versione installata: `0.2.5` (pacchetto Python `firecrawl-anydoc`)

## Installazione

```bash
python3 -m venv ~/.local/venvs/anydoc
~/.local/venvs/anydoc/bin/pip install firecrawl-anydoc
```

Qui è installato in `/data/tools/venvs/markitdown` (wrapper `/data/.local/bin/anydoc-py`, versione 0.2.5).

## Requisiti

- Python 3 con venv.
- gcc / toolchain C solo se compili da sorgente.

## Perché integrarlo / Limiti
Ideale per convertire documenti in Markdown senza passare da strumenti pesanti. Non copre formati fuori da Office/EPUB/PDF.

## Voto: 4/5
Ottimo convertitore documenti, già verificato in ambiente. Licenza MIT libera.
