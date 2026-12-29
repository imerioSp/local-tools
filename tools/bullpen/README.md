# bullpen

## Cosa fa
Pipeline Markdown → HTML/EPUB/PDF/MOBI, con pacchetti a due livelli e verifica output. Licenza MIT, 9 stelle, ultimo push il 09/04/2026 (8+ mesi): template per singolo libro, non CLI globale.

## Benefici
- Converte Markdown in vari formati di libro e verifica l'output.
- Testato su libro minimo: PDF, EPUB, MOBI e pacchetti creati, tutti gli spot-check superati.

## Come usarlo
- Si usa copiando il template per libro (non installare globalmente).
- Script di build: `build.sh`, `generate_final.py`, `package.sh`, `check-outputs.sh`
- Versione: non specificata (n/d)

## Installazione

```bash
git clone https://github.com/benhowdle89/bullpen.git
cd bullpen
pip install -r requirements.txt
```

Non si installa globalmente: si copia il template per ogni libro ed eseguono gli script (`build.sh`, `generate_final.py`, `package.sh`).

## Requisiti

- Python 3.
- Pandoc e Vale.
- Calibre opzionale (serve per generare i MOBI).

## Perché integrarlo / Limiti
Utile per editori KDP e pubblicatori e-commerce. Non è un CLI globale: va copiato per ogni libro.

## Voto: 4/5
Pipeline ebook già testata. Template per libro, non installazione globale.
