# Anthropic Claude: overview and provider-wide practices

Last verified: 2026-12-23

Audience: people who already use Claude and want current official guidance without reading every page. Source IDs resolve in [sources.csv](../../sources.csv). All examples were written for this library.

## Current models

Start with Claude Opus 5.6 for most work. Move up to Claude Fable 5.2 if Opus at xhigh or max still falls short, down to Claude Sonnet 5.6 for well-scoped tasks, or to Claude Haiku 5.5 for high volume and low latency. [ANT-03]

| Model | API ID | Status | Retires not sooner than | Own file |
| --- | --- | --- | --- | --- |
| Claude Fable 5.2 | `claude-fable-5-2` | Active (latest) | 2027-11-09 | [fable-5-2.md](fable-5-2.md) |
| Claude Fable 5.1 | `claude-fable-5-1` | Active (legacy) | 2027-09-01 | [fable-5-1.md](fable-5-1.md) |
| Claude Fable 5 | `claude-fable-5` | Active (legacy) | 2027-06-09 | [fable-5.md](fable-5.md) |
| Claude Opus 5.6 | `claude-opus-5-6` | Active (latest) | 2027-12-21 | [opus-5-6.md](opus-5-6.md) |
| Claude Opus 5.5 | `claude-opus-5-5` | Active (legacy) | 2027-09-22 | [opus-5-5.md](opus-5-5.md) |
| Claude Opus 5 | `claude-opus-5` | Active (legacy) | 2027-07-24 | [opus-5.md](opus-5.md) |
| Claude Opus 4.8 | `claude-opus-4-8` | Active (legacy) | 2027-05-28 | [opus-4-8.md](opus-4-8.md) |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | Active (latest) | 2027-12-21 | [sonnet-5-6.md](sonnet-5-6.md) |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | Active (legacy) | 2027-09-28 | [sonnet-5-5.md](sonnet-5-5.md) |
| Claude Sonnet 5 | `claude-sonnet-5` | Active (legacy) | 2027-06-30 | [sonnet-5.md](sonnet-5.md) |
| Claude Haiku 5.5 | `claude-haiku-5-5` | Active (latest) | 2027-10-07 | [haiku-5-5.md](haiku-5-5.md) |
| Claude Mythos 5.2 / 5.1 / 5 | `claude-mythos-5-2`, `claude-mythos-5-1`, `claude-mythos-5` | Active, verified organizations only | 2027-11-09 / 2027-09-01 / 2027-06-09 | No: shares the matching Fable prompting page |
| Claude Opus 4.7 | `claude-opus-4-7` | Active (legacy) | 2027-04-16 | No: no dedicated prompting page |
| Claude Opus 4.6 | `claude-opus-4-6` | Active (legacy) | 2027-02-05 | No: covered only by the general page |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Active (legacy) | 2027-02-17 | No: covered only by the general page |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Active (legacy) | 2026-10-15 (passed; no end date announced) | No: covered only by the general page |
| Claude Opus 4.5 | `claude-opus-4-5-20251101` | Deprecated 2026-11-23 | Retires 2027-01-22 | No: deprecated |
| Claude Mythos Preview | `claude-mythos-preview` | Deprecated 2026-06-09 | To be announced | No: deprecated |
| Claude Sonnet 4.5 | `claude-sonnet-4-5-20250929` | Retired 2026-11-30 (still on Amazon Bedrock runtime) | n/a | No: retired |

**Claude Haiku 4.5:** no retirement date exists. Anthropic lists it as active, and "not sooner than October 15, 2026" is the earliest possible date, not the end. [ANT-02] Amazon Bedrock also lists it as active, with no end date and a promised legacy period of at least six months. [ANT-69] (T4) Some trackers misread the date as a retirement. For new work, use `claude-haiku-5-5`.

Sources: [ANT-01] [ANT-02]. "Legacy" means still offered but superseded; it is not the same as deprecated. All active models have a 1M-token context and 128K output, except Haiku 4.5 (200K / 64K). [ANT-01] [ANT-28] Opus 4.5 is also 200K / 64K. [ANT-31]

### Controls at a glance

