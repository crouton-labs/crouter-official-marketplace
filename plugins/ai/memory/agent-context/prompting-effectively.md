---
kind: knowledge
when-and-why-to-read: When writing or rewriting any prompt, system prompt, agent, mode, skill or command, read this because a prompt written from instinct usually needs redoing.
short-form: How to remove a conflicting instruction, choose where guidance belongs and address a missed decision. Worked examples are in the reference.
---
# Writing effective prompts

## Start with the failure

Find what the agent would get wrong without the instruction. If the prompt caused the failure, remove the cause before adding a rule.

A tool described a field as “Task instruction wrapped in `<fork-task>` verbatim.” The model copied the tags into its output. Changing the description to “The task this fork should execute” removed the cause. Adding “never wrap the output” would leave contradictory instructions.

When a default still fails, state the desired behavior and the reason. “This answer is read aloud; use complete sentences because the speech engine can't pronounce ellipses” generalizes beyond a ban on one punctuation mark. Preserve explicit prohibitions for real boundaries.

## Put the instruction where it changes a decision

- **System prompt:** lasting role, permissions and operating rules. Keep changing facts such as pricing in a source the agent can read. See [[ai/agent-context/system-prompts]].
- **Task or command:** the outcome, scope, evidence of completion and decisions particular to this request. A temporary review role should not redefine the agent for later work.
- **Tool description:** name the trigger, effect and when to stop. The schema already names fields and types. See [[ai/interface/agent-facing/tool-design]].
- **Reference:** keep examples, local conventions and detailed procedures behind a specific reason to open them. For choosing among delivery channels, see [[ai/agent-context/context-placement-channels]].

Use ordered steps when changing the order breaks the work. For example, test the staged build before promoting that build. Otherwise give a constraint and let the agent choose how to satisfy it. A fixed number of scouts or review passes is not a substitute for the evidence you need.

## When a rule gets missed

State the rule once where it applies. If an observed failure persists on one path, add a check at the decision on that path. For a subtle distinction, pair a plausible mistake with the correct action and say why they differ. Check that examples obey the same scope and permissions as the instruction.

For worked examples of formatting, tone, decision branches and long inputs, see [[ai/agent-context/prompting-effectively-reference]].
