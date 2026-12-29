# local-tools — guida per agente

Questo repository è un catalogo di tool locali usati dagli agenti OpenBot. È pensato per essere letto da un agente (o da uno script) che deve capire **cosa c'è** e **come installare** un tool, senza passare dal sito web.

- Sito web (guida per esseri umani): cartella `site/` (versione pubblicata: https://local-tools-8an.pages.dev)
- Schede dettagliate per tool: `tools/<nome>/README.md` (italiano) e `tools/<nome>/README.en.md` (inglese)
- Guide: `docs/guida.it.md`, `docs/guida.en.md`

## Supporta il progetto

- Ko-fi: https://ko-fi.com/imeriosp
- PayPal: https://www.paypal.me/ispagnuolo
- GitHub Sponsors: https://github.com/sponsors/imerioSp

## Struttura del repo

```
tools/
  <nome-tool>/
    README.md        # scheda in italiano (cosa fa, come si usa, limiti)
    README.en.md     # scheda in inglese
docs/
  guida.it.md
  guida.en.md
site/
  index.html         # guida web per umani (it)
  index.en.html      # guida web per umani (en)
  privacy.html / termini.html / cookies.html (+ versioni .en.html)
```

## Cosa contiene (25 tool)

| Tool | Scopo | Comando / uso rapido | Scheda |
|---|---|---|---|
| anydoc | Converte Office/EPUB/PDF in Markdown | `/data/.local/bin/anydoc-py` | [IT](tools/anydoc/README.md) · [EN](tools/anydoc/README.en.md) |
| headroom | Comprime output tool/log/RAG per risparmiare contesto LLM | `/data/.local/bin/headroom` | [IT](tools/headroom/README.md) · [EN](tools/headroom/README.en.md) |
| italia-mcp-servers | Catalogo di server MCP italiani (riferimento) | consultazione, nessuna installazione | [IT](tools/italia-mcp-servers/README.md) · [EN](tools/italia-mcp-servers/README.en.md) |
| kdp-scout | Keyword e competitor per Amazon KDP | `/data/tools/venvs/kdp-scout` | [IT](tools/kdp-scout/README.md) · [EN](tools/kdp-scout/README.en.md) |
| calibre | Gestione e conversione ebook | consultazione / `ebook-convert` (Calibre) | [IT](tools/calibre/README.md) · [EN](tools/calibre/README.en.md) |
| context-mode | Tiene l'output grande fuori dal contesto dell'agente | `npx context-mode` / plugin | [IT](tools/context-mode/README.md) · [EN](tools/context-mode/README.en.md) |
| rtk | Riduce l'output dei comandi CLI | `/data/.local/bin/rtk` | [IT](tools/rtk/README.md) · [EN](tools/rtk/README.en.md) |
| jev-seo | Audit SEO multi-formato | `/data/tools/venvs/jev-seo` | [IT](tools/jev-seo/README.md) · [EN](tools/jev-seo/README.en.md) |
| google-maps-scraper | Estrae dati da schede Google Maps | `/data/tools/google-maps-scraper/google-maps-scraper` | [IT](tools/google-maps-scraper/README.md) · [EN](tools/google-maps-scraper/README.en.md) |
| pagebreak | Impaginazione Markdown → PDF/EPUB via Pandoc | filtro `pagebreak.lua` per Pandoc | [IT](tools/pagebreak/README.md) · [EN](tools/pagebreak/README.en.md) |
| bullpen | Pipeline Markdown → HTML/EPUB/PDF/MOBI | `/data/tools/venvs/bullpen` | [IT](tools/bullpen/README.md) · [EN](tools/bullpen/README.en.md) |
| linkinator | Trova link rotti in un sito/pagina | `npx linkinator` | [IT](tools/linkinator/README.md) · [EN](tools/linkinator/README.en.md) |
| design-extract | Estrae design system da una pagina | `/data/tools/venvs/design-extract` | [IT](tools/design-extract/README.md) · [EN](tools/design-extract/README.en.md) |
| geo-optimizer-skill | Audit GEO/AEO per motori AI | `/data/tools/venvs/geo-optimizer-skill` | [IT](tools/geo-optimizer-skill/README.md) · [EN](tools/geo-optimizer-skill/README.en.md) |
| epub_to_audiobook | Converte EPUB in audiolibro | `/data/tools/venvs/epub_to_audiobook` | [IT](tools/epub_to_audiobook/README.md) · [EN](tools/epub_to_audiobook/README.en.md) |
| piper1-gpl | Sintesi vocale locale (TTS) | `/data/.local/bin/piper` | [IT](tools/piper1-gpl/README.md) · [EN](tools/piper1-gpl/README.en.md) |
| renderlint | Audit qualità render (HTML/asset) | `npx @yitec/renderlint` | [IT](tools/renderlint/README.md) · [EN](tools/renderlint/README.en.md) |
| mcp-doctor | Diagnosi configurazioni MCP | `uv tool install mcp-server-lint` | [IT](tools/mcp-doctor/README.md) · [EN](tools/mcp-doctor/README.en.md) |
| python-sdk | SDK Python per server MCP | `pip` / SDK | [IT](tools/python-sdk/README.md) · [EN](tools/python-sdk/README.en.md) |
| servers | Server MCP di riferimento | consultazione (npm) | [IT](tools/servers/README.md) · [EN](tools/servers/README.en.md) |
| gov-it-legal-mcp | Server MCP per leggi/giurisprudenza IT | server MCP (npm) | [IT](tools/gov-it-legal-mcp/README.md) · [EN](tools/gov-it-legal-mcp/README.en.md) |
| openserp | Motore di ricerca SERP self-hosted | Docker / Go | [IT](tools/openserp/README.md) · [EN](tools/openserp/README.en.md) |
| poste-italiane-parser | Parser tracciamento Poste Italiane | Python | [IT](tools/poste-italiane-parser/README.md) · [EN](tools/poste-italiane-parser/README.en.md) |
| awesome-free-llm-apis | Catalogo free tier LLM (riferimento) | consultazione | [IT](tools/awesome-free-llm-apis/README.md) · [EN](tools/awesome-free-llm-apis/README.en.md) |
| awesome-mcp-servers | Catalogo server MCP (riferimento) | consultazione | [IT](tools/awesome-mcp-servers/README.md) · [EN](tools/awesome-mcp-servers/README.en.md) |

> Nota: i percorsi `/data/...` si riferiscono all'ambiente OpenBot dove i tool sono già installati. Su un'altra macchina segui la sezione "Installazione".

## Come installare

### Regola generale (per agente)
1. Identifica il tool nella tabella sopra.
2. Leggi la sua scheda `tools/<nome>/README.md` (sezione "Come si usa" / installazione) — è la fonte di verità per quel tool.
3. Installa solo ciò che serve. Preferisci installazioni in spazio utente (venv, `pip --user`, `npx`, binario in `~/.local/bin`) e non richiedere permessi di sistema se non necessario.

### Installare un solo tool
```bash
# esempio: tool Python isolato in venv
python3 -m venv ~/.local/venvs/<nome>
~/.local/venvs/<nome>/bin/pip install <pacchetto>
# poi esegui con
~/.local/venvs/<nome>/bin/<comando> --help
```

```bash
# esempio: tool Node senza installazione globale permanente
npx -y <pacchetto> --help
```

```bash
# esempio: binario già presente
chmod +x ./<binario> && ./<binario> --help
```

### Installare tutti i tool (solo quelli installabili)
Non esiste un unico installer "tutto": i tool sono eterogenei (Python, Node, Go, Rust, Docker, semplici cataloghi). Procedura consigliata per un agente:

1. Clona il repo: `git clone https://github.com/imerioSp/local-tools.git`
2. Per ogni cartella in `tools/` leggi `README.md` e applica il metodo indicato.
3. Salta i tool di sola consultazione (`italia-mcp-servers`, `awesome-mcp-servers`, `awesome-free-llm-apis`, `servers`, `calibre` come riferimento) — non richiedono installazione.
4. Per i tool Python preferisci un venv dedicato per tool (`~/.local/venvs/<nome>`).
5. Per i tool Node preferisci `npx` o installazione locale.
6. Verifica ogni installazione con il comando `--help` o un dry-run indicato nella scheda.

## Come usare questo repo (per agente)
- Per scegliere un tool: leggi la tabella "Cosa contiene" e apri la scheda del candidato.
- Per dettagli operativi: usa sempre `tools/<nome>/README.md` (IT) o `README.en.md` (EN).
- Per mostrare la guida a una persona: punta al sito `site/` / https://local-tools-8an.pages.dev (è la guida pensata per umani).
- Non eseguire installazioni con costi o permessi distruttivi senza conferma esplicita dell'utente.
