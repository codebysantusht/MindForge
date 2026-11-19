# InterviewIQ Prompt Library

This directory documents and organizes the AI prompt templates used by **InterviewIQ** (`InterviewIQ-Combined/backend/ai_engine.py`) along with reusable coaching prompts for extending mock interview workflows.

## Files

- [`question-generation.md`](./question-generation.md) — Role-, level-, and interview-type-specific question generation prompt used by `generate_question()`.
- [`answer-evaluation.md`](./answer-evaluation.md) — Structured 10-point rubric evaluation prompt (returning strict JSON) used by `evaluate_answer()`.
- [`coaching-and-followup.md`](./coaching-and-followup.md) — Reusable prompts for follow-up probing, STAR behavioral coaching, and post-session summaries.
- [`older-versions/question-generation-v1-v2.md`](./older-versions/question-generation-v1-v2.md) — Earlier `v1` and `v2` question-generation prompt iterations and lessons learned.
- [`older-versions/answer-evaluation-v1-v2.md`](./older-versions/answer-evaluation-v1-v2.md) — Earlier `v1` and `v2` answer-evaluation prompt iterations leading to the current JSON rubric.

## Runtime Notes

- Live requests are executed through the Google GenAI SDK in `InterviewIQ-Combined/backend/ai_engine.py`.
- Model selection uses `GEMINI_MODEL` and `GEMINI_FALLBACK_MODEL` with an automatic fallback list and `max_output_tokens=2048`.
- If live Gemini calls fail or `GEMINI_API_KEY` is unset, `ai_engine.py` automatically falls back to its built-in question bank and heuristic evaluator.
