# rtk

## Cosa fa
Proxy che accorcia l'output dei comandi prima che arrivi al modello, risparmiando contesto e token. Edizione OSS Apache-2.0, 91.6k stelle.

## Benefici
- Riduce molto l'output testuale (es. 13.8 MB → 35 byte).
- Risparmia token nelle sessioni lunghe con molti comandi.
- Già installato e verificato: `rtk gain` → 71.8% token risparmiati su 3 comandi.

## Come usarlo
- CLI: `/data/.local/bin/rtk`
- Wrapper per comandi: `rtk <comando>` (es. `rtk ls /data/OpenBot`)
- Versione installata: `1.4.0` (installato il 29/12/2026, checksum verificato)
- Plugin OpenCode: `/data/.config/opencode/plugins/rtk.ts` (attivo dal prossimo riavvio agente)
- `/data/.claude/CLAUDE.md` aggiornato con `@RTK.md`

## Installazione

Scarica l'edizione OSS della release `v1.4.0` dalla pagina [releases](https://github.com/rtk-ai/rtk/releases) (asset `rtk-oss-*`, verifica il checksum con `checksums.txt`) e posiziona il binario in `~/.local/bin/rtk`.

Il plugin per OpenCode (`/data/.config/opencode/plugins/rtk.ts`) è opzionale.

## Requisiti

- Nessuno per il binario statico.
- Plugin OpenCode opzionale.

## Perché integrarlo / Limiti
Consigliato per sessioni lunghe con output voluminosi. Non modifica i comandi, solo accorcia l'output.

## Voto: 5/5
Ottimo per risparmiare token, già verificato con misure concrete.
