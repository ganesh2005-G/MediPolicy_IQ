# MediPolicy IQ

MediPolicy IQ is a healthcare claims and policy workflow prototype. The repository contains a FastAPI backend, a Streamlit dashboard, and a separate React/Vite frontend. The documented features should be treated as prototype functionality; this repository does not establish clinical, regulatory, or production readiness.

## Repository components

- `backend/`: FastAPI routes, SQLAlchemy models and services, OCR/RAG code, and backend tests
- `frontend/`: Streamlit dashboard and API client
- `frontend-react/`: React/Vite interface
- `docker/docker-compose.yml`: backend and Streamlit services
- `docker-compose.yml`: backend, PostgreSQL, and Redis services; it does not start a frontend

The code includes claim, policy, patient, analytics, OCR, and RAG areas. Any automated decision, fraud score, or policy answer should be reviewed as a prototype result.

## Technology

- Python, FastAPI, Pydantic, SQLAlchemy, and pytest
- Streamlit, pandas, and Plotly
- React, Vite, and TypeScript
- Docker Compose
- SQLite by default, with a separate Compose configuration for PostgreSQL and Redis

## Run the backend locally

From the repository root:

```bash
cd backend
python -m venv .venv
```

Activate the environment and install dependencies:

```bash
# macOS / Linux
source .venv/bin/activate
pip install -r requirements.txt
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start the API from the `backend/` directory:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The API documentation is available at `http://127.0.0.1:8000/docs`.

## Run a frontend

### Streamlit

In a second terminal, from the repository root:

```bash
cd frontend
streamlit run streamlit_app.py
```

The dashboard calls the backend API. Some dashboard cards and charts are currently populated with fixed demonstration values, so they should not be presented as measured production analytics.

### React/Vite

In a second terminal, from the repository root:

```bash
cd frontend-react
npm ci
npm run dev
```

The React interface is a separate frontend. Its end-to-end integration with the backend was not verified during this review.

## Docker

To start the backend and Streamlit services defined in the nested Compose file:

```bash
docker compose -f docker/docker-compose.yml up --build
```

This stack exposes the backend on port 8000 and Streamlit on port 8501. The root `docker-compose.yml` defines a different stack with PostgreSQL, Redis, and the backend; it does not include a frontend. Review the environment configuration before running either stack.

## Tests

The repository includes a GitHub Actions workflow that installs `backend/requirements.txt` and runs:

```bash
python -m pytest backend/tests
```

The workflow and tests were inspected but not executed as part of this documentation change. No test result is claimed here.

## Configuration and security

Do not commit real API keys, passwords, or signing keys. The repository currently contains tracked environment/configuration files with secret-like defaults. Any value that has ever been used as a real credential should be rotated. Removing a file from a branch does not remove it from Git history; history cleanup requires a separate, deliberate process.

Use local environment variables or an untracked local environment file for secrets. The checked-in database file should also be reviewed before distribution to confirm it contains only synthetic data.

## Limitations

This is a prototype repository. The presence of API routes, dashboards, Docker files, and tests does not by itself demonstrate correctness, security, clinical suitability, or measured AI performance. Validate the implementation and use synthetic data for demos.
