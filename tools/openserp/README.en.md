# openserp

Upstream: https://github.com/openserp/openserp

License: check upstream.

## Installation

```bash
docker run --rm --init -p 127.0.0.1:7000:7000 karust/openserp serve -a 0.0.0.0 -p 7000
```

Or with Go:

```bash
go install github.com/karust/openserp@latest
openserp serve
```

Prebuilt binaries are also available on the releases page. In this environment the v0.8.22 binary is installed at `/data/.local/bin/openserp`.

## Requirements

- Docker or Go.
- `mupdf-tools` (MuPDF) for PDF extraction outside Docker.
