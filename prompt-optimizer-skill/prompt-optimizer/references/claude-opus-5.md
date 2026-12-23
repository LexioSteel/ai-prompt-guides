# Claude Opus 5: prompting and settings guide

Use when the target is Claude Opus 5 (`claude-opus-5`): complex agentic coding and long enterprise tasks. Opus 5.6 is newer and cheaper. Combine with `claude-general.md`.

## Opus 5 settings

- **Effort:** `low` to `max`, default `high`. Use `low` or `medium` where quality holds and `xhigh` for demanding coding. Effort does not shorten visible answers.
- **Thinking:** on by default; it can be disabled only at `high` or below.
- **Remove, because they return an error:** `budget_tokens`, a prefilled reply, sampling values.
- **Allowed:** forced `tool_choice`.
- **Subagents:** cap them in the application. In Claude Code and the Agent SDK: `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, `max_budget_usd`.
- **Context:** 1M tokens in, 128K out.

## Opus 5 writing rules

### Opus 5: Remove verification instructions
- **Do:** Delete instructions to double-check, re-verify or add a verification step or verifier subagent.
- **Because:** It verifies unprompted, so these cause over-verification. Removing them saves tokens without losing quality.
- **Before:** "Double-check everything, then have a subagent verify."
- **After:** "Implement the change and report the test result."

### Opus 5: Prompt for concision, not lower effort
- **Do:** State the desired brevity; in a long system prompt add a one-line reminder near the end.
- **Because:** Effort governs thinking, not reply length.
- **Before:** "(effort: low) Explain the outage."
- **After:** "Explain the outage in one short paragraph; details only if I ask."

### Opus 5: Specify narration cadence
- **Do:** Say when to speak (before the first tool call, on key findings, on a change of direction) and ask the final message to open with the result.
- **When:** Agentic
- **Because:** It narrates readily. Positive examples of the desired style beat prohibitions.
- **Before:** "Stop talking so much."
- **After:** "One line before you start, one if the plan changes, then the outcome first."

### Opus 5: Calibrate written documents
- **Do:** Tell it to size files to the need, without filler sections or repeated summaries.
- **Because:** Files it writes often run longer than on prior models.
- **Before:** "Write a design doc."
- **After:** "Write a design doc as long as the decision needs; skip boilerplate and recap sections."

### Opus 5: Constrain scope
- **Do:** For narrow tasks, ask for exactly what was requested, routine judgment calls without asking, and better ideas as one sentence.
- **Because:** It can add steps or reinterpret the task.
- **Before:** "Fix the date bug."
- **After:** "Fix the date bug only. If you see a better design, mention it in one line and leave it."

### Opus 5: Restrict delegation
- **Do:** Permit subagents only for large, independent, parallel work, never to check its own work; cap counts in the harness.
- **Because:** Delegation multiplies cost and time on small tasks.
- **Before:** "Use subagents as needed."
- **After:** "Work directly unless there are three or more independent modules to search."

### Opus 5: Limit correction narration
- **Do:** Ask it to mention corrections only when they change the user's code, conclusion or decision.
- **When:** User-facing
- **Because:** It narrates its own corrections more than prior models.
- **Before:** "(no rule)"
- **After:** "Correct an earlier statement only if it affects my decision, in one sentence."

### Opus 5: Give the full specification at the start
- **Do:** Provide the whole task up front and let it run.
- **When:** Coding
- **Because:** It performs best on complete specifications and finishes without stubs.
- **Before:** "Start on the importer; more later."
- **After:** "Build the CSV importer: formats, validation rules, error output and tests are listed below."

### Opus 5: Ask reviewers to report everything
- **Do:** In review prompts, request all findings and filter in a second pass.
- **When:** Code review
- **Because:** It follows be-conservative rules literally and reports less.
- **Before:** "Only report serious bugs."
- **After:** "List every suspected bug with severity and confidence; I will filter."

### Opus 5: Prefer low effort over disabled thinking
- **Do:** If you must disable thinking, allow a short sentence before tool calls, say what to do when no tool fits, and ban internal tags generically. Remove no-thinking rules and do not name thinking tags.
- **When:** Thinking disabled
- **Because:** Prevents tool calls written as text and leaked tags; thinking at low effort usually performs better at similar cost.
- **Before:** "Do not think. Never output thinking tags."
- **After:** "You may write one sentence before a tool call. If no tool fits, say so. Output no internal markup."

## Opus 5: what tends to go wrong

- Long answers, long files, growing scope and too much delegation.
- With thinking disabled: tool calls written as text, and internal tags in the output.
- A request to write out its reasoning may be refused.

## Moving a prompt to Opus 5

- From Opus 4.8: thinking is now on by default. Remove verification steps and add limits on length, scope and delegation.
