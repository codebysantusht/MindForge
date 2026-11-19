# MindForge — InterviewIQ

**MindForge** houses **InterviewIQ**, an AI-powered mock interview platform built with a **React + Vite + Tailwind CSS** frontend and a **FastAPI + SQLite + Google Gemini** backend. It generates role- and level-specific interview questions, evaluates answers against a structured 10-point rubric, and tracks user-specific interview history and analytics.

---

## Features

- **User Authentication & Profiles**: JWT (`HS256`, 24-hour expiry) authentication with Argon2 password hashing (`pwdlib[argon2]`), registration/login flows, and saved user preferences for target role, experience level, and interview type.
- **Role-Specific Mock Interviews**: Searchable selector with 90+ roles spanning software engineering, cybersecurity, cloud/DevOps, data/AI, and product/consulting, with configurable difficulty (`Beginner`, `Intermediate`, `Advanced`) and interview mode (`Technical`, `HR`, `Mixed`).
- **Timed Practice Sessions**: Built-in 2-minute (`02:00`) countdown timer per generated question.
- **Structured AI Evaluation**: Scores candidate responses out of `10` across four rubric dimensions:
  - **Technical Correctness** (`0–4`)
  - **Relevance** (`0–2`)
  - **Clarity** (`0–2`)
  - **Completeness** (`0–2`)
  - Returns a concise summary, strengths, actionable areas for improvement, a suggested answer, and a follow-up question.
- **High-Availability Fallbacks**: Automatically falls back across multiple Gemini models and provides a built-in curated question bank (`Cybersecurity`, `Software`, `General`) and heuristic evaluator if live Gemini API calls are unavailable.
- **Dashboard, Analytics & History**:
  - **Dashboard (`/`)**: Total interviews, average score, best score, and rubric-based Focus Areas.
  - **Analytics (`/analytics`)**: Performance level summary, score distribution, and recent score trends.
  - **History (`/history`)**: Search by role or question, filter by score tier, and inspect full evaluation details.

---

## Tech Stack

- **Frontend**: React 19, React Router v7, Vite 6, Tailwind CSS v4, Chart.js 4, Radix UI
- **Backend**: Python 3.11+, FastAPI, Uvicorn, Pydantic v2, PyJWT, `pwdlib[argon2]`, `google-genai`, `python-dotenv`
- **Database**: SQLite (`InterviewIQ-Combined/backend/data/interviewiq.db` by default)
- **Containerization & Serving**: Docker, Docker Compose, Nginx

---

## Repository Structure

```text
MindForge-main/
├── docker-compose.yml                # Multi-container setup (FastAPI backend + Nginx frontend)
├── start-prototype.bat               # Windows batch wrapper for start-prototype.ps1
├── start-prototype.ps1               # Windows PowerShell launcher for backend + frontend
├── .gitignore
├── README.md
├── docs/
│   ├── README.md                     # Documentation index
│   ├── architecture.md               # System architecture, auth flow, and SQLite schema
│   ├── api-reference.md              # Detailed REST API endpoint reference
│   └── setup-and-deployment.md       # Local, Windows script, and Docker deployment guide
├── prompts/
│   ├── README.md                     # Prompt library overview and runtime notes
│   ├── question-generation.md        # Interview question generation prompt template
│   ├── answer-evaluation.md          # 10-point rubric JSON evaluation prompt template
│   ├── coaching-and-followup.md      # Follow-up probing, STAR coaching, and study plan prompts
│   └── older-versions/               # Earlier v1 & v2 iterative prompt drafts and notes
│       ├── question-generation-v1-v2.md
│       └── answer-evaluation-v1-v2.md
└── InterviewIQ-Combined/
    ├── backend/
    │   ├── ai_engine.py              # Gemini client, fallback model chain, fallback bank/evaluator
    │   ├── api.py                    # FastAPI app, JWT auth, and REST API endpoints
    │   ├── database.py               # SQLite schema initialization and user/interview queries
    │   ├── test_gemini.py            # Standalone Gemini connectivity check
    │   ├── requirements.txt          # Python dependencies
    │   ├── Dockerfile                # Backend container (Python 3.11-slim + Uvicorn)
    │   └── .env.example              # Backend environment template
    ├── frontend/
    │   ├── src/
    │   │   ├── pages/                # Dashboard, MockInterview, Analytics, History, Settings, Login, Register
    │   │   ├── components/           # ProtectedRoute and UI components
    │   │   ├── partials/             # Sidebar, Header, Banner, and dashboard cards
    │   │   └── charts/               # Chart.js configuration and chart components
    │   ├── nginx.conf                # Nginx SPA routing and /api/ reverse proxy
    │   ├── package.json              # Node dependencies and Vite scripts
    │   ├── Dockerfile                # Multi-stage Node 20 build -> Nginx Alpine image
    │   └── .env.example              # Frontend environment template
    ├── .gitignore
    └── README.md
```

---

