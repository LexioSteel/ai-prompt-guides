# GPT-5.4 (`gpt-5.4`, `gpt-5.4-pro`)

Last verified: 2026-12-22

Status: active, listed under "More models" [OAI-04]. The small variants have separate guidance: [gpt-5.4-mini.md](gpt-5.4-mini.md) and [gpt-5.4-nano.md](gpt-5.4-nano.md).

## Model purpose
- `gpt-5.4`: general-purpose software engineering, reasoning, writing and tool use [OAI-09].
- `gpt-5.4-pro`: harder problems, using more compute for more consistent answers [OAI-09].

## Context window
1M tokens. Requests over 272K tokens have separate pricing and rate limits [OAI-09].

## Reasoning or effort controls
- `none` (default), `low`, `medium`, `high`, `xhigh` [OAI-09].
- `none` suits fast execution; `low` suits latency-sensitive work with complex instructions; `medium` or `high` suits research-heavy work; avoid `xhigh` unless evals justify it [OAI-09].
- Before raising effort, add a completeness contract, a verification loop and tool-persistence rules (practices 2 to 4) [OAI-09].
- With `none`, prompt the model to think or outline steps first [OAI-09].

## Parameters (supported / unsupported)
- `temperature`, `top_p` and `logprobs` work only at effort `none`; any other effort returns an error [OAI-09].
- `text.verbosity`: `low`, `medium` (default), `high`. Prompt wording still adjusts length inside that range [OAI-09].
- Length and depth alternatives to sampling: effort, verbosity, `max_output_tokens` [OAI-09].
- Image `detail`: set it explicitly. `original` for dense, OCR, spatial or click-accuracy work; `high` for standard fidelity; `low` when cost matters more [OAI-09].

## Output-format control
- For parse-sensitive output, ask for the target format only, with no fences or invented fields, a bracket-balance check, and an explicit error if the schema is missing [OAI-09].
- Ask for flat lists (no nesting) and `1.` numbering [OAI-09].
- For bounding boxes, fix the coordinate format and normalization, request page, label, snippet and confidence per box, and do a second pass on dense pages [OAI-09].

## Tool use
- `allowed_tools` restricts the model to a subset in `auto` or `required` mode; `tool_search` defers loading definitions; custom tools accept raw text and optional Lark grammars [OAI-09].
- Built-in computer use: run it in an isolated browser or VM and keep a human in the loop for high-impact actions [OAI-09].
- Mark messages with `phase`: `commentary` for interim updates, `final_answer` for the result. Keep values when replaying history; do not add it to user messages [OAI-09].

## Practices

### 1. Write an output contract
- **Practice:** List the sections wanted, in order, and say nothing else should be returned. Be concise without cutting evidence or completion checks.
- **Applies to:** `gpt-5.4`, API
- **Why it works:** It removes guesswork about shape and stops brevity from deleting proof (inference).
- **Example:**
  - Before: "Summarize the incident."
  - After: "Return three sections in this order: Impact, Cause, Next step. Nothing before or after. Keep the log line that supports the cause."
- **Evidence:** [OAI-09], T1, High

### 2. Add a completeness contract
- **Practice:** Say the task is unfinished until every item is done or marked `[blocked]` with the missing data named. Ask for a coverage check on lists and pages.
- **Applies to:** `gpt-5.4`, API, batch or multi-item tasks
- **Why it works:** It gives a testable definition of finished (inference).
- **Example:**
  - Before: "Classify these 60 tickets."
  - After: "Classify all 60 tickets. Count them at the end. Mark any you cannot classify [blocked] and state what is missing."
- **Evidence:** [OAI-09], T1, High

### 3. Require persistence and fallbacks with tools
- **Practice:** Tell it to keep calling tools until the task passes verification, and to try one or two alternative queries or sources before concluding nothing exists.
- **Applies to:** `gpt-5.4` with tools, API
- **Why it works:** An empty or narrow first lookup is weak evidence of absence.
- **Example:**
  - Before: "Look up the contract."
  - After: "Find the contract. If the first search is empty, try the client's former name and a wider date range before reporting that it is missing."
- **Evidence:** [OAI-09], T1, High

### 4. Add a verification loop
- **Practice:** Before the final answer, have it check correctness, grounding, format, and whether any side effect needs permission.
- **Applies to:** `gpt-5.4`, API
- **Why it works:** It targets the four named error types instead of a general "be careful" (inference).
- **Example:**
  - Before: "Make sure it is right."
  - After: "Before answering: does each number appear in the source, does the output match the schema, and would any step change live data? Fix problems first."
- **Evidence:** [OAI-09], T1, High

### 5. State the follow-through policy
- **Practice:** Proceed on clear, reversible, low-risk steps. Ask first when a step is irreversible, has external side effects, or needs sensitive information.
- **Applies to:** `gpt-5.4`, agents, API
- **Why it works:** It ties permission to reversibility, so the model does not have to guess (inference).
- **Example:**
  - Before: "Handle the calendar cleanup."
  - After: "Draft and reorganize freely. Ask me before deleting an event or emailing anyone."
