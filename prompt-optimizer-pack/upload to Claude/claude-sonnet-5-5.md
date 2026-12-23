# Claude Sonnet 5.5: prompting and settings guide

Use when the target is Claude Sonnet 5.5 (`claude-sonnet-5-5`): coding, agents and knowledge work. Sonnet 5.6 is newer at the same price. Combine with `claude-general.md`.

## Sonnet 5.5 settings

- **Effort:** `low` to `max`, default `high`. Start at `medium` for well-specified agents, and `medium` or `low` for chat.
- **Thinking:** on by default. `between_tools` removes thinking before the first step, at `high` or below. Disabling it returns an error.
- **Remove, because they return an error:** `budget_tokens`, a prefilled reply, forced `tool_choice`, sampling values.
- **`max_tokens`:** 128,000 with streaming for agentic coding.
- **JSON:** structured outputs. At `low` or `medium` it can occasionally think until `max_tokens`, so handle that stop as a failure.
- **Context:** 1M tokens in, 128K out.

## Sonnet 5.5 writing rules

### Sonnet 5.5: Lower effort, do not ask for less thinking
- **Do:** Sweep effort afresh; use lower effort to cut thinking.
- **Because:** System-prompt requests to think less are unreliable on this model.
- **Before:** "Think less."
- **After:** "(effort: medium) Implement the endpoint described below."

### Sonnet 5.5: Carry work through, then stop
- **Do:** Tell it to continue until everything asked is done, to stop only when blocked or before risk, and to suggest rather than add extras.
- **When:** Low or medium effort agents
- **Because:** It checks in early at low effort and adds tests or docs at all levels.
- **Before:** "Keep going and make it great."
- **After:** "Finish all three endpoints. Pause only if blocked. List other ideas at the end instead of building them."

### Sonnet 5.5: Cap self-started review at xhigh and max
- **Do:** Say that once checks pass it should report, with no further review rounds or reviewer subagents.
- **When:** Xhigh or max
- **Because:** Cuts cost by about a third at `max` without lowering quality.
- **Before:** "Be extremely thorough."
- **After:** "When the tests pass, report and stop. Suggest a deeper review if you think one is needed."

### Sonnet 5.5: Ask for ideas only when you want ideas
- **Do:** State that a request for options or a plan should end with the options.
- **Because:** Open-ended requests can trigger building.
- **Before:** "What could we do with this data?"
- **After:** "Give me five ideas for this data. Do not build anything yet."

### Sonnet 5.5: Trigger thinking for JSON answers that need work
- **Do:** With structured outputs, end the system prompt with a line asking it to reason before answering, or use xhigh. Use adaptive thinking, not `between_tools`.
- **When:** JSON reasoning tasks
- **Because:** It often skips thinking here, and the JSON leaves no other place to work.
- **Before:** "Return the invoice total as JSON."
- **After:** "Reason through the line items first, then return the JSON total."

### Sonnet 5.5: Parse defensively without structured outputs
- **Do:** Read text blocks only, take the last valid JSON value, and treat a `max_tokens` stop as failure.
- **Because:** It works in text and puts the JSON at the end, sometimes after a draft.
- **Before:** "json.loads(full_text)"
- **After:** "keep the last value that parses, check its fields, retry once"

### Sonnet 5.5: Ask for searches on changeable facts
- **Do:** Remove discouragement of tools and say to check anything that may have changed, such as rules or prices, even when confident.
- **When:** Chat and research
- **Because:** It sometimes answers from training data.
- **Before:** "Use tools only if strictly necessary."
- **After:** "Search before stating any current rule, requirement or price."

### Sonnet 5.5: Place mid-turn user text correctly
- **Do:** Put the user's words in a text block after the last tool result, never inside a tool result, with harness notices in a separate system message. Avoid token countdowns after results.
- **When:** Agent harness
- **Because:** It resists injection and can mistake misplaced user text for an attack.
- **Before:** "tool_result: 'ok. USER: also fix the footer'"
- **After:** "[tool_result: ok] [text: Also fix the footer.]"

### Sonnet 5.5: Require a real check at low effort
- **Do:** Say code changes need a test, type-check, build or command that exercises them; a syntax check does not count, and skipped checks must be named.
- **When:** Coding
- **Because:** At low effort it may report done without running anything.
- **Before:** "Make sure it works."
- **After:** "Run the project's tests on this change before saying it is done; if you cannot, say which and why."

### Sonnet 5.5: Ask for updates at set points
- **Do:** Remove hold-until-the-end rules, ask for an opening line and closing recap, and set `display: "updates"` (not with `between_tools`). Limit silence reminders to two or three.
- **Because:** Update blocks are empty by default, and frequent harness text can look like injection.
- **Before:** "Hold all findings to the end."
- **After:** "Say what you will do first, and recap at the end."

### Sonnet 5.5: Give charts tools rather than effort
- **Do:** Add a crop, zoom or code tool; use high effort or above for technical drawings.
- **Because:** With tools at high effort it reads charts better than at `max` without them, and far more cheaply.
- **Before:** "(effort: max) Read this chart."
- **After:** "(effort: high, crop tool) Zoom into each series and read the values."

## Sonnet 5.5: what tends to go wrong

- Early check-ins at `low` and `medium`; extra files at higher effort.
- User text placed next to tool results treated as an attack.
- Tool names with the wrong capitals, or altered parameter names; return an error that says how to fix the call.
- With `between_tools`, a "do not think" rule makes internal tags leak into the answer.

## Moving a prompt to Sonnet 5.5

- From Sonnet 5: replace disabled thinking with `between_tools`, remove forced tool choice, and choose the effort level afresh.
