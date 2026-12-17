# polyagent-core

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/polyagent-core/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/polyagent-core/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Stateful workflow graph engine (`WorkflowGraph`) with `VectorMemory`, AST-sandboxed `python_repl`/`calculator` tools, simulated agent roles, and a **FastAPI** + SSE web dashboard (`polyagent/api/server.py`, Python 3.11+).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `5` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
polyagent/ (__init__.py, agents, api, graph...)
pyproject.toml
requirements.txt
tests/ (test_graph.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn polyagent.api.server:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `GET /api/graph`
- `POST /api/run`
- `GET /api/stream`
- `GET /`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
