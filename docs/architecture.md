# System Architecture

**InterviewIQ** is structured as a decoupled client–server web application with a React single-page frontend, a FastAPI backend, SQLite persistence, and Google Gemini AI integration.

---

## High-Level Flow

```text
+---------------------------+        HTTPS / HTTP (JSON + Bearer JWT)       +---------------------------+
|   React 19 + Vite SPA     |  <----------------------------------------->  |     FastAPI Backend       |
|  (Nginx in Docker / Vite) |                                               |   (uvicorn api:app)       |
+---------------------------+                                               +-------------+-------------+
                                                                                          |
                                                      +-----------------------------------+-----------------------------------+
                                                      |                                                                       |
                                                      v                                                                       v
                                      +-------------------------------+                                       +-------------------------------+
                                      |        SQLite Database        |                                       |      Google Gemini API        |
                                      | (backend/data/interviewiq.db) |                                       |  (with Fallback Question Bank |
                                      +-------------------------------+                                       |   & Heuristic Evaluator)      |
                                                                                                              +-------------------------------+
```

---

## Components

### 1. Frontend (`InterviewIQ-Combined/frontend/`)
- **Routing (`src/App.jsx`)**:
  - Public routes: `/login`, `/register`
  - Protected routes (wrapped in `ProtectedRoute`): `/` (`Dashboard`), `/mock-interview` (`MockInterview`), `/analytics` (`Analytics`), `/history` (`History`), `/settings` (`Settings`)
- **Authentication State**:
  - Stores the JWT access token in `sessionStorage` (`interviewiq-token`) and sends `Authorization: Bearer <token>` headers to protected backend endpoints.
- **Mock Interview Session (`src/pages/MockInterview.jsx`)**:
  - Supports 90+ target roles, 3 difficulty levels (`Beginner`, `Intermediate`, `Advanced`), and 3 interview types (`Technical`, `HR`, `Mixed`).
  - Starts a 120-second (`02:00`) countdown timer upon question generation.

### 2. Backend API (`InterviewIQ-Combined/backend/api.py`)
- **Authentication & Security**:
  - Password hashing with Argon2 via `pwdlib` (`PasswordHash.recommended()`).
  - Stateless JWT bearer authentication (`HS256`, 24-hour token expiry) signed using `INTERVIEWIQ_SECRET_KEY`.
- **CORS**:
  - Allows `http://localhost:5173`, `http://127.0.0.1:5173`, `http://localhost:3000`, `http://127.0.0.1:3000`, plus any comma-separated origins in `CORS_ORIGINS` (or `*` with `allow_credentials=False`).

### 3. AI Engine & High-Availability Fallbacks (`InterviewIQ-Combined/backend/ai_engine.py`)
- **Gemini Client**: Uses `google-genai` with a 120-second HTTP timeout and `max_output_tokens=2048`.
- **Model Fallback Chain**: Tries `PRIMARY_MODEL` (`GEMINI_MODEL`, default `gemini-3.5-flash-lite`), `FALLBACK_MODEL` (`GEMINI_FALLBACK_MODEL`, default `gemini-3.5-flash`), and additional backup Gemini models, retrying once per model on error.
- **Offline / Quota Fallback**:
  - **Question Generation**: `get_fallback_question()` matches roles into `Cybersecurity`, `Software`, or `General` and selects a curated question matching the requested level and interview type.
  - **Answer Evaluation**: `get_fallback_evaluation()` applies a word-count/depth heuristic across the same 10-point rubric so evaluations and database saves never fail if live Gemini calls are unavailable.

---

## Database Schema (`InterviewIQ-Combined/backend/database.py`)

Initialized automatically at startup via `init_db()` at `DATABASE_PATH` (defaults to `backend/data/interviewiq.db`), with `PRAGMA foreign_keys = ON`.

### `users` Table
| Column | Type | Constraints / Default |
| --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` |
| `full_name` | `TEXT` | `NOT NULL` |
| `email` | `TEXT` | `NOT NULL UNIQUE COLLATE NOCASE` |
| `password_hash` | `TEXT` | `NOT NULL` |
| `target_role` | `TEXT` | Default `'Cybersecurity Analyst'` |
| `experience_level` | `TEXT` | Default `'Beginner'` |
| `interview_type` | `TEXT` | Default `'Technical'` |
| `created_at` | `TEXT` | `NOT NULL` (UTC ISO-8601) |

### `interviews` Table
| Column | Type | Constraints / Default |
| --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` |
| `role` | `TEXT` | `NOT NULL` |
| `level` | `TEXT` | `NOT NULL` |
| `interview_type` | `TEXT` | `NOT NULL` |
| `question` | `TEXT` | `NOT NULL` |
| `answer` | `TEXT` | `NOT NULL` |
| `score` | `REAL` | Total score (`0.0–10.0`) |
| `feedback` | `TEXT` | `NOT NULL` (JSON-serialized rubric object) |
| `created_at` | `TEXT` | `NOT NULL` (UTC ISO-8601) |
| `user_id` | `INTEGER` | `REFERENCES users(id) ON DELETE CASCADE` (indexed via `idx_interviews_user_id`) |
