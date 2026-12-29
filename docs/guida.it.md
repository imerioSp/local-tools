# Guida ai tool locali

## Introduzione

Questa cartella contiene la documentazione dei **25 tool locali adottati** nel progetto. Ogni tool ha una scheda dedicata in italiano (`<nome-tool>.it.md`) e in inglese (`<nome-tool>.en.md`), con le stesse sezioni: cosa fa, benefici, come usarlo, perché integrarlo (o limiti) e voto 1-5 con motivazione.

I tool sono installati o disponibili in percorsi locali (sotto `/data/.local/bin`, `/data/tools`, `/data/OpenBot/Shared`) e non richiedono spese aggiuntive. Nessuno è stato pubblicato né pushato su repository remoti.

## Tabella dei tool adottati

| Tool | Cosa fa | Voto | Come si usa (percorso/comando) | Quando usarlo | Beneficio principale |
|------|---------|------|-------------------------------|---------------|----------------------|
| anydoc | Office/EPUB/PDF → Markdown | 4/5 | `/data/.local/bin/anydoc-py` | Convertire documenti in Markdown | Testi pronti da pubblicare |
| headroom | Comprime output tool/log/RAG per LLM | 4/5 | `/data/.local/bin/headroom` | Sessioni lunghe con molto output | Risparmia token e contesto |
| italia-mcp-servers | Catalogo MCP italiani | 5/5 | Consultazione (nessuna installazione) | Trovare MCP italiani | Riferimento servizi PA |
| kdp-scout | Keyword e competitor KDP | 5/5 | `/data/tools/venvs/kdp-scout` | Pubblicare ebook su Amazon KDP | Ricerca keyword mirata |
| calibre | Gestione e conversione ebook | 5/5 | `/data/tools` | Lavorare con ebook | Conversione formati libro |
| awesome-mcp-servers | Catalogo server MCP | 4/5 | Consultazione (nessuna installazione) | Scoprire server MCP | Elenco curato MCP |
| gov-it-legal-mcp | Legislazione italiana e giurisprudenza | 5/5 | `/data/OpenBot/Shared/gov-it-legal-mcp-fork` | Consultare leggi italiane | Norme e giurisprudenza IT |
| tools (Standard Ebooks) | Toolset EPUB `se` CLI | 4/5 | `/data/.local/bin/se` | Creare EPUB professionali | Standard Ebooks |
| piper1-gpl | TTS locale veloce | 5/5 | `/data/.local/bin` (piper-it) | Sintesi vocale locale | Audio da testo senza cloud |
| python-sdk (MCP) | SDK Python per server/client MCP | 5/5 | `/data/tools/venvs/mcp-sdk` | Sviluppare server MCP | Standard ufficiale MCP |
| servers (MCP reference) | Raccolta server MCP di riferimento | 4/5 | Consultazione (nessuna installazione) | Esempi per scrivere MCP | Esempi di server MCP |
| pagebreak | Filtro Lua Pandoc per interruzioni pagina | 4/5 | `/data/.local/bin/pandoc`, `/data/tools/pagebreak/pagebreak.lua` | Impaginare ebook/PDF con Pandoc | Impaginazione documenti |
| mcp-doctor | Diagnosi e riparazione server MCP | 4/5 | `/data/.local/bin/mcp-doctor` | Controllare/fix configurazioni MCP | Checkup MCP |
| awesome-free-llm-apis | Catalogo free tier LLM | 4/5 | Consultazione (nessuna installazione) | Trovare LLM gratuiti | Elenco provider free LLM |
| geo-optimizer-skill | Audit GEO/AEO (score 0-100) | 5/5 | `/data/.local/bin/geo` | Valutare visibilità siti su AI | Fix prioritizzati SEO/GEO |
| bullpen | Markdown → HTML/EPUB/PDF/MOBI | 4/5 | Template per libro (copiare, non installare) | Produrre libri da Markdown | Conversione e verifica ebook |
| jev-seo | Audit SEO 52 regole, report PDF/XLSX/MD | 4/5 | `/data/.local/bin/jevseo` | Audit SEO di siti web | Report SEO multi-formato |
| linkinator | Checker link rotti HTML/URL | 5/5 | `/data/.local/bin/linkinator` | Controllare link in siti/documentazione | QA e CI sui link |
| google-maps-scraper | Scraper Google Maps (CLI/REST/MCP) | 5/5 | `/data/.local/bin/google-maps-scraper` | Ricerche di mercato locali | Dati attività locali da Maps |
| design-extract | Estrae design system (token, colori, componenti) | 5/5 | `/data/.local/bin/designlang` | Analizzare design di pagine web | Token CSS/FIGMA/Tailwind |
| renderlint | Lint UI renderizzata (contrasto, overflow, a11y) | 4/5 | `/data/.local/bin/renderlint` | Verificare interfacce utente prima della consegna | Fix suggeriti e screenshot |
| epub_to_audiobook | EPUB → audio/M4B (Edge/Piper/Azure/OpenAI/Gemini) | 4/5 | `epub-to-audiobook --doctor / --preview` | Produrre audiolibri da EPUB | Provider gratuiti inclusi |
| rtk | Proxy accorcia output comandi per l'agente | 5/5 | `/data/.local/bin/rtk` | Sessioni lunghe con output voluminosi | Risparmia token (fino al ~72%) |
| context-mode | Tiene output grande fuori dal contesto | 5/5 | `setup --agents opencode` | Sessioni lunghe con molti turni | Zero telemetria, riduce contesto |
| paroleitaliane | Liste parole italiane (1000 comuni, 280k, 660k, cognomi) | 3/5 | `/data/OpenBot/Shared/risorse-lingua/` | Keyword, vocabolario, filtri testi | Risorsa linguistica italiana |

