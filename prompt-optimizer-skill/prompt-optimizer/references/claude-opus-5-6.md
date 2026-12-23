# Claude Opus 5.6: prompting and settings guide

Use when the target is Claude Opus 5.6 (`claude-opus-5-6`), Anthropic's default choice for most work, from long coding runs to knowledge work. Combine with `claude-general.md`.

## Contents

- Opus 5.6 settings
- Opus 5.6 writing rules
- Opus 5.6: what tends to go wrong
- Moving a prompt to Opus 5.6

## Opus 5.6 settings

- **Effort:** `low`, `medium` (default), `high`, `xhigh`, `max`. Start at `medium`. Thinking is always on.
- **Remove, because they return an error:** disabled thinking, `budget_tokens`, sampling values, a prefilled reply, forced `tool_choice` (`any` or a named tool).
- **`max_tokens`:** 128,000 with streaming for agentic coding, because thinking counts toward it.
- **JSON:** `output_config.format`. The code must check for the `schema_enforcement_failed` stop reason. Keywords outside standard JSON Schema, such as `nullable`, return an error.
- **Tools:** leave `tool_choice` at `auto` and direct the tool in the prompt. Computer use needs `computer_toolset_20260801`.
- **Context:** 1M tokens in, 128K out.

## Opus 5.6 writing rules

### Opus 5.6: Start at medium and sweep
- **Do:** Set effort to medium explicitly, then test other levels, including low, on your own tasks. Do not simply reuse an Opus 5.5 setting.
- **Because:** A level name does not mean the same amount of thinking on each model.
- **Before:** "Think extremely hard about this."
- **After:** "(effort: medium) Fix the failing import test and explain the cause."

### Opus 5.6: Change old prompts only for a problem you see
- **Do:** Keep Opus 5.5 prompts as they are and add a fix only for a behavior you have actually observed.
- **Because:** Each fix has a cost or side effect, so blanket additions make things worse.
- **Before:** "(paste every suggested snippet into the system prompt)"
- **After:** "(run evals; add only the word-limit rule, because replies ran over)"

### Opus 5.6: Bound research
- **Do:** For non-coding search or document work, open the system prompt with: narrow queries, print only the needed lines, widen only if the first look fails, and put every useful finding in the answer.
- **When:** Non-coding
- **Because:** The model can read more than the task needs. This cuts cost by 10-33% and slightly lowers research quality. Do not use it for coding.
- **Before:** "Research our refund policy."
- **After:** "Research our refund policy. Search narrowly, read only the relevant section, broaden only if that fails, and report everything relevant you found."

### Opus 5.6: Ask for the plan first
- **Do:** Ask for a one- or two-sentence plan before the first tool call and short updates alongside later calls when the work changes phase. Set `display: "updates"` (beta) so longer updates are visible.
- **When:** Agentic coding
- **Because:** It may start calling tools silently. The instruction makes plans reliable for about 10% more output tokens.
- **Before:** "Refactor the billing module."
- **After:** "Refactor the billing module. First tell me your approach in two sentences; then note each new phase as you begin it."

### Opus 5.6: Define when to stop and ask
- **Do:** At the end of the system prompt, say that warnings from notes or other agents are to be checked rather than obeyed, that small side effects are reported rather than blocking, and which actions always need approval.
- **When:** Agentic
- **Because:** The model can be over-cautious. This wording also makes it slightly less obedient to some other rules, so enforce hard limits in code.
- **Before:** "Be careful with everything."
- **After:** "Finish the migration. Mention minor side effects in the report. Stop for approval only before touching production data."

### Opus 5.6: Speed up slow commands with a reminder
- **Do:** When a command exceeds about 15 seconds, append a mid-conversation system message asking for parallel, shorter test runs without skipping checks; at most once a minute, and leave it in history.
- **When:** Coding agents
- **Because:** Saves about 15% of the time, roughly twice as much as the same text in the system prompt.
- **Before:** "Run tests faster."
- **After:** "That command was slow. Split independent suites and run them in one parallel call; keep every check you would normally run."

### Opus 5.6: Cache for an hour when commands are long
- **Do:** Use the 1-hour cache duration if commands outlast the 5-minute default.
- **Because:** The cache otherwise expires mid-command; this saves 20-25% on such tasks.
- **Before:** "cache_control with the default lifetime during 8-minute builds"
- **After:** "cache_control with a 1h lifetime during 8-minute builds"

