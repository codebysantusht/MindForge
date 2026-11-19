# Question Generation — Older Prompt Versions (`v1` & `v2`)

This document records the earlier prompt iterations that led to the current `v3` question-generation prompt in [`../question-generation.md`](../question-generation.md) (`InterviewIQ-Combined/backend/ai_engine.py`).

---

## Version 1 (`v1`) — Initial Zero-Shot Prompt

```text
Generate an interview question for a {role} candidate.
```

### Observed Limitations in `v1`
- No difficulty calibration (`Beginner`, `Intermediate`, `Advanced`).
- No separation between `Technical`, `HR` (behavioral), and `Mixed` interview modes.
- The model frequently returned numbered lists, sample answers, or multi-paragraph explanations instead of a single standalone question.

---

## Version 2 (`v2`) — Role, Level & Type Scoped Prompt

```text
You are a technical interviewer.

Ask one {interview_type} interview question for a {level} {role} candidate.
Keep it clear and relevant to the role.
```

### Improvements Over `v1`
- Added persona framing (`technical interviewer`) and explicit parameters (`{role}`, `{level}`, `{interview_type}`).
- Reduced off-topic questions.

### Remaining Limitations Solved in `v3` (Current)
- Persona wording (`technical interviewer`) biased `HR` sessions toward purely technical trivia instead of behavioral/situational questions.
- Responses could still include introductory filler, multiple sub-questions, or hints/answers.
- **Current `v3`** (in `ai_engine.py`) switches to `"professional interview coach"`, maps `Technical` / `HR` / `Mixed` explicitly, enforces **1–2 sentences**, and forbids including the answer or explanation.
