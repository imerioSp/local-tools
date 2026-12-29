# headroom

## Cosa fa
Comprime l'output di strumenti, log e RAG prima di inviarlo al modello linguistico. Licenza Apache-2.0.

## Benefici
- Riduce la quantità di testo che arriva all'LLM, risparmiando contesto e token.
- Utile nelle sessioni lunghe con molti output (log, test, letture di file grandi).
- Già installato e verificato (prova install OK).

## Come usarlo
- CLI: `/data/.local/bin/headroom`
- Versione installata: `0.46.0` (installato con `uv tool headroom-ai`, include anche `headroom-cache-ttl`)

## Installazione

```bash
uv tool install headroom-ai
```

Qui installato in versione 0.46.0 (comandi `headroom` e `headroom-cache-ttl`).

## Requisiti

- Python 3 con `uv`.

## Perché integrarlo / Limiti
Consigliato per sessioni lunghe e output voluminosi. Non modifica il flusso di lavoro, solo accorcia ciò che il modello legge.

## Voto: 4/5
Strumento pratico per risparmiare token, già funzionante. Licenza Apache-2.0 permissiva.
