# Claude Fable 5.2

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Demanding reasoning and long-horizon agentic work. Use it when Opus at higher effort still misses your bar. [ANT-17] [ANT-33]
- Model ID `claude-fable-5-2`; Active (latest); released 2026-11-09; $8 / $40 per MTok; knowledge cutoff June 2026. [ANT-17]
- Requires 30-day data retention. [ANT-17]
- Claude Mythos 5.2 (`claude-mythos-5-2`) has the same capabilities, for verified organizations only. [ANT-33]

## Context window

- 1M tokens (default and maximum), 128K output. [ANT-33]

## Reasoning or effort controls

- Adaptive thinking always on; `disabled` returns 400. [ANT-45]
- Effort default high on the API, medium in Claude Code. [ANT-06] [ANT-62]
- At high and above it thinks before almost every reply, even a greeting. [ANT-06]
- Per-message effort is available in beta. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, adaptive thinking with `display`, structured outputs, mid-conversation system messages. [ANT-45] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, disabled thinking, forced `tool_choice`, prefill, non-default sampling values. [ANT-33] [ANT-37] [ANT-45]
- `max_tokens` of 64,000 beat 16,384 clearly: at 16,384 the cap ended 85% of attempts on one internal benchmark. [ANT-57]

## Output-format control

- Effort barely changes reply length; control length and tone by prompt. [ANT-06]
- Follows style rules closely, so hard sentence limits make prose choppy. [ANT-06]
- Structured outputs for JSON. [ANT-48]

## Tool use

- Leave `tool_choice` at `auto`. [ANT-53]
- Subagent use depends on how strongly your prompts invite it. [ANT-06]
- Computer use needs the toolset version, except on Amazon Bedrock. [ANT-33]

## Practices

### 1. Pick effort by setting
- **Practice:** Start at high; use medium for interactive coding and chat, low for quick or high-volume tasks, xhigh and max only for measured gains.
- **Applies to:** Claude Fable 5.2 (`claude-fable-5-2`), API; the source page also covers Claude Mythos 5.2
- **Why it works:** Most of the gain arrives by high. Answer-directly lines do not stop thinking at medium or above.
- **Example:** Before: "Answer without deliberating." / After: "(effort: low) What does this flag do?"
- **Evidence:** [ANT-06], T1, High

### 2. Tell it to finish
- **Practice:** Add a system-prompt section: do not stop while work is owed, work through ordinary obstacles, leave deliberate blocks alone and report them, still confirm risky steps.
- **Applies to:** Claude Fable 5.2, API, agents at low or medium
- **Why it works:** About half as many sessions ended with continuable work, for about 30% more output tokens.
- **Example:** Before: "Complete the task." / After: "Keep going until all four modules are ported. Retry timeouts and fix failing tests; do not touch files marked locked, just tell me."
- **Evidence:** [ANT-06], T1, High

### 3. Approve specifically
- **Practice:** Reply with the exact action approved, not a bare continue; in standing rules, name precisely which actions need approval.
- **Applies to:** Claude Fable 5.2, API
- **Why it works:** Broad approval rules made it hold back about half of routine internal messages in one test.
- **Example:** Before: "go" / After: "Yes, run the migration on staging only."
- **Evidence:** [ANT-06], T1, High

### 4. State who owns the code
- **Practice:** Say the codebase is its own to design if you want consolidation; omit that when you want minimal change.
- **Applies to:** Claude Fable 5.2, API, coding
- **Why it works:** Consolidation rose from under 10% to about 75% of runs, with 70-80% more tokens and unrequested changes. A no-refactor rule does not cancel it.
- **Example:** Before: "Add a date parser." / After: "You maintain this codebase and own its design. Add a date parser."
- **Evidence:** [ANT-06], T1, High

### 5. Ask for opening, updates and recap
- **Practice:** Set `display: "updates"` (beta), request a first line, brief updates and a self-contained recap; after several silent steps append a turn-scoped reminder.
- **Applies to:** Claude Fable 5.2, API, interactive agents
- **Why it works:** It can run silently. The recap text cost about 20% more output; the reminder halved the longest silences.
- **Example:** Before: "Work on it." / After: "Say what you will do first, update me at each stage, and end with a recap I can read on its own."
- **Evidence:** [ANT-06] [ANT-46], T1, High

### 6. Price delegation in the tool description
- **Practice:** If it over-delegates, describe in the subagent tool what a subagent costs, when it is worthwhile, and how to brief it. Remove standing delegate lines first.
- **Applies to:** Claude Fable 5.2, API, harness with subagents
- **Why it works:** A longer cost-focused description roughly halved subagents at high effort.
- **Example:** Before: "run_agent: starts a helper." / After: "run_agent: starts a helper that re-reads context at full cost. Use only for independent work over ten minutes; include goal, files and expected output."
- **Evidence:** [ANT-06], T1, High

### 7. Prune accumulated caution
- **Practice:** Delete outdated warnings from memory and notes, list steps that need no approval, narrow stop conditions, and scope absolutes.
- **Applies to:** Claude Fable 5.2, API
- **Why it works:** It treats never as absolute and follows old cautions closely.
- **Example:** Before: "Never delete files." / After: "Ask before deleting files outside /tmp."
- **Evidence:** [ANT-06], T1, High

### 8. Hide token budgets
- **Practice:** Do not show the model a remaining-token budget in the prompt; test without it.
- **Applies to:** Claude Fable 5.2, API
- **Why it works:** A large displayed budget raised spend with no performance gain in coding tests.
- **Example:** Before: "You have 2,000,000 tokens left." / After: "(no budget shown)"
- **Evidence:** [ANT-06], T1, High

### 9. Drop the settled-answer line
- **Practice:** Remove the rule to treat earlier answers as done if you want errors caught.
- **Applies to:** Claude Fable 5.2, API, chat
- **Why it works:** It cut thinking but made the model far less likely to flag its own mistakes.
- **Example:** Before: "Treat previous answers as final." / After: "(removed)"
- **Evidence:** [ANT-06], T1, High

### 10. Write for a low-context reader
- **Practice:** For final reports, say the reader saw none of the work: key points first, full plain sentences, no invented labels, bullets only for separate items.
- **Applies to:** Claude Fable 5.2, API
- **Why it works:** Its reports after long work assume context the reader lacks.
- **Example:** Before: "Report back." / After: "Report for someone who has seen none of this: outcome first, plain sentences, no shorthand you invented."
- **Evidence:** [ANT-06], T1, High

## Known failure modes

- Early turn endings at low and medium effort. [ANT-06]
- Duplicates existing code when ownership is unstated. [ANT-06]
- Unneeded approvals from piled-up caution. [ANT-06]
- 400 when the system prompt, tools or earlier turns change while thinking blocks are returned. [ANT-33]
- Refusals: `cyber`, `cryptanalysis`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`, or null. [ANT-06]

## Changes from the previous version

- Previous version: Claude Fable 5.1. Lower price ($8 / $40 against $10 / $50). [ANT-17] [ANT-18]
- Failed prefix checks now return 400. [ANT-33]
- Think-less prompts that usually worked on 5.1 no longer do at medium and above. [ANT-06]
- At xhigh and max it may use subagents to review its own work, unlike 5.1. [ANT-06]
- On a research benchmark it cost 20-61% less than 5.1 per effort level and scored 4.7-7.0 points lower. [ANT-57]
