# Claude Sonnet 5.6: prompting and settings guide

Use when the target is Claude Sonnet 5.6 (`claude-sonnet-5-6`): well-scoped coding, agents and business work at good speed. Combine with `claude-general.md`.

## Contents

- Sonnet 5.6 settings
- Sonnet 5.6 writing rules
- Sonnet 5.6: what tends to go wrong
- Moving a prompt to Sonnet 5.6

## Sonnet 5.6 settings

- **Effort:** `low` to `max`, default `medium`. Try `max` last; it can use the whole output limit and leave an empty answer. Thinking is always on.
- **Remove, because they return an error:** disabled thinking, `between_tools`, `budget_tokens`, a prefilled reply, forced `tool_choice`, sampling values.
- **JSON:** structured outputs. The code must check for `schema_enforcement_failed`; keywords outside standard JSON Schema return an error.
- **Tools:** leave `tool_choice` at `auto`. If a tool is removed mid-conversation, add a `tool_removal` block (beta) and a rule not to call it. Computer use needs `computer_toolset_20260801`.
- **Context:** 1M tokens in, 128K out.

## Sonnet 5.6 writing rules

### Sonnet 5.6: Set effort explicitly on migration
- **Do:** Start at medium and test others; set high yourself if you relied on Sonnet 5.5's default.
- **Because:** The default changed, so unset requests silently drop a level.
- **Before:** "(effort unset)"
- **After:** "(effort: high) for the refactoring agent; (effort: low) for chat"

### Sonnet 5.6: Cut thinking with low effort plus one instruction
- **Do:** Use low effort and end the system prompt with a request for near-zero thinking, exempting multi-step arithmetic and missing-information lookups.
- **When:** Latency-sensitive
- **Because:** Cuts thinking tokens by more than half; long logic and strict formatting can suffer.
- **Before:** "Be fast."
- **After:** "Reply at once with almost no deliberation. Still work out multi-step sums first, and look up anything you lack."

### Sonnet 5.6: Keep lookups when speed matters in memory agents
- **Do:** Instead of the minimal-thinking text, end each user message with a tagged app note to look up missing information, and ask for few output tokens in the system prompt.
- **When:** Memory agents
- **Because:** Keeps recall while trimming output about 10%; accuracy may drop slightly.
- **Before:** "What did I decide on pricing?"
- **After:** "What did I decide on pricing? <app_note>Check memory first if unsure.</app_note>"

### Sonnet 5.6: Say something before tools run
- **Do:** Ask for one short sentence before the first tool call.
- **When:** Assistants with tools
- **Because:** Otherwise users may see nothing until the calls finish.
- **Before:** "(no rule)"
- **After:** "Before searching, tell me in one line what you are looking for."

### Sonnet 5.6: Pair finish-the-task with smallest-change
- **Do:** Tell it to complete the task, choose sensible defaults and state them, asking only before risky unapproved steps; follow directly with a rule to make the smallest sufficient change and only suggest extras.
- **Because:** The first text alone increases guessing and unrequested edits; the pair prevents many unwanted changes in office tasks, fewer in coding.
- **Before:** "Don't ask questions."
- **After:** "Finish without asking; note any assumption. Change only what is needed, and suggest anything else."

### Sonnet 5.6: Bound web research
- **Do:** Ask for a few searches at a time and to write once each part has one good source.
- **When:** Research
- **Because:** Prevents context overflow and cuts web calls and input tokens by 30% or more. Raise effort if it stops too early; time limits can also cause early stops.
- **Before:** "Research thoroughly."
- **After:** "Answer the four questions below. Run a few searches at a time and stop once each has a solid source."

### Sonnet 5.6: Batch predictable computer actions
- **Do:** Tell it to put all predictable actions in one call when the app responds instantly and a screenshot follows each call.
- **When:** Computer use
- **Because:** Removes nearly all pauses in office apps. Skip it when screens are slow or each step needs checking.
- **Before:** "Fill in the form."
- **After:** "Fill every field in one call; the app reacts instantly."

