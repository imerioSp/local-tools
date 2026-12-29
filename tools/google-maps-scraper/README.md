# google-maps-scraper

## Cosa fa
Scraper di Google Maps con CLI, REST e MCP, con modalità veloce senza browser. Licenza MIT, 9037 stelle, aggiornato il 27/12/2026.

## Benefici
- Estrae dati di attività locali da Google Maps (nome, telefono, sito, rating, indirizzo).
- Modalità veloce che non richiede browser.
- Già installato e verificato: prova su "cafes in Athens" → 17 righe CSV.

## Come usarlo
- CLI: `/data/.local/bin/google-maps-scraper`
- Versione installata: `4.1.2` (release v1.33.0 linux-amd64, checksum verificato)
- Esempio: `google-maps-scraper -input queries.txt -results out.csv -fast-mode -depth 1 -zoom 15 -radius 2000 -geo '37.98376,23.72784'`
- Usare rispettando i termini di servizio di Google.

## Installazione

Scarica il binario della release `v1.33.0` (linux-amd64, verifica il checksum in `checksums.txt`) dalla pagina [releases](https://github.com/gosom/google-maps-scraper/releases) e posizionalo in `~/.local/bin/google-maps-scraper`.

In alternativa si usa l'immagine Docker ufficiale (vedi README upstream).

## Requisiti

- Nessuno per il binario statico (oppure Docker).
- Rispettare i termini di servizio di Google.

## Perché integrarlo / Limiti
Ottimo per ricerche di mercato e attività locali. Richiede rispetto dei termini di Google.

## Voto: 5/5
Scraper potente e già verificato. Licenza MIT libera.