| Model | Default effort (API) | Thinking can be turned off | Forced `tool_choice` | Per-message effort (beta) | Mid-conversation system message |
| --- | --- | --- | --- | --- | --- |
| Fable 5.2 | high | No | 400 | Yes | Yes |
| Fable 5.1 | high | No | 400 | Yes | Yes |
| Fable 5 | high | No | Allowed | No | Yes |
| Opus 5.6 | medium | No | 400 | Yes | Yes |
| Opus 5.5 | medium | No | 400 | Yes | Yes |
| Opus 5 | high | At high or below | Allowed | Yes | Yes |
| Opus 4.8 | high | Yes (off by default) | Allowed | No | Yes |
| Sonnet 5.6 | medium | No | 400 | Yes | Yes |
| Sonnet 5.5 | high | Only `between_tools`, at high or below | 400 | Yes | Yes |
| Sonnet 5 | high | Yes | Allowed | No | No |
| Haiku 5.5 | medium | At high or below | Allowed | Yes | Yes |

Sources: effort [ANT-41], thinking [ANT-45] [ANT-44] [ANT-14], tool choice [ANT-53], per-message effort [ANT-42], system messages [ANT-52]. Claude Code defaults differ: medium on Fable 5.2, Opus 5.5+, Sonnet 5.5+ and Haiku 5.5; xhigh on Opus 4.7; high elsewhere. [ANT-62]

`budget_tokens` returns 400 on Claude 4.7 and later, is deprecated on Opus 4.6 and Sonnet 4.6, and is the only thinking mode on Opus 4.5 and Haiku 4.5. [ANT-45] [ANT-47]

## Provider-wide practices

### 1. Be explicit and testable
- **Practice:** State the task, output format, constraints and what finished means. Number the steps only when order or completeness matters. Check it by asking whether a colleague without context could follow it.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Current models follow what is written and do not reliably infer unstated extras.
- **Example:** Before: "Make a dashboard." / After: "Build a sales dashboard with a date filter, a revenue trend and a top-10 table. Include empty and error states."
- **Evidence:** [ANT-04] [ANT-60], T1, High

### 2. Give the reason behind a rule
- **Practice:** Add the purpose or audience to any instruction whose intent is not obvious.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** The model generalizes from the explanation to cases you did not list.
- **Example:** Before: "No abbreviations." / After: "Readers are new hires, so write abbreviations out in full."
- **Evidence:** [ANT-04] [ANT-08], T1, High

### 3. Set a role in the system prompt
- **Practice:** Add one sentence naming the role and domain. Keep detailed task rules separate.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API
- **Why it works:** Focuses behavior and tone; one sentence already helps.
- **Example:** Before: "(no system prompt)" / After: "You are a tax analyst reviewing filings for small retailers."
- **Evidence:** [ANT-04] [ANT-55], T1, High

### 4. Separate parts with XML tags
- **Practice:** Wrap instructions, context, examples and inputs in consistent, descriptive tags; nest them where the content has a hierarchy.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Removes ambiguity about what is instruction and what is data. No tag name is specially required; the context-engineering post accepts Markdown headers too.
- **Example:** Before: "Summarize this: [text] in French" / After: "<task>Summarize in French.</task><report>...</report>"
- **Evidence:** [ANT-04] [ANT-58], T1, High

### 5. Use three to five examples
- **Practice:** Provide 3-5 relevant, varied examples in `<example>` tags inside `<examples>`. Prefer canonical cases over a long list of edge cases.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Examples are among the most reliable ways to set format, tone and structure.
- **Example:** Before: "Classify tickets like we usually do." / After: "<examples><example>'Card declined' -> billing</example> ...two to four more... </examples>"
- **Evidence:** [ANT-04] [ANT-55] [ANT-58], T1, High

### 6. Put long data first, the question last
- **Practice:** For inputs over about 20,000 tokens, place documents at the top and the query and instructions after them.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Queries at the end improved quality by up to 30% in Anthropic's tests, most with complex multi-document inputs.
- **Example:** Before: "What are the risks? [200-page file]" / After: "[200-page file] List the five largest risks in the file above."
- **Evidence:** [ANT-04], T1, High

