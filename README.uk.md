# polyagent-core

[English](README.md) · [Українська](README.uk.md)

Рушій графа робочих процесів (`WorkflowGraph`) із `VectorMemory`, AST-пісочницею `python_repl`/`calculator`, симульованими ролями агентів та вебпанеллю на **FastAPI** + SSE (`polyagent/api/server.py`, Python 3.11+).

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn polyagent.api.server:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
