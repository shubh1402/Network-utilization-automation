# Network Utilization Automation

## Commands
- Install: pip install -c constraints.txt -r requirements.txt -r requirements-dev.txt
- Regenerate lock: see the header comment in constraints.txt
- Env: copy .env.example to .env (DATA_SOURCE=demo needs no credentials)
- Lint: ruff check src tests
- Test: pytest -q
- Run: uvicorn src.api.app:app --reload
- Docker: docker build -t net-util . && docker run -p 8000:8000 --env-file .env net-util

Python >= 3.10. CI and Docker use 3.12.

## CI
.github/workflows/ci.yml runs on push to main and on all PRs:
ruff check src tests, then pytest -q. Lint failures block the tests.

## Rules
- Never commit .env, credentials, or real site data. Only .env.example.
- Run ruff and pytest before any commit.
- Do not push to main directly. Work on a branch and let me merge.
- Keep the full test suite passing. If a change requires deleting or
  skipping a test, stop and ask me first.
- Do not add dependencies without telling me why.
