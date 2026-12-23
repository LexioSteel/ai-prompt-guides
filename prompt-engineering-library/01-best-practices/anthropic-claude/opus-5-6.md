# Claude Opus 5.6

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Long-running agentic coding and knowledge work; Anthropic's recommended starting model for most workloads. [ANT-20] [ANT-03]
- Model ID `claude-opus-5-6`; Active (latest); released 2026-12-21; $4 / $20 per MTok input/output; reliable knowledge cutoff October 2026. [ANT-20]
- Requires 30-day data retention unless the organization is eligible for zero data retention; otherwise a 400 error on the Claude API. [ANT-20] [ANT-34]

## Context window

- 1M tokens in, 128K tokens out. [ANT-20]
- 1M tokens is roughly 555k words on the tokenizer used since Opus 4.7. [ANT-20]
- The 300k batch-output beta header has no effect on this model. [ANT-34]

## Reasoning or effort controls

- Adaptive thinking is always on; `disabled` returns 400. [ANT-45]
- `output_config.effort`: low, medium (default), high, xhigh, max. [ANT-41]
- Per-message effort (beta) changes the level mid-conversation without losing the cache. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, `thinking: {type: "adaptive"}` with `display`, structured outputs, strict tools, mid-conversation system messages. [ANT-45] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, disabled thinking, prefilled last assistant turn, forced `tool_choice` (`any` or `tool`), non-default sampling values. API version 2026-10-21 rejects `temperature`, `top_p` and `top_k` entirely. [ANT-38] [ANT-45] [ANT-02]
- `max_tokens`: 128,000 with streaming for agentic coding, because thinking counts toward it. [ANT-09]

## Output-format control

- Use `output_config.format` for JSON. Check for the `schema_enforcement_failed` stop reason before parsing; most non-JSON-Schema keywords such as `nullable` return 400. [ANT-34]
- Default writing is more concise than Opus 5.5. [ANT-09]

## Tool use

- Leave `tool_choice` at `auto` and direct the tool in the prompt, since forcing is rejected. [ANT-53] [ANT-38]
- More likely than Opus 5.5 to mix server and client tool calls in one response, so check your tool loop. [ANT-34]
- Context editing clears tool results with no prior warning to the model, so have the agent save what it needs. [ANT-34]
- Computer use needs the `computer_toolset_20260801` toolset. [ANT-34]

## Practices

### 1. Start at medium and sweep
- **Practice:** Set effort to medium explicitly, then test other levels, including low, on your own tasks. Do not carry over an Opus 5.5 setting unexamined.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** A level name does not mean the same amount of thinking on each model.
- **Example:** Before: "Think extremely hard about this." / After: "(effort: medium) Fix the failing import test and explain the cause."
- **Evidence:** [ANT-09], T1, High

### 2. Change old prompts only on evidence
- **Practice:** Keep Opus 5.5 prompts as they are and add a fix only for a behavior you have actually observed.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** Each fix has a measured cost or side effect, so blanket additions make things worse.
- **Example:** Before: "(paste every suggested snippet into the system prompt)" / After: "(run evals; add only the word-limit rule, because replies ran over)"
- **Evidence:** [ANT-09], T1, High

### 3. Bound research
- **Practice:** For non-coding search or document work, open the system prompt with: narrow queries, print only the needed lines, widen only if the first look fails, and put every useful finding in the answer.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API, non-coding
- **Why it works:** The model can read more than the task needs. Tested cost reduction was 10-33%, with slightly lower web-research scores; not recommended for coding.
- **Example:** Before: "Research our refund policy." / After: "Research our refund policy. Search narrowly, read only the relevant section, broaden only if that fails, and report everything relevant you found."
- **Evidence:** [ANT-09], T1, High

### 4. Ask for the plan first
- **Practice:** Ask for a one- or two-sentence plan before the first tool call and short updates alongside later calls when the work changes phase. Set `display: "updates"` (beta) so longer updates are visible.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API, agentic coding
- **Why it works:** It may start calling tools silently. The instruction made plans reliable for about 10% more output tokens.
- **Example:** Before: "Refactor the billing module." / After: "Refactor the billing module. First tell me your approach in two sentences; then note each new phase as you begin it."
- **Evidence:** [ANT-09] [ANT-46], T1, High

### 5. Define when to stop and ask
- **Practice:** At the end of the system prompt, say that warnings from notes or other agents are to be checked rather than obeyed, that small side effects are reported rather than blocking, and which actions always need approval.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API, agentic
- **Why it works:** The model can be over-cautious. The fix also made it slightly less obedient to some other rules, so enforce hard limits in code.
- **Example:** Before: "Be careful with everything." / After: "Finish the migration. Mention minor side effects in the report. Stop for approval only before touching production data."
- **Evidence:** [ANT-09], T1, High

### 6. Speed up slow commands with a reminder
- **Practice:** When a command exceeds about 15 seconds, append a mid-conversation system message asking for parallel, shorter test runs without skipping checks; at most once a minute, and leave it in history.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API, coding agents
- **Why it works:** Cut average time about 15%, against about 8% when the same text sat in the system prompt.
- **Example:** Before: "Run tests faster." / After: "That command was slow. Split independent suites and run them in one parallel call; keep every check you would normally run."
- **Evidence:** [ANT-09] [ANT-52], T1, High

