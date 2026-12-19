# Kairox MVP - Project File Details

Total files: **220** (including this one)


## Root

| File | Lines | Purpose |
|---|---|---|
| `.env.example` | 52 | KAIROX - Enterprise Hindsight AI Agent |
| `.gitignore` | 18 | Python |
| `README.md` | 62 | Kairox — Adaptive Enterprise Decision & Knowledge Agent (Powered by Hindsight Memory) |

## .github/

| File | Lines | Purpose |
|---|---|---|
| `.github/PULL_REQUEST_TEMPLATE.md` | 4 | # What changed |
| `.github/workflows/ci.yml` | 41 |  |

## ai/

| File | Lines | Purpose |
|---|---|---|
| `ai/__init__.py` | 6 | Kairox AI Agent, RAG Pipeline, Tools, and LLM Gateway. |
| `ai/agent.py` | 209 | Kairox Agent Controller: full multi-step reasoning, recall, RAG, tool calling, retain & reflection. |
| `ai/llm.py` | 185 | Unified LLM Gateway supporting OpenAI, Google Gemini, and deterministic enterprise synthesis. |
| `ai/prompts.py` | 33 | Prompt templates for Kairox Enterprise Decision & Knowledge Agent. |
| `ai/rag.py` | 205 | Enterprise RAG Pipeline: PDF/DOCX/TXT/CSV parsing, chunking, Qdrant + SQL hybrid search. |
| `ai/tools.py` | 76 | Executable tools invoked by the Kairox AI Agent during multi-step reasoning. |

## assets/

| File | Lines | Purpose |
|---|---|---|
| `assets/README.md` | 2 | assets |
| `assets/architecture.svg` | 10 |  |
| `assets/logo.svg` | 1 |  |

## backend/

