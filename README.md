# MediPolicy IQ

[![CI](https://github.com/ganesh2005-G/MediPolicy_IQ/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/ganesh2005-G/MediPolicy_IQ/actions/workflows/ci-cd.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

A multi-tenant healthcare insurance claims adjudication and policy rule prototype built with a **FastAPI + SQLAlchemy** backend, a **Streamlit** dashboard, and a **React 18 / Vite 5** web interface.

> **Prototype Scope Note**: This repository is a demonstration prototype using seeded synthetic data—it is not clinically validated or production-ready. `OCRDocumentParser.parse_document` returns preset structured payloads rather than live OCR extraction, `PolicyRAGAssistant.answer_policy_query` matches keywords against a 6-entry in-memory knowledge base, and fraud scoring is a deterministic rule-based `0–100` heuristic rather than a trained ML model.

---

## Problem Statement

Healthcare claims processing spans multiple stakeholders (hospitals, insurers, administrators), dual-insurance Coordination of Benefits (COB), dynamic policy exclusions, and audit risk reviews. MediPolicy IQ models these workflows in a layered, tenant-isolated backend with interactive UIs for reviewing claims, rules, and risk flags.

---

## Key Features

- **Multi-Tenant Backend & RBAC**: FastAPI API with SQLAlchemy ORM, Pydantic validation, bcrypt password hashing, JWT auth, permission-based RBAC dependencies, tenant context isolation, and automatic startup seeding.
- **Coordination of Benefits (COB) Engine** (`cob_service.py`): Calculates primary and secondary insurer liability splits across deductibles, co-pays, and sum-insured limits.
- **Dynamic Policy Rule Engine** (`rules/engine.py`): Evaluates database-backed rules covering pre-authorization checks, non-network hospital penalties, cosmetic exclusions, and daily room-rent caps.
- **Rule-Based Fraud Risk Scoring** (`fraud_service.py`): Computes a deterministic `0–100` risk score with audit flags for high-value claims, diagnosis vs. length-of-stay deviations, CPT overbilling checks, and non-network hospitals.
- **Dual Frontend Interfaces**:
  - `frontend/`: Multi-page **Streamlit** dashboard (claims management, OCR view, rule editor, AI assistant, fraud analytics).
  - `frontend-react/`: **React 18 / Vite 5** SPA covering login, dashboard, claims adjudication, OCR workspace, policy rules, assistant chat, and fraud analytics.
- **Docker & CI**: Compose stacks for both SQLite + Streamlit (`docker/docker-compose.yml`) and PostgreSQL + Redis + API (`docker-compose.yml`), plus a GitHub Actions `pytest` workflow.

---

## System Architecture

```mermaid
flowchart LR
    ST["Streamlit UI (:8501)"] -->|REST| API["FastAPI Backend (:8000)"]
    RC["React / Vite UI"] -->|REST / JWT| API
    API --> AUTH["JWT + RBAC + Tenant Context"]
    AUTH --> SVC["Domain Services"]
    SVC --> COB["COB Liability Calculator"]
    SVC --> RULES["Policy Rule Engine"]
    SVC --> FRAUD["Rule-Based Fraud Scorer"]
    SVC --> OCR["OCR Parser (Preset Payloads)"]
    SVC --> RAG["Policy Assistant (Keyword KB)"]
    SVC --> DB[("SQLAlchemy DB\n(SQLite / PostgreSQL)")]
```

---

## Prototype Screenshots

<p align="center">
  <img src="screenshots/react_dashboard.png" alt="MediPolicy IQ React Dashboard" width="48%" />
  <img src="screenshots/react_claims.png" alt="MediPolicy IQ Claims Adjudication Workspace" width="48%" />
</p>
<p align="center">
  <img src="screenshots/react_ocr.png" alt="MediPolicy IQ OCR Workspace" width="48%" />
  <img src="screenshots/react_ai_assistant.png" alt="MediPolicy IQ Policy Assistant" width="48%" />
</p>

<sub>Screenshots show the React/Vite prototype UI populated with seeded demonstration records.</sub>

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.12, FastAPI, Pydantic, SQLAlchemy, Uvicorn, bcrypt, python-jose (JWT), Pytest |
| **Frontends** | React 18, Vite 5, React Router, Axios, Lucide React; Streamlit, Pandas, Plotly |
| **Data & Infra** | SQLite (default), PostgreSQL & Redis (Compose), Docker, Docker Compose, GitHub Actions |

---

## Project Structure

```text
MediPolicy_IQ/
├── backend/
│   ├── app/
│   │   ├── ai/rag/             # Keyword-based policy Q&A & booking assistant
│   │   ├── api/
│   │   │   ├── dependencies/   # Auth & RBAC dependencies
│   │   │   ├── routes/         # auth, patients, hospitals, policies, claims, ocr, rag, analytics, tenants
│   │   │   └── router.py
│   │   ├── core/               # config.py (env-based settings), security.py (bcrypt/JWT), logging
│   │   ├── database/           # engine, base, audit, seed data
│   │   ├── models/             # SQLAlchemy ORM models
│   │   ├── ocr/                # Preset OCR document parser
│   │   ├── repositories/       # Generic repository pattern
│   │   ├── rules/              # Dynamic policy rule engine
│   │   ├── schemas/            # Pydantic schemas
│   │   ├── services/           # claim_service, cob_service, fraud_service, medical_coding
│   │   ├── tenants/            # Tenant isolation context
│   │   └── main.py             # FastAPI entrypoint
│   ├── tests/                  # Pytest unit & isolation tests
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/                   # Multi-page Streamlit dashboard
├── frontend-react/             # React 18 / Vite 5 web app
├── docker/                     # Backend + Streamlit Compose stack
├── screenshots/                # Prototype UI screenshots
├── .github/workflows/ci-cd.yml
├── .env.example
├── .gitignore
└── docker-compose.yml          # Backend + PostgreSQL + Redis Compose stack
```

---

## Getting Started

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv .venv

# macOS / Linux
source .venv/bin/activate
# Windows PowerShell
# .\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- **Swagger Docs**: `http://127.0.0.1:8000/docs`
- **Health Check**: `http://127.0.0.1:8000/api/v1/health`

### 2. Frontend Options

**Streamlit Dashboard:**
```bash
cd frontend
streamlit run streamlit_app.py
```

**React / Vite Interface:**
```bash
cd frontend-react
npm ci
npm run dev
```

### 3. Docker Compose

Copy `.env.example` to `.env`, set unique values for `SECRET_KEY` and `POSTGRES_PASSWORD`, then launch:

```bash
# Backend + PostgreSQL + Redis
docker compose up --build

# OR Backend + Streamlit
docker compose -f docker/docker-compose.yml up --build
```

---

## Automated Testing

From `backend/`:

```bash
python -m pytest tests -v
```

---

## Configuration & Security

- Do not commit populated `.env` files, API keys, or hardcoded signing secrets.
- `backend/app/core/config.py` generates a random process-local `SECRET_KEY` for development when unset; deployments should supply a stable high-entropy `SECRET_KEY` through environment variables.

---

## Future Improvements

- Replace preset OCR responses with live OCR extraction (`pymupdf` / Tesseract / vision model).
- Connect `PolicyRAGAssistant` to real document embeddings and vector search.
- Train and evaluate a supervised fraud-detection model on synthetic labeled claim datasets.
- Standardize currency formatting across both Streamlit and React demo views.

---

## License

No explicit license file is currently included in this repository. All rights reserved by the author unless otherwise specified.
