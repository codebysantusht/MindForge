# Setup & Deployment Guide

This guide covers running **MindForge (InterviewIQ)** locally, via Windows helper scripts, and with Docker Compose.

---

## 1. Local Development Setup

### Backend (`InterviewIQ-Combined/backend/`)

1. Create and activate a Python 3.10+ virtual environment:
   ```bash
   cd InterviewIQ-Combined/backend
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS / Linux:
   # source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure `.env` from `.env.example`:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   INTERVIEWIQ_SECRET_KEY=replace_with_a_long_random_secret
   ```
4. Start the server:
   ```bash
   uvicorn api:app --reload
   ```
5. Optional Gemini connectivity check:
   ```bash
   python test_gemini.py
   ```

### Frontend (`InterviewIQ-Combined/frontend/`)

1. Install Node.js packages:
   ```bash
   cd InterviewIQ-Combined/frontend
   npm install
   ```
2. Optional: copy `.env.example` to `.env.local` if the backend is not on `http://127.0.0.1:8000`:
   ```env
   VITE_API_URL=http://127.0.0.1:8000
   ```
3. Start Vite:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173`.

---

## 2. Windows Prototype Scripts

From the repository root:
- Run `start-prototype.bat` or `start-prototype.ps1`.
- Prerequisites: `InterviewIQ-Combined/backend/.venv` and `InterviewIQ-Combined/frontend/node_modules` must already be set up.
- If `InterviewIQ-Combined/backend/.env` does not exist, `start-prototype.ps1` generates one with a random 32-character `INTERVIEWIQ_SECRET_KEY`, `CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173`, and `GEMINI_MODEL=gemini-2.5-flash`.

---

## 3. Docker Compose Deployment

From the repository root (`docker-compose.yml`):

```bash
docker compose up --build
```

- **Backend container (`mindforge-backend`)**:
  - Builds from `./InterviewIQ-Combined/backend/Dockerfile` (`python:3.11-slim`).
  - Exposes port `8000`.
  - Persists SQLite data in the `backend-data` named volume mounted at `/app/data`.
- **Frontend container (`mindforge-frontend`)**:
  - Multi-stage build (`node:20-alpine` -> `nginx:alpine`) from `./InterviewIQ-Combined/frontend/Dockerfile`.
  - Passes `VITE_API_URL=http://localhost:8000` at build time and serves the built SPA on port `3000` (`80` inside the container).
  - `InterviewIQ-Combined/frontend/nginx.conf` handles SPA fallback (`try_files $uri $uri/ /index.html`) and proxies `/api/` to `http://backend:8000/api/` if served behind the same origin.

> **Production reminder:** Always set a strong `INTERVIEWIQ_SECRET_KEY` and your `GEMINI_API_KEY` via environment variables rather than relying on the `docker-compose.yml` prototype default.
