# Claude Sonnet 5: prompting and settings guide

Use when the target is Claude Sonnet 5 (`claude-sonnet-5`): coding and agentic tasks. Sonnet 5.6 is newer at the same price. Combine with `claude-general.md`.

## Sonnet 5 settings

- **Effort:** `low` to `max`, default `high`; `xhigh` for the hardest coding.
- **Thinking:** on by default; it can be disabled at any effort.
- **Remove, because they return an error:** `budget_tokens`, a prefilled reply, sampling values.
- **Allowed:** forced `tool_choice`. **Not available:** system messages mid-conversation.
- **`max_tokens`:** set it higher than for Sonnet 4.6, because the same text uses about 30% more tokens.
- **Context:** 1M tokens in, 128K out.

## Sonnet 5 writing rules

### Sonnet 5: Raise effort for shallow reasoning
- **Do:** Use high or xhigh for complex problems; at low, add one line saying the task needs multistep reasoning.
- **Because:** It respects effort strictly and can under-think at low.
- **Before:** "(effort: low) Try harder."
- **After:** "(effort: xhigh) Trace why this cache returns stale data."

### Sonnet 5: State the scope of every instruction
- **Do:** Name all items an instruction covers.
- **Because:** It reads literally and does not generalize.
- **Before:** "Use sentence case in the title."
- **After:** "Use sentence case in the title and every heading."

### Sonnet 5: Nudge tools when thinking is off
- **Do:** Say why and when to call each tool.
- **When:** Thinking disabled
- **Because:** It is less likely to consider tools without thinking.
- **Before:** "You can search."
- **After:** "Search before answering any question about current versions."

### Sonnet 5: Show the brevity you want
- **Do:** Ask for focused answers and give a positive example.
- **Because:** Positive examples work better than lists of what to avoid.
- **Before:** "Don't ramble."
- **After:** "Answer like this: 'Yes. Set the flag to true, then restart.'"

### Sonnet 5: Restrict thinking to hard problems
- **Do:** If a large system prompt triggers too much thinking, say to reason only for multistep problems.
- **Because:** The trigger is steerable; measure the effect.
- **Before:** "(no rule)"
- **After:** "Reason first for multistep problems only; otherwise reply directly."

### Sonnet 5: Remove forced status scaffolding
- **Do:** Delete rules that force periodic summaries.
- **Because:** It already updates regularly.
- **Before:** "Summarize every 3 calls."
- **After:** "(removed)"

### Sonnet 5: Get variety through options
- **Do:** Ask for several distinct directions before building, or give exact palette, type and spacing.
- **When:** Design
- **Because:** Temperature is unavailable, and vague negatives only change which default it uses.
- **Before:** "Surprise me with something clean."
- **After:** "Propose four directions with background, accent and typeface; build the one I pick."

### Sonnet 5: Separate finding from filtering in review
- **Do:** Ask for all findings with confidence and severity, or give a concrete reporting threshold.
- **When:** Code review
- **Because:** Conservative wording is obeyed and hides real bugs.
- **Before:** "Don't nitpick."
- **After:** "Report anything that could break behavior or tests; skip naming preferences."

### Sonnet 5: Put the full task in the first turn
- **Do:** Give intent and constraints up front in interactive coding.
- **Because:** Gradual specification costs tokens and sometimes quality.
- **Before:** "Build a form."
- **After:** "Build a signup form: fields, validation and error text are listed below; no new libraries."

### Sonnet 5: Keep tables out of the prompt
- **Do:** Upload the data as a file and ask for code. Totals and averages over pasted tables are often wrong.
- **Before:** "[1,800-row CSV] What is the average?"
- **After:** "sales.csv is uploaded. Compute the average with code."

## Sonnet 5: what tends to go wrong

- Shallow thinking at `low`; answers cut off when `max_tokens` is tight at `high` or above.
- The same default visual style in every design left unspecified.

## Moving a prompt to Sonnet 5

- From Sonnet 4.6: remove `budget_tokens` and sampling values. `medium` here is comparable to `high` there.
