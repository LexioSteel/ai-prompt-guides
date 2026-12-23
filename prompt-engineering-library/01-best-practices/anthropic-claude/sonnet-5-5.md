# Claude Sonnet 5.5

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Coding, agentic and knowledge work; for the hardest long-horizon work Anthropic points to Opus. [ANT-14]
- Model ID `claude-sonnet-5-5`; Active (legacy), Sonnet 5.6 is current; released 2026-09-28; $2 / $10 per MTok; knowledge cutoff June 2026. [ANT-25]

## Context window

- 1M tokens in, 128K tokens out; up to 300k on the Batch API with a beta header. [ANT-25]

## Reasoning or effort controls

- Adaptive thinking by default; `disabled` returns 400. `between_tools` removes up-front thinking at high effort or below. [ANT-14] [ANT-45]
- Effort default high. Start at medium for well-specified agents, medium or low for chat. [ANT-14]
- Per-message effort needs adaptive thinking; it fails with `between_tools`. [ANT-14]

## Parameters (supported / unsupported)

- Supported: effort, adaptive or `between_tools` thinking, structured outputs, mid-conversation system messages. [ANT-14] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, disabled thinking, prefill, forced `tool_choice`, non-default sampling values. [ANT-45] [ANT-04] [ANT-53]
- `max_tokens`: 128,000 with streaming for agentic coding. [ANT-14]

## Output-format control

- Use structured outputs where available; otherwise parse the last JSON value in the text. [ANT-14]

## Tool use

- Sometimes mis-cases a tool name or varies a parameter name; accept or return a corrective error. [ANT-14]
- Remove minimize-tool-calls language if it under-searches. [ANT-14]

## Practices

### 1. Lower effort, do not ask for less thinking
- **Practice:** Sweep effort afresh; use lower effort to cut thinking.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API
- **Why it works:** System-prompt requests to think less are unreliable on this model.
- **Example:** Before: "Think less." / After: "(effort: medium) Implement the endpoint described below."
- **Evidence:** [ANT-14], T1, High

### 2. Carry work through, then stop
- **Practice:** Tell it to continue until everything asked is done, to stop only when blocked or before risk, and to suggest rather than add extras.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API, low or medium effort agents
- **Why it works:** It checks in early at low effort and adds tests or docs at all levels.
- **Example:** Before: "Keep going and make it great." / After: "Finish all three endpoints. Pause only if blocked. List other ideas at the end instead of building them."
- **Evidence:** [ANT-14], T1, High

### 3. Cap self-started review at xhigh and max
- **Practice:** Say that once checks pass it should report, with no further review rounds or reviewer subagents.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API, xhigh or max
- **Why it works:** Cut session cost about a third at max with no quality change in tests.
- **Example:** Before: "Be extremely thorough." / After: "When the tests pass, report and stop. Suggest a deeper review if you think one is needed."
- **Evidence:** [ANT-14] [ANT-57], T1, High

### 4. Ask for ideas only when you want ideas
- **Practice:** State that a request for options or a plan should end with the options.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API
- **Why it works:** Open-ended requests can trigger building.
- **Example:** Before: "What could we do with this data?" / After: "Give me five ideas for this data. Do not build anything yet."
- **Evidence:** [ANT-14], T1, High

### 5. Trigger thinking for JSON answers that need work
- **Practice:** With structured outputs, end the system prompt with a line asking it to reason before answering, or use xhigh. Use adaptive thinking, not `between_tools`.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API, JSON reasoning tasks
- **Why it works:** It often skips thinking here, and the JSON leaves no other place to work.
- **Example:** Before: "Return the invoice total as JSON." / After: "Reason through the line items first, then return the JSON total."
- **Evidence:** [ANT-14], T1, High

### 6. Parse defensively without structured outputs
- **Practice:** Read text blocks only, take the last valid JSON value, and treat a `max_tokens` stop as failure.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API
- **Why it works:** It works in text and puts the JSON at the end, sometimes after a draft.
- **Example:** Before: "json.loads(full_text)" / After: "keep the last value that parses, check its fields, retry once"
- **Evidence:** [ANT-14], T1, High

### 7. Ask for searches on changeable facts
- **Practice:** Remove discouragement of tools and say to check anything that may have changed, such as rules or prices, even when confident.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API, chat and research
- **Why it works:** It sometimes answers from training data.
- **Example:** Before: "Use tools only if strictly necessary." / After: "Search before stating any current rule, requirement or price."
- **Evidence:** [ANT-14], T1, High

### 8. Place mid-turn user text correctly
- **Practice:** Put the user's words in a text block after the last tool result, never inside a tool result, with harness notices in a separate system message. Avoid token countdowns after results.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API, agent harness
- **Why it works:** It resists injection and can mistake misplaced user text for an attack.
- **Example:** Before: "tool_result: 'ok. USER: also fix the footer'" / After: "[tool_result: ok] [text: Also fix the footer.]"
- **Evidence:** [ANT-14] [ANT-52], T1, High

### 9. Require a real check at low effort
- **Practice:** Say code changes need a test, type-check, build or command that exercises them; a syntax check does not count, and skipped checks must be named.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API, coding
- **Why it works:** At low effort it may report done without running anything.
- **Example:** Before: "Make sure it works." / After: "Run the project's tests on this change before saying it is done; if you cannot, say which and why."
- **Evidence:** [ANT-14], T1, High

### 10. Ask for updates at set points
- **Practice:** Remove hold-until-the-end rules, ask for an opening line and closing recap, and set `display: "updates"` (not with `between_tools`). Limit silence reminders to two or three.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API
- **Why it works:** Update blocks are empty by default, and frequent harness text can look like injection.
- **Example:** Before: "Hold all findings to the end." / After: "Say what you will do first, and recap at the end."
- **Evidence:** [ANT-14] [ANT-46], T1, High

### 11. Give charts tools rather than effort
- **Practice:** Add a crop, zoom or code tool; use high effort or above for technical drawings.
- **Applies to:** Claude Sonnet 5.5 (`claude-sonnet-5-5`), API
- **Why it works:** With tools at high effort it read charts better than at max without them, far more cheaply.
- **Example:** Before: "(effort: max) Read this chart." / After: "(effort: high, crop tool) Zoom into each series and read the values."
- **Evidence:** [ANT-14], T1, High

## Known failure modes

- Early check-ins at low and medium effort; extra files at higher effort. [ANT-14]
- Structured outputs at low or medium occasionally think until `max_tokens`. [ANT-14]
- Treats user text placed near tool results as injected. [ANT-14]
- No-thinking rules with `between_tools` increase internal tags in output. [ANT-14]
- Refusals: `cyber`, `bio`, `frontier_llm`, `reasoning_extraction`, `general_harms`. [ANT-14]

## Changes from the previous version

- Previous version: Claude Sonnet 5; same price. [ANT-25] [ANT-26]
- Disabled thinking replaced by `between_tools`. [ANT-14] [ANT-45]
- Effort levels recalibrated. [ANT-14]
- Forced tool choice now rejected; mid-conversation system messages and per-message effort added. [ANT-53] [ANT-52] [ANT-42]