## Quick Start

### Option 1: Docker Compose (Recommended)

From the repository root (`MindForge-main/`):

```bash
# Optional: export GEMINI_API_KEY and INTERVIEWIQ_SECRET_KEY in your shell
docker compose up --build
```

- **Frontend (Nginx)**: `http://localhost:3000`
- **Backend API (FastAPI)**: `http://localhost:8000`
- **Swagger API Docs**: `http://localhost:8000/docs`

> **Note:** SQLite data is persisted in the `backend-data` Docker volume (`/app/data`). Always override `INTERVIEWIQ_SECRET_KEY` before deploying beyond local prototyping.

---

### Option 2: Windows Prototype Launcher

Ensure the Python virtual environment (`InterviewIQ-Combined/backend/.venv`) and npm packages (`InterviewIQ-Combined/frontend/node_modules`) are installed first, then run from `MindForge-main/`:

```powershell
.\start-prototype.bat
# or
.\start-prototype.ps1
```

If `InterviewIQ-Combined/backend/.env` does not exist, `start-prototype.ps1` automatically creates one with a randomly generated `INTERVIEWIQ_SECRET_KEY`. Open that `.env` file and add your `GEMINI_API_KEY` to enable live Gemini responses.

---

### Option 3: Manual Local Development

#### Prerequisites
- **Python** 3.10+ (3.11 recommended)
- **Node.js** (v20+ recommended) and **npm**
- A **Google Gemini API key** (optional for offline fallback mode, required for live AI generation)

#### 1. Start the Backend

```bash
cd InterviewIQ-Combined/backend
python -m venv .venv
```

Activate the virtual environment:

- **Windows (PowerShell)**:
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
- **macOS / Linux**:
  ```bash
  source .venv/bin/activate
  ```

Install dependencies and configure `.env`:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Update `InterviewIQ-Combined/backend/.env`:

```env
GEMINI_API_KEY=your_gemini_api_key_here
INTERVIEWIQ_SECRET_KEY=your_long_random_jwt_secret
```

Run FastAPI:

```bash
uvicorn api:app --reload
```

- **API Root**: `http://127.0.0.1:8000/`
- **Interactive API Docs**: `http://127.0.0.1:8000/docs`

#### 2. Start the Frontend

In a second terminal:

```bash
cd InterviewIQ-Combined/frontend
npm install
cp .env.example .env.local   # Optional: customize VITE_API_URL
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`).

---

## Environment Variables

### Backend (`InterviewIQ-Combined/backend/.env`)

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `INTERVIEWIQ_SECRET_KEY` | Yes | — | Secret key used for signing and verifying JWT access tokens |
| `GEMINI_API_KEY` | Recommended | — | Google Gemini API key for live question generation and evaluation |
| `GEMINI_MODEL` | No | `gemini-3.5-flash-lite` | Primary Gemini model (`gemini-2.5-flash` in `docker-compose.yml`) |
| `GEMINI_FALLBACK_MODEL` | No | `gemini-3.5-flash` | Fallback Gemini model (`gemini-2.0-flash` in `docker-compose.yml`) |
| `CORS_ORIGINS` | No | Localhost 5173/3000 | Comma-separated allowed CORS origins (or `*`) |
| `DATABASE_PATH` | No | `backend/data/interviewiq.db` | Custom path for the SQLite database file |

### Frontend (`InterviewIQ-Combined/frontend/.env.local`)

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `VITE_API_URL` | No | `http://127.0.0.1:8000` | Base URL for backend API requests |

---

## API Endpoints

All routes except `/`, `/api/health`, `/api/auth/register`, and `/api/auth/login` require an `Authorization: Bearer <token>` header.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | API status check |
| `GET` | `/api/health` | Health check (`{"status": "healthy"}`) |
| `POST` | `/api/auth/register` | Register a new user account (minimum password length: 8) |
| `POST` | `/api/auth/login` | Authenticate user and return a JWT access token |
| `GET` | `/api/auth/me` | Fetch the current authenticated user profile |
| `PUT` | `/api/auth/profile` | Update full name, target role, experience level, and interview type |
| `POST` | `/api/generate-question` | Generate an interview question for a role, level, and type |
| `POST` | `/api/evaluate-answer` | Evaluate an answer, save to SQLite, and return rubric feedback |
| `GET` | `/api/history` | Retrieve up to 100 recent interviews for the current user |
| `GET` | `/api/history/{interview_id}` | Retrieve details for a specific interview belonging to the current user |
| `GET` | `/api/analytics` | Retrieve totals, average/best score, score distribution, and recent scores |

---

## Security & Git Hygiene

- Never commit `.env`, `.env.*` (other than `.env.example`), API keys, JWT secrets, or SQLite database files (`backend/data/`).
- Do not commit `node_modules/`, `.venv/`, or build artifacts (`dist/`).
- Always set a strong, random `INTERVIEWIQ_SECRET_KEY` outside local prototyping.
