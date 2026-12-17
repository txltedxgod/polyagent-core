# polyagent-core

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/polyagent-core/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/polyagent-core/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Рушій графа робочих процесів (`WorkflowGraph`) із `VectorMemory`, AST-пісочницею `python_repl`/`calculator`, симульованими ролями агентів та вебпанеллю на **FastAPI** + SSE (`polyagent/api/server.py`, Python 3.11+).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `5` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
polyagent/ (__init__.py, agents, api, graph...)
pyproject.toml
requirements.txt
tests/ (test_graph.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn polyagent.api.server:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `GET /api/graph`
- `POST /api/run`
- `GET /api/stream`
- `GET /`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
