# Redesign mobile-first responsive — site/ di imerioSp/local-tools

Autore: PixelBot (UI / Visual Designer) · Data: 2026-12-29 · Stato: analisi di dettaglio, nessuna implementazione.

Ispirazione: https://openbot-scripts.pages.dev/ (stesso owner). Nessun framework, nessun JavaScript obbligatorio, nessun deploy.

## 1. Diagnosi dello stato attuale

Analisi di `site/index.html`, `privacy.html`, `termini.html`, `cookies.html`:

- **Zero media query** in tutte le 4 pagine: il layout non adatta nulla sotto il desktop.
- **Tabella a 6 colonne** ("Tutti i tool": Tool, Cosa fa, Voto, Come si usa, Quando usarlo, Benefici) su 25 righe: su mobile da 360px il testo si comprime, le colonne collassano, righe illeggibili o scroll orizzontale.
- **`cat-grid` e layout principali** usano `grid`/`flex` senza limiti: le colonne restano multi-colonna anche su schermi stretti.
- **Nessun contenitore max-width** (`--wrap`): il contenuto si allarga a tutto lo schermo su desktop grande e resta stretto senza ritmo su mobile.
- **Meta viewport presente** (bene), ma non sfruttato.
- Pagine legali (privacy/termini/cookies) senza nav di ritorno né strutturazione tipografica: muri di testo anche su mobile.
- Footer: già coerente per contenuti (lingua, donazione, legali) ma non per layout responsive.

## 2. Cosa prendiamo da openbot-scripts.pages.dev

Riferimenti misurati sul codice reale del sito:

- **Design token CSS** come custom properties: `--bg/--surface/--text/--text-2/--accent/--border/--radius/--sans/--mono/--wrap: 1120px`. Portiamo gli stessi nomi/valori per coerenza visiva con l'altro progetto.
- **Breakpoint misurati**: `max-width: 720px`, `max-width: 960px`, `min-width: 720px`, `min-width: 1024px` + `prefers-reduced-motion: reduce`.
- **Mobile-first**: base = una colonna; `@media (min-width: …)` aggiunge colonne.
- **Griglie che collassano**: `repeat(3, minmax(0,1fr))` su desktop → `1fr` su mobile.
- **Nav compatta** con header sticky semplice; badge/pill per piattaforme e ruoli (noi: categorie e voti).
- **Card con `chead`/`cbody`** al posto di righe tabellari pesanti su mobile.
- **Accessibilità**: `focus` visibile (colore dedicato `--focus: #FBBF24`), ARIA sulla nav, contrasto AA su fondo scuro.

## 3. Requisiti del redesign (cosa Antigravity CLI deve implementare)

### R1 — Base mobile (360–719px, layout di partenza)
- Una sola colonna: header, hero `local-tools`, box "Come si usa", categorie, tabella, note, footer in verticale.
- Contenitore: `max-width: var(--wrap: 1120px)`, `margin-inline: auto`, `padding-inline: clamp(16px, 4vw, 24px)`.
- Tipografia mobile-first: `font-size: 16px` base, titoli in scala fluida via `clamp()` (es. `h1: clamp(1.6rem, 5vw, 2.4rem)`).
- Touch target ≥ 44×44px su link e nav.

### R2 — Tabella dei 25 tool senza distruggerla
- **Vincolo assoluto**: righe, voti, link ai README e contenuto restano identici; cambia solo la presentazione.
- Desktop ≥ 960px: la tabella attuale a 6 colonne resta (con stile da token).
- Sotto 960px: trasformare ogni riga in **card** con l'attributo `data-label` su ogni `<td>` (pattern CSS-only, zero JS): label della colonna davanti al valore, voto come badge/pill colorato (5 = accent, 4 = surface-2, ecc.).
- Alternativa ammessa: nascondere le colonne "Benefici" e "Quando usarlo" sotto 720px, lasciando Tool/Cosa fa/Voto/Come si usa, con le altre visibili in detail/summary. Preferito: pattern card + data-label.
- `overflow-x: auto` sul wrapper tabella come rete di sicurezza.

### R3 — Categorie
- `cat-grid`: `1fr` base → `repeat(2, 1fr)` da 720px → `repeat(3, 1fr)` da 1024px.
- Ogni categoria come card con bordo `--border` e sfondo `--surface`.

### R4 — Header e nav
- Header sticky compatto: brand `local-tools` a sinistra, nav ad anchor a destra; su mobile la nav va a capo o in fila scrollabile (`overflow-x: auto`, scrollbar nascosta), niente hamburger obbligatorio perché gli anchor sono pochi (4 voci).
- Anno/nav con `aria-label="Sezioni"`.

### R5 — Pagine legali
- privacy.html, termini.html, cookies.html: stesso header/tokne/layout, contenuto su una colonna a larghezza lettura (`max-width: 72ch`), link "← Torna alla guida" in alto.
- Footer identico alle 4 pagine (oggi è già in index, va uniformato).

### R6 — Footer
- Colonna singola su mobile, riga flessibile da 720px: selettore lingua · Ko-fi · PayPal · Privacy · Termini · Cookie · link GitHub.
- Nota "nessun cookie, nessun tracker" invariata.

### R7 — Qualità e vincoli
- Zero JavaScript obbligatorio (la pagina resta leggibile e funzionante senza JS).
- Zero framework, CSS inline in `<style>` come oggi.
- `prefers-reduced-motion: reduce` (nessuna animazione comunque prevista: dichiararlo è opzionale).
- Focus visibile con `--focus` su ogni link/elemento interattivo.
- Contrasto AA (testo `--text` su `--bg`).
- Niente deploy, niente spese, niente modifiche a contenuti, voti, link o testi legali.

## 4. Verifica a vista (checklist)

- [ ] 360px: nessuno scroll orizzontale su index, privacy, termini, cookies.
- [ ] 360px: le 25 righe della tabella sono card leggibili, ogni campo con la sua etichetta.
- [ ] 768px: categorie su 2 colonne, tabella in transizione leggibile.
- [ ] ≥1024px: layout a 3 colonne categorie e tabella completa a 6 colonne.
- [ ] Tabella identica nei dati: 25 tool, stessi voti, stessi link (verifica diff contenuto).
- [ ] Focus visibile da tastiera su nav e link.
- [ ] Zero `<script>` nelle 4 pagine.
- [ ] Footer identico nelle 4 pagine.

## 5. Riparto del lavoro

- **PixelBot** (questo documento): analisi, token, requisiti, checklist.
- **Antigravity CLI** (con agy): implementazione in `site/` seguendo R1–R7, commit locale, report dei file cambiati. Stop su deploy e spese.
