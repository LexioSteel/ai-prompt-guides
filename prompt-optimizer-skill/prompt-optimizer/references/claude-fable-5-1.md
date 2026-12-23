# Claude Fable 5.1: prompting and settings guide

Use when the target is Claude Fable 5.1 (`claude-fable-5-1`) or Claude Mythos 5.1 (`claude-mythos-5-1`): long autonomous work with clear goals, coding, research, and vision with tools. Fable 5.2 is newer and cheaper. Combine with `claude-general.md`.

## Contents

- Fable 5.1 settings
- Fable 5.1 writing rules
- Fable 5.1: what tends to go wrong
- Moving a prompt to Fable 5.1

## Fable 5.1 settings

- **Effort:** `low` to `max`, default `high`. `medium` roughly matches Fable 5. Thinking is always on.
- **Remove, because they return an error:** disabled thinking, `budget_tokens`, forced `tool_choice`, a prefilled reply, sampling values.
- **JSON:** structured outputs.
- **Context:** 1M tokens in, 128K out.

## Fable 5.1 writing rules

### Fable 5.1: Sweep every effort level
- **Do:** Test low to max; include low against smaller models at higher effort.
- **Because:** Low is often competitive on cost per task while scoring higher.
- **Before:** "(effort: high everywhere)"
- **After:** "(effort: low) for lookups, (effort: high) for the refactor"

### Fable 5.1: Remove narration suppressors
- **Do:** Delete hold-findings lines, set `display: "updates"` (beta), then ask for an opening line and self-contained recap. Say so if your UI hides tool output.
- **Because:** It writes fewer updates than Fable 5 and may print output users cannot see.
- **Before:** "Hold all findings until the end."
- **After:** "Tell me what you are starting, and end with a recap. I cannot see command output, so quote what matters."

### Fable 5.1: Nudge batching each turn
- **Do:** After each round of tool results, append a turn-scoped system message (beta) asking it to list needs privately and request all independent items together. Leave old copies in place.
- **When:** Coding and computer-use loops
- **Because:** It otherwise issues implied calls one per turn, adding round trips.
- **Before:** "Read the config."
- **After:** "List what you need next, then fetch everything independent in a single response."

### Fable 5.1: Keep history append-only
- **Do:** Return assistant turns exactly as received; send new instructions as messages, never as edits to system, tools or old turns.
- **Because:** Edits invalidate thinking blocks and the cache, and can return 400.
- **Before:** "(rewrite system prompt mid-session)"
- **After:** "(append a system message with the new rule)"

### Fable 5.1: Define and ban mannered prose
- **Do:** In a user message, preferably, describe the ornate style to avoid and ask for literal wording.
- **Because:** Its prose can be dense and metaphorical.
- **Before:** "Write better."
- **After:** "Use literal phrasing. No metaphors where a plain phrase exists; short paragraphs."

### Fable 5.1: Replace anti-formatting rules
- **Do:** Remove them, or say when lists are right.
- **When:** Chat
- **Because:** It already under-formats.
- **Before:** "Never use bullets."
- **After:** "Use a list when there are several parallel items; otherwise prose."

### Fable 5.1: Show one correct quoting example
- **Do:** Add one full example: request, ideal answer with paraphrase and one short marked quote, and a line on why it is right.
- **When:** Summarizing sources
- **Because:** It can reproduce source text without quotation marks.
- **Before:** "Don't plagiarize."
- **After:** "<example>request, model answer paraphrasing both reports with one marked phrase, reason it is correct</example>"

### Fable 5.1: Declare autonomy and scope
- **Do:** Say no one can answer mid-task, reversible steps need no permission, and any promise in the last paragraph should be done now; add that the request is the full scope and extras are suggestions.
- **When:** Unattended
- **Because:** It may announce or ask instead of acting. The statement that nobody is watching carries much of the effect.
- **Before:** "Work independently."
- **After:** "I am offline until morning. Do all reversible steps without asking; if your last paragraph promises work, do it first. Suggest extras, do not build them."

### Fable 5.1: List what compaction must keep
- **Do:** In a client-side summary prompt, require problems and fixes, options rejected and why, exact constraints, current state, open items, and exact names and numbers; keep user words closer than its own.
- **Because:** It responds well to explicit retention lists.
- **Before:** "Summarize so far."
- **After:** "Summarize: decisions and constraints verbatim, what failed, what is done, what is open, all names and figures exactly."

### Fable 5.1: Limit extras and test files
- **Do:** Say to report nearby bugs rather than fix them, state assumptions, and commit tests only where the repository already does.
- **When:** Coding
- **Because:** Cuts unrequested additions without hurting success.
- **Before:** "Add the feature with tests."
- **After:** "Add the feature. Report other bugs you see. One test per behavior, matching neighboring files."

### Fable 5.1: Prompt search at low effort
- **Do:** Say that recognizing a name is not knowing its current state, and to search it as written; or raise effort for that turn.
- **When:** Low effort
- **Because:** It answers from memory more often at low.
- **Before:** "Tell me about ToolX."
- **After:** "Search 'ToolX' exactly as written before answering, even if it sounds familiar."

### Fable 5.1: Phrase code checks to avoid false positives
- **Do:** Ask whether there are bugs rather than whether it compiles; supply docs for rare languages; strip base64 from tool output.
- **Because:** These situations raise classifier false positives.
- **Before:** "Does this compile without errors?"
- **After:** "Are there any bugs in this program?"

### Fable 5.1: Ask for surgical edits
- **Do:** Say to minimize tokens by editing in place when the result is the same.
- **When:** File editing
- **Because:** It rewrites whole files more than Fable 5.
- **Before:** "Update the README."
- **After:** "Change only the install section of the README, in place."

### Fable 5.1: Prevent double drafting
- **Do:** Run long deliverables at high. At xhigh or max, tell it the total token limit and to plan in thinking but write the text once.
- **Because:** It may draft everything in thinking and again in the reply.
- **Before:** "(effort: max) Write the handbook."
- **After:** "Thinking and reply share about 64,000 tokens. Settle the outline first, then write the handbook once."

### Fable 5.1: Do not block the lead agent
- **Do:** Make subagent launch return at once, deliver results in later user messages, and give a separate wait tool.
- **When:** Multi-agent
- **Because:** Work finishes sooner at similar quality and cost.
- **Before:** "run_agent (blocks until finished)"
- **After:** "run_agent (returns an ID); wait_agent(ID)"

### Fable 5.1: Give vision a crop tool
- **Do:** Provide a container with image libraries or a crop tool.
- **Because:** It does best when it can zoom and verify.
- **Before:** "Read this chart."
- **After:** "Crop each panel, enlarge it, then read the values."

## Fable 5.1: what tends to go wrong

- Silent turns, and announcing work instead of doing it.
- Dense, metaphorical prose, and quotations without quotation marks.
- Whole files rewritten for a small edit, and extra tests.
- A request to write out its reasoning can be refused.

## Moving a prompt to Fable 5.1

- From Fable 5: prompts work unchanged, apart from forced tool choice, which is now rejected.