- **Evidence:** [OAI-09], T1, High

### 6. Resolve prerequisites, then parallelize
- **Practice:** Ask it to check dependencies first even when the final action looks obvious, parallelize only independent lookups, and synthesize before further calls.
- **Applies to:** `gpt-5.4` with tools, API
- **Why it works:** Parallel calls that depend on each other act on missing inputs (inference).
- **Example:**
  - Before: "Book the room for the team."
  - After: "Look up headcount and room capacity together. Compare them. Only then book."
- **Evidence:** [OAI-09], T1, High

### 7. Scope mid-conversation changes
- **Practice:** When instructions change, state the scope, what is overridden and what carries forward. Say that newer user instructions override style defaults but not safety, honesty, privacy or permission rules.
- **Applies to:** `gpt-5.4`, multi-turn, API
- **Why it works:** It avoids unresolved conflicts between old and new instructions (inference).
- **Example:**
  - Before: "Actually, make it shorter."
  - After: "For the next reply only, limit it to 80 words. Keep the citation rule."
- **Evidence:** [OAI-09], T1, High

### 8. Lock citations to retrieved sources
- **Practice:** Allow citations only to sources retrieved in this workflow, attached to specific claims. Forbid invented URLs, citations or quote spans.
- **Applies to:** `gpt-5.4`, research, API
- **Why it works:** It makes each citation checkable (inference).
- **Example:**
  - Before: "Add sources."
  - After: "After each claim, cite the document ID you retrieved. If none supports it, label the sentence 'unsupported'."
- **Evidence:** [OAI-09], T1, High

### 9. Run research in three passes
- **Practice:** Plan 3 to 6 sub-questions, retrieve with one or two follow-up leads each, then synthesize and resolve conflicts. Stop when more searching is unlikely to change the conclusion. Do not use this on short execution tasks.
- **Applies to:** `gpt-5.4`, research, API
- **Why it works:** It separates coverage from synthesis and supplies a stop rule (inference).
- **Example:**
  - Before: "Research battery recycling rules."
  - After: "List 4 sub-questions on battery recycling rules, research each, follow up to 2 leads per question, then write one synthesis that notes conflicts."
- **Evidence:** [OAI-09], T1, High

### 10. Fence off tool boundaries in coding agents
- **Practice:** Say which tool edits files and which runs commands, use the patch tool rather than shell for edits, and require a build, test or listing before declaring completion.
- **Applies to:** `gpt-5.4`, coding agents, API
- **Why it works:** It prevents tool names being typed as shell commands and unverified completion claims.
- **Example:**
  - Before: "Fix the bug."
  - After: "Edit only with the patch tool. Use the shell only for real commands. Finish by running the affected tests and reporting the result."
- **Evidence:** [OAI-09], T1, High

### 11. Limit progress updates
- **Practice:** Ask for one sentence on the outcome and one on the next step. Do not narrate routine calls; only the first plan may be longer.
- **Applies to:** `gpt-5.4`, agents, API
- **Why it works:** Users see decisions without a log (inference).
- **Example:**
  - Before: "Keep me posted."
  - After: "Update me at each phase change: what you found, what is next. Two sentences."
- **Evidence:** [OAI-09], T1, High

### 12. Separate persona from per-response controls
- **Practice:** Keep the lasting persona apart from channel, register, banned formatting and hard length limits, and state that persona never overrides the output format.
- **Applies to:** `gpt-5.4`, API
- **Why it works:** Voice then cannot break a required format.
- **Example:**
  - Before: "You are witty. Email the client."
  - After: "Persona: dry, courteous. This reply: email, under 120 words, no bullets. The format rules win over persona."
- **Evidence:** [OAI-09], T1, High

### 13. Constrain front-end design
- **Practice:** Ask for one composition on the first screen, a brand-led hero with a full-bleed image, few cards, and two or three purposeful motions. An existing design system takes precedence.
- **Applies to:** `gpt-5.4`, front-end coding, API
- **Why it works:** Unconstrained output tends toward generic, overbuilt layouts.
- **Example:**
  - Before: "Build a landing page for a bakery."
  - After: "Build a bakery landing page: one full-width photo, the bakery name as the dominant text, one action, no card grid, two motions at most."
- **Evidence:** [OAI-09], T1, High

## Known failure modes
- Concluding "no results" after one narrow search [OAI-09].
- Preambles treated as final answers when `phase` is missing [OAI-09].
- Vertical drift in bounding boxes on dense pages [OAI-09].
- Overbuilt, generic front ends [OAI-09].

## Changes from the previous version
- `gpt-5.2` to `gpt-5.4` with default settings is described as a drop-in replacement [OAI-09].
- First mainline model with built-in computer use and trained for native compaction [OAI-09]. Compact after milestones and keep prompts functionally the same afterward [OAI-09].
- From other models: start at the same effort for `gpt-5.2` and `gpt-5.3-codex`; `none` for `gpt-4.1` or `gpt-4o`; `medium` for `o3` [OAI-09]. Change one thing at a time: model, pinned effort, evals, then prompt [OAI-09].
