# renderlint

## Cosa fa
Lint dell'interfaccia utente renderizzata: contrasto, overflow, clipping, controlli non etichettati, viewport, responsive e altro per agenti AI. Licenza MIT, 806 stelle, v0.2.0.

## Benefici
- Trova problemi di accessibilità e resa nell'UI renderizzata.
- Suggerisce fix e produce screenshot.
- Già installato e verificato: contrasto 2.32:1, overflow 384px, testo 8px, input senza label → 5 errori/2 warning, exit 1.

## Come usarlo
- CLI: `/data/.local/bin/renderlint`
- Versione installata: `4.1.2` (installato come `npm -g @yitec/renderlint 0.2.0`)

## Installazione

```bash
npm install -g @yitec/renderlint
```

Qui v0.2.0 con wrapper `/data/.local/bin/renderlint`.

## Requisiti

- Node.js con npm.

## Perché integrarlo / Limiti
Consigliato prima di consegnare interfacce utente. Licenza MIT libera.

## Voto: 4/5
Lint UI già funzionante con fix suggeriti. Licenza MIT libera.