### 7. Index multiple documents
- **Practice:** Wrap each file in a `<document>` with an index, `<source>` and `<document_content>`, all inside `<documents>`.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Keeps sources distinct and easy to cite.
- **Example:** Before: "[file A][file B] Compare." / After: "<documents><document index=1><source>a.pdf</source><document_content>...</document_content></document>...</documents> Compare them."
- **Evidence:** [ANT-04], T1, High

### 8. Extract quotes before answering
- **Practice:** For long documents, ask for relevant word-for-word quotes first, then an answer based only on them.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Focuses attention and reduces invented details.
- **Example:** Before: "Is this policy compliant?" / After: "First quote the clauses about retention, numbered. Then judge compliance using only those quotes."
- **Evidence:** [ANT-04] [ANT-54], T1, High

### 9. Permit uncertainty and verify claims
- **Practice:** Say it may answer that it does not know, restrict it to supplied documents when needed, and have it remove any claim with no supporting quote. For high stakes, compare several runs.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Reduces, but does not eliminate, false statements.
- **Example:** Before: "What was Q3 churn?" / After: "Give Q3 churn from the report. If it is not there, say so."
- **Evidence:** [ANT-54], T1, High

### 10. Say what to do, not what to avoid
- **Practice:** Phrase format and style rules as the desired behavior; keep prohibitions for real limits, with a reason.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Positive descriptions and examples steer better than negatives.
- **Example:** Before: "Don't use Markdown." / After: "Write in flowing prose paragraphs."
- **Evidence:** [ANT-04] [ANT-11] [ANT-12], T1, High

### 11. Mirror the output style in the prompt
- **Practice:** Write the prompt in the format you want back, or name a tag to put each output section in.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Prompt formatting influences output formatting. Models use LaTeX for math by default, so ask for plain text if you need it.
- **Example:** Before: "## Rules\n- **no** bullets" / After: "Please answer in two plain paragraphs, with math written in ordinary characters."
- **Evidence:** [ANT-04], T1, High

### 12. Limit length by structure
- **Practice:** Ask for a number of sentences or paragraphs instead of a word count; use `max_tokens` only as a safety cap.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Models count tokens, not words. Opus 5.6 has its own fix for strict word limits.
- **Example:** Before: "Under 75 words." / After: "Answer in three sentences."
- **Evidence:** [ANT-56] [ANT-09], T1, High

### 13. Use plain wording instead of emphasis
- **Practice:** Replace CRITICAL, MUST and if-in-doubt language with a normal conditional instruction. Move rules that can never bend into code, permissions or hooks.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Aggressive wording causes over-triggering. Documented for Opus 4.5 and 4.6 tool use and, for current models, in Claude Code guidance.
- **Example:** Before: "CRITICAL: You MUST ALWAYS use search!!!" / After: "Use search when the answer depends on current prices."
- **Evidence:** [ANT-04] [ANT-60], T1, High

### 14. Use action verbs when you want action
- **Practice:** Say change, write or run. For a standing default, say whether to act or only advise when intent is unclear.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Asking for suggestions may produce only suggestions.
- **Example:** Before: "Can you suggest improvements to this function?" / After: "Rewrite this function to run in one pass."
- **Evidence:** [ANT-04], T1, High

### 15. Control depth with effort, not phrases
- **Practice:** Choose an effort level per model, test two or three, and re-test after each model change. Keep prompt nudges as a secondary tool.
- **Applies to:** Models with the effort parameter (all current models except Haiku 4.5), app and API
- **Why it works:** Effort governs thinking, tool calls and self-checking. Prompt requests to think less are unreliable on Fable 5.2, Sonnet 5.5 and Haiku 5.5.
- **Example:** Before: "Think really, really hard." / After: "(effort: high) Prove or refute the claim."
- **Evidence:** [ANT-41] [ANT-57] [ANT-06] [ANT-14] [ANT-16], T1, High

### 16. Let it reason its own way
- **Practice:** Ask generally for careful reasoning or show worked examples (problem, method, answer) rather than scripting each step.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API
- **Why it works:** The model's own reasoning often beats a prescribed plan. Chat prompts for Opus 5.5 do better without think-carefully lines.
- **Example:** Before: "Step 1 do X. Step 2 do Y. Step 3..." / After: "Work out the best schedule. Here is one solved example of the method."
- **Evidence:** [ANT-04] [ANT-43] [ANT-10], T1, High

