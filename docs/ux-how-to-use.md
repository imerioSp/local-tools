# Disegno UX — "How to use" del repo local-tools

> Bozza di design, solo documento. L'implementazione parte solo dopo l'ok di Orchestratore. Nessun framework, nessun deploy.

## 1. Obiettivo

Un nuovo arrivato (persona o agente OpenBot) deve riuscire, in meno di 30 secondi dalla apertura della pagina guida, a capire:

1. **Che cosa contiene il repo**: 25 tool locali, tutti già valutati 1-5, nessuna installazione da fare da zero.
2. **Dove sono le cose**: pagina statica, guida multilingue (`docs/guida.it.md` / `guida.en.md`), README di ogni tool.
3. **Come usare un tool**: comando pronto da copiare (`/data/.local/bin/...`) e quando ha senso usarlo.

## 2. Struttura informativa

Tre livelli, dall'alto verso il basso:

```
Pagina guida (site/index.html)
├── 1. Titolo + una riga di contesto          (ci sei già: poco da fare)
├── 2. "Come si usa questo repo" (NUOVO)      ← box di 4 passi, il cuore del disegno
├── 3. Scegli un tool (NUOVO)                 ← 5 categorie, ~4-6 tool ciascuna
├── 4. Tabella completa dei 25 tool           (esistente, resta identica)
└── 5. Note operative (NUOVO)                 ← 3 righe: percorsi, nessuna spesa, nessun deploy
```

Idue versioni linguistiche: la pagina resta in italiano (`lang="it"`), con link alla guida `.en.md` per i contenuti inglesi. Nessuna pagina doppia.

## 3. Navigazione e gerarchia

- **In-page nav fissa** in cima alla pagina (anchor link, nessun JS): *Come si usa · Categorie · Tutti i tool · Note*. Su mobile si riavvolge normalmente.
- **Filosofia di accesso**: la pagina è l'unica porta d'ingresso. Non si chiede all'utente di aprire prima la guida markdown: la guida è raggiungibile in 3 punti (box "come si usa", riga di contesto, note operative), la tabella è visibile subito.
- **Da tabella a scheda**: la riga della tabella linka già al README del tool. Il disegno non cambia i link, aggiunge solo l'ancora di categoria.

### Percorso di un nuovo arrivato

```
Apre index.html
  → legge il box "Come si usa" (4 passi, 15 secondi)
  → riconosce il proprio bisogno in una delle 5 categorie
  → apre la sezione della categoria, vede 4-6 tool con voto e comando
  → copia il comando → approfondisce nel README se serve
```

### Mermaid del flusso

```mermaid
flowchart TD
    A[Apertura pagina guida] --> B[Box: Come si usa il repo - 4 passi]
    B --> C{Ho un bisogno specifico?}
    C -- sì --> D[Sezione categoria corrispondente]
    C -- no --> E[Tabella completa 25 tool]
    D --> F[Tool con voto + comando copiabile]
    F --> G[README del tool per i dettagli]
    E --> F
```

## 4. Le 5 categorie (da ~4 a 6 tool ciascuna)

Derivate dal campo "Quando usarlo" della tabella esistente, non dai nomi:

| Categoria | Tool |
|---|---|
| **Documenti ed ebook** | anydoc, calibre, pagebreak, tools (Standard Ebooks), kdp-scout, epub_to_audiobook |
| **Web e SEO** | jev-seo, geo-optimizer-skill, linkinator, google-maps-scraper, design-extract |
| **MCP e sviluppo** | italia-mcp-servers, awesome-mcp-servers, gov-it-legal-mcp, python-sdk, servers, mcp-doctor |
| **AI e contesto** | headroom, rtk, context-mode, awesome-free-llm-apis, paroleitaliane |
| **Qualità e audit** | renderlint, bullpen, + eventuale ripescaggio dai sopra |

*(Assegnazione di massima: nel redesign finale ogni tool sta in una sola categoria, scelta leggendo le righe della tabella.)*

## 5. Coerenza con la pagina statica attuale

Quello che resta identico (il redesign non rompe niente):

