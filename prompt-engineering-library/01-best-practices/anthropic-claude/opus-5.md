# Claude Opus 5

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Complex agentic coding and enterprise work, especially long-horizon tasks. [ANT-11]
- Model ID `claude-opus-5`; Active (legacy), Opus 5.6 is current; released 2026-07-24; $5 / $25 per MTok; knowledge cutoff May 2026. [ANT-22]

## Context window

- 1M tokens, both default and maximum, with consistent instruction following throughout; 128K output. [ANT-11] [ANT-22]

## Reasoning or effort controls

- Adaptive thinking on by default; can be disabled only at high effort or below. [ANT-11] [ANT-45]
- Effort default high; use low and medium freely where quality holds; xhigh for demanding coding. [ANT-11]
- Effort does not reliably shorten visible replies. [ANT-11]

## Parameters (supported / unsupported)

- Supported: effort, per-message effort (beta), adaptive or disabled thinking, forced `tool_choice`, structured outputs, mid-conversation system messages. [ANT-42] [ANT-45] [ANT-53] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, prefill, non-default sampling values, disabled thinking at xhigh or max. [ANT-45] [ANT-04]

## Output-format control

- Structured outputs for JSON. [ANT-48]
- Prompt for length explicitly; default replies and written files run long. [ANT-11]

## Tool use

- Delegates to subagents more readily than earlier models; cap it. [ANT-11]
- Claude Code and Agent SDK caps: `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, `max_budget_usd`. [ANT-11]

## Practices

### 1. Remove verification instructions
- **Practice:** Delete instructions to double-check, re-verify or add a verification step or verifier subagent.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API
- **Why it works:** It verifies unprompted, so these cause over-verification. Removing them saved tokens with no quality loss.
- **Example:** Before: "Double-check everything, then have a subagent verify." / After: "Implement the change and report the test result."
- **Evidence:** [ANT-11] [ANT-04] [ANT-57], T1, High

### 2. Prompt for concision, not lower effort
- **Practice:** State the desired brevity; in a long system prompt add a one-line reminder near the end.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API
- **Why it works:** Effort governs thinking, not reply length.
- **Example:** Before: "(effort: low) Explain the outage." / After: "Explain the outage in one short paragraph; details only if I ask."
- **Evidence:** [ANT-11], T1, High

### 3. Specify narration cadence
- **Practice:** Say when to speak (before the first tool call, on key findings, on a change of direction) and ask the final message to open with the result.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API, agentic
- **Why it works:** It narrates readily. Positive examples of the desired style beat prohibitions.
- **Example:** Before: "Stop talking so much." / After: "One line before you start, one if the plan changes, then the outcome first."
- **Evidence:** [ANT-11], T1, High

### 4. Calibrate written documents
- **Practice:** Tell it to size files to the need, without filler sections or repeated summaries.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API
- **Why it works:** Files it writes often run longer than on prior models.
- **Example:** Before: "Write a design doc." / After: "Write a design doc as long as the decision needs; skip boilerplate and recap sections."
- **Evidence:** [ANT-11], T1, High

### 5. Constrain scope
- **Practice:** For narrow tasks, ask for exactly what was requested, routine judgment calls without asking, and better ideas as one sentence.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API
- **Why it works:** It can add steps or reinterpret the task.
- **Example:** Before: "Fix the date bug." / After: "Fix the date bug only. If you see a better design, mention it in one line and leave it."
- **Evidence:** [ANT-11], T1, High

### 6. Restrict delegation
- **Practice:** Permit subagents only for large, independent, parallel work, never to check its own work; cap counts in the harness.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API
- **Why it works:** Delegation multiplies cost and time on small tasks.
- **Example:** Before: "Use subagents as needed." / After: "Work directly unless there are three or more independent modules to search."
- **Evidence:** [ANT-11], T1, High

### 7. Limit correction narration
- **Practice:** Ask it to mention corrections only when they change the user's code, conclusion or decision.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API, user-facing
- **Why it works:** It narrates its own corrections more than prior models.
- **Example:** Before: "(no rule)" / After: "Correct an earlier statement only if it affects my decision, in one sentence."
- **Evidence:** [ANT-11], T1, High

### 8. Give the full specification at the start
- **Practice:** Provide the whole task up front and let it run.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API, coding
- **Why it works:** It performs best on complete specifications and finishes without stubs.
- **Example:** Before: "Start on the importer; more later." / After: "Build the CSV importer: formats, validation rules, error output and tests are listed below."
- **Evidence:** [ANT-11], T1, High

### 9. Ask reviewers to report everything
- **Practice:** In review prompts, request all findings and filter in a second pass.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API, code review
- **Why it works:** It follows be-conservative rules literally and reports less.
- **Example:** Before: "Only report serious bugs." / After: "List every suspected bug with severity and confidence; I will filter."
- **Evidence:** [ANT-11], T1, High

### 10. Prefer low effort over disabled thinking
- **Practice:** If you must disable thinking, allow a short sentence before tool calls, say what to do when no tool fits, and ban internal tags generically. Remove no-thinking rules and do not name thinking tags.
- **Applies to:** Claude Opus 5 (`claude-opus-5`), API, thinking disabled
- **Why it works:** Prevents tool calls written as text and leaked tags; thinking at low effort usually performs better at similar cost.
- **Example:** Before: "Do not think. Never output thinking tags." / After: "You may write one sentence before a tool call. If no tool fits, say so. Output no internal markup."
- **Evidence:** [ANT-11] [ANT-44], T1, High

## Known failure modes

- Long replies, long files, scope growth, over-delegation. [ANT-11]
- With thinking disabled: tool calls emitted as text, internal tags in output. [ANT-11]
- Requests for written-out reasoning may be refused as `reasoning_extraction`. [ANT-11]

## Changes from the previous version

- Previous version: Claude Opus 4.8. Thinking is now on by default. [ANT-45]
- Longer default replies, more delegation, self-verification without prompting. [ANT-11]
- Better code-review precision and recall, holding at lower effort. [ANT-11]
- Running an audit over Opus 4.8 prompts made Opus 5 cheaper and more accurate in Anthropic's support-desk evaluation. [ANT-57]
