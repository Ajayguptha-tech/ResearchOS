# ResearchOS — AI Research Intelligence Platform

ResearchOS is an AI-powered academic research intelligence platform designed to bridge the gap between early research hypotheses and peer-review-ready execution. It provides a structured, evidence-backed workspace that guides researchers through topic exploration, literature discovery, gap analysis, methodology formulation, experimental design, and paper drafting.

---

## Architecture Overview

ResearchOS is built as a multi-tier platform combining a high-performance modern web interface, an asynchronous REST backend, and a specialized seven-agent AI architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                 Next.js 14 Frontend UI                      │
│      (React 18, TypeScript, Tailwind CSS, Lucide Icons)     │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTP / JSON API Proxy
┌──────────────────────────────▼──────────────────────────────┐
│                  FastAPI Backend Server                     │
│      (SQLAlchemy 2.0 ORM, Pydantic v2, JWT Security)        │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
┌──────────────▼──────────────┐┌──────────────▼───────────────┐
│     Seven AI Agents         ││       Data Persistence       │
│ • Research Planner Agent    ││ • PostgreSQL (Production)    │
│ • Literature Search Agent   ││ • SQLite (Local Development) │
│ • Paper Analyzer Agent      ││ • Local Storage & Parsing    │
│ • Research Gap Agent        ││ • Neo4j / Graph (Optional)   │
│ • Dataset Recommender Agent │└──────────────────────────────┘
│ • Experiment Planner Agent  │
│ • Paper Writing Agent       │
└─────────────────────────────┘
```

---

## The Seven AI Research Agents

All AI recommendations in ResearchOS are grounded in retrieved evidence, verified literature metadata, and explicit citations:

1. **Research Planner Agent** (`ai/agents/research_planner_agent.py`):  
   Translates raw research questions and problems into formalized research objectives, scope boundaries, and measurable study criteria.
2. **Literature Search Agent** (`ai/agents/literature_search_agent.py`):  
   Performs live academic paper queries across **Semantic Scholar** and **Crossref**, applying exponential backoff rate-limiting, deduplication, and citation-weighted relevance ranking.
3. **Paper Analyzer Agent** (`ai/agents/paper_analyzer_agent.py`):  
   Parses uploaded scholarly documents (PDF, DOCX, TXT, CSV, XLSX, PPTX) to extract key findings, methodologies, claimed contributions, and study limitations.
4. **Research Gap Agent** (`ai/agents/research_gap_agent.py`):  
   Analyzes literature clusters and identified limitations to highlight open research niches, conflicting findings in existing work, and high-impact study opportunities.
5. **Dataset Recommendation Agent** (`ai/agents/dataset_recommendation_agent.py`):  
   Evaluates project criteria and domain requirements to suggest appropriate open datasets, corpora (e.g. arXiv, Semantic Scholar, Kaggle), and data collection protocols.
6. **Experiment Planning Agent** (`ai/agents/experiment_planning_agent.py`):  
   Generates phased experimental workflows, specifying baselines, evaluation metrics, computational resources, and risk mitigations.
7. **Paper Writing Agent** (`ai/agents/paper_writing_agent.py`):  
   Drafts publication-grade manuscript sections (Abstract, Introduction, Literature Review, Methodology, Discussion) adhering to IEEE academic structure, utilizing source grounding and deterministic fallback synthesis.

*(Supported by the **Roadmap Generator Agent** for timeline milestone tracking and the **Supervisor Review Service** for project oversight).*

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript 5, Tailwind CSS 3, Lucide React |
| **Backend** | FastAPI 0.115, Uvicorn 0.30, SQLAlchemy 2.0, Pydantic v2, Python-Jose (JWT) |
| **Database** | PostgreSQL with `psycopg` 3.2 (Production), SQLite (Development) |
| **External APIs**| Semantic Scholar Academic Graph REST API, Crossref Works REST API |
| **AI / LLM** | Deterministic Academic Synthesis Engine + Local Ollama / LLM endpoint support |
| **Containerization**| Docker, Docker Compose, Multi-stage Dockerfiles |

---

## Project Structure

```text
ResearchOS/
├── ai/                              # Seven AI research agents and pipelines
│   ├── agents/
│   │   ├── dataset_recommendation_agent.py
│   │   ├── experiment_planning_agent.py
│   │   ├── literature_search_agent.py
│   │   ├── paper_analyzer_agent.py
│   │   ├── paper_writing_agent.py
│   │   ├── research_gap_agent.py
│   │   ├── research_planner_agent.py
│   │   └── roadmap_generator_agent.py
│   └── pipelines/
│       └── research_pipeline.py
├── backend/                         # FastAPI backend service
│   ├── app/
│   │   ├── api/v1/routes/           # Modular REST API endpoints
│   │   │   ├── auth.py
│   │   │   ├── projects.py
│   │   │   ├── research.py
│   │   │   ├── papers.py
│   │   │   ├── paper_drafts.py
│   │   │   ├── evidence_sessions.py
│   │   │   └── ...
│   │   ├── core/                    # Settings and configuration
│   │   ├── db/                      # SQLAlchemy models, sessions, migrations
│   │   ├── schemas/                 # Pydantic request/response schemas
│   │   └── services/                # Document parsing, auth, and agents
│   ├── requirements.txt             # Python dependencies
│   └── tests/                       # Pytest automated test suites
├── frontend/                        # Next.js 14 frontend application
│   ├── app/                         # App Router pages and API proxy
│   ├── components/                  # UI components and navigation
│   ├── lib/                         # Client API utilities and connection handlers
│   └── package.json                 # Node dependencies and build scripts
├── infra/                           # Dockerfiles and deployment infrastructure
│   └── docker/
│       ├── backend.Dockerfile
│       └── frontend.Dockerfile
├── docker-compose.yml               # Multi-container local orchestration
├── render.yaml                      # Render deployment specification
├── start-researchos.bat             # Windows one-click dual startup script
├── start-backend.bat                # Windows backend startup script
├── start-frontend.bat               # Windows frontend startup script
├── .env.example                     # Environment variable template
├── .gitignore                       # Git ignore security rules
└── README.md                        # Project documentation
```

---

## Quick Start

### Prerequisites
- **Python**: 3.11 or 3.12
- **Node.js**: 18.x or 20.x
- **Git**

---

### Method 1: Local Execution (Windows)

ResearchOS includes automated Windows startup scripts:
1. Double-click `start-researchos.bat` (launches both Backend and Frontend in separate windows).
2. Or run each independently:
   - Backend: `start-backend.bat` (starts at `http://localhost:8000`)
   - Frontend: `start-frontend.bat` (starts at `http://localhost:3000`)

