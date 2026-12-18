---
kind: knowledge
when-and-why-to-read: When handling token budgeting, RAG, prompt caching, compression or long-context overflow in an LLM system, read this because intuitive choices there degrade quality and cost.
short-form: Token budgeting, placement effects, RAG, prompt caching, compression, and multi-turn context strategies.
---

# Context Management

## Budget the request you send

Count system instructions, tool schemas, retained history and retrieved text together. Reserve room for the output the task needs. If the request is too large, drop irrelevant passages and old tool results before cutting instructions or evidence needed for the next decision. See [[ai/agent-context/context-management-reference]] for counting and compaction examples.

Liu et al. (2024) found that models could miss evidence buried in the middle of a long input. Position effects vary with the model and input length (arXiv 2508.07479). Check retrieval and answer quality at the lengths you actually use rather than targeting a fixed percentage of the window.

## Claimed vs. Effective Context Length

Advertised context length is not effective context length. The RULER benchmark (NVIDIA, 2024) tested 10 models across 4K–128K using 13 tasks beyond simple needle retrieval. Most models claiming 128K+ had practical limits at 50–65% of advertised for complex reasoning tasks. Simple needle-in-haystack tests produce near-perfect scores but dramatically overstate real capability.

Worse: even with *perfect retrieval* (the model can locate all relevant text), task performance degrades 14–85% as context grows (arXiv 2510.05381). Retrieval and reasoning degrade at different rates. More context helps retrieval and hurts reasoning.

**Benchmark your model at your actual working length before assuming it can handle it.**

## Retrieval: Precision Over Volume

The dominant RAG failure is not the model hallucinating from nothing — it's the retriever returning plausibly relevant but actually unhelpful chunks, which the model then synthesizes incorrectly.

Filtering irrelevant retrieved passages reduces hallucinations by up to 64% (FILCO). The pattern that works:

```
High-recall retrieval (50–100 candidates)
  → Cross-encoder rerank (10–25% additional precision)
  → Pass top 5–10 to LLM
```

Never pass raw top-k directly. Context stuffing hurts more than it helps.

**When RAG hurts:**
- **HyDE** (Hypothetical Document Embeddings): helps ambiguous/conceptual queries, but ARAGOG (2024) showed it causes -0.065 precision vs. naive RAG on factoid queries. Don't apply universally.
- **Query decomposition**: +288% on multi-hop QA (PopQA), but ARAGOG found it underperformed naive RAG on generic queries.
- **LLM-based reranking**: ARAGOG found it *hurt* performance (-0.0514 precision). Cross-encoder reranking is faster and better.

The highest-ROI advanced pattern is **iterative retrieval with a confidence gate**: if first retrieval yields low-similarity results, rewrite the query and retrieve again rather than passing low-quality context to the LLM.

## Compression: When It Helps and When It Destroys

LLMLingua-2 (Microsoft Research, ACL 2024) achieves 2x–5x compression with minimal quality loss and 3–6x faster inference. The original LLMLingua (EMNLP 2023) demonstrated up to 20x compression with ~1.5% accuracy loss on reasoning benchmarks. More surprising: CompLLM research found 2x compressed context *outperforming* uncompressed on long sequences — compression removes noise that dilutes attention.

**Extractive beats abstractive for fact retrieval.** Extractive reranker compression gave +7.89 F1 on 2WikiMultihopQA at 4.5x compression; abstractive compression at similar ratios *decreased* F1 by 4.69. If your task involves specific facts, function signatures, or numerical values — use extractive compression or don't compress at all.

**When compression hurts:**
- Governance-sensitive content where information loss is unacceptable
- Agent loops where over-aggressive compression forces re-fetching already-retrieved artifacts — creating more inference calls than the compression saved (Factory.ai)
- Situations where failure signals matter — summaries obscure the natural signals that should cause agents to stop

**Preserve breadcrumbs** even when compressing prose: file paths, function names, commit hashes, timestamps. Low token cost, high recovery value.

## Caching: 60–90% Cost Reduction for Free

Prompt caching has zero quality impact and significant cost impact. Cache-friendly design is the cheapest optimization available.

**Cache-friendly principle:** Static content first, dynamic content last. A timestamp or session ID at the top of a system prompt invalidates the cache on every request.

| | Anthropic | OpenAI |
|---|---|---|
| Control | Explicit breakpoints | Automatic |
| Read discount | 90% | 50% |
| Write premium | 25–100% | None |
| TTL | 5 min or 1 hour | 5–10 min |

Anthropic requires marking blocks with `"cache_control": {"type": "ephemeral"}`. OpenAI caches automatically for prompts 1,024+ tokens. Anthropic's explicit control is more powerful; OpenAI's is zero-config.

Production case studies: Thomson Reuters Labs (60% cost reduction), YUV.AI (70% cost reduction). See also [[ai/agent-context/system-prompts]] for how prompt slot placement affects cache hit rates.

Known Anthropic cache invalidation triggers: changing `tool_choice`, toggling web search/citations, modifying thinking parameters.

## Multi-Turn Management: Masking Beats Summarization

JetBrains Research (2025) compared observation masking vs. LLM summarization in agent tool-use loops. Observation masking was **52% cheaper with 2.6% higher solve rates**. Agents with summarized context ran 13–15% longer because summaries obscured natural failure signals that would otherwise have caused them to stop.

**Observation masking:** Replace older tool outputs with placeholders (`[observation truncated]`) while keeping action history and reasoning intact. Maintain a rolling window of ~10 turns.

**When to use what:**

| Approach | Cost Reduction | Quality Impact | Use For |
|---|---|---|---|
| Observation masking | 52% | +2.6% solve rate | Agent tool-use loops |
| LLM summarization | 50%+ | Agents run 13–15% longer | Selected high-value segments only |
| Sliding window | Variable | Abrupt early-context loss | Short-horizon chat |
| Compaction (summarize + restart) | High | Good if done carefully | Long coding sessions |

Anthropic's recommended escalation: (1) clear tool outputs after use, (2) structured note-taking outside context, (3) sub-agent delegation returning 1–2K token summaries.


