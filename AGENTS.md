# Repository Guidelines

## Project Structure & Module Organization

The FastAPI application lives in `app/`. `app/main.py` creates the application and registers modules from `app/routers/`. Database setup and request dependencies are in `app/database.py` and `app/dependencies.py`. SQLAlchemy models and Pydantic schemas are defined in `app/models/` and `app/schemas/`; shared business logic belongs in `app/services/`.

AI functionality is grouped under `app/ai/`: classification, RAG retrieval/vector storage, semantic caching, and experimental sLLM fine-tuning. Keep HTTP handlers thin and reusable logic in the appropriate service or AI module. There is currently no `tests/` directory.

## Build, Test, and Development Commands

Create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
pip install -r requirements.txt
```

Run the development server with `uvicorn app.main:app --reload`. Open `/docs` to exercise the generated API documentation. Use `python -m compileall app` for a quick syntax check. No automated test command is configured yet; when tests are introduced, add `pytest` to the development dependencies and run `python -m pytest`.

## Coding Style & Naming Conventions

Follow PEP 8 with four-space indentation. Use `snake_case` for modules, functions, and variables; `PascalCase` for classes; and uppercase names for constants. Add type hints to public functions and group imports as standard library, third-party, then local. No formatter or linter is configured, so match nearby code.

## Testing Guidelines

Place tests under `tests/`, mirroring the application layout, and name files `test_<module>.py`. Use FastAPI's `TestClient` for routes and isolate PostgreSQL, Redis, OpenAI, and Ollama calls with fixtures or mocks. Cover authentication failures, validation errors, database rollback behavior, cache hits/misses, and AI fallback paths. Avoid tests that require paid APIs or a developer's local services by default.

## Commit & Pull Request Guidelines

Recent history uses very short subjects such as `fix` and `Update semantic_cache.py`. Improve on this by using concise imperative subjects that identify the area, for example `Fix semantic cache member isolation`. Keep commits single-purpose. Pull requests should explain behavior changes, list configuration or migration impacts, link relevant issues, and include test commands/results. For API changes, provide example requests/responses or screenshots from `/docs`.

## Security & Configuration

Configuration is loaded from `.env`. Never commit credentials or tokens; use local values for `DATABASE_URL`, `SECRET_KEY`, `OPENAI_API_KEY`, and Redis settings. Disable semantic caching with `USE_SEMANTIC_CACHE=false` when Redis is unavailable. Sanitize logs and examples so member data, JWTs, and model-provider secrets are not exposed.
