# Claude Sonnet 5

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Coding and agentic tasks. [ANT-15]
- Model ID `claude-sonnet-5`; Active (legacy), Sonnet 5.6 is current; released 2026-06-30; $2 / $10 per MTok; knowledge cutoff January 2026. [ANT-26]

## Context window

- 1M tokens in, 128K tokens out. [ANT-26]

## Reasoning or effort controls

- Adaptive thinking on by default; can be disabled at any effort. [ANT-15] [ANT-45]
- Effort default high; xhigh for the hardest coding. Medium is comparable to Sonnet 4.6 at high. [ANT-15]
- No per-message effort. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, adaptive or disabled thinking, forced `tool_choice`, structured outputs. [ANT-45] [ANT-53] [ANT-48]
- Unsupported (400): `budget_tokens`, prefill, non-default sampling values. [ANT-15] [ANT-04] [ANT-45]
- No mid-conversation system messages. [ANT-52]
- The tokenizer yields about 30% more tokens than Sonnet 4.6, so raise `max_tokens`. [ANT-15]

## Output-format control

- Length follows task complexity; prompt for a fixed style. [ANT-15]
- Structured outputs for JSON. [ANT-48]

## Tool use

- More agentic than Sonnet 4.6. With thinking disabled it is less likely to use tools, so add a nudge. [ANT-15]
- 1080p screenshots balance cost and quality for computer use. [ANT-15]

## Practices

### 1. Raise effort for shallow reasoning
- **Practice:** Use high or xhigh for complex problems; at low, add one line saying the task needs multistep reasoning.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API
- **Why it works:** It respects effort strictly and can under-think at low.
- **Example:** Before: "(effort: low) Try harder." / After: "(effort: xhigh) Trace why this cache returns stale data."
- **Evidence:** [ANT-15], T1, High

### 2. State the scope of every instruction
- **Practice:** Name all items an instruction covers.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API
- **Why it works:** It reads literally and does not generalize.
- **Example:** Before: "Use sentence case in the title." / After: "Use sentence case in the title and every heading."
- **Evidence:** [ANT-15], T1, High

### 3. Nudge tools when thinking is off
- **Practice:** Say why and when to call each tool.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API, thinking disabled
- **Why it works:** It is less likely to consider tools without thinking.
- **Example:** Before: "You can search." / After: "Search before answering any question about current versions."
- **Evidence:** [ANT-15], T1, High

### 4. Show the brevity you want
- **Practice:** Ask for focused answers and give a positive example.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API
- **Why it works:** Positive examples work better than lists of what to avoid.
- **Example:** Before: "Don't ramble." / After: "Answer like this: 'Yes. Set the flag to true, then restart.'"
- **Evidence:** [ANT-15], T1, High

### 5. Restrict thinking to hard problems
- **Practice:** If a large system prompt triggers too much thinking, say to reason only for multistep problems.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API
- **Why it works:** The trigger is steerable; measure the effect.
- **Example:** Before: "(no rule)" / After: "Reason first for multistep problems only; otherwise reply directly."
- **Evidence:** [ANT-15], T1, High

### 6. Remove forced status scaffolding
- **Practice:** Delete rules that force periodic summaries.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API
- **Why it works:** It already updates regularly.
- **Example:** Before: "Summarize every 3 calls." / After: "(removed)"
- **Evidence:** [ANT-15], T1, High

### 7. Get variety through options
- **Practice:** Ask for several distinct directions before building, or give exact palette, type and spacing.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API, design
- **Why it works:** Temperature is unavailable, and vague negatives only change which default it uses.
- **Example:** Before: "Surprise me with something clean." / After: "Propose four directions with background, accent and typeface; build the one I pick."
- **Evidence:** [ANT-15], T1, High

### 8. Separate finding from filtering in review
- **Practice:** Ask for all findings with confidence and severity, or give a concrete reporting threshold.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API, code review
- **Why it works:** Conservative wording is obeyed and hides real bugs.
- **Example:** Before: "Don't nitpick." / After: "Report anything that could break behavior or tests; skip naming preferences."
- **Evidence:** [ANT-15], T1, High

### 9. Put the full task in the first turn
- **Practice:** Give intent and constraints up front in interactive coding.
- **Applies to:** Claude Sonnet 5 (`claude-sonnet-5`), API
- **Why it works:** Gradual specification costs tokens and sometimes quality.
- **Example:** Before: "Build a form." / After: "Build a signup form: fields, validation and error text are listed below; no new libraries."
- **Evidence:** [ANT-15], T1, High

## Known failure modes

- Under-thinking at low effort; truncated answers when `max_tokens` is tight at high or above. [ANT-15]
- Settles into a default visual style. [ANT-15]
- Pasting tables into prompts is error-prone: 7 of 25 aggregate questions correct pasted, against 25 of 25 with code execution. [ANT-57]

## Changes from the previous version

- Previous version: Claude Sonnet 4.6. Adaptive thinking on by default rather than off. [ANT-15]
- `budget_tokens` and sampling parameters now return 400. [ANT-15]
- New tokenizer; lower price ($2 / $10 against $3 / $15). [ANT-15] [ANT-26] [ANT-32]