### 7. Cache for an hour when commands are long
- **Practice:** Use the 1-hour cache duration if commands outlast the 5-minute default.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** The cache otherwise expires mid-command; tested saving was 20-25% on such tasks.
- **Example:** Before: "cache_control with the default lifetime during 8-minute builds" / After: "cache_control with a 1h lifetime during 8-minute builds"
- **Evidence:** [ANT-09] [ANT-49], T1, High

### 8. Leave room for compaction
- **Practice:** Set `max_tokens` to at least 16,000 for compaction, or at least 64,000 with streaming at xhigh or max.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** Its summaries are longer than Opus 5.5's; at 4,096 the summary was often missing.
- **Example:** Before: "max_tokens: 4096 on a compacting request" / After: "max_tokens: 16000 on a compacting request"
- **Evidence:** [ANT-09], T1, High

### 9. Ask for full detail where omission is costly
- **Practice:** For legal or record-type work, say that no length target applies, that nothing may be dropped, and that the reader will not check the sources.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** Default concision is occasionally too terse. This adds 25-35% length and 15-25% cost, so do not make it a default.
- **Example:** Before: "Review this contract." / After: "Review this contract. Your memo is the only record the partner will read: cover every risk clause, tightly worded, with a short summary on top."
- **Evidence:** [ANT-09], T1, High

### 10. Delete compression-style rules
- **Practice:** Remove old rules that tell the model to drop grammar or write in fragments.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** They make its already concise prose hard to follow.
- **Example:** Before: "Omit articles. Fragments only." / After: "Write short, complete sentences."
- **Evidence:** [ANT-09], T1, High

### 11. Aim below strict length limits
- **Practice:** If a limit is strict, tell the model to target roughly 70% of it, or just under it when editing the user's own text or filling a form.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** It underestimates its own length; tested replies then nearly always complied.
- **Example:** Before: "Maximum 200 words." / After: "Hard limit 200 words, so aim for about 140."
- **Evidence:** [ANT-09], T1, High

### 12. Require worked arithmetic for number-only answers
- **Practice:** Tell the model to calculate stepwise in thinking or with a tool before giving a bare number.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API, low or medium effort
- **Why it works:** It occasionally skips steps when only a number is requested.
- **Example:** Before: "Total cost? Number only." / After: "Work out the total in your thinking or with code, then reply with the number only."
- **Evidence:** [ANT-09], T1, High

### 13. Keep blocks inside their bullets
- **Practice:** Tell the model to indent a quote or code block beneath the bullet it belongs to.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** Unindented blocks split the list, mostly when messages go through a tool.
- **Example:** Before: "List each fix with its code." / After: "List each fix; indent its code block under the bullet."
- **Evidence:** [ANT-09], T1, High

### 14. Ask for visual polish in the user turn
- **Practice:** For pages, artifacts or illustrations, put a plain request for a better-looking result in the user message.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** It keeps visuals simple by default. Even a minimal nudge helped, for 15-40% more output tokens and longer waits.
- **Example:** Before: "Build a landing page." / After: "Build a landing page, and put real effort into making it look polished."
- **Evidence:** [ANT-09], T1, High

### 15. Say who does the work in estimates
- **Practice:** State whether people or the model will do the work when asking for a time estimate.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** Estimates usually assume the model is the worker.
- **Example:** Before: "How long will this take?" / After: "How long will this take a team of two engineers?"
- **Evidence:** [ANT-09] [ANT-34], T1, High

### 16. Introduce text sent after tool results
- **Practice:** When a system message follows tool results, open it with a line saying who sent it and when: your application or the user.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API, agent harness
- **Why it works:** Without an opening line the model may ignore the message, such as a decision or handoff note.
- **Example:** Before: "system: Use the EU region." / After: "system: The user sent this message during your work: use the EU region."
- **Evidence:** [ANT-52], T1, High

### 17. Explain a classifier stop neutrally
- **Practice:** If you continue after a refusal, add a user-message note saying a safety check stopped the reply, the content must not be recreated, and no reason should be guessed. Return error results for tool calls that did not run.
- **Applies to:** Claude Opus 5.6 (`claude-opus-5-6`), API
- **Why it works:** Otherwise the model may tell users the refusal was a mistake.
- **Example:** Before: "Why did you stop? Continue." / After: "An automated check stopped your last reply. Do not recreate it; tell the user that and carry on with the other parts."
- **Evidence:** [ANT-09], T1, High

## Known failure modes

- Over-reading in research; silent starts; unnecessary check-ins; slow test runs. [ANT-09]
- Missing compaction summaries at low `max_tokens`. [ANT-09]
- May ignore a system message placed after tool results unless it opens with an introductory line. [ANT-09] [ANT-52]
- Refusals by category: `bio`, `cyber`, `cryptanalysis`, `frontier_llm`, `reasoning_extraction`. Prompts that ask it to write out its reasoning can trigger the last one; use `display: "summarized"` instead. [ANT-09]
- Editing the system prompt, tools or earlier turns while returning thinking blocks fails with 400 by default. [ANT-34] [ANT-51]

## Changes from the previous version

- Previous version: Claude Opus 5.5. Same thinking, effort and tool-choice settings, same prices. [ANT-34] [ANT-20] [ANT-21]
- New: 30-day retention requirement, default 400 on edited history, structured outputs that can stop unmatched, stricter schema keywords. [ANT-34]
- Behavior: reads more, writes more concisely, starts tools before stating a plan, longer compaction summaries. [ANT-34] [ANT-09]
- Thinking summaries arrive after the reasoning ends rather than streaming during it. [ANT-34]
- Thinking blocks do not carry over to other models. [ANT-34]