---

### Method 2: Manual Terminal Setup

#### Backend Setup
```bash
cd backend
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

#### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` or `http://localhost:3000/workspace` in your browser.

---

### Method 3: Docker Compose

To launch the complete stack with PostgreSQL:
```bash
docker compose up --build -d
```
- Frontend: `http://localhost:3000`
- Backend API Docs: `http://localhost:8000/docs`

---

## Environment Configuration

Copy `.env.example` to `backend/.env` to customize settings. Safe default template:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `APP_NAME` | Name of the application | `ResearchOS` |
| `ENVIRONMENT` | Running mode (`development` / `production`) | `development` |
| `DATABASE_URL` | Database connection URL | `sqlite:///./data/researchos.db` |
| `SECRET_KEY` | JWT signing secret | Generate strong secret in production |
| `CORS_ORIGINS` | Allowed CORS origins (comma-separated) | `http://localhost:3000,...` |
| `AI_PROVIDER` | AI provider strategy (`local`) | `local` |
| `LOCAL_LLM_URL`| Local Ollama / LLM endpoint | `http://localhost:11434` |
| `EMAIL_PROVIDER`| Email OTP delivery (`console` or `smtp`) | `console` |
| `UPLOAD_DIR` | Uploaded document storage directory | `./data/uploads` |
| `MAX_UPLOAD_BYTES`| Maximum upload file size | `10485760` (10 MB) |

For frontend production deployments (e.g. Vercel), set:
- `NEXT_PUBLIC_API_BASE_URL`: URL of the deployed backend (e.g. `https://your-backend.onrender.com`).

---

## Database Configuration

- **SQLite (Development)**:  
  Default configuration. Created automatically in `data/researchos.db` upon initial launch.
- **PostgreSQL (Production)**:  
  Set `DATABASE_URL=postgresql://user:password@host:port/dbname`. ResearchOS automatically normalizes connection strings to `postgresql+psycopg://` and creates all schema tables and indexes on startup via `Base.metadata.create_all(bind=engine)`.

---

## API Documentation & Health Checks

Once the backend is running, access:
- **Interactive Swagger UI**: `http://localhost:8000/docs`
- **ReDoc UI**: `http://localhost:8000/redoc`
- **Liveness Health Check**: `http://localhost:8000/health` &rarr; `{"status": "ok", "service": "researchos-backend"}`
- **Dependency Diagnostics**: `http://localhost:8000/health/dependencies` (checks DB connection, vector storage, and AI providers)

---

## Testing Instructions

Automated backend test suites are managed with `pytest`:
```bash
cd backend
pytest
```
To run targeted unit and integration tests:
```bash
pytest tests/test_research.py -v
pytest tests/test_projects.py -v
```

---

## Limitations & Future Scope

### Current Capabilities & Constraints
- **Literature Search**: Queries Semantic Scholar and Crossref public APIs subject to standard academic rate limits.
- **Document Parsing**: Extracts text from PDF, DOCX, TXT, CSV, XLSX, and PPTX. Scanned image-only PDFs without OCR text layers require pre-processing.
- **File Retention**: Uploaded binary documents are saved to local filesystem (`./data/uploads`) while extracted text is persisted directly in PostgreSQL. For multi-instance cloud deployments on ephemeral disks, an S3-compatible object store can be plugged in for raw binary retention.
- **LLM Grounding**: Operates reliably with grounded deterministic synthesis templates without external LLMs. An optional local Ollama instance can be attached via `LOCAL_LLM_URL` for generative text synthesis.

---

## License

This project is developed for research workflows, academic study planning, and research intelligence.
