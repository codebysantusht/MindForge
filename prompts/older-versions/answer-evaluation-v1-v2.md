# Answer Evaluation — Older Prompt Versions (`v1` & `v2`)

This document records the earlier prompt iterations that led to the current `v3` structured JSON rubric prompt in [`../answer-evaluation.md`](../answer-evaluation.md) (`InterviewIQ-Combined/backend/ai_engine.py`).

---

## Version 1 (`v1`) — Unstructured Prose Evaluation

```text
Evaluate the following interview answer for a {role} role.
Question: {question}
Answer: {answer}

Give a score out of 10, mention what was good, what can be improved, and provide a better answer.
```

### Observed Limitations in `v1`
- Returned free-form Markdown prose that could not be reliably parsed by the backend or stored in SQLite analytics (`score`, `technical_correctness`, `relevance`, `clarity`, `completeness`).
- Scoring criteria varied across runs because there was no fixed rubric breakdown.

---

## Version 2 (`v2`) — Rubric + Early JSON Draft

```text
You are an interview evaluator.
Evaluate the candidate's answer for {role} ({level}).

Question: {question}
Answer: {answer}

Score out of 10 using:
- Technical correctness (0-4)
- Relevance (0-2)
- Clarity (0-2)
- Completeness (0-2)

Return JSON with keys: score, summary, technical_correctness, relevance, clarity, completeness, strengths, areas_for_improvement, suggested_answer.
```

### Improvements Over `v1`
- Introduced the 10-point weighted rubric (`4 + 2 + 2 + 2`) required by the Dashboard Focus Areas and Analytics views.
- Requested structured JSON output.

### Remaining Limitations Solved in `v3` (Current)
- The model often wrapped JSON inside ` ```json ... ``` ` Markdown fences, requiring defensive parsing.
- Category fractions (e.g., `"4/4"`, `"2/2"`) occasionally did not match the total `score`, and `strengths` / `areas_for_improvement` arrays could be empty or returned as strings.
- Lacked `follow_up_question` and hallucination guardrails.
- **Current `v3`** (in `ai_engine.py`) explicitly bans Markdown code fences, provides an exact JSON example template, adds `follow_up_question`, enforces minimum strength/improvement counts, requires total score consistency, and instructs the evaluator not to invent mistakes or candidate experience.
