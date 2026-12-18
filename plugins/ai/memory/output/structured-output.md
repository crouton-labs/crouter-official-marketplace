---
kind: knowledge
when-and-why-to-read: When getting reliable typed JSON from an LLM with JSON Schema, Zod, Pydantic or Instructor, or debugging malformed model JSON, read this because schema choices decide extraction quality.
short-form: Reliable typed JSON from LLMs — constrained decoding, JSON Schema, Zod, Pydantic, Instructor, schema design.
---

# Structured Output

Structured output guarantees valid typed JSON from LLMs — the model can only emit tokens that conform to your schema. The question isn't how it works but when you need it.

**Use when:** data extraction, API responses, agent tool outputs, any downstream code that parses the response.

**Don't use when:** prose, creative writing, chat, or when the quality cost outweighs the reliability gain.

For code examples and provider-specific patterns, see [[ai/output/structured-output-reference]].

## The Quality Problem

Constrained decoding can affect accuracy. Tam et al. (2024) found a 26–32 percentage-point drop on math for the models and JSON constraints tested. Compare constrained and unconstrained outputs on your own cases if quality drops.

Enforcement is syntactic, not semantic — valid JSON can still contain a wrong answer.

## Schema Design: The #1 Lever

The PARSE paper (2025) found structural reorganization was the top optimization for extraction accuracy — more impactful than model choice or prompt engineering. A single ambiguous field name (`final_choice` alongside `potential_final_choices`) collapsed accuracy from **95% → 4.5%** in Instructor's experiments.

### Return what the caller can verify

For a source-based answer, use `answer` and `supporting_quote`. Allow both to be null when the passage contains no answer. Check that both are present or both null and that the quote occurs in the source. A matching quote alone does not prove it supports the answer.


### Rules that matter

- Flat over nested. PARSE found flattening was the most frequent successful optimization (55% of cases).
- Specific field descriptions: "Full legal name including first and last" beats "The name". Specific descriptions reduced errors by up to 64.7% (PARSE).
- String enums for constrained choices — reduces downstream cleaning by ~70% (PARSE).
- `minimum`/`maximum`/`pattern` — neither Anthropic nor OpenAI enforces these at the grammar level. Validate post-generation.
- Max 24 optional parameters (Anthropic hard limit).
- Recursive schemas not supported on Anthropic.

These patterns apply directly to [[ai/interface/agent-facing/tool-design]] — tool schemas are structured output schemas.

## The Production Loop

```
Type system (Zod/Pydantic)
  → JSON Schema
    → LLM with constrained decoding
      → Validate (syntactic: already guaranteed; semantic: your validators)
        → Retry with error feedback on failure
```

Libraries doing this loop:
- **Python**: Instructor wraps OpenAI/Anthropic/Groq/etc, feeds validation errors back into the conversation, retries up to `max_retries`.
- **TypeScript/OpenAI**: `zodResponseFormat` + `beta.chat.completions.parse()` — returns `.parsed` typed directly.
- **TypeScript/Anthropic**: `zodOutputFormat` helper from `@anthropic-ai/sdk/helpers/zod`.
- **TypeScript/any provider**: Vercel AI SDK `generateObject` / `streamObject` with a Zod schema.

Zod v4 has native `z.toJSONSchema()` for converting schemas to JSON Schema format.


For mechanism details, provider comparison, streaming patterns, and failure modes, see [[ai/output/structured-output-reference]].
