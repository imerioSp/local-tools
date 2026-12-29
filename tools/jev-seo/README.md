# jev-seo

## Cosa fa
Audit SEO live con 52 regole e valutazioni Jev, report in PDF/XLSX/Markdown. Licenza MIT, 1146 stelle, aggiornato il 24/12/2026.

## Benefici
- Esegue audit SEO completi di siti web.
- Genera report in più formati (PDF, XLSX, Markdown).
- Già installato e verificato: `jevseo doctor` OK e 38 test offline passati.

## Come usarlo
- CLI: `/data/.local/bin/jevseo`
- Comando di prova: `jevseo doctor`
- Versione installata: `4.1.2`
- Nota: le valutazioni Jev richiedono `TYPESAFE_API_KEY` (circa 1 cent/sito); senza chiave l'audit è parziale.

## Installazione

```bash
git clone https://github.com/AgriciDaniel/jev-seo.git
cd jev-seo
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
bin/jevseo doctor
```

`bin/jevseo doctor` verifica dipendenze e chiavi senza mai stamparle.

## Requisiti

- Python 3.10 o superiore.
- Libreria Pango per WeasyPrint (Debian/Ubuntu: `sudo apt install libpango-1.0-0 libpangoft2-1.0-0`).
- Opzionale: Playwright + Chromium per le pagine che usano JavaScript.
- `TYPESAFE_API_KEY` solo per le valutazioni Jev (circa 1 centesimo a sito); senza chiave l'audit è parziale.

## Perché integrarlo / Limiti
Utile a chi si occupa di SEO. Alcune valutazioni richiedono una chiave API a pagamento.

## Voto: 4/5
Audit SEO completo, già funzionante in parte offline. Licenza MIT libera.
