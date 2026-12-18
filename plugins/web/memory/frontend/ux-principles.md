---
kind: knowledge
when-and-why-to-read: "When diagnosing why a user misses an action, gets stuck, or has to oversee autonomous work, read this for concrete checks and ways to surface decisions and recovery."
short-form: Walk the user’s task and diagnose hierarchy, grouping, interaction cost and feedback failures. For autonomous work, put pending decisions first, match the response to what blocked the work, keep an inspectable trace, and backtest rules before enabling them.
rationale: >-
  The visual hierarchy, CRAP, data-ink, Jakob/Tesler/Miller and "how these map to slop" sections, and the Gestalt and Norman additions, are adapted from samber's frontend-design-deslop design-theory reference (github.com/samber/cc-skills, MIT). This document owns usability heuristics and the perception and interaction laws; the checklist of generated-looking tells is [[web/frontend/ai-tells]]; chart drawing is [[web/frontend/data-viz]].
---
# UX principles

Diagnose why a specific design fails the user's task. For interfaces that oversee autonomous work, put what needs a person ahead of what the system did.

## First Principles Before Frameworks

Three gates before reaching for any established pattern:

1. **What is the actual user goal?** Not the feature, not the screen — the verb. "Find the broken deployment" not "view the dashboard." If you can't state it as an action, you don't understand the problem yet.

2. **Why does the current/conventional pattern exist?** Every UX convention solved a specific problem in a specific context. A sidebar nav solved "persistent access to many sections." If your product has 3 sections, that solved problem isn't yours. Name the original problem before inheriting the solution.

3. **What would you build if the pattern didn't exist?** Strip away convention. Given this user, this goal, this context — what's the minimum interface? Sometimes the answer is the same as the convention. Often it isn't.

**Failure mode: Pattern-first design.** You reach for a dashboard layout because the prompt said "dashboard." You add a sidebar because apps have sidebars. You use tabs because there are categories. Every choice was a pattern match, none was a design decision. The interface works but solves no specific problem well.

**Self-check:** For each major structural choice, can you explain why it's right for *this* problem without referencing convention? "Users need X, this structure enables X" — not "dashboards typically have this."

---

## Evaluate the rendered task

Walk the shortest plausible route to the user's goal. At each step, check whether the next action is visible and understandable, the result is clear, and the person can recover. Report the exact failure and its effect, not just the name of a heuristic. For a formal survey on request, use [Nielsen's heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).

- **Hierarchy:** If the heading is bold, the label colored, the section boxed and the card shadowed, everything competes. De-emphasize neighbors. Make secondary text recede with contrast rather than shrinking it to illegibility. Check the hierarchy in grayscale before relying on a color accent; keep text readable.
- **Proximity and alignment:** Put a label closer to its input than to the previous field. Try spacing and a shared alignment before drawing boxes around related items. If one action matters more, break the visual similarity there, not on every button. See [[web/frontend/visual-craft]] for layout details.
- **Interaction cost:** An icon-only action far from the thing it affects is harder to find and hit; put it near the object with a clear label and usable target (Fitts). If equivalent-looking pricing plans stall a choice, name a recommended default and distinguish the plans by the decision that matters (Hick).
- **Data density:** In a table prefer light row separators to heavy borders; label series directly where possible. A dense dashboard can be clearer than a sparse view filled with decoration. Decide what question each chart answers before adding it; see [[web/frontend/data-viz]].
- **Wayfinding:** Replace navigation icons whose meaning depends on a tooltip with visible labels. On a long scrolling view, use headings or landmarks so people can tell where they are and return to a section.
- **Feedback and recovery:** Don't block the flow with a modal for routine information. Reserve confirmation for consequential actions so people still read it. A silent failure leaves the person unable to decide whether to retry; show what happened and the available recovery.

Use the cause to give the fix: "these cards have no proximity grouping" tells someone what to inspect; "make it less generic" doesn't. See [[web/frontend/ai-tells]] for visual symptoms and [[web/frontend/states-and-interactions]] for control behavior.

## Oversight of autonomous work

For background agents, pipelines, scheduled jobs and approval flows, separate what needs a person now from what they might inspect later. Lead with blocked decisions and show whether the relevant work is running, paused, idle or failed; show how long it has been blocked when that helps someone prioritize. A notification must earn the interruption and be dismissible. Keep completed runs, output metrics and tool activity out of the main view unless they help the person decide or act. If the overview includes power controls, make the on/off state clear and guard consequential changes with confirmation or undo.

### Match the action to the reason for interrupting

| What happened | What the person gets |
| --- | --- |
| Work finished and the result warrants their attention | A short explanation they can dismiss; no action required. |
| The system has one proposed action that needs permission | The exact proposed action and consequences, with approve and reject in view. |
| There are several valid ways forward | A choice with concrete consequences for each option and a recommendation. |
| The system needs a fact it can't infer | Explain why it needs that fact and ask for just the missing input. |
| A tool failed or work cannot continue | Say what failed and show the available recovery: retry, ignore or take over. |

Put enough information to decide on the same page as the action. Resolve simple decisions inline when the channel supports it; for complex ones, link directly to the relevant details and action. Batch low-priority notices and chain related decisions where it saves reopening context. Match the channel to urgency and the person's habits; don't use more urgent wording to compensate for missing context.

### Keep an inspectable history apart from pending actions

Show recent runs in reverse chronological order, labeled by what triggered them, what they did, and their outcome and duration, not just by timestamp. If one agent can own several runs, let people drill down from the agent to a run to its steps, using the product's own names. In the run detail, show the steps in execution order with expandable inputs, tools and outputs, like a Datadog trace. Add search and filters when runs accumulate and export when people need to analyze the history elsewhere. Show success/failure, duration/spend or task counts where they help with that inspection.

### Backtest a rule before enabling it

Let people simulate a configurable automation against historical data before it goes live. Show a concrete result, such as "These conditions would have triggered 23 times last week." Use this for alert thresholds, trigger conditions and routing rules.
