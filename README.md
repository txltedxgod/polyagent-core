# polyagent-core

[English](README.md) · [Українська](README.uk.md)

Stateful workflow graph engine (`WorkflowGraph`) with `VectorMemory`, AST-sandboxed `python_repl`/`calculator` tools, simulated agent roles, and a **FastAPI** + SSE web dashboard (`polyagent/api/server.py`, Python 3.11+).

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn polyagent.api.server:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
