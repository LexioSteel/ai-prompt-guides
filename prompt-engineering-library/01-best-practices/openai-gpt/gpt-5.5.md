# GPT-5.5 (`gpt-5.5`)

Last verified: 2026-12-22

Status: active, listed under "More models" rather than as a flagship [OAI-04]. Practices shared by the whole GPT family are in [overview.md](overview.md).

## Model purpose
Coding and professional work [OAI-04]. OpenAI's guide says to treat it as a new family to tune, not a drop-in replacement for `gpt-5.2` or `gpt-5.4` [OAI-08].

## Context window
1,050,000 tokens; 128,000 maximum output; knowledge cutoff 2025-12-01. Prompts over 272K input tokens cost more [OAI-31].

## Reasoning or effort controls
- `reasoning.effort`: `none`, `low`, `medium` (default), `high`, `xhigh` [OAI-08].
- Try `low` before `none` for latency-sensitive work that uses tools or several steps. Keep `none` for tasks with no reasoning or chained tool calls [OAI-08].
- Raise to `high` or `xhigh` only when evals show a measurable gain; higher effort can cause overthinking and extra searching [OAI-08].

## Parameters (supported / unsupported)
- Supported: `reasoning.effort`; `text.verbosity` (default `medium`; `low` is proportionally more concise than `low` on GPT-5.4); `prompt_cache_key`; `previous_response_id` [OAI-08].
- Image `detail`: unset or `auto` keeps images unresized up to 10,240,000 pixels or a 6,000-pixel dimension; `high` keeps up to 2,500,000 pixels or 2,048 pixels; `low` downsizes images above 512 pixels more aggressively [OAI-08].
- Unsupported parameters are not listed in the GPT-5.5 guide [OAI-08].

## Output-format control
- Remove schemas from the prompt and use Structured Outputs [OAI-08].
- Combine `text.verbosity` with a described output shape. Reserve heavy structure for cases where it helps comprehension or the UI needs a stable format [OAI-08].

## Tool use
- Put tool guidance (purpose, inputs, side effects, retry safety, errors) in the tool descriptions, not the main prompt [OAI-08].
- Prefer hosted tools where they fit, and tool search for large catalogs [OAI-08].
- When replaying assistant items by hand, return each `phase` value unchanged; never add `phase` to user messages [OAI-08].

## Practices

### 1. Describe the outcome, not the procedure
- **Practice:** State the goal, success criteria, constraints and output shape. Prescribe the path only when the exact path matters.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** The model follows instructions more literally and picks efficient paths itself, so a rigid sequence adds needless steps.
- **Example:**
  - Before: "First read the ticket, then read the policy, then compare each clause, then list exceptions, then pick a tool, then explain everything."
  - After: "Resolve this refund ticket. Done means: a decision supported by the policy and the account record, any permitted refund issued, and a reply with decision, amount and next step. If a needed fact is missing, ask for that one fact."
- **Evidence:** [OAI-08], T1, High

### 2. Give explicit stop rules
- **Practice:** Tell the model when it has enough: after each result, check whether the core request can be answered with adequate evidence, and stop if so.
- **Applies to:** `gpt-5.5`, API, long or tool-heavy tasks
- **Why it works:** Following instructions thoroughly without a stop rule produces extra tool loops.
- **Example:**
  - Before: "Research this thoroughly."
  - After: "After each lookup, ask yourself whether the question can now be answered with a cited source. If yes, answer. Do not reduce accuracy or skip a calculation to save a step."
- **Evidence:** [OAI-08], T1, High

### 3. Set a retrieval budget
- **Practice:** Start with one broad keyword search. Permit another only if a key fact is missing, an important claim would be unsupported, a named document must be read, or exhaustive coverage was requested. Forbid searches that only polish wording.
- **Applies to:** `gpt-5.5` with search or retrieval tools, API
- **Why it works:** It replaces a vague "be thorough" with a testable condition (inference).
- **Example:**
  - Before: "Search until you are confident."
  - After: "Run one broad search. Search again only if a date, owner or figure I asked for is still missing. Never treat 'not found' as 'no'."
- **Evidence:** [OAI-08], T1, High

### 4. Reserve absolutes for true invariants
- **Practice:** Use "always", "never" and "must" only for safety rules or required fields. Write judgment calls as decision rules.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** Literal instruction following makes an overstated rule fire where it does not fit (inference).
- **Example:**
  - Before: "ALWAYS search before answering."
  - After: "Search when the answer depends on information that may have changed this year. Otherwise answer directly."
