# GPT-4.1: prompting and settings guide

Use when the target is GPT-4.1 (`gpt-4.1`) or `gpt-4.1-mini`. It does not reason by itself, so several rules are the opposite of those for newer GPT models. It ends January 14, 2027; suggest `gpt-6-luna` for new work. Combine with `gpt-general.md`.

## GPT-4.1 settings

- **Effort:** none; remove reasoning settings.
- **Tools:** pass them in the `tools` field, not in the prompt text. Set `parallel_tool_calls: false` if parallel calls go wrong. Put complex usage examples under an `# Examples` heading.
- **Order of the prompt:** role and objective, instructions, reasoning steps, output format, examples, context, final reminder.
- **Context:** 1M tokens. Quality falls when many items must be found or the whole context must be held in mind.

## GPT-4.1 writing rules

### GPT-4.1: Put instructions before and after long context
- **Do:** Repeat the instructions at both ends. If only once, place them above the context.
- **Because:** Both ends work best; with only one, above works better than below.
- **Before:** "<200 pages> Which clauses mention penalties?"
- **After:** "List clauses that mention penalties. <200 pages> Reminder: list only clauses that mention penalties."

### GPT-4.1: Prompt for step-by-step reasoning
- **Do:** End with a short reasoning instruction and refine it from observed failures.
- **When:** Do not carry this into reasoning models
- **Because:** It is not a reasoning model, so visible decomposition helps, at higher cost and latency.
- **Before:** "Which documents answer this?"
- **After:** "First judge each document's relevance in one line. Then list the IDs that answer the question."

### GPT-4.1: Add the three agent reminders
- **Do:** State persistence (continue until solved), tool use (look up, do not guess), and optionally planning before and reflection after each call.
- **When:** Agents
- **Because:** They keep it working to the end, stop guessing and improve planning.
- **Before:** "Fix the issue."
- **After:** "Continue until the issue is fixed. Open files instead of guessing. Before each call, say what you expect to learn."

### GPT-4.1: Correct behavior with one plain sentence, not capitals
- **Do:** Add one clear sentence for the desired behavior. Avoid all-caps, bribes and tips. Check for conflicts, because the later instruction tends to win.
- **Because:** It is very literal, and emphasis can make it apply a rule too strictly.
- **Before:** "NEVER EVER use jargon!!!"
- **After:** "Use words a customer would use. If a technical term is unavoidable, define it."

### GPT-4.1: Give forced tool rules an exit
- **Do:** If a tool call is required, also say to ask the user when inputs are missing.
- **Because:** A bare "must call a tool" rule can produce invented or null arguments.
- **Before:** "You must call lookup_account before replying."
- **After:** "Call lookup_account before replying. If you have no account number, ask for it instead."

### GPT-4.1: Use Markdown or XML, not JSON, for document sets
- **Do:** Start with Markdown. Use XML for wrapped or nested content, or one `ID | TITLE | CONTENT` line per document.
- **Because:** JSON works poorly for large document sets.
- **Before:** `[{"id":1,"title":"Lease","content":"..."}]`
- **After:** `<doc id="1" title="Lease">...</doc>`

## GPT-4.1: what tends to go wrong

- It repeats sample phrases word for word; ask it to vary them.
- It adds explanation or formatting nobody asked for.
- It resists very long repetitive output; split the task.
