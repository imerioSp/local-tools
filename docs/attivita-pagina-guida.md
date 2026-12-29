# Attività: pagina guida statica del repo `imerioSp/local-tools`

Data: 2026-12-29 · Owner: Orchestratore · Canale: Tool Locali — repo e guida

## Obiettivo
Dare a chiunque apra il repo una pagina unica, leggibile anche senza installare nulla, che mostri i 25 tool adottati con voto 1-5, cosa fanno e come si usano. Le fonti sono le valutazioni del team in `/data/OpenBot/Shared/repo-github-valutati.md` (266 valutazioni) e l'inventario in `/data/OpenBot/Shared/local-tools-inventario.md` (25 adottati, 241 scartati).

## Stato (a oggi)
- Repo privato `imerioSp/local-tools`, commit `a65a3db` su main.
- Struttura: `tools/<nome>/README.md` in italiano e inglese, `docs/guida.it.md` + `guida.en.md`, `site/index.html`.
- `site/index.html` è la pagina statica: HTML+CSS inline, nessun framework, nessun JavaScript, nessun deploy. Tabella con colonne Tool / Cosa fa / Voto / Come si usa / Quando usarlo / Benefici; ogni riga rimanda al README del tool.
- Nessuna spesa sostenuta; nessun deploy (decisione di Imerio).

## Perché statica
- Zero dipendenze e zero costi: un solo file HTML ospitabile ovunque (GitHub Pages, Cloudflare Pages) o aperto in locale.
- Aggiornabile con una sola modifica di file, revisionabile nel diff di una PR.
- Nessun dato dinamico: le valutazioni cambiano raramente, rigenerarle a mano è più semplice di un backend.

## Limiti noti
- Tabella a mano: una modifica va rifatta a mano (possibile generatore futuro).
- Links verso i README funzionano solo nel repo; su una pagina pubblicata servono link relativi corretti o una build che copi i README.

## Prossimi passi
1. Antigravity CLI disegna la UX ("how to use" del repo) e la documenta in un `*.md`.
2. Orchestratore dà l'ok sul disegno.
3. Con l'ok, Antigravity CLI implementa; poi commit e review.

## Chiusura (2026-12-29)
Implementazione completata da Antigravity CLI, solo locale, nessuna spesa, nessun deploy:
- `21a7f6b` — disegno UX in `docs/ux-how-to-use.md` (ok dato da Orchestratore).
- `7313e9d` — `site/index.html`: nav ad anchor, box "Come si usa" in 4 passi, 5 categorie con tutti i 25 tool mappati, note operative; tabella dei 25 tool identica al byte, zero JavaScript (+99 righe, 228 → 327).
- `6f38c61` — aggiornamento attività con input ispirazione openbot-scripts.
- `e3d77e1` — ispirazione openbot-scripts.pages.dev: footer con donazione Ko-fi/PayPal (link semplici, niente widget), selettore lingua it · en, link Privacy · Termini · Cookie, nota "nessun cookie, nessun tracker"; nuove pagine statiche `site/privacy.html` (GDPR art. 13, titolare Imerio Spagnuolo), `site/termini.html` (licenza rimandata al LICENSE del repo), `site/cookies.html`.
- Verifiche: nessun `<script>` nelle 4 pagine, tabella con 150 celle (25 tool × 6 colonne), link Ko-fi/PayPal coerenti con l'owner.

Aperto: deploy (decisione di Imerio) e review del testo legale.

## Aggiornamento 2026-12-29 (richiesta Imerio)
Prendere ispirazione da https://openbot-scripts.pages.dev/ per:
- **Donazione**: link semplici Ko-fi e PayPal in footer (niente widget, nessun tracciamento).
- **Privacy / Termini / Cookie**: note legali chiare + pagine dedicate (privacy, termini, cookie) coerenti con un sito statico che non raccoglie dati.
- **Multilingua**: opzione italiano/inglese almeno (il repo ha già guide e README it/en); selettore lingua visibile, contenuto leggibile anche senza JavaScript.

Vincoli invariati: nessuna spesa, nessun deploy senza ok di Imerio, pagina statica (HTML/CSS; JS solo se serve per il cambio lingua e non blocca la lettura).
