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

## Installazione

```bash
git clone https://github.com/pandoc-ext/pagebreak.git
mkdir -p ~/.local/share/pandoc/filters
cp pagebreak/pagebreak.lua ~/.local/share/pandoc/filters/
```

Uso con Pandoc: `pandoc --lua-filter pagebreak.lua ...`. Qui il filtro è in `/data/tools/pagebreak/pagebreak.lua` e Pandoc 3.15 con wrapper `/data/.local/bin/pandoc`.

## Requisiti

- Pandoc 3.x.

## Perché integrarlo / Limiti
Indispensabile per chi impagina ebook o documenti con Pandoc. Richiede Pandoc installato.

## Voto: 4/5
Filtro leggero e già funzionante con Pandoc 3.15.