## Come e quando usare i tool

- **Strumenti da riga di comando** (`/data/.local/bin`): qualsiasi, linkinator, geo-optimizer-skill, design-extract, renderlint, rtk, piper1-gpl, mcp-doctor, pandoc/pagebreak. Usali direttamente nel terminale.
- **Ambienti virtuali Python** (`/data/tools/venvs/...`): anydoc, kdp-scout, python-sdk. Attiva il venv prima di usare il modulo o il wrapper.
- **Cataloghi da consultare** (nessuna installazione): italia-mcp-servers, awesome-mcp-servers, awesome-free-llm-apis, servers. Leggili come riferimento quando cerchi un MCP o un LLM gratuito.
- **Fork già in uso**: gov-it-legal-mcp si trova in `/data/OpenBot/Shared/gov-it-legal-mcp-fork`, nessuna nuova installazione necessaria.
- **Risorse lingue**: paroleitaliane si legge direttamente da `/data/OpenBot/Shared/risorse-lingua/`.

## Consigli pratici

1. **Risparmia token nelle sessioni lunghe**: usa `rtk` o `context-mode` prima di lanciare comandi con output molto grande (log, test, crawler).
2. **Controlla i link prima di pubblicare**: lancia `linkinator` sui file HTML per evitare link rotti.
3. **Verifica le interfacce**: usa `renderlint` prima di consegnare UI, per contrasto, accessibilità e overflow.
4. **Converti documenti**: `anydoc` e `calibre` coprono Office/EPUB/PDF → Markdown e gestione ebook.
5. **TTS in italiano**: `piper1-gpl` è già disponibile come `piper-it`, senza costi cloud.
6. **SEO e GEO**: `jev-seo` per audit SEO classici, `geo-optimizer-skill` per visibilità su motori di risposta AI.
7. **Leggi italiane**: `gov-it-legal-mcp` è il fork già pronto per Normattiva e giurisprudenza amministrativa.
8. **Non installare due volte**: i tool cataloghi (italia-mcp-servers, awesome-mcp-servers, awesome-free-llm-apis, servers) non si installano, si consultano.
