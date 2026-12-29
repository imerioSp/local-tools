# context-mode

## Cosa fa
Plugin che tiene fuori dal contesto dell'agente l'output grande dei tool. Locale, zero telemetria. Licenza ELv2 (uso gratuito anche sul lavoro, vietato offrirlo come servizio ospitato), 45.1k stelle.

## Benefici
- Riduce drasticamente il contesto usato (es. output 1821 byte → 5 byte nel contesto).
- Nessuna telemetria.
- Già installato e verificato: `setup --agents opencode` PASS su tutti i 13 check doctor.

## Come usarlo
- Installato con `npm -g` (versione `2.2.25`).
- Comando di setup: `setup --agents opencode`
- Attivo per OpenCode dal prossimo riavvio dell'agente.
- Versione indicata nell'inventario: `4.1.2` (nota registro: v2.2.25)

## Installazione

```bash
npm install -g context-mode
context-mode setup --agents opencode
```

Qui installato in versione 2.2.25; il setup passa tutti i 13 check del doctor.

## Requisiti

- Node.js con npm.

## Perché integrarlo / Limiti
Utile in sessioni lunghe con molti turni e tool con output pesante. In sessioni brevi l'effetto è minimo ma innocuo.

## Voto: 5/5
Plugin efficace per risparmiare contesto, già verificato con 13 check passati.
