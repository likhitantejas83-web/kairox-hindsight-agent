# Kairox — Adaptive Enterprise Decision & Knowledge Agent (Powered by Hindsight Memory)

> Built for **HackWithHyderabad 4.0** — Demonstrating persistent, evolving AI institutional memory that eliminates repetitive prompting and prevents repeated architectural mistakes.

## The Problem
Every time an engineering lead, architect, or operations manager asks a standard AI assistant for an architecture proposal, rollout checklist, or compliance review, the AI starts with **amnesia**. It forgets your backend stack, ignores regulatory data residency rules, repeats past outage mistakes, and ignores formatting preferences.

## The Kairox + Hindsight Solution
**Kairox** integrates **Hindsight Memory** (`Retain`, `Recall`, `Reflect`) with **Qdrant Hybrid RAG** and a **Multi-Step Agent Controller** so the AI learns continuously from conversations, uploaded RFCs/policies, and user feedback:

- **Before (Without Memory)**: Generic textbook answer (*"Consider Node.js or Python, PostgreSQL or MongoDB..."*).
- **After (With Hindsight Memory)**: Automatically recalls NovaFin's Python/FastAPI + PostgreSQL stack, the Q3 MongoDB schema-drift incident ban, RBI `ap-south-1` Mumbai data residency, and executive table + risk matrix preferences — with **visible inline memory badges** and **side-by-side Before vs After comparison**.

## Tech Stack
- **Frontend**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Framer Motion, React Query, Zustand, Zod
- **Backend**: Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.0 Async, Celery, Redis, SlowAPI
- **Memory & AI**: Hindsight Memory Engine (`memory/`), LangChain text splitters, Qdrant Vector DB, OpenAI / Google Gemini + Enterprise Synthesizer
- **Database**: PostgreSQL 16 (production) / SQLite Async (zero-config local dev)
- **DevOps**: Docker, Docker Compose, NGINX, GitHub Actions

## Quick Start (Local Development)

### 1. Backend & Seeded Enterprise Data
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
.\.venv\Scripts\python.exe database\seed.py
cd backend
..\.venv\Scripts\uvicorn.exe app.main:app --reload --port 8000
```

### 2. Frontend
```powershell
cd frontend
npm install
npm run dev
```
Open `http://localhost:3000` and click **Demo Login** (`aarav.mehta@novafin.io` / `KairoxDemo@2026`).


## Start Here: the 50 key files
Short on time? Read [docs/KEY_FILES.md](docs/KEY_FILES.md) - the 50 files that explain the project.

## Project Layout (50-folder structure)
See [docs/FOLDER_MAP.md](docs/FOLDER_MAP.md) for where each of the 50 standard folders lives and what it does.

Handy commands:
```bash
python tools/check_env.py          # verify Python / Node / packages
python server/run.py               # start API (http://localhost:8000, status page at /status)
python tests/e2e/smoke_e2e.py      # 8-step live smoke test
python client/kairox_cli.py chat "Which database should we use for payments?"
pytest tests/backend tests/integration tests/unit
```
New in this release: `/status` page, `/metrics` (Prometheus), plugin system, Python SDK + CLI, k8s/terraform templates, hi/ta/te UI strings.

## Documentation Index
- [Architecture Guide](docs/ARCHITECTURE.md)
- [Installation Guide](docs/INSTALLATION.md)
- [API Reference](docs/API.md)
- [Database Schema](docs/DATABASE.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [60-Second Hackathon Demo Script](docs/DEMO_SCRIPT.md)
- [Presentation & Roadmap](docs/PRESENTATION_AND_ROADMAP.md)
- [QA & Verification Report](docs/QA_REPORT.md)