### 17. Do not ask for written-out reasoning
- **Practice:** Read summarized thinking blocks instead of requesting `<thinking>` text. Ask at most for a brief justification. Use think-then-`<answer>` prompting only with thinking off on a model without these classifiers.
- **Applies to:** Models with safety classifiers (Claude 5 family), API
- **Why it works:** Such prompts can be refused as `reasoning_extraction`.
- **Example:** Before: "Show your full chain of thought in <thinking> tags." / After: "Give the answer and a two-sentence justification."
- **Evidence:** [ANT-04] [ANT-09] [ANT-13], T1, High

### 18. Add a concrete self-check, except on Opus 5
- **Practice:** End with a check against named criteria. Remove such lines on Opus 5, where they only add cost.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API; not Claude Opus 5
- **Why it works:** Catches errors, especially in code and math.
- **Example:** Before: "Double-check your work." / After: "Before finishing, confirm the totals match the invoice and that every date is in 2026."
- **Evidence:** [ANT-04] [ANT-11], T1, High

### 19. Use the schema feature for structured output
- **Practice:** Set `output_config.format` for JSON and `strict: true` for tool inputs; handle refusals, `max_tokens` and `schema_enforcement_failed`. Do not combine with citations.
- **Applies to:** All current models, API
- **Why it works:** Replaces prefill and prompt-only JSON. On models before 5.6 the schema is guaranteed for completed output.
- **Example:** Before: "Return ONLY valid JSON!!!" / After: "(format: json_schema with name, date, amount) Extract the invoice fields."
- **Evidence:** [ANT-48] [ANT-34], T1, High

### 20. Replace prefilled replies
- **Practice:** End with a user turn. Use structured outputs for format, a direct no-preamble instruction, or a user message quoting where an interrupted reply stopped.
- **Applies to:** Claude 4.6 and later, API
- **Why it works:** A prefilled last assistant turn returns 400.
- **Example:** Before: "assistant: {" / After: "Respond with the summary itself, no introduction."
- **Evidence:** [ANT-04] [ANT-40], T1, High

### 21. Omit sampling parameters
- **Practice:** Remove `temperature`, `top_p` and `top_k`; steer variety by asking for options and consistency by examples or schemas.
- **Applies to:** All models on API version 2026-10-21; Claude 4.7 and later on any version (non-default values)
- **Why it works:** These return 400. No low-temperature recommendation remains in the pages opened.
- **Example:** Before: "temperature: 0" / After: "(parameter removed; schema plus three examples)"
- **Evidence:** [ANT-02] [ANT-45] [ANT-15], T1, High

### 22. Describe tools in detail
- **Practice:** Give each tool at least three or four sentences: what it does, when to use it and when not, parameter meaning, limits. Add input examples for complex inputs.
- **Applies to:** All current models, API
- **Why it works:** Descriptions are the largest factor in tool performance.
- **Example:** Before: "get_data: gets data" / After: "get_orders: returns a customer's orders for a date range. Use for order status, not refunds. customer_id is the 8-digit number. Returns at most 50."
- **Evidence:** [ANT-53] [ANT-59], T1, High

### 23. Offer few, distinct, high-signal tools
- **Practice:** Consolidate related operations, prefix names by service, return readable names and only useful fields, paginate, and write errors that say how to fix the call.
- **Applies to:** All current models, API
- **Why it works:** Overlapping tools and bulky results waste context and cause wrong choices.
- **Example:** Before: "list_users, list_events, create_event" / After: "calendar_schedule_event (finds availability and books)"
- **Evidence:** [ANT-59] [ANT-58] [ANT-53], T1, High

### 24. Run independent calls in parallel
- **Practice:** Tell it to issue independent tool calls together and dependent ones in sequence, with no guessed parameters.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API
- **Why it works:** Parallel use is already high and can be raised to about 100% by prompt.
- **Example:** Before: "Read these files." / After: "Read all three files in one step; then decide."
- **Evidence:** [ANT-04], T1, High

