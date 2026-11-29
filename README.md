# AnalyzeFlow (ThinkFirst)

**Understand the problem before you build the solution.**

AnalyzeFlow is a web application that audits a business's website and turns the result into a clear, evidence-based report. You describe your business and your goals, submit your website URL, and AnalyzeFlow fetches the page, measures it, runs an AI analysis, and returns scored findings and prioritized recommendations across design, technical performance, and business positioning.

It was built as a group project for *Information System Analysis and Design* at Lincoln University College.

---

## Table of Contents

- [Why AnalyzeFlow](#why-analyzeflow)
- [Features](#features)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Team](#team)
- [License](#license)

---

## Why AnalyzeFlow

Many beginners build solutions before they understand the problem. AnalyzeFlow starts with the problem: it combines a short business questionnaire with measurable facts from the live website, so recommendations are tied to real evidence and not guesses.

## Features

- **Guided business wizard:** industry, goal, challenges, and business stage collected step by step.
- **Live website analysis:** the backend fetches the submitted site and extracts titles, headings, calls to action, images, forms, social links, and more.
- **25 weighted checks** across three categories (technical, visual, business), for example HTTPS, response time, mobile viewport, security headers, alt text, meta description, and clear calls to action.
- **Scores from 0 to 100** for technical, visual, business, and overall.
- **AI-written report** with an executive summary, framework answers, severity-rated findings, and prioritized recommendations (priority, effort, impact, first step).
- **Works without an AI key:** a deterministic rule-based analyzer is the default and the fallback if the AI provider fails.
- **Progress tracking:** analysis runs as a background job with stages and a progress percentage.
- **User accounts:** registration and login with JWT access and refresh tokens.
- **Case studies** page and public stats endpoint.

## How It Works

```
Business wizard + URL
        │
        ▼
  queued → fetching_site → extracting_signals → running_analysis → saving_report → done
                │                  │                    │
          Fetch the page    25 rule-based checks    AI analysis (or
          (safe scraper)    + sub-scores            rule-based fallback)
                                                          │
                                                          ▼
                                              Scored, evidence-grounded report
```

1. **Fetch:** a guarded scraper downloads the page (timeouts, size limits, redirect limits, and private-host blocking).
2. **Measure:** deterministic signals are computed from the page. Anything measurable is measured, never inferred, so a missing meta description is a fact and never depends on model behavior.
3. **Analyze:** the facts and the business context go to the AI provider, which must return a structured, validated report. Findings without evidence are dropped.
4. **Report:** the report is saved and shown in the web app.

The AI layer is pluggable. Providers implement one method (`analyze`) against a typed contract, and OpenRouter is implemented. See [`Backend/app/services/ai/README_AI.md`](Backend/app/services/ai/README_AI.md).

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy (async), Alembic migrations |
| Scraping | httpx, BeautifulSoup, selectolax |
| Auth | JWT (PyJWT), bcrypt |
| AI | OpenRouter (pluggable provider interface) |
| Testing and linting | pytest, Ruff |
| Deployment | Vercel (web and API), Neon Postgres, Docker Compose for local development |

## Project Structure

```
AnalyzeFlow/
├── index.html            # Landing page and analysis wizard
├── report.html           # Report view
├── case-study.html       # Case study page
├── js.js                 # Frontend logic
├── api.js                # API client (auto-switches between local and production)
├── style.css
├── vercel.json
└── Backend/
    ├── app/
    │   ├── main.py               # FastAPI entrypoint
    │   ├── api/v1/endpoints/     # auth, audits, reports, businesses, case studies, lookups, stats, admin
    │   ├── core/                 # config, security, logging, error handling
    │   ├── db/ and models/       # database session and ORM models
    │   ├── schemas/              # Pydantic request and response models
    │   └── services/
    │       ├── scraper/          # fetcher, extractor, rule-based signals
    │       ├── analysis/         # analysis pipeline
    │       ├── ai/               # provider contract, OpenRouter and mock providers
    │       └── jobs/             # job queue and runner
    ├── alembic/                  # database migrations
    ├── scripts/seed.py           # seed data
    ├── tests/                    # pytest suite
    ├── docs/                     # handoff and deployment guides
    ├── Dockerfile
    └── docker-compose.yml
```

## Getting Started

### Prerequisites

- Python 3.12 (the version used in the project's Docker image)
- PostgreSQL 16 (or Docker)
- A modern web browser

### 1. Clone the repository

```bash
git clone https://github.com/AdamAliAli/AnalyzeFlow.git
cd AnalyzeFlow/Backend
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Generate a secret key and set it as `SECRET_KEY` in `.env`:

```bash
python -c "import secrets; print(secrets.token_urlsafe(64))"
```

Never commit your real `.env` file.

### 3. Run the backend

**Option A: Docker (recommended)**

```bash
docker compose up --build
```

This starts PostgreSQL, applies migrations, seeds the database, and serves the API on `http://localhost:8000`.

**Option B: Manual**

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# make sure PostgreSQL is running and DATABASE_URL in .env points to it
alembic upgrade head
python -m scripts.seed
uvicorn app.main:app --reload
```

Interactive API docs are available at `http://localhost:8000/docs`.

### 4. Run the frontend

The frontend is a static site. From the repository root, serve it with any static server, for example the VS Code **Live Server** extension (port `5500`) or:

```bash
cd ..
python -m http.server 5500
```

Then open `http://localhost:5500`. When served from `localhost`, `api.js` automatically talks to the local backend at `http://localhost:8000/api/v1`. On any other host it uses the deployed API.

## Configuration

Key variables in `Backend/.env` (see `.env.example` for the full list):

| Variable | Purpose | Default |
| --- | --- | --- |
| `DATABASE_URL` | Async PostgreSQL connection string | local Postgres |
| `SECRET_KEY` | Signs JWT tokens | must be changed |
| `CORS_ORIGINS` | Allowed frontend origins (comma-separated) | localhost:5500 and others |
| `AI_PROVIDER` | `mock` or `openrouter` | `mock` |
| `AI_MODEL` | Model identifier for the provider | empty |
| `AI_API_KEY` | Provider API key | empty |
| `AI_TIMEOUT_SECONDS` | Timeout per AI attempt | `90` |
| `SCRAPER_TIMEOUT_SECONDS` | Site fetch timeout | `15` |
| `SCRAPER_MAX_BYTES` | Maximum page size fetched | `3000000` |
| `JOB_RUNNER` | `inline`, `worker`, or `request` | `inline` |

### Enabling AI analysis

```dotenv
AI_PROVIDER=openrouter
AI_MODEL=your-openrouter-model-id
AI_API_KEY=your_own_openrouter_key
```

Pick a model that supports tool calling. Restart the backend after changing these values. If the AI provider fails, the report falls back to the rule-based analyzer.

## API Overview

Base path: `/api/v1`. Full interactive documentation lives at `/docs` (Swagger) and `/redoc`.

| Area | Endpoints |
| --- | --- |
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me` |
| Audits | `POST /audits`, `GET /audits`, `GET /audits/{id}`, `GET /audits/{id}/job`, `POST /audits/{id}/run`, `POST /audits/{id}/retry` |
| Reports | `GET /audits/{id}/report` |
| Business profiles | `GET/POST /businesses`, `GET/PATCH/DELETE /businesses/{id}` |
| Case studies | `GET /case-studies`, `GET /case-studies/{slug}` |
| Lookups | `GET /lookups`, `/lookups/industries`, `/goals`, `/challenges`, `/business-stages` |
| Other | `GET /health`, `GET /stats` |

Submitting an audit requires a signed-in user (`Authorization: Bearer <access_token>`).

## Testing

```bash
cd Backend
pip install -r requirements-dev.txt
pytest
```

The suite covers the page extractor, fetcher, rule-based signals, the mock AI provider, and security utilities. Linting uses Ruff (`ruff check .`).

## Deployment

The repository deploys as two Vercel projects from the same repo:

| Project | Root directory | Serves |
| --- | --- | --- |
| `analyzeflow-web` | `/` | Static frontend |
| `analyzeflow-api` | `Backend` | FastAPI app |

Use a pooled Postgres connection string (for example from Neon) for serverless deployments. Step-by-step instructions are in [`Backend/docs/VERCEL_DEPLOYMENT.md`](Backend/docs/VERCEL_DEPLOYMENT.md).

## Documentation

- [`Backend/docs/FRONTEND_HANDOFF.md`](Backend/docs/FRONTEND_HANDOFF.md): how the frontend connects to the API
- [`Backend/docs/AI_HANDOFF.md`](Backend/docs/AI_HANDOFF.md): the AI provider contract
- [`Backend/docs/SCHEMA_NOTES.md`](Backend/docs/SCHEMA_NOTES.md): database schema notes
- [`Backend/docs/VERCEL_DEPLOYMENT.md`](Backend/docs/VERCEL_DEPLOYMENT.md): deployment guide
- [`Backend/app/services/ai/README_AI.md`](Backend/app/services/ai/README_AI.md): AI integration details

## Team

Group project at Lincoln University College, 2026.

| Name | Role |
| --- | --- |
| Hadi Bachir | Analysis, project report and documentation, presentation |
| Anan Kher Bek | Back-End |
| JR-Sitraka | DataBase |
| Adam Ali | Front-End |

## License

MIT License

Copyright (c) 2026 Hadi Bachir

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
