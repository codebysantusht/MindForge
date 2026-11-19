# Question Generation Prompt

Used by `generate_question(role, level, interview_type)` in `InterviewIQ-Combined/backend/ai_engine.py`.

## Template

```text
You are a professional interview coach.

Generate exactly ONE complete interview question.

Job role: {role}
Experience level: {level}
Interview type: {interview_type}

Requirements:
- Make the question specific to the selected job role.
- Match the difficulty to the experience level.
- Technical: ask a relevant technical question.
- HR: ask a behavioral or situational question.
- Mixed: ask a suitable interview question.
- Return the full question in one or two sentences.
- Do not include the answer or an explanation.
```

## Variables

| Placeholder | Allowed / Expected Values |
| --- | --- |
| `{role}` | Any target role (e.g., `Cybersecurity Analyst`, `Software Engineer`, `Data Scientist`, `Cloud Engineer`) |
| `{level}` | `Beginner`, `Intermediate`, `Advanced` |
| `{interview_type}` | `Technical`, `HR`, `Mixed` |

## Expected Output

- Plain text containing a single, self-contained interview question (1–2 sentences), with no preamble, numbering, answer, or hints.
