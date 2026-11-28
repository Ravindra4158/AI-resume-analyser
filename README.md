# AI Resume Analyzer

A full-stack FastAPI and React application that parses resumes (PDF, DOCX, TXT), compares them against a target role or job description, scores readiness and ATS compliance, and returns actionable feedback alongside a prioritized upskilling roadmap.

## Key Features

- **Multi-format resume parsing**: Extracts and normalizes text from `.pdf` (`pdfplumber`), `.docx` (`python-docx`), and `.txt` uploads up to 5 MB (`MAX_UPLOAD_BYTES`).
- **Role-aware skill extraction & gap analysis**:
  - Matches candidate skills against a curated database of 242 skills in `data/skills_db.json`.
  - Infers required role skills from a job title or full job description using exact skill matching, keyword scoring across 188 role profiles in `data/job_roles.json`, and built-in role defaults (capped at 20 unique skills).
  - Detects missing structural sections (`experience`, `projects`, `education`) and thin content (`resume detail` when under 250 words).
- **Weighted readiness scoring & ATS compliance**:
  - Computes an overall 0–100 score weighted across **skills (40%)**, **experience (30%)**, **projects (20%)**, and **ATS format (10%)**.
  - Runs a separate 10-point ATS compliance check (`ats_compliance`) covering section headers, contact info, date timelines, formatting artifacts, bullet usage, and action-verb density.
- **Role-specific feedback (deterministic fallback + optional LLM)**:
  - Works out of the box with zero API keys using role-family templates (`technical`, `business`, `design`, `healthcare`, `legal`, `education`, `general`).
  - Optionally integrates with **Gemini** (via its OpenAI-compatible endpoint) or **OpenAI** (`openai` SDK `responses.create` with strict JSON schema) for tailored strengths, weaknesses, improvements, priority actions, rewritten resume bullets, and interview questions.
- **Prioritized upskilling roadmap**: Orders missing skills by importance, learning duration, and difficulty, returning estimated weeks, curated learning resources, and certifications.
- **React dashboard**: Upload interface with client-side file validation, score cards, matched/missing skill badges, feedback panels, and combined next-step recommendations.

## Tech Stack

- **Backend**: Python, FastAPI, Uvicorn, Pydantic, `pdfplumber`, `python-docx`, `openai`, `python-dotenv`
- **Frontend**: React 19, Vite 6, Tailwind CSS, `lucide-react` (with `typescript` installed in dependencies; UI entry in `frontend/src/main.jsx`)
- **Testing**: `pytest`, `httpx` (FastAPI `TestClient`)

## Project Structure

```text
.
├── backend/
│   ├── ai_engine/
│   │   ├── feedback.py        # LLM integration (Gemini/OpenAI-compatible) + fallback routing
│   │   ├── role_feedback.py   # Role-family detection & deterministic feedback templates
│   │   └── upskilling.py      # Missing-skill prioritization & learning roadmap
│   ├── analyzer/
│   │   ├── ats.py             # ATS compliance checks, issues, and recommendations
│   │   ├── gap.py             # Weak/missing section detection
│   │   ├── matcher.py         # Skill set intersection & match percentage
│   │   ├── scorer.py          # Weighted overall & breakdown scoring
│   │   └── skills.py          # Skill extraction & role-skill inference
│   ├── parser/
│   │   └── resume_parser.py   # PDF, DOCX, and TXT extraction & normalization
│   ├── config.py              # Environment-based Settings dataclass
│   ├── main.py                # FastAPI app, CORS, error handler, /health & /analyze
│   ├── schemas.py             # Pydantic response models
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── main.jsx           # React dashboard application
│   │   └── styles.css         # Tailwind CSS styles
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js         # Proxies /api to http://127.0.0.1:8000
│   └── .env.example
├── data/
│   ├── job_roles.json         # 188 role profiles with keywords & expected skills
│   └── skills_db.json         # 242 recognized skills
├── samples/
│   ├── strong_frontend_resume.txt
│   └── weak_frontend_resume.txt
├── scripts/
│   ├── smoke_api.sh           # Curl smoke test against /health and /analyze
│   └── start-backend.ps1      # Windows PowerShell launcher for Uvicorn
├── tests/
│   └── test_api.py            # Backend API and analyzer unit/integration tests
├── .env.example
└── pytest.ini
```

## Setup & Running Locally

### 1. Backend (FastAPI)

From `backend/`, create a virtual environment, install dependencies, and start Uvicorn:

**macOS / Linux:**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

**Windows PowerShell:**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Or launch from the repository root on Windows (requires `backend\.venv` already created):

```powershell
.\scripts\start-backend.ps1
```