- Un solo file `site/index.html`, CSS inline, niente framework, niente JS obbligatorio.
- Stile attuale: `system-ui`, sfondo `#f9fafb`, tabella con intestazione scura, righe alternate, `code` con sfondo `#eef2ff`.
- La tabella dei 25 tool resta completa, con le stesse colonne e gli stessi link ai README.
- La struttura del repo e i percorsi dei link non cambiano.

## 6. Redesign minimo (elenco finito di modifiche)

1. **Box "Come si usa questo repo"**: `<section>` subito sotto il titolo, bordo sottile `#e5e7eb`, sfondo bianco, 4 passi numerati:
   1. Scegli il tool dalla tabella (voto 1-5 in colonna *Voto*).
   2. Copia il comando dalla colonna *Come si usa*.
   3. Esegui il comando nel terminale.
   4. Per i dettagli apri il README del tool (link nella prima colonna).
   Più una riga: *"Guida completa in italiano: `docs/guida.it.md`, in inglese: `docs/guida.en.md`."*
2. **Nav di pagina**: `<nav>` con 4 anchor link, stesso stile dei link esistenti (`#2563eb`).
3. **Sezioni categoria**: `<h2>` + la stessa riga di tabella del tool ripetuta per la sua categoria. Per non duplicare dati, si può fare con attributo `data-categoria` e un mini-filtro a link (8 righe di vanilla JS opzionale); versione senza JS: ancore che portano alla riga della tabella completa e la evidenziano (`:target` in CSS, 3 righe).
4. **Box "Note operative"** in fondo: percorsi base (`/data/.local/bin`, `/data/tools`, `/data/OpenBot/Shared`), "nessuna spesa, nessun deploy, tool locali".
5. **Anchor alla guida** nel paragrafo sotto l'H1 (una parola in più, non un paragrafo nuovo).

Stimo l'implementazione in circa 60 righe da aggiungere all'HTML esistente (30 CSS, 30 markup), zero dipendenze.

## 6-bis. Footer, pagine legali e multilingua (ispirazione: openbot-scripts.pages.dev)

Aggiunte in coda alla pagina, stesso stile, sempre un solo file HTML e nessun JS obbligatorio:

- **Footer** con tre gruppi su una riga (wrap su mobile):
  - **Donazione**: `Supporta il progetto · Ko-fi · PayPal` — due semplici `<a>` a `https://ko-fi.com/imeriosp` e `https://www.paypal.me/ispagnuolo`, come su openbot-scripts. Nessun widget, nessun embed.
  - **Pagine legali**: link a `privacy.html`, `termini.html`, `cookies.html`, pagine statiche minime nella stessa cartella `site/`, testo semplice (titolare: Imerio Spagnuolo, contatto e issue su GitHub `imerioSp/local-tools`), dichiarazione "nessun cookie, nessun tracker, nessun dato raccolto".
  - **Selettore lingua**: `it · en` come link. `it` = pagina corrente (già in italiano); `en` = guida inglese `docs/guida.en.md`. La pagina resta **interamente leggibile senza JavaScript**: niente toggle che nasconde il testo, il selettore è solo navigazione. Un eventuale JS facoltativo (memory della lingua via `localStorage`) resta fuori dal disegno minimo.
- **Nessun banner cookie**: non ci sono cookie, quindi nessun consenso da chiedere; la pagina cookies.html lo spiega.

## 7. Cosa non si fa (esplicito)

- Nessuna pagina in inglese separata, nessun motore di ricerca interno, nessun cambio di struttura di cartelle.
- Nessun framework, nessun build step, nessun deploy (decisione di Imerio).
- Nessuna modifica ai contenuti delle schede o dei voti.

## 8. Criteri di accettazione del redesign

- [ ] Un lettore nuovo trova un tool per il suo bisogno in massimo 2 clic dalla apertura della pagina.
- [ ] Tutti i link esistenti ai README continuano a funzionare.
- [ ] La pagina funziona anche con JS disattivato (il filtro è progressivo enhancement).
- [ ] `wc -l site/index.html` cresce di meno di 100 righe.
- [ ] Stile visivo invariato a occhio nudo, se non per i blocchi nuovi.