| File | Lines | Purpose |
|---|---|---|
| `backend/app/__init__.py` | 1 |  |
| `backend/app/api/__init__.py` | 1 |  |
| `backend/app/api/deps.py` | 49 | FastAPI dependency injection for authentication and RBAC. |
| `backend/app/api/v1/__init__.py` | 1 |  |
| `backend/app/api/v1/admin.py` | 38 | Admin Panel API endpoints (RBAC protected). |
| `backend/app/api/v1/agent.py` | 76 | AI Agent chat, streaming, conversation history, and feedback learning endpoints. |
| `backend/app/api/v1/analytics.py` | 20 | Analytics & Business Intelligence API endpoints. |
| `backend/app/api/v1/auth.py` | 30 | Authentication API endpoints. |
| `backend/app/api/v1/documents.py` | 50 | Knowledge Base Document Upload & Management API endpoints. |
| `backend/app/api/v1/memory.py` | 76 | Hindsight Memory API endpoints. |
| `backend/app/api/v1/search.py` | 59 | Unified Semantic & Keyword Search across Memories, Documents, and Conversations. |
| `backend/app/api/v1/users.py` | 72 | User profile and notifications API endpoints. |
| `backend/app/constants/__init__.py` | 28 | App-wide fixed values: roles, limits, intents and error codes. |
| `backend/app/controllers/__init__.py` | 1 | Controllers: request handling that orchestrates services and views (MVC layer). |
| `backend/app/controllers/system_controller.py` | 45 | System endpoints: /status (HTML), /metrics (Prometheus) and /api/v1/system/info (JSON). |
| `backend/app/core/__init__.py` | 1 |  |
| `backend/app/core/config.py` | 74 | Application configuration using Pydantic Settings. |
| `backend/app/core/logging.py` | 38 | Structured JSON-friendly logging configuration for Kairox backend. |
| `backend/app/core/rate_limit.py` | 13 | API rate limiting using slowapi with safe test/dev bypasses if needed. |
| `backend/app/core/security.py` | 68 | JWT authentication, bcrypt password hashing, and RBAC helpers. |
| `backend/app/db/__init__.py` | 1 |  |
| `backend/app/db/base.py` | 29 | SQLAlchemy declarative base with common UUID and timestamp helpers. |
| `backend/app/db/session.py` | 43 | Async SQLAlchemy engine and session management. |
| `backend/app/main.py` | 92 | Kairox FastAPI Application Entrypoint. |
| `backend/app/middleware/__init__.py` | 4 |  |
| `backend/app/middleware/metrics.py` | 54 | In-process request metrics rendered in Prometheus text format (no extra dependency). |
| `backend/app/middleware/request_context.py` | 40 | Pure-ASGI middleware: request id, timing header and metrics (safe for SSE streaming). |
| `backend/app/models/__init__.py` | 1 |  |
| `backend/app/models/entities.py` | 242 | SQLAlchemy ORM models covering all 13 enterprise tables. |
| `backend/app/plugins/__init__.py` | 33 | Tiny plugin registry. Plugins are callables registered against named hooks. |
| `backend/app/plugins/pii_redactor.py` | 16 | Built-in plugin: masks emails, phone numbers and card-like numbers before text is stored. |
| `backend/app/repositories/__init__.py` | 1 |  |
| `backend/app/repositories/repositories.py` | 119 | Repository pattern encapsulating database queries across entities. |
| `backend/app/schemas/__init__.py` | 1 |  |
| `backend/app/schemas/schemas.py` | 164 | Pydantic v2 request and response schemas with strict validation. |
| `backend/app/services/__init__.py` | 1 |  |
| `backend/app/services/admin_service.py` | 100 | Admin monitoring, user management, and audit log service. |
| `backend/app/services/agent_service.py` | 222 | Service layer orchestrating AI Agent chat, side-by-side comparison, and feedback learning. |
| `backend/app/services/analytics_service.py` | 110 | Analytics and Business Intelligence service. |
| `backend/app/services/auth_service.py` | 177 | Authentication and user lifecycle service. |
| `backend/app/services/document_service.py` | 140 | Service layer for Knowledge Base uploads, validation, RAG indexing, and search. |
| `backend/app/services/memory_service.py` | 129 | Service layer for Hindsight Memory operations. |
| `backend/app/utils/__init__.py` | 29 | Small, pure helper functions (formatting, parsing, ids). |
| `backend/app/views/__init__.py` | 3 |  |
| `backend/app/views/status_page.py` | 17 | Server-rendered HTML view for the /status page. |
| `backend/app/workers/__init__.py` | 1 |  |
| `backend/app/workers/celery_app.py` | 28 | Celery background worker configuration for async memory consolidation & indexing. |
| `backend/requirements.txt` | 40 | Core Web Framework |
| `backend/static/status.css` | 7 |  |

## benchmarks/

| File | Lines | Purpose |
|---|---|---|
| `benchmarks/README.md` | 3 | benchmarks |
| `benchmarks/bench_api.py` | 41 | Simple latency benchmark. Start the API first.   python benchmarks/bench_api.py [N] |
| `benchmarks/results/latest.json` | 30 |  |

## changelogs/

| File | Lines | Purpose |
|---|---|---|
| `changelogs/README.md` | 2 | changelogs |
| `changelogs/v1.0.0-mvp.md` | 14 | v1.0.0 - MVP |

## client/

| File | Lines | Purpose |
|---|---|---|
| `client/README.md` | 3 | client |
| `client/kairox_cli.py` | 58 | Command-line client for Kairox. |

## config/

| File | Lines | Purpose |
|---|---|---|
| `config/README.md` | 4 | config |
| `config/app.config.json` | 5 |  |
| `config/logging.json` | 1 |  |
| `config/rate_limits.json` | 1 |  |

## data/

| File | Lines | Purpose |
|---|---|---|
| `data/README.md` | 5 | data |
| `data/lookups/intents.json` | 1 |  |
| `data/sample_docs/data_residency_policy.txt` | 7 |  |
| `data/sample_docs/payments_service_rfc.txt` | 6 |  |
| `data/sample_docs/q3_mongodb_incident_postmortem.txt` | 6 |  |

## database/

