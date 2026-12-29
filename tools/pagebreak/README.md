# pagebreak

## Cosa fa
Filtro Lua per Pandoc che inserisce interruzioni di pagina (page break) in EPUB, DOCX, HTML, LaTeX e Typst. Licenza MIT, leggero (un file `.lua`).

## Benefici
- Utile per impaginare ebook e PDF (es. editori KDP e pubblicatori e-commerce).
- Già installato con copia del filtro e Pandoc pronto.

## Come usarlo
- Filtro Lua: `/data/tools/pagebreak/pagebreak.lua` (copia anche in `/data/.local/share/pandoc/filters/pagebreak.lua`)
- Pandoc: `/data/.local/bin/pandoc` (wrapper), ambiente `/data/tools/pandocenv`
- Versione installata: `3.15` (Pandoc)
- Prova: `pandoc --version` → OK

## Perché integrarlo / Limiti
Indispensabile per chi impagina ebook o documenti con Pandoc. Richiede Pandoc installato.

## Voto: 4/5
Filtro leggero e già funzionante con Pandoc 3.15.