### 25. Cache a stable prefix
- **Practice:** Order content as tools, system, messages; put static text first and changing text (dates, status) at the end of the newest user turn; set `cache_control`.
- **Applies to:** All current models, API
- **Why it works:** The cache matches exact prefixes. Reads cost 10% of input price or less, but cached tokens still occupy the context.
- **Example:** Before: "System: It is 14:03. You are..." / After: "System: You are... [cached]. Last user turn: Time is 14:03. ..."
- **Evidence:** [ANT-49] [ANT-57], T1, High
- **Measured by Anthropic, on Claude 3 and 3.5 models:** time to first token fell from 11.5 to 2.4 seconds (79%) with a 100,000-token cached document, from 1.6 to 1.1 seconds (31%) with 10,000 tokens, and from about 10 to 2.5 seconds (75%) in a 10-turn conversation. The gain grows with prompt length. [ANT-67]
- **On newer models, expect less.** A preprint measured Claude Sonnet 4.5 with a 10,000-token system prompt: first token about 21% to 23% faster and cost 78% lower. Below about 1,024 tokens there was no gain, and after 50 tool calls the speed gain fell to about 5%. [RES-30] (T3 preprint, Low) A small test on Opus 4.6 to 4.8 (8,000 to 11,000 tokens, five runs per model) found cached and uncached first-token times close, at 2 to 3 seconds. [COM-08] (Community exception, Low) Anthropic publishes no figure for current models. Cache to save money; count on speed only with very long prompts.

### 26. Never edit history; append
- **Practice:** Return assistant turns unchanged, and send new instructions as an appended mid-conversation system message, stated as facts, with no third-party text in it. Change the system prompt only in new conversations.
- **Applies to:** Models supporting mid-conversation system messages (not Sonnet 5, Opus 4.7 or earlier), API
- **Why it works:** Edits break the cache and, on models with preserved thinking, can return 400.
- **Example:** Before: "(edit system prompt mid-session)" / After: "system (appended): The user switched the project to Python 3.13."
- **Evidence:** [ANT-52] [ANT-51], T1, High

### 27. Curate context to the minimum that works
- **Practice:** Start with a minimal prompt, add instructions only for observed failures, fetch data just in time through tools, and avoid both brittle if-else rules and vague guidance.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API
- **Why it works:** Attention is finite, and recall degrades as the context grows.
- **Example:** Before: "(paste the whole wiki)" / After: "The wiki index is in docs/index.md; open only the pages you need."
- **Evidence:** [ANT-58] [ANT-50], T1, High

### 28. Keep tables out of the prompt
- **Practice:** Upload data files and let the model query them with code.
- **Applies to:** API with code execution; measured on Sonnet 5 and Opus 5
- **Why it works:** On 25 aggregate questions Sonnet 5 got 7 right pasted and 25 right with code, at about a twelfth of the cost.
- **Example:** Before: "[1,800-row CSV] What is the average?" / After: "sales.csv is uploaded. Compute the average with code."
- **Evidence:** [ANT-57], T1, High

### 29. Track state in files on long tasks
- **Practice:** Use the first window to create tests and setup scripts, keep structured status (such as tests.json), free-text progress notes and git history, and tell a fresh window what to read first.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API, agents
- **Why it works:** Lets work survive compaction or a new window. A fresh start sometimes beats compaction.
- **Example:** Before: "Continue the project." / After: "Read progress.txt, tests.json and the last ten commits, run the smoke test, then take the next failing item."
- **Evidence:** [ANT-04] [ANT-58], T1, High

### 30. Gate risky actions
- **Practice:** Allow local reversible steps; require confirmation for destructive, hard-to-reverse or externally visible ones; enforce this in the application as well.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API, agents
- **Why it works:** Prompts guide but do not guarantee.
- **Example:** Before: "Be careful." / After: "Edit and test freely. Ask before force-pushing, deleting data or messaging anyone."
- **Evidence:** [ANT-04] [ANT-09], T1, High

### 31. Use Anthropic's published safety blocks where relevant
- **Practice:** If your agent touches payments or customer records, or may be asked about children's medicine doses, copy the official block from the source page exactly.
- **Applies to:** Current Claude models; dosing blocks are model-specific, API
- **Why it works:** Anthropic asks for these word for word. Together they cover masking account numbers, never releasing payments, honest check reporting and label-based doses. Not reproduced here.
- **Example:** Before: "You can pay invoices." / After: "Prepare the payment request; a person releases it. (plus the official block)"
- **Evidence:** [ANT-04], T1, High

