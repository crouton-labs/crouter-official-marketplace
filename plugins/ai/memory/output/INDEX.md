---
kind: knowledge
when-and-why-to-read: When shaping what an LLM emits, such as typed JSON, evals and quality gates, varied generation or editing prose, open this dir because it routes to the right playbook.
short-form: LLM output engineering — structured output, evals/quality gates, output variety, sounding human.
---

# LLM output engineering

What an LLM emits, and how to make it reliable, varied, and human. Route by task:

- **"Get reliable typed JSON / extract structured data"** → [[ai/output/structured-output]] (constrained decoding, schema design).
- **"Build evals or a CI quality gate"** → [[ai/output/eval-and-quality-gates]] (LLM-as-judge, regression tests, metrics that work).
- **"Outputs feel samey across repeated calls"** → [[ai/output/output-variety]] (negative examples, constraint/seed rotation).
- **"Edit prose"** — keep the sender’s facts, real uncertainty, and voice. Use their samples when available. Cut filler without adding experiences, opinions, or feelings the sender did not express.

Docs:

- **structured-output** — reliable typed JSON via constrained decoding and schemas.
- **eval-and-quality-gates** — evals, LLM-as-judge, regression, guardrails.
- **output-variety** — varied, non-repetitive generation in loops.