| File | Lines | Purpose |
|---|---|---|
| `database/__init__.py` | 1 |  |
| `database/backup.sh` | 21 | !/usr/bin/env bash |
| `database/migrations/001_initial_schema.sql` | 3 | Migration 001: Initial Kairox Enterprise Schema |
| `database/schema.sql` | 205 | KAIROX Enterprise AI Agent - Production PostgreSQL + pgvector Schema |
| `database/seed.py` | 268 | Idempotent realistic enterprise seed script for NovaFin Technologies Pvt. Ltd. |

## docker/

| File | Lines | Purpose |
|---|---|---|
| `docker/Dockerfile.backend` | 22 |  |
| `docker/Dockerfile.frontend` | 19 |  |
| `docker/docker-compose.yml` | 94 |  |
| `docker/nginx.conf` | 46 |  |

## docs/

| File | Lines | Purpose |
|---|---|---|
| `docs/API.md` | 27 | API Documentation |
| `docs/ARCHITECTURE.md` | 36 | Architecture Documentation |
| `docs/DATABASE.md` | 18 | Database Documentation |
| `docs/DEMO_SCRIPT.md` | 9 | HackWithHyderabad 4.0 — 60-Second Live Demo Script |
| `docs/DEPLOYMENT.md` | 20 | Deployment Guide |
| `docs/FOLDER_MAP.md` | 58 | Folder Map - the 50-folder layout |
| `docs/INSTALLATION.md` | 24 | Installation Guide |
| `docs/Kairox.postman_collection.json` | 67 |  |
| `docs/PRESENTATION_AND_ROADMAP.md` | 16 | Presentation Outline, Social Copy & Roadmap |
| `docs/QA_REPORT.md` | 33 | QA & Verification Report — Kairox Enterprise AI Platform |
| `docs/openapi.json` | 1946 |  |

## examples/

| File | Lines | Purpose |
|---|---|---|
| `examples/README.md` | 2 | examples |
| `examples/curl_examples.sh` | 9 | !/usr/bin/env bash |
| `examples/quickstart.py` | 17 | End-to-end example using the SDK. Start the API first: python server/run.py |

## frontend/

| File | Lines | Purpose |
|---|---|---|
| `frontend/jest.config.js` | 17 |  |
| `frontend/jest.setup.ts` | 27 |  |
| `frontend/next-env.d.ts` | 6 | <reference types="next" /> |
| `frontend/next.config.ts` | 8 |  |
| `frontend/package-lock.json` | 6986 |  |
| `frontend/package.json` | 39 |  |
| `frontend/postcss.config.mjs` | 6 |  |
| `frontend/public/favicon.svg` | 1 |  |
| `frontend/public/manifest.webmanifest` | 1 |  |
| `frontend/public/robots.txt` | 4 |  |
| `frontend/src/app/admin/page.tsx` | 224 |  |
| `frontend/src/app/analytics/page.tsx` | 149 |  |
| `frontend/src/app/chat/page.tsx` | 637 |  |
| `frontend/src/app/dashboard/page.tsx` | 321 |  |
| `frontend/src/app/globals.css` | 61 | font-inter: "Inter", "Segoe UI", system-ui, -apple-system, sans-serif; |
| `frontend/src/app/knowledge/page.tsx` | 255 |  |
| `frontend/src/app/layout.tsx` | 26 |  |
| `frontend/src/app/login/page.tsx` | 191 |  |
| `frontend/src/app/memory/page.tsx` | 315 |  |
| `frontend/src/app/page.tsx` | 322 |  |
| `frontend/src/app/profile/page.tsx` | 157 |  |
| `frontend/src/app/settings/page.tsx` | 78 |  |
| `frontend/src/app/signup/page.tsx` | 167 |  |
| `frontend/src/components/AppShell.tsx` | 385 |  |
| `frontend/src/components/MarkdownRenderer.tsx` | 197 |  |
| `frontend/src/components/Providers.tsx` | 31 |  |
| `frontend/src/components/ui/primitives.tsx` | 109 |  |
| `frontend/src/constants/index.ts` | 7 |  |
| `frontend/src/hooks/index.ts` | 3 |  |
| `frontend/src/hooks/useDebounce.ts` | 11 | Returns `value` after it has stopped changing for `delay` ms. |
| `frontend/src/hooks/useLocalStorage.ts` | 29 | SSR-safe localStorage-backed state. |
| `frontend/src/hooks/useMounted.ts` | 8 | True after first client render; avoids hydration mismatches. |
| `frontend/src/layouts/AuthLayout.tsx` | 8 | Centered card layout for login / signup style pages. |
| `frontend/src/layouts/DashboardLayout.tsx` | 6 | Authenticated layout: sidebar + top bar + content. |
| `frontend/src/layouts/index.ts` | 2 |  |
| `frontend/src/lib/api.ts` | 119 |  |
| `frontend/src/lib/i18n.ts` | 12 |  |
| `frontend/src/lib/utils.ts` | 73 |  |
| `frontend/src/locales/en.json` | 1 |  |
| `frontend/src/locales/hi.json` | 1 |  |
| `frontend/src/locales/ta.json` | 1 |  |
| `frontend/src/locales/te.json` | 1 |  |
| `frontend/src/pages/README.md` | 7 | pages |
| `frontend/src/store/useAppStore.ts` | 66 |  |
| `frontend/src/styles/tokens.css` | 10 | Kairox design tokens (prefixed to avoid clashing with Tailwind/shadcn variables). |
| `frontend/src/types/api.ts` | 32 | Shared API types mirroring backend/app/schemas. |
| `frontend/src/utils/format.ts` | 27 | Small pure formatting helpers. |
| `frontend/tailwind.config.ts` | 51 |  |
| `frontend/tsconfig.json` | 23 |  |

