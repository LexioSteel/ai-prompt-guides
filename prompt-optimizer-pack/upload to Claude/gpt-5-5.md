# GPT-5.5: prompting and settings guide

Use when the target is GPT-5.5 (`gpt-5.5`): coding and professional work. Combine with `gpt-general.md`.

## GPT-5.5 settings

- **Effort:** `none`, `low`, `medium` (default), `high`, `xhigh`. Try `low` before `none` when tools or several steps are involved. Too much effort causes overthinking and extra searches.
- **Length:** `text.verbosity`, default `medium`; `low` is very concise.
- **Remove:** `temperature`, `top_p`, `top_logprobs`.
- **JSON:** Structured Outputs; take the schema out of the prompt.
- **Images:** set `detail` to `low` to save tokens; the default keeps images nearly full size.
- **Tools:** put purpose, inputs, side effects and errors in the tool descriptions, not in the main prompt.
- **History:** return each `phase` value unchanged, and never add `phase` to user messages.
- **Context:** 1,050,000 tokens in total, 128,000 out. Above 272,000 input tokens, prompts cost more.

## GPT-5.5 writing rules

### GPT-5.5: Describe the outcome, not the procedure
- **Do:** State the goal, success criteria, constraints and output shape. Prescribe the path only when the exact path matters.
- **Because:** The model follows instructions more literally and picks efficient paths itself, so a rigid sequence adds needless steps.
- **Before:** "First read the ticket, then read the policy, then compare each clause, then list exceptions, then pick a tool, then explain everything."
- **After:** "Resolve this refund ticket. Done means: a decision supported by the policy and the account record, any permitted refund issued, and a reply with decision, amount and next step. If a needed fact is missing, ask for that one fact."

### GPT-5.5: Give explicit stop rules
- **Do:** Tell the model when it has enough: after each result, check whether the core request can be answered with adequate evidence, and stop if so.
- **When:** Long or tool-heavy tasks
- **Because:** Following instructions thoroughly without a stop rule produces extra tool loops.
- **Before:** "Research this thoroughly."
- **After:** "After each lookup, ask yourself whether the question can now be answered with a cited source. If yes, answer. Do not reduce accuracy or skip a calculation to save a step."

### GPT-5.5: Set a retrieval budget
- **Do:** Start with one broad keyword search. Permit another only if a key fact is missing, an important claim would be unsupported, a named document must be read, or exhaustive coverage was requested. Forbid searches that only polish wording.
- **When:** With search or retrieval tools
- **Before:** "Search until you are confident."
- **After:** "Run one broad search. Search again only if a date, owner or figure I asked for is still missing. Never treat 'not found' as 'no'."

### GPT-5.5: Reserve absolutes for true invariants
- **Do:** Use "always", "never" and "must" only for safety rules or required fields. Write judgment calls as decision rules.
- **Before:** "ALWAYS search before answering."
- **After:** "Search when the answer depends on information that may have changed this year. Otherwise answer directly."

### GPT-5.5: Define personality and collaboration style separately, both briefly
- **Do:** Use one short block for tone and warmth, another for when to ask, assume or check.
- **When:** In conversational products
- **Because:** The default style is concise and task-focused, which can read as curt to customers.
- **Before:** "Be friendly."
- **After:** "Tone: warm, plain, unhurried. Collaboration: proceed on reasonable assumptions; ask one narrow question only if the answer would change the result."

### GPT-5.5: Request a short visible preamble
- **Do:** For multi-step or tool-heavy tasks, ask for one or two sentences that acknowledge the request and name the first step before any tool call.
- **When:** In streaming interfaces
- **Because:** It shortens the time until the user sees something while the model reasons.
- **Before:** (no instruction)
- **After:** "Before the first tool call, tell the user in one sentence what you will check first."

### GPT-5.5: Separate sourced facts from creative wording
- **Do:** In drafts such as slides or launch copy, cite factual claims and forbid invented names, metrics, roadmap status or capabilities. Allow labeled placeholders.
- **Before:** "Write a punchy launch page."
- **After:** "Write a punchy launch page. Take every number and feature from the brief and cite its section. Where the brief is silent, write [TO CONFIRM]."

### GPT-5.5: Give it a way to check its work
- **Do:** Name the concrete check: tests, type or lint check, build, or a rendered preview inspected for clipping and missing content. If the check cannot run, ask for the reason and the next best check.
- **Before:** "Double-check the page."
- **After:** "Render the page at 390 and 1440 px, look for clipped or overlapping text, fix it, and render again."

### GPT-5.5: Preserve the artifact when editing
- **Do:** Tell it to keep length, structure and genre first, then improve clarity, without adding claims.
- **Before:** "Improve this memo."
- **After:** "Edit this memo for clarity. Keep its length, headings and memo form. Add no new claims."

### GPT-5.5: Use a short sectioned skeleton
- **Do:** Order the prompt as Role, Personality, Goal, Success criteria, Constraints, Output, Stop rules. Add detail only where it changes behavior.
- **Before:** a long paragraph mixing tone, steps and format
- **After:** "Goal: ... / Success criteria: ... / Constraints: ... / Output: ... / Stop when: ..."

### GPT-5.5: Do not supply today's date
- **Do:** Remove the current-date line from the prompt.
- **Before:** "Today is 3 March. Summarize..."
- **After:** "Summarize..." (state a time zone or business date only if it differs from UTC)

## GPT-5.5: what tends to go wrong

- A curt tone with customers when no personality is given.
- Generic web pages: stock hero images, nested cards, decorative gradients, visible instructions.

## Moving a prompt to GPT-5.5

- From GPT-5.4 or 5.2: start from a fresh, minimal prompt and add back only what proves necessary. It reads instructions more literally. The default effort rises from `none` to `medium`.