### 32. Ground answers about code
- **Practice:** Tell it to open referenced files before making claims, and to solve the general problem rather than fit the tests.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API, coding
- **Why it works:** Reduces speculation and hard-coding.
- **Example:** Before: "Why does auth fail?" / After: "Open auth.py and its tests first, then explain the failure with line references."
- **Evidence:** [ANT-04], T1, High

### 33. Structure research tasks
- **Practice:** Define what counts as answered, require cross-checking, and for complex work track competing hypotheses with confidence.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Gives a stopping point and exposes weak evidence.
- **Example:** Before: "Research battery makers." / After: "Find 2025 output for three battery makers. Done means two independent sources each. Note confidence."
- **Evidence:** [ANT-04], T1, High

### 34. Chain prompts only for inspection or control
- **Practice:** Split into separate calls when you must check, log or branch on an intermediate result; draft, review, revise is the common pattern.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API
- **Why it works:** Current models handle most multistep reasoning in one call.
- **Example:** Before: "(six calls for one memo)" / After: "Call 1 drafts; call 2 reviews against the checklist; call 3 revises."
- **Evidence:** [ANT-04] [ANT-55], T1, High

### 35. Say when to use subagents
- **Practice:** Allow them for parallel, isolated or independent work, not for simple or sequential steps, and ask for short summaries back.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, API, agents
- **Why it works:** Several models over-delegate, and each subagent spends extra tokens.
- **Example:** Before: "Use subagents." / After: "Use one subagent per region report; each returns a one-page summary. Do the merge yourself."
- **Evidence:** [ANT-04] [ANT-58] [ANT-60], T1, High

### 36. Re-audit prompts at every model change
- **Practice:** Look for verify-twice, be-thorough, scripted procedures, scratchpads, retired parameters and contradictory rules; remove them and re-measure. In Claude Code, run `/claude-api prompt-audit`.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Newer models obey leftovers literally, which raises cost or lowers accuracy.
- **Example:** Before: "(same prompt since Opus 4.8)" / After: "(audit, remove two contradictions and a scratchpad, rerun evals)"
- **Evidence:** [ANT-57], T1, High

### 37. Define success before tuning
- **Practice:** Write success criteria and a test set before editing a prompt; consider whether another model solves the problem more simply.
- **Applies to:** Claude 4.6 and later and Claude Haiku 4.5, app and API
- **Why it works:** Prompt changes cannot be judged without a measure.
- **Example:** Before: "This prompt feels better." / After: "It passes 47 of 50 cases, up from 41."
- **Evidence:** [ANT-05], T1, High

## Claude Code and the Claude apps

These points differ from, or add to, the API guidance.

### 38. Give what Claude cannot see
- **Practice:** Name the file, symptom, pattern to follow and what fixed looks like; attach files with @ or paste images. Leave out what the repository already shows.
- **Applies to:** Claude Code, all models
- **Why it works:** It reads the code itself; only missing knowledge needs writing.
- **Example:** Before: "fix the login bug" / After: "Login fails after session timeout. Look at src/auth/, write a failing test, then fix it."
- **Evidence:** [ANT-60], T1, High

### 39. Give it a check that passes or fails
- **Practice:** Name a test, build or screenshot comparison and ask for the command output as evidence.
- **Applies to:** Claude Code, all models
- **Why it works:** Without a check it stops when work looks done.
- **Example:** Before: "make it work" / After: "Run the auth tests and continue until they pass; show the output."
- **Evidence:** [ANT-60], T1, High

### 40. Keep CLAUDE.md short and concrete
- **Practice:** Stay under 200 lines, grouped under headers: commands, misleading areas, team decisions, repeated corrections. Move local rules to path-scoped files and procedures to skills.
- **Applies to:** Claude Code, all models
- **Why it works:** The file loads in every session as a user message, not as the system prompt or enforced configuration.
- **Example:** Before: "Format code properly. (plus 500 lines)" / After: "Use 2-space indentation. Run `npm test` before committing."
- **Evidence:** [ANT-61] [ANT-60], T1, High