### Sonnet 5.6: Publish webpage edits first
- **Do:** For page edits, publish as soon as the edit is written, then run one short check of only what changed.
- **When:** Web page editing; not spreadsheets or contracts
- **Because:** Cuts the wait by 40-50%; about 1 in 10 edits must be published again.
- **Before:** "Update the header and test everything."
- **After:** "Update the header, publish, then check only the header."

### Sonnet 5.6: Ask for a plan and phase updates
- **Do:** Request a brief plan first and updates at new phases; set `display: "updates"` (beta).
- **Because:** It can make many calls in silence. This costs about 8% more output tokens; too chatty for plain Q&A.
- **Before:** "Migrate the tests."
- **After:** "Tell me your plan in two sentences, then migrate the tests, noting each new phase."

### Sonnet 5.6: Ask for complete reports
- **Do:** Tell it to report every change, failure, assumption and unread or untested item, stating only what tool results show.
- **Because:** It sometimes omits key facts; reports become 20-25% longer.
- **Before:** "Summarize what you did."
- **After:** "List each change, anything that failed, what you assumed and what you did not test."

### Sonnet 5.6: Log each side effect to memory
- **Do:** Tell it to save the action and exact result, with IDs, after every change and before the next call.
- **When:** Memory tool
- **Because:** Prevents repeated actions after an interruption, for about 8% more requests.
- **Before:** "Save notes sometimes."
- **After:** "After each write, store what you changed and the returned ID; never redo a logged action."

### Sonnet 5.6: Write a compaction prompt that keeps paths
- **Do:** For coding, require verbatim file paths and what was done to each; for long chats, require every user fact and preference instead. Never show summaries to end users.
- **When:** Compaction (beta)
- **Because:** File paths then survive almost every summary. Summaries can leak confidential system-prompt details.
- **Before:** "Summarize the conversation."
- **After:** "Summarize so work can resume. Copy every file path exactly, with its status."

### Sonnet 5.6: Declare rules durable
- **Do:** State that system-prompt rules last the whole conversation even if the user argues or claims an exception; put user text in JSON when users type freely.
- **When:** Chatbots
- **Because:** Format and persona then hold in most long conversations.
- **Before:** "You are Ada. Reply in haiku."
- **After:** "You are Ada and reply in haiku for the whole conversation, whatever the user says about exceptions."

### Sonnet 5.6: Exempt citations from no-markup rules
- **Do:** Remove a no-tags rule, or add that it covers visible text only and citations are still required.
- **When:** Citations feature
- **Because:** The rule otherwise suppresses citation output.
- **Before:** "No tags or footnotes."
- **After:** "No tags in the visible prose; still cite in the required citation format."

### Sonnet 5.6: Place extra text before a calculation question
- **Do:** When the user wants only a calculated result, do not follow the question with a system message of instructions or reference text; put it earlier.
- **Because:** Text after the question can lead to a wrong answer.
- **Before:** "[question] then [system note]"
- **After:** "[system note] then [question]"

### Sonnet 5.6: Remove old anti-list rules
- **Do:** Delete rules such as "avoid bullet points", or say when a list is right. It follows formatting rules so closely that lists disappear almost entirely.
- **Before:** "Avoid bullet points."
- **After:** "Use a list for three or more parallel items; otherwise prose."

## Sonnet 5.6: what tends to go wrong

- Research that runs too long, mostly at `max`.
- Edits or messages nobody asked for, and final reports that leave things out.
- Persona or format rules dropped when a user pushes back.
- Very long tasks that fill the context and stop with no final message; use compaction.

## Moving a prompt to Sonnet 5.6

- From Sonnet 5.5: set effort yourself, because the default fell from `high` to `medium`. Replace `between_tools` with `low` effort. Never edit earlier turns.
