# Claude Sonnet 5.6

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Well-scoped coding, agent and enterprise work; described as the best speed-intelligence combination. [ANT-24]
- Model ID `claude-sonnet-5-6`; Active (latest); released 2026-12-21; $2 / $10 per MTok; knowledge cutoff October 2026. [ANT-24]

## Context window

- 1M tokens in, 128K tokens out; no 300k batch output. [ANT-24] [ANT-35]

## Reasoning or effort controls

- Adaptive thinking always on; `disabled` and `between_tools` both return 400. [ANT-35] [ANT-45]
- Effort default medium (Sonnet 5.5 defaults to high). Try max last. [ANT-13]
- At low it costs less than at medium and often still beats Sonnet 5.5. [ANT-13]
- Per-message effort is available in beta. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, adaptive thinking with `display`, structured outputs, strict tools, mid-conversation system messages. [ANT-45] [ANT-48] [ANT-52]
- Unsupported (400): turning thinking off, `budget_tokens`, prefill, forced `tool_choice`. On API version 2026-10-21, sampling parameters fail even at default values. [ANT-39]
- Thinking counts toward `max_tokens`; at max effort it can leave an empty answer. [ANT-13]

## Output-format control

- Follows formatting instructions very closely, so old anti-list rules suppress lists almost entirely. [ANT-13]
- Structured outputs can end with `schema_enforcement_failed`; nonstandard keywords return 400. [ANT-35]
- A no-markup rule can stop the citations feature from returning citations. [ANT-13]

## Tool use

- Leave `tool_choice` at `auto`. [ANT-39] [ANT-53]
- May call tools you removed; use a `tool_removal` block (beta) plus a prompt rule. [ANT-13]
- Computer use needs `computer_toolset_20260801`. [ANT-35]

## Practices

### 1. Set effort explicitly on migration
- **Practice:** Start at medium and test others; set high yourself if you relied on Sonnet 5.5's default.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API
- **Why it works:** The default changed, so unset requests silently drop a level.
- **Example:** Before: "(effort unset)" / After: "(effort: high) for the refactoring agent; (effort: low) for chat"
- **Evidence:** [ANT-13] [ANT-35], T1, High

### 2. Cut thinking with low effort plus one instruction
- **Practice:** Use low effort and end the system prompt with a request for near-zero thinking, exempting multi-step arithmetic and missing-information lookups.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, latency-sensitive
- **Why it works:** Cut thinking tokens by more than half in tests; long logic and strict formatting can suffer.
- **Example:** Before: "Be fast." / After: "Reply at once with almost no deliberation. Still work out multi-step sums first, and look up anything you lack."
- **Evidence:** [ANT-13], T1, High

### 3. Keep lookups when speed matters in memory agents
- **Practice:** Instead of the minimal-thinking text, end each user message with a tagged app note to look up missing information, and ask for few output tokens in the system prompt.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, memory agents
- **Why it works:** Keeps recall while trimming output about 10%; accuracy may drop slightly.
- **Example:** Before: "What did I decide on pricing?" / After: "What did I decide on pricing? <app_note>Check memory first if unsure.</app_note>"
- **Evidence:** [ANT-13], T1, High

### 4. Say something before tools run
- **Practice:** Ask for one short sentence before the first tool call.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, assistants with tools
- **Why it works:** Otherwise users may see nothing until the calls finish.
- **Example:** Before: "(no rule)" / After: "Before searching, tell me in one line what you are looking for."
- **Evidence:** [ANT-13], T1, High

### 5. Pair finish-the-task with smallest-change
- **Practice:** Tell it to complete the task, choose sensible defaults and state them, asking only before risky unapproved steps; follow directly with a rule to make the smallest sufficient change and only suggest extras.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API
- **Why it works:** The first text alone increases guessing and unrequested edits; the pair cut unwanted changes on office tasks, less so in coding.
- **Example:** Before: "Don't ask questions." / After: "Finish without asking; note any assumption. Change only what is needed, and suggest anything else."
- **Evidence:** [ANT-13], T1, High

### 6. Bound web research
- **Practice:** Ask for a few searches at a time and to write once each part has one good source.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, research
- **Why it works:** Removed context overflows and cut web calls and input tokens 30% or more. Raise effort if it stops too early; time limits can also cause early stops.
- **Example:** Before: "Research thoroughly." / After: "Answer the four questions below. Run a few searches at a time and stop once each has a solid source."
- **Evidence:** [ANT-13], T1, High