## infra/

| File | Lines | Purpose |
|---|---|---|
| `infra/README.md` | 3 | infra |
| `infra/terraform/main.tf` | 51 | Kairox - AWS (ap-south-1 / Mumbai) reference infrastructure. |
| `infra/terraform/outputs.tf` | 1 |  |
| `infra/terraform/variables.tf` | 11 |  |

## k8s/

| File | Lines | Purpose |
|---|---|---|
| `k8s/README.md` | 4 | k8s |
| `k8s/backend.yaml` | 42 |  |
| `k8s/configmap.yaml` | 10 |  |
| `k8s/frontend.yaml` | 31 |  |
| `k8s/ingress.yaml` | 16 |  |
| `k8s/namespace.yaml` | 4 |  |
| `k8s/secret.example.yaml` | 12 | Copy to secret.yaml, fill in real values, and never commit it. |

## memory/

| File | Lines | Purpose |
|---|---|---|
| `memory/__init__.py` | 11 | Hindsight Memory Layer for Kairox Enterprise AI Agent. |
| `memory/client_adapter.py` | 59 | Optional external Hindsight server HTTP adapter with graceful fallback. |
| `memory/engine.py` | 315 | Core Hindsight Memory Engine: Retain, Recall, Reflect, Rank, and Compress. |
| `memory/extractor.py` | 226 | Structured memory extraction, entity recognition, and deterministic embeddings. |

## monitoring/

| File | Lines | Purpose |
|---|---|---|
| `monitoring/README.md` | 4 | monitoring |
| `monitoring/docker-compose.monitoring.yml` | 11 | Run the API on :8000 first, then:  docker compose -f monitoring/docker-compose.monitoring.yml up |
| `monitoring/grafana/dashboard.json` | 12 |  |
| `monitoring/prometheus/alerts.yml` | 13 |  |
| `monitoring/prometheus/prometheus.yml` | 9 |  |

## scripts/

| File | Lines | Purpose |
|---|---|---|
| `scripts/package_zip.py` | 37 | Creates a clean, submission-ready ZIP archive excluding caches, venv, and node_modules. |
| `scripts/run_dev.ps1` | 5 | Launch Kairox Backend + Frontend in Development Mode |
| `scripts/setup.ps1` | 23 | Kairox Setup Script (Windows PowerShell) |
| `scripts/setup.sh` | 19 | !/usr/bin/env bash |

## security/

| File | Lines | Purpose |
|---|---|---|
| `security/AUDIT_NOTES.md` | 10 | Audit notes - MVP review |
| `security/README.md` | 2 | security |
| `security/SECURITY.md` | 20 | Security Policy |
| `security/THREAT_MODEL.md` | 10 | Threat model (MVP) |

