# API Reference

Base URL (local development): `http://127.0.0.1:8000`  
Interactive OpenAPI / Swagger UI: `http://127.0.0.1:8000/docs`

All endpoints other than `/`, `/api/health`, `/api/auth/register`, and `/api/auth/login` require:

```http
Authorization: Bearer <access_token>
```

---

## Health & Status

### `GET /`
Returns API status:
```json
{
  "message": "InterviewIQ API is running",
  "status": "online"
}
```

### `GET /api/health`
Returns health status:
```json
{
  "status": "healthy"
}
```

---

## Authentication & Profile

### `POST /api/auth/register` (`201 Created`)
Creates a new user account.

**Request Body:**
```json
{
  "full_name": "Jane Doe",
  "email": "jane@example.com",
  "password": "strongpassword"
}
```
- Validation: `full_name` (2–100 chars), `email` (5–254 chars, valid format), `password` (8–128 chars).
- Returns `409 Conflict` if the normalized email already exists.

### `POST /api/auth/login` (`200 OK`)
Authenticates credentials and returns a bearer token (`HS256`, valid for 24 hours).

**Request Body:**
```json
{
  "email": "jane@example.com",
  "password": "strongpassword"
}
```
**Response:**
```json
{
  "access_token": "<jwt>",
  "token_type": "bearer",
  "user": {
    "id": 1,
    "full_name": "Jane Doe",
    "email": "jane@example.com",
    "target_role": "Cybersecurity Analyst",
    "experience_level": "Beginner",
    "interview_type": "Technical",
    "created_at": "2026-11-19T10:57:52+00:00"
  }
}
```

### `GET /api/auth/me` (`200 OK`)
Returns the authenticated user's profile (excluding `password_hash`).

### `PUT /api/auth/profile` (`200 OK`)
Updates profile and default interview settings.

**Request Body:**
```json
{
  "full_name": "Jane Doe",
  "target_role": "Security Engineer",
  "experience_level": "Intermediate",
  "interview_type": "Mixed"
}
```
- `experience_level` must be one of: `Beginner`, `Intermediate`, `Advanced` (`400` otherwise).
- `interview_type` must be one of: `Technical`, `HR`, `Mixed` (`400` otherwise).

---

## AI Mock Interview

### `POST /api/generate-question` (`200 OK`)
Generates a single interview question using Gemini (with automatic fallback to curated questions if offline).

**Request Body:**
```json
{
  "role": "Cybersecurity Analyst",
  "level": "Beginner",
  "interview_type": "Technical"
}
```
**Response:**
```json
{
  "question": "What is the CIA triad in information security, and how would you apply its principles to protect customer data?"
}
```

### `POST /api/evaluate-answer` (`200 OK`)
Evaluates the answer against the 10-point rubric, saves the interview record to SQLite for the authenticated user, and returns structured feedback.

**Request Body:**
```json
{
  "role": "Cybersecurity Analyst",
  "level": "Beginner",
  "interview_type": "Technical",
  "question": "What is the CIA triad in information security?",
  "answer": "Confidentiality, Integrity, and Availability..."
}
```
**Response:**
```json
{
  "feedback": {
    "score": 8.5,
    "summary": "Clear explanation covering all three pillars.",
    "technical_correctness": "3.5/4",
    "relevance": "2/2",
    "clarity": "1.5/2",
    "completeness": "1.5/2",
    "strengths": ["..."],
    "areas_for_improvement": ["..."],
    "suggested_answer": "...",
    "follow_up_question": "..."
  },
  "interview_id": 12,
  "message": "Evaluation completed and interview saved successfully."
}
```

---

## History & Analytics

### `GET /api/history` (`200 OK`)
Returns up to 100 recent interviews for the current user ordered by `created_at DESC`.

```json
{
  "total": 2,
  "interviews": [ ... ]
}
```

### `GET /api/history/{interview_id}` (`200 OK`)
Returns a single interview belonging to the current user, or `404 Not Found` if missing or owned by another user.

### `GET /api/analytics` (`200 OK`)
Returns aggregated performance metrics for the current user:
```json
{
  "total_interviews": 5,
  "average_score": 7.8,
  "best_score": 9.5,
  "score_distribution": [
    { "score": 7.5, "count": 2 },
    { "score": 9.5, "count": 1 }
  ],
  "recent_scores": [
    { "id": 5, "role": "Cybersecurity Analyst", "score": 9.5, "created_at": "..." }
  ]
}
```
