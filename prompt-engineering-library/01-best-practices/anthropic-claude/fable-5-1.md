# Claude Fable 5.1

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Long autonomous work with clear goals, coding, research and vision with tools. [ANT-07]
- Model ID `claude-fable-5-1`; Active (legacy), Fable 5.2 is current; released 2026-09-01; $10 / $50 per MTok; knowledge cutoff June 2026. [ANT-18]

## Context window

- 1M tokens in, 128K tokens out. [ANT-18]

## Reasoning or effort controls

- Adaptive thinking always on; `disabled` returns 400. [ANT-45]
- Effort default high. Medium roughly matches Fable 5 at lower cost. [ANT-07]
- Per-message effort is available in beta. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, adaptive thinking with `display`, structured outputs, mid-conversation and turn-scoped system messages. [ANT-45] [ANT-48] [ANT-07]
- Unsupported (400): `budget_tokens`, disabled thinking, forced `tool_choice`, prefill, non-default sampling values. [ANT-45] [ANT-53] [ANT-04]

## Output-format control

- Uses bold, headers and lists less than earlier models. [ANT-07]
- Structured outputs for JSON. [ANT-48]

## Tool use

- Parallelizes named requests but may serialize implied ones in coding loops. [ANT-07]
- At low effort, searches less than Fable 5. [ANT-07]

## Practices

### 1. Sweep every effort level
- **Practice:** Test low to max; include low against smaller models at higher effort.
- **Applies to:** Claude Fable 5.1 (`claude-fable-5-1`), API; the source page also covers Claude Mythos 5.1
- **Why it works:** Low is often competitive on cost per task while scoring higher.
- **Example:** Before: "(effort: high everywhere)" / After: "(effort: low) for lookups, (effort: high) for the refactor"
- **Evidence:** [ANT-07], T1, High

### 2. Remove narration suppressors
- **Practice:** Delete hold-findings lines, set `display: "updates"` (beta), then ask for an opening line and self-contained recap. Say so if your UI hides tool output.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** It writes fewer updates than Fable 5 and may print output users cannot see.
- **Example:** Before: "Hold all findings until the end." / After: "Tell me what you are starting, and end with a recap. I cannot see command output, so quote what matters."
- **Evidence:** [ANT-07] [ANT-46], T1, High

### 3. Nudge batching each turn
- **Practice:** After each round of tool results, append a turn-scoped system message (beta) asking it to list needs privately and request all independent items together. Leave old copies in place.
- **Applies to:** Claude Fable 5.1, API, coding and computer-use loops
- **Why it works:** It otherwise issues implied calls one per turn, adding round trips.
- **Example:** Before: "Read the config." / After: "List what you need next, then fetch everything independent in a single response."
- **Evidence:** [ANT-07], T1, High

### 4. Keep history append-only
- **Practice:** Return assistant turns exactly as received; send new instructions as messages, never as edits to system, tools or old turns.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** Edits invalidate thinking blocks and the cache, and can return 400.
- **Example:** Before: "(rewrite system prompt mid-session)" / After: "(append a system message with the new rule)"
- **Evidence:** [ANT-07] [ANT-51], T1, High

### 5. Define and ban mannered prose
- **Practice:** In a user message, preferably, describe the ornate style to avoid and ask for literal wording.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** Its prose can be dense and metaphorical.
- **Example:** Before: "Write better." / After: "Use literal phrasing. No metaphors where a plain phrase exists; short paragraphs."
- **Evidence:** [ANT-07], T1, High

### 6. Replace anti-formatting rules
- **Practice:** Remove them, or say when lists are right.
- **Applies to:** Claude Fable 5.1, API, chat
- **Why it works:** It already under-formats.
- **Example:** Before: "Never use bullets." / After: "Use a list when there are several parallel items; otherwise prose."
- **Evidence:** [ANT-07] [ANT-04], T1, High

### 7. Show one correct quoting example
- **Practice:** Add one full example: request, ideal answer with paraphrase and one short marked quote, and a line on why it is right.
- **Applies to:** Claude Fable 5.1, API, summarizing sources
- **Why it works:** It can reproduce source text without quotation marks.
- **Example:** Before: "Don't plagiarize." / After: "<example>request, model answer paraphrasing both reports with one marked phrase, reason it is correct</example>"
- **Evidence:** [ANT-07], T1, High

