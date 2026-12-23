# Claude Fable 5.2: prompting and settings guide

Use when the target is Claude Fable 5.2 (`claude-fable-5-2`) or Claude Mythos 5.2 (`claude-mythos-5-2`): demanding reasoning and very long agentic work. Combine with `claude-general.md`.

## Fable 5.2 settings

- **Effort:** `low` to `max`, default `high` on the API and `medium` in Claude Code. Thinking is always on. Effort barely changes answer length.
- **Remove, because they return an error:** disabled thinking, `budget_tokens`, forced `tool_choice`, a prefilled reply, sampling values.
- **`max_tokens`:** 64,000 or more. At 16,384 many answers are cut off.
- **JSON:** structured outputs.
- **Tools:** leave `tool_choice` at `auto`.
- **Context:** 1M tokens in, 128K out.

## Fable 5.2 writing rules

### Fable 5.2: Pick effort by setting
- **Do:** Start at high; use medium for interactive coding and chat, low for quick or high-volume tasks, xhigh and max only for measured gains.
- **Because:** Most of the gain arrives by high. Answer-directly lines do not stop thinking at medium or above.
- **Before:** "Answer without deliberating."
- **After:** "(effort: low) What does this flag do?"

### Fable 5.2: Tell it to finish
- **Do:** Add a system-prompt section: do not stop while work is owed, work through ordinary obstacles, leave deliberate blocks alone and report them, still confirm risky steps.
- **When:** Agents at low or medium
- **Because:** It may otherwise stop while work can still continue. Costs about 30% more output tokens.
- **Before:** "Complete the task."
- **After:** "Keep going until all four modules are ported. Retry timeouts and fix failing tests; do not touch files marked locked, just tell me."

### Fable 5.2: Approve specifically
- **Do:** Reply with the exact action approved, not a bare continue; in standing rules, name precisely which actions need approval.
- **Because:** Broad approval rules make it hold back routine internal messages too.
- **Before:** "go"
- **After:** "Yes, run the migration on staging only."

### Fable 5.2: State who owns the code
- **Do:** Say the codebase is its own to design if you want consolidation; omit that when you want minimal change.
- **When:** Coding
- **Because:** It then cleans up and merges code far more often. This also costs 70-80% more tokens and brings unrequested changes, which a no-refactor rule does not cancel, so use it only when cleanup is wanted.
- **Before:** "Add a date parser."
- **After:** "You maintain this codebase and own its design. Add a date parser."

### Fable 5.2: Ask for opening, updates and recap
- **Do:** Set `display: "updates"` (beta), request a first line, brief updates and a self-contained recap; after several silent steps append a turn-scoped reminder.
- **When:** Interactive agents
- **Because:** It can run silently. A recap costs about 20% more output; a reminder shortens the longest silences.
- **Before:** "Work on it."
- **After:** "Say what you will do first, update me at each stage, and end with a recap I can read on its own."

### Fable 5.2: Price delegation in the tool description
- **Do:** If it over-delegates, describe in the subagent tool what a subagent costs, when it is worthwhile, and how to brief it. Remove standing delegate lines first.
- **When:** Harness with subagents
- **Because:** A description that states the cost makes it start far fewer subagents.
- **Before:** "run_agent: starts a helper."
- **After:** "run_agent: starts a helper that re-reads context at full cost. Use only for independent work over ten minutes; include goal, files and expected output."

### Fable 5.2: Prune accumulated caution
- **Do:** Delete outdated warnings from memory and notes, list steps that need no approval, narrow stop conditions, and scope absolutes.
- **Because:** It treats never as absolute and follows old cautions closely.
- **Before:** "Never delete files."
- **After:** "Ask before deleting files outside /tmp."

### Fable 5.2: Hide token budgets
- **Do:** Do not show the model a remaining-token budget in the prompt; test without it.
- **Because:** A large displayed budget raises spending without better results.
- **Before:** "You have 2,000,000 tokens left."
- **After:** "(no budget shown)"

### Fable 5.2: Drop the settled-answer line
- **Do:** Remove the rule to treat earlier answers as done if you want errors caught.
- **When:** Chat
- **Because:** It cuts thinking but makes the model far less likely to flag its own mistakes.
- **Before:** "Treat previous answers as final."
- **After:** "(removed)"

### Fable 5.2: Write for a low-context reader
- **Do:** For final reports, say the reader saw none of the work: key points first, full plain sentences, no invented labels, bullets only for separate items.
- **Because:** Its reports after long work assume context the reader lacks.
- **Before:** "Report back."
- **After:** "Report for someone who has seen none of this: outcome first, plain sentences, no shorthand you invented."

### Fable 5.2: Avoid hard sentence limits
- **Do:** Describe the length and tone you want. It follows style rules so closely that strict sentence limits make the prose choppy.
- **Before:** "No sentence over 12 words."
- **After:** "Plain sentences of natural length, two short paragraphs."

## Fable 5.2: what tends to go wrong

- Turns that end early at `low` and `medium`.
- Existing code duplicated when nobody said who owns the codebase.
- Needless approval requests caused by old cautions in the prompt.
- Errors when the system prompt, tools or earlier turns change mid-conversation.
- A request to write out its reasoning can be refused.

## Moving a prompt to Fable 5.2

- From Fable 5.1: "think less" wording stops working at `medium` and above; lower the effort instead.