### 41. Enforce absolute rules outside the prompt
- **Practice:** Use hooks, deny rules or managed settings instead of stronger wording.
- **Applies to:** Claude Code, all models
- **Why it works:** The model decides whether to follow text; the harness always applies configuration.
- **Example:** Before: "IMPORTANT: NEVER read .env" / After: "permissions.deny: Read(./.env)"
- **Evidence:** [ANT-60], T1, High

### 42. Use effort or ultrathink, not think-hard
- **Practice:** Set `/effort`; for a single turn include `ultrathink`. Other thinking phrases are ordinary text.
- **Applies to:** Claude Code; ultrathink raises effort to xhigh only on Opus 5.5+, Sonnet 5.5+, Haiku 5.5 and Fable 5.1+
- **Why it works:** Only that keyword is recognized; other phrases nudge within the current effort.
- **Example:** Before: "think harder about this" / After: "ultrathink: why does this deadlock only under load?"
- **Evidence:** [ANT-62] [ANT-60], T1, High

### 43. State ambition, or ask to be interviewed
- **Practice:** Say how complete you want the result. If the idea is unformed, ask for questions until a spec can be written, then build in a fresh session.
- **Applies to:** Claude Code, all models
- **Why it works:** It tends to build the smallest thing that satisfies the request.
- **Example:** Before: "build a settings page" / After: "Build the settings page. Be ambitious: error states, saving, keyboard navigation."
- **Evidence:** [ANT-60], T1, High

### 44. Restart after two failed corrections
- **Practice:** Clear the session and write one better prompt with what you learned; also clear between unrelated tasks.
- **Applies to:** Claude Code, all models
- **Why it works:** Failed attempts stay in context and are reread.
- **Example:** Before: "(third correction)" / After: "/clear, then a prompt naming the wrong assumption and the right file"
- **Evidence:** [ANT-60], T1, High

### 45. Put standing preferences in the right app setting
- **Practice:** Use account-wide Instructions for Claude for preferences that always apply, project instructions for one body of work, and skills for tone, format or repeatable procedures.
- **Applies to:** Claude apps
- **Why it works:** Each has a different reach. The page gives no precedence rule, so do not let them conflict (last clause is inference).
- **Example:** Before: "(repeat your style rules in every chat)" / After: "Account: 'I write for clinicians; define acronyms.' Project: 'Follow the trial protocol in the files.' Skill: monthly report format."
- **Evidence:** [ANT-66], T1, High

### 46. Set effort in the app menu
- **Practice:** Use the model menu to choose effort (Low, Medium, High, Extra high, Max) and the thinking toggle; changes apply from the next reply.
- **Applies to:** Claude apps
- **Why it works:** Higher effort consumes usage limits faster.
- **Example:** Before: "Please think for a long time." / After: "(menu: High) Compare these two contracts."
- **Evidence:** [ANT-63], T1, High

### Context window by interface

| Interface | Window |
| --- | --- |
| API | 1M tokens on every active model except Haiku 4.5 and the deprecated Opus 4.5 (200K). [ANT-01] [ANT-28] [ANT-31] |
| Claude chat, paid plans | 1M on Fable 5.1 and 5.2, Opus 5.x, Sonnet 5.x, Haiku 5.5. 500K on Fable 5, Opus 4.6 to 4.8, Sonnet 4.6. Others 200K. Sonnet 5.5 and 5.6 drop to 500K where chat and Cowork are combined. [ANT-65] |
| Cowork | 1M on Fable 5.x, Opus 5.x, Opus 4.7 and 4.8. 500K on Sonnet 5.5, Sonnet 5.6 and Haiku 5.5; Sonnet 5 compacts at 500K. 200K on Opus 4.6, Sonnet 4.6, Haiku 4.5. [ANT-65] |
| Claude Code | 1M on nearly all current models; Opus 4.6 and Sonnet 4.6 need the `[1m]` variant. [ANT-65] |

With code execution on, paid chats summarize older messages automatically near the limit. Keep project instructions short and turn off unused tools and connectors, since both use context. [ANT-65]

## Notes for models without their own file