The backend listens on `http://localhost:8000` (`http://127.0.0.1:8000`). When `ENVIRONMENT` is not `production`, interactive OpenAPI docs are available at `http://localhost:8000/docs` and `http://localhost:8000/redoc`.

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`. By default (`VITE_API_URL=/api`), Vite proxies `/api/*` requests to `http://127.0.0.1:8000/*`. Start the backend before submitting a resume in the UI.

Other frontend scripts in `frontend/package.json`:

- `npm run build` — build production assets with Vite
- `npm run preview` — preview the production build with `/api` proxy enabled

## Environment Variables

`backend/config.py` loads variables via `python-dotenv` (`find_dotenv()`, without overriding existing process environment variables). See `.env.example`, `backend/.env.example`, and `frontend/.env.example`.

### Backend

| Variable | Default | Description |
| --- | --- | --- |
| `APP_NAME` | `AI Resume Analyzer` | FastAPI application title |
| `APP_VERSION` | `1.0.0` | API version returned by `/health` |
| `ENVIRONMENT` | `development` | Set to `production` to disable `/docs` and `/redoc` |
| `ALLOWED_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173,http://0.0.0.0:5173` | Comma-separated CORS allowed origins |
| `MAX_UPLOAD_BYTES` | `5242880` | Maximum allowed upload size in bytes (5 MB) |
| `RESUME_PREVIEW_CHARS` | `800` | Configured preview length in `Settings` |
| `GEMINI_API_KEY` / `OPENAI_API_KEY` | `""` | API key enabling LLM feedback (`GEMINI_API_KEY` takes precedence) |
| `GEMINI_MODEL` / `OPENAI_MODEL` | `gemini-1.5-pro` | Model identifier passed to `client.responses.create` |
| `GEMINI_BASE_URL` / `OPENAI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta/openai/` | Base URL for the OpenAI-compatible client |
| `GEMINI_TIMEOUT_SECONDS` / `OPENAI_TIMEOUT_SECONDS` | `25` | Request timeout in seconds |

### Frontend

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_URL` | `/api` | Backend base URL (uses Vite `/api` proxy locally, or set a full backend URL in deployment) |

### Gemini / OpenAI-Compatible Integration

When no API key is configured, `generate_feedback` uses the deterministic role-specific fallback (`source: "fallback"`).

To enable LLM-generated feedback with Gemini:

```bash
export GEMINI_API_KEY="your_api_key_here"
export GEMINI_MODEL="gemini-1.5-pro"
export GEMINI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai/"
```

Or use `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL` for an OpenAI or custom OpenAI-compatible provider. The backend calls `openai.OpenAI(...).responses.create(...)` with structured JSON schema output (`resume_feedback`) and automatically falls back to deterministic feedback if the request fails or returns invalid JSON.

## API Reference

### `GET /health`

Returns service health and configuration metadata:

```json
{
  "status": "ok",
  "version": "1.0.0",
  "environment": "development"
}
```

### `POST /analyze`

Accepts `multipart/form-data`:

- `resume` (required): `.pdf`, `.docx`, or `.txt` file.
- `job_role` (optional, default `""`): target role title, job description, or skill list.

Returns a JSON payload matching `AnalyzeResponse` (`backend/schemas.py`):

- `filename`, `job_role`
- `resume_skills`, `required_skills`, `matched_skills`, `missing_skills`, `weak_sections`
- `score`: `{ "overall": int, "breakdown": { "skills": int, "experience": int, "projects": int, "ats_format": int } }`
- `feedback`: `{ "source": "fallback" | "gemini" | "openai", "role_type": str | null, "strengths": [...], "weaknesses": [...], "improvements": [...], "priority_actions": [...], "rewritten_bullets": [...], "interview_questions": [...] }`
- `ats_compliance`: `{ "score": int, "issues": [...], "recommendations": [...] }`
- `upskilling_roadmap`: `{ "total_weeks": int, "priority_order": [...], "skills_roadmap": [...], "message": str }`

Error responses use the format:

```json
{
  "error": {
    "message": "Please upload a PDF, DOCX, or TXT resume.",
    "status_code": 400
  }
}
```

## Testing & Verification

Run the backend test suite from the repository root (`pytest.ini` sets `pythonpath = backend`):

```bash
pip install -r backend/requirements-dev.txt
pytest
```

Run the API smoke script against a running backend and sample resumes:

```bash
./scripts/smoke_api.sh
./scripts/smoke_api.sh samples/weak_frontend_resume.txt
```

Build-check the frontend:

```bash
cd frontend
npm run build
```

## Notes & Limitations

- Skill extraction and ATS checks are heuristic/regex-based (`data/skills_db.json` and `backend/analyzer/`), so phrasing variations outside the keyword list may not be matched automatically.
- `backend/ai_engine/feedback.py` uses the OpenAI SDK's `responses.create` API with `text.format` `json_schema`; provider endpoints that do not support the Responses API will trigger the deterministic fallback.
- In `frontend/src/main.jsx`, the feedback status badge checks `source === "openai"`, so when `feedback.source` is `"gemini"`, the badge label currently still renders `"Fallback feedback"`.
- `RESUME_PREVIEW_CHARS` is loaded in `backend/config.py`, though `/analyze` does not currently include a resume preview field in its response.