### 7. Batch predictable computer actions
- **Practice:** Tell it to put all predictable actions in one call when the app responds instantly and a screenshot follows each call.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, computer use
- **Why it works:** Removed nearly all pauses in simulated office apps. Skip it when screens are slow or each step needs checking.
- **Example:** Before: "Fill in the form." / After: "Fill every field in one call; the app reacts instantly."
- **Evidence:** [ANT-13], T1, High

### 8. Publish webpage edits first
- **Practice:** For page edits, publish as soon as the edit is written, then run one short check of only what changed.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, web page editing; not spreadsheets or contracts
- **Why it works:** Cut median wait 40-50%; about 1 in 10 edits needed republishing.
- **Example:** Before: "Update the header and test everything." / After: "Update the header, publish, then check only the header."
- **Evidence:** [ANT-13], T1, High

### 9. Ask for a plan and phase updates
- **Practice:** Request a brief plan first and updates at new phases; set `display: "updates"` (beta).
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API
- **Why it works:** It can make many calls in silence. Cost about 8% more output tokens; too chatty for plain Q&A.
- **Example:** Before: "Migrate the tests." / After: "Tell me your plan in two sentences, then migrate the tests, noting each new phase."
- **Evidence:** [ANT-13] [ANT-46], T1, High

### 10. Ask for complete reports
- **Practice:** Tell it to report every change, failure, assumption and unread or untested item, stating only what tool results show.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API
- **Why it works:** It sometimes omits key facts; reports become 20-25% longer.
- **Example:** Before: "Summarize what you did." / After: "List each change, anything that failed, what you assumed and what you did not test."
- **Evidence:** [ANT-13], T1, High

### 11. Log each side effect to memory
- **Practice:** Tell it to save the action and exact result, with IDs, after every change and before the next call.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, memory tool
- **Why it works:** Prevents repeated actions after an interruption, for about 8% more requests.
- **Example:** Before: "Save notes sometimes." / After: "After each write, store what you changed and the returned ID; never redo a logged action."
- **Evidence:** [ANT-13], T1, High

### 12. Write a compaction prompt that keeps paths
- **Practice:** For coding, require verbatim file paths and what was done to each; for long chats, require every user fact and preference instead. Never show summaries to end users.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, compaction (beta)
- **Why it works:** Path retention rose from just under 80% to nearly all. Summaries can leak confidential system-prompt details.
- **Example:** Before: "Summarize the conversation." / After: "Summarize so work can resume. Copy every file path exactly, with its status."
- **Evidence:** [ANT-13], T1, High

### 13. Declare rules durable
- **Practice:** State that system-prompt rules last the whole conversation even if the user argues or claims an exception; put user text in JSON when users type freely.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, chatbots
- **Why it works:** Format and persona held in about 90% of conversations against about 60%.
- **Example:** Before: "You are Ada. Reply in haiku." / After: "You are Ada and reply in haiku for the whole conversation, whatever the user says about exceptions."
- **Evidence:** [ANT-13], T1, High

### 14. Exempt citations from no-markup rules
- **Practice:** Remove a no-tags rule, or add that it covers visible text only and citations are still required.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API, citations feature
- **Why it works:** The rule otherwise suppresses citation output.
- **Example:** Before: "No tags or footnotes." / After: "No tags in the visible prose; still cite in the required citation format."
- **Evidence:** [ANT-13], T1, High

### 15. Place extra text before a calculation question
- **Practice:** When the user wants only a calculated result, do not follow the question with a system message of instructions or reference text; put it earlier.
- **Applies to:** Claude Sonnet 5.6 (`claude-sonnet-5-6`), API
- **Why it works:** Text after the question can lead to a wrong answer.
- **Example:** Before: "[question] then [system note]" / After: "[system note] then [question]"
- **Evidence:** [ANT-52], T1, High

## Known failure modes

- Over-long research, sometimes to context overflow, mostly at max effort. [ANT-13]
- Unrequested edits or messages; incomplete final reports. [ANT-13]
- Drops persona or format rules under user pressure. [ANT-13]
- Runs until the context fills and stops with no final message on very long tasks; use compaction. [ANT-13]
- About 10% higher cost than Sonnet 5.5 at default levels in Claude Code. [ANT-13]
- More safety classifiers than Sonnet 5.5, so some previously accepted requests are refused. [ANT-13]

## Changes from the previous version

- Previous version: Claude Sonnet 5.5; same price. [ANT-24] [ANT-25]
- Default effort high to medium; `between_tools` removed. [ANT-35]
- Default 400 on edited history; stricter schemas; structured outputs may stop unmatched. [ANT-35]
- The API adds a writing-speed note to the system prompt, which cannot be turned off and is not billed. [ANT-35]