- **Evidence:** [OAI-08], T1, High

### 5. Define personality and collaboration style separately, both briefly
- **Practice:** Use one short block for tone and warmth, another for when to ask, assume or check.
- **Applies to:** `gpt-5.5` in conversational products, API
- **Why it works:** The default style is concise and task-focused, which can read as curt to customers.
- **Example:**
  - Before: "Be friendly."
  - After: "Tone: warm, plain, unhurried. Collaboration: proceed on reasonable assumptions; ask one narrow question only if the answer would change the result."
- **Evidence:** [OAI-08], T1, High

### 6. Request a short visible preamble
- **Practice:** For multi-step or tool-heavy tasks, ask for one or two sentences that acknowledge the request and name the first step before any tool call.
- **Applies to:** `gpt-5.5` in streaming interfaces, API
- **Why it works:** It shortens the time until the user sees something while the model reasons.
- **Example:**
  - Before: (no instruction)
  - After: "Before the first tool call, tell the user in one sentence what you will check first."
- **Evidence:** [OAI-08], T1, High

### 7. Separate sourced facts from creative wording
- **Practice:** In drafts such as slides or launch copy, cite factual claims and forbid invented names, metrics, roadmap status or capabilities. Allow labeled placeholders.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** It leaves room for style without letting style introduce facts (inference).
- **Example:**
  - Before: "Write a punchy launch page."
  - After: "Write a punchy launch page. Take every number and feature from the brief and cite its section. Where the brief is silent, write [TO CONFIRM]."
- **Evidence:** [OAI-08], T1, High

### 8. Give it a way to check its work
- **Practice:** Name the concrete check: tests, type or lint check, build, or a rendered preview inspected for clipping and missing content. If the check cannot run, ask for the reason and the next best check.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** Verification needs a tool and a named criterion, not a general request to be careful (inference).
- **Example:**
  - Before: "Double-check the page."
  - After: "Render the page at 390 and 1440 px, look for clipped or overlapping text, fix it, and render again."
- **Evidence:** [OAI-08], T1, High

### 9. Preserve the artifact when editing
- **Practice:** Tell it to keep length, structure and genre first, then improve clarity, without adding claims.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** It sets an order of priority between fidelity and polish (inference).
- **Example:**
  - Before: "Improve this memo."
  - After: "Edit this memo for clarity. Keep its length, headings and memo form. Add no new claims."
- **Evidence:** [OAI-08], T1, High

### 10. Use a short sectioned skeleton
- **Practice:** Order the prompt as Role, Personality, Goal, Success criteria, Constraints, Output, Stop rules. Add detail only where it changes behavior.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** It covers the outcome-first elements without process instructions (inference).
- **Example:**
  - Before: a long paragraph mixing tone, steps and format
  - After: "Goal: ... / Success criteria: ... / Constraints: ... / Output: ... / Stop when: ..."
- **Evidence:** [OAI-08], T1, High

### 11. Do not supply today's date
- **Practice:** Remove the current-date line from the prompt.
- **Applies to:** `gpt-5.5`, API
- **Why it works:** The guide says the model already knows the current UTC date. A changing date line also breaks a cached prefix (inference).
- **Example:**
  - Before: "Today is 3 March. Summarize..."
  - After: "Summarize..." (state a time zone or business date only if it differs from UTC)
- **Evidence:** [OAI-08], T1, High

## Known failure modes
- Overthinking and extra searching at unnecessarily high effort [OAI-08].
- Curt tone in customer-facing products unless personality is specified [OAI-08].
- Generic front ends: stock heroes, nested cards, decorative gradients, visible instructional text [OAI-08].
- Preambles mistaken for final answers when `phase` is dropped (documented for the shared `phase` mechanism in the GPT-5.4 guide) [OAI-09].

## Changes from the previous version
Compared with GPT-5.4 [OAI-08]:
- Default effort is `medium` (GPT-5.4 defaults to `none` [OAI-09]).
- More literal instruction following, more concise style, and fewer reasoning tokens at the same effort.
- `low` verbosity is more concise, and unset or `auto` image detail now behaves like original resolution.
- Migration: change the model ID, start from a fresh minimal prompt, benchmark accuracy, tokens and latency, then add instructions back.