## seeds/

| File | Lines | Purpose |
|---|---|---|
| `seeds/README.md` | 4 | seeds |
| `seeds/extra_memories.json` | 5 |  |
| `seeds/load_extra_memories.py` | 21 | Load extra demo memories through the public API.  python seeds/load_extra_memories.py |

## server/

| File | Lines | Purpose |
|---|---|---|
| `server/README.md` | 3 | server |
| `server/run.py` | 34 | Start the Kairox API.   python server/run.py [--port 8000] [--reload] |

## src/

| File | Lines | Purpose |
|---|---|---|
| `src/README.md` | 3 | src |
| `src/kairox_sdk/__init__.py` | 6 | Kairox Python SDK: a thin client for the Kairox REST API. |
| `src/kairox_sdk/client.py` | 87 | Synchronous client for the Kairox API (built on httpx). |

## tests/

| File | Lines | Purpose |
|---|---|---|
| `tests/backend/conftest.py` | 68 | Shared pytest fixtures using an isolated async test database and FastAPI TestClient. |
| `tests/backend/test_agent.py` | 52 | AI Agent reasoning, Before vs After baseline comparison, streaming, and feedback loop tests. |
| `tests/backend/test_analytics.py` | 21 | Unified Search & Analytics API tests. |
| `tests/backend/test_auth.py` | 53 | Authentication, registration, JWT refresh, and health check tests. |
| `tests/backend/test_documents.py` | 34 | RAG Document Upload, chunking, semantic retrieval, and deletion tests. |
| `tests/backend/test_memory.py` | 88 | Hindsight Memory CRUD, Recall, Reflect, Compression, and Personalization tests. |
| `tests/backend/test_security.py` | 53 | OWASP Security, JWT validation, RBAC, SQLi safety, and invalid upload tests. |
| `tests/backend/test_system.py` | 19 | System endpoints added by the controllers/middleware layers. |
| `tests/backend/test_users.py` | 29 | User profile, preferences, and notifications API tests. |
| `tests/e2e/README.md` | 3 | e2e |
| `tests/e2e/playwright.spec.ts` | 10 | Browser e2e (Playwright). Not run in this repo's CI by default. |
| `tests/e2e/smoke_e2e.py` | 37 | Black-box smoke test against a RUNNING server (python server/run.py). |
| `tests/fixtures/README.md` | 2 | fixtures |
| `tests/fixtures/chat_request.json` | 1 |  |
| `tests/fixtures/documents.json` | 1 |  |
| `tests/frontend/Chat.test.tsx` | 51 |  |
| `tests/frontend/Dashboard.test.tsx` | 76 |  |
| `tests/frontend/Format.test.ts` | 17 |  |
| `tests/frontend/Login.test.tsx` | 12 |  |
| `tests/frontend/Memory.test.tsx` | 68 |  |
| `tests/integration/test_full_workflow.py` | 86 | Full End-to-End Enterprise User Journey Integration Test. |
| `tests/performance/load_test.py` | 44 | Locust load testing suite for Kairox Enterprise API. |
| `tests/performance/test_concurrency.py` | 49 | Automated 100-request concurrency & memory retrieval benchmark. |
| `tests/unit/README.md` | 3 | unit |
| `tests/unit/test_utils_plugins.py` | 48 | Unit tests for utils, constants, plugins and metrics (no server needed). |

## tools/

| File | Lines | Purpose |
|---|---|---|
| `tools/README.md` | 3 | tools |
| `tools/check_env.py` | 33 | Environment doctor: verifies Python, Node and key packages before you run Kairox. |
| `tools/export_openapi.py` | 16 | Write the live OpenAPI schema to docs/openapi.json (no server needed). |

## tutorials/

| File | Lines | Purpose |
|---|---|---|
| `tutorials/01-getting-started.md` | 7 | Tutorial 1 - Getting started (10 minutes) |
| `tutorials/02-hindsight-memory.md` | 6 | Tutorial 2 - See the memory working |
| `tutorials/03-deploy.md` | 6 | Tutorial 3 - Deploy |
| `tutorials/README.md` | 2 | tutorials |
