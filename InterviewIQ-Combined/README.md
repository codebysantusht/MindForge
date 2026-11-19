# InterviewIQ

**InterviewIQ** is an AI-powered mock interview web application featuring a **React + Vite + Tailwind CSS** frontend and a **FastAPI + SQLite + Google Gemini** backend. It generates role- and experience-tailored interview questions, evaluates candidate responses against a structured 10-point rubric, and tracks user-specific interview history and performance analytics.

---

## Features

- **User Authentication & Profiles**: Secure registration and login using JWT (`HS256`, 24-hour expiry) and Argon2 password hashing, plus saved preferences for target role, experience level, and interview type.
- **Role-Specific Mock Interviews**: Choose from 90+ roles across software engineering, cybersecurity, cloud/DevOps, data/AI, and product/consulting, with configurable difficulty (`Beginner`, `Intermediate`, `Advanced`) and interview mode (`Technical`, `HR`, `Mixed`).
- **Timed Practice Sessions**: Built-in 2-minute (`02:00`) countdown timer for each generated question.
- **Structured AI Evaluation**: Evaluates answers using Google Gemini and scores responses out of 10 across four rubric categories:
  - **Technical Correctness** (`0–4`)
  - **Relevance** (`0–2`)
  - **Clarity** (`0–2`)
  - **Completeness** (`0–2`)
  - Includes a concise summary, strengths, actionable areas for improvement, a suggested answer, and a follow-up question.
- **High-Availability Fallbacks**: Automatically falls back across multiple Gemini models and includes a built-in fallback question bank (`Cybersecurity`, `Software`, `General`) and heuristic evaluator if live Gemini API calls are unavailable.
- **Dashboard, Analytics & History**:
  - **Dashboard (`/`)**: Overview metrics (total interviews, average score, best score) and rubric-based Focus Areas.
  - **Analytics (`/analytics`)**: Performance level summary, score distribution, and recent score trends.
  - **History (`/history`)**: Searchable and score-filterable archive of past interviews with full feedback inspection.

---

## Tech Stack

- **Frontend**: React 19, React Router v7, Vite 6, Tailwind CSS v4, Chart.js 4, Radix UI
- **Backend**: Python 3.11+, FastAPI, Uvicorn, Pydantic v2, PyJWT, `pwdlib[argon2]`, `google-genai`, `python-dotenv`
- **Database**: SQLite (stored locally at `backend/data/interviewiq.db` by default)
- **Containerization**: Docker, Docker Compose, Nginx

---

## Project Structure

```text
InterviewIQ-Combined/
├── backend/
│   ├── ai_engine.py         # Gemini client, model fallback chain, and fallback bank/evaluator
│   ├── api.py               # FastAPI application, JWT auth, and REST API routes
│   ├── database.py          # SQLite schema initialization and user/interview queries
│   ├── test_gemini.py       # Standalone Gemini connectivity check script
│   ├── requirements.txt     # Python dependencies
│   ├── Dockerfile           # Backend container image (Python 3.11-slim + Uvicorn)
│   └── .env.example         # Backend environment variable template
├── frontend/
│   ├── src/
│   │   ├── pages/           # Dashboard, MockInterview, Analytics, History, Settings, Login, Register
│   │   ├── components/      # ProtectedRoute and UI components
│   │   ├── partials/        # Sidebar, Header, Banner, and dashboard cards
│   │   └── charts/          # Chart.js configuration and chart components
│   ├── nginx.conf           # Nginx config serving SPA routes and proxying /api/
│   ├── package.json         # Node dependencies and Vite scripts
│   ├── Dockerfile           # Multi-stage Node 20 build -> Nginx Alpine image
│   └── .env.example         # Frontend environment variable template
├── .gitignore
└── README.md
```

> **Note:** If you are running from the parent `MindForge-main/` directory, root-level `docker-compose.yml`, `start-prototype.ps1`, and `start-prototype.bat` scripts are also available for orchestration.

---

## Getting Started (Local Development)

### Prerequisites

- **Python** 3.10+ (3.11 recommended)
- **Node.js** (v20+ recommended) and **npm**
- A **Google Gemini API key** (optional for offline fallback mode, required for live AI generation)

### 1. Run the Backend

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

Install dependencies and configure environment variables:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Edit `backend/.env` and set your values:

```env
GEMINI_API_KEY=your_gemini_api_key_here
INTERVIEWIQ_SECRET_KEY=your_long_random_jwt_secret
```

Start the FastAPI server:

```bash
uvicorn api:app --reload
```

- **API Root**: `http://127.0.0.1:8000/`
- **Interactive Swagger Docs**: `http://127.0.0.1:8000/docs`

### 2. Run the Frontend

Open a second terminal:

```bash
cd InterviewIQ-Combined/frontend
npm install
```

Optionally copy `.env.example` to `.env.local` if your backend runs on a non-default URL:

```bash
cp .env.example .env.local
```

Start the Vite dev server:

```bash
npm run dev
```

Open the URL printed by Vite (typically `http://localhost:5173`).

---

## Running with Docker Compose or Windows Scripts

From the parent `MindForge-main/` directory:

- **Docker Compose**:
  ```bash
  docker compose up --build
  ```
  - Frontend (Nginx): `http://localhost:3000`
  - Backend (FastAPI): `http://localhost:8000`
- **Windows Quick Launcher**:
  Run `start-prototype.bat` or `start-prototype.ps1` (automatically generates `backend/.env` with a random `INTERVIEWIQ_SECRET_KEY` if missing and launches both backend and frontend in PowerShell windows).

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `INTERVIEWIQ_SECRET_KEY` | Yes | — | Secret key used for signing and verifying JWT access tokens |
| `GEMINI_API_KEY` | Recommended | — | Google Gemini API key for live question generation and evaluation |
| `GEMINI_MODEL` | No | `gemini-3.5-flash-lite` | Primary Gemini model (`gemini-2.5-flash` in `docker-compose.yml`) |
| `GEMINI_FALLBACK_MODEL` | No | `gemini-3.5-flash` | Fallback Gemini model (`gemini-2.0-flash` in `docker-compose.yml`) |
| `CORS_ORIGINS` | No | Localhost 5173/3000 | Comma-separated allowed CORS origins (or `*`) |
| `DATABASE_PATH` | No | `backend/data/interviewiq.db` | Custom path for the SQLite database file |

### Frontend (`frontend/.env.local`)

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
| `GET` | `/api/auth/me` | Fetch current authenticated user profile |
| `PUT` | `/api/auth/profile` | Update full name, target role, experience level, and interview type |
| `POST` | `/api/generate-question` | Generate an interview question for a role, level, and type |
| `POST` | `/api/evaluate-answer` | Evaluate a candidate answer, save to SQLite, and return rubric feedback |
| `GET` | `/api/history` | Retrieve up to 100 recent interviews for the current user |
| `GET` | `/api/history/{interview_id}` | Retrieve details for a specific interview belonging to the current user |
| `GET` | `/api/analytics` | Retrieve user totals, average/best score, score distribution, and recent scores |

---

## Security & Git Hygiene

- Never commit `.env`, `.env.*` (other than `.env.example`), API keys, JWT secrets, or SQLite database files (`backend/data/`).
- Do not commit `node_modules/`, `.venv/`, or build artifacts (`dist/`).
- Always set a strong, random `INTERVIEWIQ_SECRET_KEY` outside local prototyping.
