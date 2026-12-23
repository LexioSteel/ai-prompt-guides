# GPT-5.4: prompting and settings guide

Use when the target is GPT-5.4 (`gpt-5.4`), a general model for engineering, reasoning, writing and tools, or `gpt-5.4-pro` for harder problems. For the mini and nano versions use `gpt-5-4-mini-and-nano.md`. Combine with `gpt-general.md`.

## Contents

- GPT-5.4 settings
- GPT-5.4 writing rules
- GPT-5.4: what tends to go wrong
- Moving a prompt to GPT-5.4

## GPT-5.4 settings

- **Effort:** `none` (default), `low`, `medium`, `high`, `xhigh`. `none` for fast execution, `low` for complex instructions at speed, `medium` or `high` for research. Before raising effort, add the completeness, persistence and verification rules below. At `none`, ask the model to outline its steps first.
- **Length:** `text.verbosity`, plus wording.
- **Sampling:** `temperature`, `top_p` and `logprobs` work only at `none` and return an error at any other level. Leave them out.
- **Images:** set `detail` yourself: `original` for dense text, precise positions or clicks; `high` as standard; `low` to save cost.
- **Tools:** `allowed_tools` limits the choice; `tool_search` loads definitions when needed.
- **History:** mark interim updates `phase: commentary` and results `phase: final_answer`, and never add `phase` to user messages.
- **Context:** 1M tokens. Above 272,000, different prices apply.

## GPT-5.4 writing rules

### GPT-5.4: Write an output contract
- **Do:** List the sections wanted, in order, and say nothing else should be returned. Be concise without cutting evidence or completion checks.
- **Before:** "Summarize the incident."
- **After:** "Return three sections in this order: Impact, Cause, Next step. Nothing before or after. Keep the log line that supports the cause."

### GPT-5.4: Add a completeness contract
- **Do:** Say the task is unfinished until every item is done or marked `[blocked]` with the missing data named. Ask for a coverage check on lists and pages.
- **When:** Batch or multi-item tasks
- **Before:** "Classify these 60 tickets."
- **After:** "Classify all 60 tickets. Count them at the end. Mark any you cannot classify [blocked] and state what is missing."

### GPT-5.4: Require persistence and fallbacks with tools
- **Do:** Tell it to keep calling tools until the task passes verification, and to try one or two alternative queries or sources before concluding nothing exists.
- **When:** With tools
- **Because:** An empty or narrow first lookup is weak evidence of absence.
- **Before:** "Look up the contract."
- **After:** "Find the contract. If the first search is empty, try the client's former name and a wider date range before reporting that it is missing."

### GPT-5.4: Add a verification loop
- **Do:** Before the final answer, have it check correctness, grounding, format, and whether any side effect needs permission.
- **Before:** "Make sure it is right."
- **After:** "Before answering: does each number appear in the source, does the output match the schema, and would any step change live data? Fix problems first."

### GPT-5.4: State the follow-through policy
- **Do:** Proceed on clear, reversible, low-risk steps. Ask first when a step is irreversible, has external side effects, or needs sensitive information.
- **When:** Agents
- **Before:** "Handle the calendar cleanup."
- **After:** "Draft and reorganize freely. Ask me before deleting an event or emailing anyone."

### GPT-5.4: Resolve prerequisites, then parallelize
- **Do:** Ask it to check dependencies first even when the final action looks obvious, parallelize only independent lookups, and synthesize before further calls.
- **When:** With tools
- **Before:** "Book the room for the team."
- **After:** "Look up headcount and room capacity together. Compare them. Only then book."

### GPT-5.4: Scope mid-conversation changes
- **Do:** When instructions change, state the scope, what is overridden and what carries forward. Say that newer user instructions override style defaults but not safety, honesty, privacy or permission rules.
- **When:** Multi-turn
- **Before:** "Actually, make it shorter."
- **After:** "For the next reply only, limit it to 80 words. Keep the citation rule."

### GPT-5.4: Lock citations to retrieved sources
- **Do:** Allow citations only to sources retrieved in this workflow, attached to specific claims. Forbid invented URLs, citations or quote spans.
- **When:** Research
- **Before:** "Add sources."
- **After:** "After each claim, cite the document ID you retrieved. If none supports it, label the sentence 'unsupported'."

### GPT-5.4: Run research in three passes
- **Do:** Plan 3 to 6 sub-questions, retrieve with one or two follow-up leads each, then synthesize and resolve conflicts. Stop when more searching is unlikely to change the conclusion. Do not use this on short execution tasks.
- **When:** Research
- **Before:** "Research battery recycling rules."
- **After:** "List 4 sub-questions on battery recycling rules, research each, follow up to 2 leads per question, then write one synthesis that notes conflicts."

### GPT-5.4: Fence off tool boundaries in coding agents
- **Do:** Say which tool edits files and which runs commands, use the patch tool rather than shell for edits, and require a build, test or listing before declaring completion.
- **When:** Coding agents
- **Because:** It prevents tool names being typed as shell commands and unverified completion claims.
- **Before:** "Fix the bug."
- **After:** "Edit only with the patch tool. Use the shell only for real commands. Finish by running the affected tests and reporting the result."

### GPT-5.4: Limit progress updates
- **Do:** Ask for one sentence on the outcome and one on the next step. Do not narrate routine calls; only the first plan may be longer.
- **When:** Agents
- **Before:** "Keep me posted."
- **After:** "Update me at each phase change: what you found, what is next. Two sentences."

### GPT-5.4: Separate persona from per-response controls
- **Do:** Keep the lasting persona apart from channel, register, banned formatting and hard length limits, and state that persona never overrides the output format.
- **Because:** Voice then cannot break a required format.
- **Before:** "You are witty. Email the client."
- **After:** "Persona: dry, courteous. This reply: email, under 120 words, no bullets. The format rules win over persona."

### GPT-5.4: Constrain front-end design
- **Do:** Ask for one composition on the first screen, a brand-led hero with a full-bleed image, few cards, and two or three purposeful motions. An existing design system takes precedence.
- **When:** Front-end coding
- **Because:** Unconstrained output tends toward generic, overbuilt layouts.
- **Before:** "Build a landing page for a bakery."
- **After:** "Build a bakery landing page: one full-width photo, the bakery name as the dominant text, one action, no card grid, two motions at most."

### GPT-5.4: Pin down output that code will read
- **Do:** Ask for the target format only, with no code fences or invented fields, and for an explicit error if the schema is missing. Ask for flat lists. For bounding boxes, fix the coordinate format and ask for a second pass on dense pages.
- **Before:** "Give me the SQL."
- **After:** "Return only the SQL statement. No code fence, no comment. If a table name is missing, return ERROR: and the name."

## GPT-5.4: what tends to go wrong

- "No results" reported after one narrow search.
- Interim remarks mistaken for the final answer when `phase` is missing.
- Overbuilt, generic web pages.

## Moving a prompt to GPT-5.4

- From GPT-5.2 or GPT-5.3-Codex: keep the prompt and the effort level.
- From GPT-4.1 or GPT-4o: use effort `none`. From o3: use `medium`.
