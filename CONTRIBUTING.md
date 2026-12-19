# Contributing to Kairox

Thanks for helping! Quick path:

1. Fork and clone, then run `python tools/check_env.py`.
2. Backend: `pip install -r backend/requirements.txt` and `pytest tests/backend tests/integration tests/unit`.
3. Frontend: `cd frontend && npm install && npx tsc --noEmit && npm test && npm run build`.
4. Open a pull request using the template. Keep changes focused and add a test for new behaviour.

Good first areas: new plugins (`backend/app/plugins/`), more UI languages (`frontend/src/locales/`), more sample documents (`data/sample_docs/`).
Report security issues privately - see [SECURITY.md](SECURITY.md).
