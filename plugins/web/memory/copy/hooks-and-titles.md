---
kind: knowledge
when-and-why-to-read: "When writing a headline, title, opening line or intro for an article or post, read this because the opening decides whether the rest gets read."
short-form: "Open with a specific gap, surprising evidence, a scene, a bounded payoff or relevant authority. Cut generic openings, make the title work where it appears, and check that the draft delivers what the title promises. Full catalogs are for explicit requests."
rationale: >-
  Adapted from samber's copywriting-hooks and technical-article-writer skills (github.com/samber/cc-skills, MIT); French-language material and the skills' interview and output workflows were dropped. This document owns openings and titles. AI-generated phrase tells live in [[web/copy/ai-writing-tells]]; article structure in [[web/copy/technical-articles]]; end-of-article asks in [[web/copy/cta]]; landing-page headlines in [[web/frontend/marketing-pages]].
---

# Hooks and titles

## Write the opening the piece can support

The opening gives the reader a reason to read sentence two. Start with a detail, claim or question the reader already has a reason to care about. Replace "many companies" with the actual companies, "recently" with the date or event, and "studies show" with the sourced finding or nothing. Read the first line cold: what makes the next line worth reading?

- **Open a gap the reader can name.** Start from something familiar and show what doesn't fit. "How does Shen Yun make any money? Short answer: they don't." (Packy McCormick.) Give the reader an answer early enough to keep their trust; close any remaining loops by the end. "You won't believe what happened next" doesn't tell them what matters.
- **Break an expectation you can defend.** For a technical deep dive, start from the measurement or the broken assumption, not an unsupported contrarian claim. Ogilvy's Rolls-Royce headline makes "quiet" testable: at 60 miles an hour, the loudest noise is the electric clock. If the evidence is a statistic, cite its source and supply the comparison that makes it surprising.
- **Start inside a scene when the story turns on what happens there.** Talese opens with Sinatra holding a glass of bourbon and a cigarette, waiting in a dark bar. The scene gives the reader a reason to stay; a tutorial reader usually needs the problem first, not the author's morning routine. A personal essay can start with an admission; a corporate byline shouldn't perform vulnerability ("I almost didn't write this").
- **Name a bounded payoff for a tutorial.** "By the end of this article, you'll know exactly when to use goroutines and when not to" says what the reader will be able to decide. Start from a recognizable problem and what it costs rather than manufacturing fear. Example: Go CI benchmarks run on a different CPU architecture than production, so a reported regression may not reproduce; the guide shows how to detect the mismatch.
- **Use authority only when it adds evidence.** A named person and a specific relevant action can carry the opening. A generic quote attributed to Einstein cannot. Verify the quote and tell the reader what you dispute or add.

When options are useful, vary how they earn attention rather than rewriting one claim three times. A long-form scene, an observation that overturns an assumption, and a direct statement of the reader's problem make genuinely different openings; pick the approaches that fit the piece and the channel. Don't force a scene or a confession where the reader came for a fast answer.

### Openers to cut

- "In today's fast-paced world…", "Recently…" and "Now more than ever…": name the change or start at the event.
- "Have you ever wondered…?" and a chain of rhetorical questions: ask the one question the reader was already trying to answer, or put the finding first.
- "Productivity, defined as…": only lead with a definition if immediately overturning it is the point.
- "In this article, I'll discuss…", "At [Company], we believe…" and "Writing about writing is hard…": put the actual promise, observation or scene in that spot.
- "Imagine waking up…" and "You're not alone": a specific shared scene or frustration earns the empathy; the setup doesn't.
- "Hot take:" and "Most people won't admit this, but…": lead with the claim and its evidence, not the social-post preamble. See [[web/copy/ai-writing-tells]] for current tells.

## Titles

### The core mechanic: calibrated curiosity

When a title is meant to earn a click, name the stakes without giving away the resolution. The question must be real, not manufactured. Research on 8,977 A/B experiments (Upworthy, _Scientific Reports_ 2024) found a curvilinear relationship: too vague produces confusion (no foothold for curiosity); too specific removes motivation to click. The sweet spot: name the stakes, withhold the resolution.

**The craft test.** Does the title open a gap the reader cares about, and does the article genuinely close it? If yes, that's craft. If the content doesn't deliver what the title implied, that's clickbait — it destroys trust for future clicks.

### Keep the promise specific

Name the tool, constraint, result or audience when it narrows the promise: "3 compiler flags that reduced binary size by 40%" tells a developer what evidence to expect; "Why our fastest service runs the slowest language" gives the reader a specific contradiction to resolve. "I saved €500/month" beats "I saved money" when the number is real and explained. A format label such as `[Benchmark]` or `[Template]` is useful if the article includes that deliverable. A direct how-to should name the task and the constraint it actually handles. Avoid "The Ultimate Guide to X," "You won't believe…," or an invented constraint added for tension.

Draft different title angles when useful (a question the piece answers, a measured result, a how-to with its constraint). Revisit the title against the finished draft: can you point to the passage that delivers each implied result? If not, change the title or deliver the missing work. Match the title to the job; don't conceal an answer the reader came to retrieve directly.

### Check the display surface

- Search or docs: front-load the topic or tool. Check the rendered search title rather than treating a character count as a guarantee.
- Social feed: the first visible line must make sense before mobile truncation or "see more." The first post in an X thread should stand on its own.
- Newsletter: put the distinguishing words early in the subject; "Newsletter" takes up space without saying why to open this issue.

For a wider catalog of hooks, formulas or studies, use the [full reference](https://github.com/crouton-labs/crouter-official-marketplace/blob/bb4d5c460fbdda8de1c00c6fa44d58674e979fa3/plugins/web/memory/copy/hooks-and-titles.md) only when explicitly requested. The reported click rates are findings for their samples, not platform rules or a substitute for the draft delivering on the title.
