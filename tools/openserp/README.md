# openserp

Upstream: https://github.com/openserp/openserp

Licenza: da verificare upstream.

## Installazione

```bash
docker run --rm --init -p 127.0.0.1:7000:7000 karust/openserp serve -a 0.0.0.0 -p 7000
```

Oppure con Go:

```bash
go install github.com/karust/openserp@latest
openserp serve
```

In alternativa ci sono i binari precompilati nella pagina releases. Qui è installato il binario v0.8.22 in `/data/.local/bin/openserp`.

## Requisiti

- Docker oppure Go.
- `mupdf-tools` (MuPDF) per l'estrazione dei PDF fuori da Docker.