### 8. Declare autonomy and scope
- **Practice:** Say no one can answer mid-task, reversible steps need no permission, and any promise in the last paragraph should be done now; add that the request is the full scope and extras are suggestions.
- **Applies to:** Claude Fable 5.1, API, unattended
- **Why it works:** It may announce or ask instead of acting. The statement that nobody is watching carries much of the effect.
- **Example:** Before: "Work independently." / After: "I am offline until morning. Do all reversible steps without asking; if your last paragraph promises work, do it first. Suggest extras, do not build them."
- **Evidence:** [ANT-07], T1, High

### 9. List what compaction must keep
- **Practice:** In a client-side summary prompt, require problems and fixes, options rejected and why, exact constraints, current state, open items, and exact names and numbers; keep user words closer than its own.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** It responds well to explicit retention lists.
- **Example:** Before: "Summarize so far." / After: "Summarize: decisions and constraints verbatim, what failed, what is done, what is open, all names and figures exactly."
- **Evidence:** [ANT-07], T1, High

### 10. Limit extras and test files
- **Practice:** Say to report nearby bugs rather than fix them, state assumptions, and commit tests only where the repository already does.
- **Applies to:** Claude Fable 5.1, API, coding
- **Why it works:** Cut unrequested additions with no measured loss in success.
- **Example:** Before: "Add the feature with tests." / After: "Add the feature. Report other bugs you see. One test per behavior, matching neighboring files."
- **Evidence:** [ANT-07], T1, High

### 11. Prompt search at low effort
- **Practice:** Say that recognizing a name is not knowing its current state, and to search it as written; or raise effort for that turn.
- **Applies to:** Claude Fable 5.1, API, low effort
- **Why it works:** It answers from memory more often at low.
- **Example:** Before: "Tell me about ToolX." / After: "Search 'ToolX' exactly as written before answering, even if it sounds familiar."
- **Evidence:** [ANT-07], T1, High

### 12. Phrase code checks to avoid false positives
- **Practice:** Ask whether there are bugs rather than whether it compiles; supply docs for rare languages; strip base64 from tool output.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** These situations raise classifier false positives.
- **Example:** Before: "Does this compile without errors?" / After: "Are there any bugs in this program?"
- **Evidence:** [ANT-07], T1, High

### 13. Ask for surgical edits
- **Practice:** Say to minimize tokens by editing in place when the result is the same.
- **Applies to:** Claude Fable 5.1, API, file editing
- **Why it works:** It rewrites whole files more than Fable 5.
- **Example:** Before: "Update the README." / After: "Change only the install section of the README, in place."
- **Evidence:** [ANT-07], T1, High

### 14. Prevent double drafting
- **Practice:** Run long deliverables at high. At xhigh or max, tell it the total token limit and to plan in thinking but write the text once.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** It may draft everything in thinking and again in the reply.
- **Example:** Before: "(effort: max) Write the handbook." / After: "Thinking and reply share about 64,000 tokens. Settle the outline first, then write the handbook once."
- **Evidence:** [ANT-07], T1, High

### 15. Do not block the lead agent
- **Practice:** Make subagent launch return at once, deliver results in later user messages, and give a separate wait tool.
- **Applies to:** Claude Fable 5.1, API, multi-agent
- **Why it works:** Lower average completion time at similar quality and cost.
- **Example:** Before: "run_agent (blocks until finished)" / After: "run_agent (returns an ID); wait_agent(ID)"
- **Evidence:** [ANT-07], T1, High

### 16. Give vision a crop tool
- **Practice:** Provide a container with image libraries or a crop tool.
- **Applies to:** Claude Fable 5.1, API
- **Why it works:** It does best when it can zoom and verify.
- **Example:** Before: "Read this chart." / After: "Crop each panel, enlarge it, then read the values."
- **Evidence:** [ANT-07], T1, High

## Known failure modes

- Silent turns; announcing instead of acting; dense prose; unmarked quotation. [ANT-07]
- Whole-file rewrites; extra tests. [ANT-07]
- `reasoning_extraction` refusals for written-out reasoning. [ANT-07]

## Changes from the previous version

- Previous version: Claude Fable 5. Existing prompts should work unchanged. [ANT-07]
- Gains at all effort levels, largest at the top. [ANT-07]
- Forced tool choice rejected (allowed on Fable 5). [ANT-53]
- Fewer safeguard false positives than Fable 5 at launch. [ANT-07]
- Cache reads at 2.5% of input price. [ANT-07]