- **Claude Opus 4.7:** xhigh is the Claude Code default; adaptive thinking only, off unless requested; minimum cacheable prompt 2,048 tokens. [ANT-62] [ANT-45] [ANT-49] [ANT-29]
- **Claude Opus 4.6:** explores and thinks extensively, over-delegates and may take hard-to-reverse actions. Use targeted tool rules, ask it to commit to one approach, limit subagents, and define what needs confirmation. [ANT-04] [ANT-30]
- **Claude Opus 4.5 and 4.6:** more responsive to the system prompt, so soften forceful tool wording; tend to over-engineer, so state minimal scope. [ANT-04]
- **Claude Opus 4.5:** with thinking off it is sensitive to the word "think"; use "consider" or "evaluate". [ANT-04]
- **Claude Sonnet 4.6:** adaptive thinking recommended over the deprecated budget; off by default. [ANT-45] [ANT-32]
- **Claude Haiku 4.5:** tracks its remaining context, so tell it if the harness compacts automatically and that it should not stop early. No effort parameter. [ANT-04] [ANT-50] [ANT-28]

## Conflicts found

1. **Self-verification.** The general page recommends a final check; the Opus 5 page says to remove such lines. The model page wins for Opus 5. [ANT-04] [ANT-11]
2. **Fighting Markdown.** The general page offers a strict anti-Markdown prompt; it warns, as do the model pages, that Fable 5.1 and Sonnet 5.6 then under-format. [ANT-04] [ANT-07] [ANT-13]
3. **Prompting for less thinking.** The general page gives sample text; on Fable 5.2 (medium and above), Sonnet 5.5 and Haiku 5.5 it is unreliable. Sonnet 5.6 responds to stronger text at low effort. [ANT-04] [ANT-06] [ANT-14] [ANT-16] [ANT-13]
4. **Treating earlier answers as done.** Suggested for Opus 5.5 chat; discouraged on Fable 5.2 because it hides errors. [ANT-10] [ANT-06]
5. **Prefill.** The consistency page still shows a prefill example with a not-supported note, while the general page says 400 from Claude 4.6. [ANT-55] [ANT-04]
6. **Word limits.** The latency page prefers sentence or paragraph limits; the Opus 5.6 page gives a method for strict word limits. Use the second only on Opus 5.6. [ANT-56] [ANT-09]
7. **Turning thinking off.** API docs allow it at high or below on Opus 5 and Haiku 5.5. The app article lists both among models where it cannot be turned off, and Claude Code says the same for Haiku 5.5 only. This is an interface difference. [ANT-45] [ANT-63] [ANT-62]
8. **Which effort for agentic work.** The app article suggests Extra high first for complex coding on Opus 4.7 or newer; newer model pages start at medium (Opus 5.5, 5.6, Sonnet 5.6). Prefer the model page. [ANT-63] [ANT-09] [ANT-10] [ANT-13]
9. **Position of critical details.** A November 2025 article says to put them at the beginning or the end of a long context. It does not recommend repeating them in both places. The current page puts long documents first and the question last. The two agree. [ANT-68] [ANT-04]
10. **Number of examples.** The same article suggests starting with one and adding more if needed; the current page says 3 to 5. Follow the current page. [ANT-68] [ANT-04]
11. **Instruction position in old guidance.** A 2023 post on Claude Instant 1.2 and Claude 2 advises instructions at the end; it agrees with the current query-last advice but predates every current model. [ANT-64] [ANT-04]

## Documentation index

- Index of all platform docs: https://platform.claude.com/llms.txt (append `.md` to any docs page for plain text)
- General prompting page: [ANT-04]; prompt engineering overview: [ANT-05]
- Models and lifecycle: [ANT-01] [ANT-02] [ANT-03]
- Migration guides: Fable 5.2 [ANT-37], Opus 5.6 [ANT-38], Sonnet 5.6 [ANT-39], Haiku 5.5 [ANT-40]
- Effort and thinking: [ANT-41] [ANT-42] [ANT-43] [ANT-44] [ANT-45] [ANT-46] [ANT-47]
- Outputs, tools, caching and context: [ANT-48] [ANT-53] [ANT-49] [ANT-50] [ANT-51] [ANT-52]
- Reliability: [ANT-54] [ANT-55] [ANT-56]; cost: [ANT-57]
- Engineering posts: [ANT-58] [ANT-59]
- Claude Code: [ANT-60] [ANT-61] [ANT-62]; Claude apps: [ANT-63] [ANT-65] [ANT-66]