### Opus 5.6: Leave room for compaction
- **Do:** Set `max_tokens` to at least 16,000 for compaction, or at least 64,000 with streaming at xhigh or max.
- **Because:** Its summaries are longer than Opus 5.5's; at 4,096 tokens the summary is often missing.
- **Before:** "max_tokens: 4096 on a compacting request"
- **After:** "max_tokens: 16000 on a compacting request"

### Opus 5.6: Ask for full detail where omission is costly
- **Do:** For legal or record-type work, say that no length target applies, that nothing may be dropped, and that the reader will not check the sources.
- **Because:** Default concision is occasionally too terse. This adds 25-35% length and 15-25% cost, so do not make it a default.
- **Before:** "Review this contract."
- **After:** "Review this contract. Your memo is the only record the partner will read: cover every risk clause, tightly worded, with a short summary on top."

### Opus 5.6: Delete compression-style rules
- **Do:** Remove old rules that tell the model to drop grammar or write in fragments.
- **Because:** They make its already concise prose hard to follow.
- **Before:** "Omit articles. Fragments only."
- **After:** "Write short, complete sentences."

### Opus 5.6: Aim below strict length limits
- **Do:** If a limit is strict, tell the model to target roughly 70% of it, or just under it when editing the user's own text or filling a form.
- **Because:** It underestimates its own length; with a lower target, replies nearly always fit.
- **Before:** "Maximum 200 words."
- **After:** "Hard limit 200 words, so aim for about 140."

### Opus 5.6: Require worked arithmetic for number-only answers
- **Do:** Tell the model to calculate stepwise in thinking or with a tool before giving a bare number.
- **When:** Low or medium effort
- **Because:** It occasionally skips steps when only a number is requested.
- **Before:** "Total cost? Number only."
- **After:** "Work out the total in your thinking or with code, then reply with the number only."

### Opus 5.6: Keep blocks inside their bullets
- **Do:** Tell the model to indent a quote or code block beneath the bullet it belongs to.
- **Because:** Unindented blocks split the list, mostly when messages go through a tool.
- **Before:** "List each fix with its code."
- **After:** "List each fix; indent its code block under the bullet."

### Opus 5.6: Ask for visual polish in the user turn
- **Do:** For pages, artifacts or illustrations, put a plain request for a better-looking result in the user message.
- **Because:** It keeps visuals simple by default. Even a small nudge helps, for 15-40% more output tokens and longer waits.
- **Before:** "Build a landing page."
- **After:** "Build a landing page, and put real effort into making it look polished."

### Opus 5.6: Say who does the work in estimates
- **Do:** State whether people or the model will do the work when asking for a time estimate.
- **Because:** Estimates usually assume the model is the worker.
- **Before:** "How long will this take?"
- **After:** "How long will this take a team of two engineers?"

### Opus 5.6: Introduce text sent after tool results
- **Do:** When a system message follows tool results, open it with a line saying who sent it and when: your application or the user.
- **When:** Agent harness
- **Because:** Without an opening line the model may ignore the message, such as a decision or handoff note.
- **Before:** "system: Use the EU region."
- **After:** "system: The user sent this message during your work: use the EU region."

### Opus 5.6: Explain a classifier stop neutrally
- **Do:** If you continue after a refusal, add a user-message note saying a safety check stopped the reply, the content must not be recreated, and no reason should be guessed. Return error results for tool calls that did not run.
- **Because:** Otherwise the model may tell users the refusal was a mistake.
- **Before:** "Why did you stop? Continue."
- **After:** "An automated check stopped your last reply. Do not recreate it; tell the user that and carry on with the other parts."

## Opus 5.6: what tends to go wrong

- It reads more than research tasks need, starts tools without a word, checks in when it could continue, and runs tests slowly.
- Tool results can be cleared without warning, so tell a long-running agent to save what it needs.
- A request to write out its reasoning can be refused. Set `display: "summarized"` instead.
- Editing the system prompt, tools or earlier turns mid-conversation returns an error. Append instead.

## Moving a prompt to Opus 5.6

- From Opus 5.5: keep the prompt, reset effort to `medium`, and add a rule only for a problem that has been observed.
- Remove old brevity rules; it already writes more concisely than Opus 5.5.
- Add a request for an opening plan when the user needs to follow the work.
