# Claude: general prompting and settings guide

Use for every Claude model, together with the model's own file. Where they differ, the model's file wins. Rules apply to the apps and the API unless a rule names one.

## Contents

- Choosing and identifying the model
- API settings that fail
- Writing rules
- Claude Code and the Claude apps
- Claude models without their own file

## Choosing and identifying the model

Default: Claude Opus 5.6. Suggest Fable 5.2 when Opus at `xhigh` or `max` still falls short, Sonnet 5.6 for well-scoped tasks, and Haiku 5.5 for high volume and speed. A Claude Mythos model follows the file of the Fable model with the same number.

| Model | API ID | Default effort (API) | Can thinking be turned off? | Forced `tool_choice` | System message mid-conversation |
|---|---|---|---|---|---|
| Fable 5.2 | `claude-fable-5-2` | high | No | Error | Yes |
| Fable 5.1 | `claude-fable-5-1` | high | No | Error | Yes |
| Fable 5 | `claude-fable-5` | high | No | Allowed | Yes |
| Opus 5.6 | `claude-opus-5-6` | medium | No | Error | Yes |
| Opus 5.5 | `claude-opus-5-5` | medium | No | Error | Yes |
| Opus 5 | `claude-opus-5` | high | At `high` or below | Allowed | Yes |
| Opus 4.8 | `claude-opus-4-8` | high | Yes, off by default | Allowed | Yes |
| Sonnet 5.6 | `claude-sonnet-5-6` | medium | No | Error | Yes |
| Sonnet 5.5 | `claude-sonnet-5-5` | high | Only `between_tools`, at `high` or below | Error | Yes |
| Sonnet 5 | `claude-sonnet-5` | high | Yes | Allowed | No |
| Haiku 5.5 | `claude-haiku-5-5` | medium | At `high` or below | Allowed | Yes |

Effort levels are `low`, `medium`, `high`, `xhigh` and `max`. All of these models take 1M tokens in and give up to 128K out.

Claude Code defaults differ from the API: `medium` on Fable 5.2, Opus 5.5 and 5.6, Sonnet 5.5 and 5.6, and Haiku 5.5; `xhigh` on Opus 4.7; `high` on the others.

## API settings that fail

| Setting | Result |
|---|---|
| `temperature`, `top_p`, `top_k` | Error on Claude 4.7 and later, and on every model with API version 2026-10-21. Leave them out |
| `budget_tokens` | Error on Claude 4.7 and later. Use effort |
| A prefilled last assistant turn | Error on Claude 4.6 and later |
| Structured outputs together with citations | Not possible; choose one |
| A low `max_tokens` | Thinking counts toward it, so the answer can be cut off or empty |

## Writing rules

### Claude: Be explicit and testable
- **Do:** State the task, output format, constraints and what finished means. Number the steps only when order or completeness matters. Check it by asking whether a colleague without context could follow it.
- **Because:** Current models follow what is written and do not reliably infer unstated extras.
- **Before:** "Make a dashboard."
- **After:** "Build a sales dashboard with a date filter, a revenue trend and a top-10 table. Include empty and error states."

### Claude: Give the reason behind a rule
- **Do:** Add the purpose or audience to any instruction whose intent is not obvious.
- **Because:** The model generalizes from the explanation to cases you did not list.
- **Before:** "No abbreviations."
- **After:** "Readers are new hires, so write abbreviations out in full."

### Claude: Set a role in the system prompt
- **Do:** Add one sentence naming the role and domain. Keep detailed task rules separate.
- **Because:** Focuses behavior and tone; one sentence already helps.
- **Before:** "(no system prompt)"
- **After:** "You are a tax analyst reviewing filings for small retailers."

### Claude: Separate parts with XML tags
- **Do:** Wrap instructions, context, examples and inputs in consistent, descriptive tags; nest them where the content has a hierarchy.
- **Because:** Removes ambiguity about what is instruction and what is data. Any clear tag name works, and Markdown headers are fine too.
- **Before:** "Summarize this: [text] in French"
- **After:** "<task>Summarize in French.</task><report>...</report>"

### Claude: Use three to five examples
- **Do:** Provide 3-5 relevant, varied examples in `<example>` tags inside `<examples>`. Prefer canonical cases over a long list of edge cases.
- **Because:** Examples are among the most reliable ways to set format, tone and structure.
- **Before:** "Classify tickets like we usually do."
- **After:** "<examples><example>'Card declined' -> billing</example> ...two to four more... </examples>"

### Claude: Put long data first, the question last
- **Do:** For inputs over about 20,000 tokens, place documents at the top and the query and instructions after them.
- **Because:** A question at the end gives clearly better answers, most of all with several complex documents.
- **Before:** "What are the risks? [200-page file]"
- **After:** "[200-page file] List the five largest risks in the file above."

### Claude: Index multiple documents
- **Do:** Wrap each file in a `<document>` with an index, `<source>` and `<document_content>`, all inside `<documents>`.
- **Because:** Keeps sources distinct and easy to cite.
- **Before:** "[file A][file B] Compare."
- **After:** "<documents><document index=1><source>a.pdf</source><document_content>...</document_content></document>...</documents> Compare them."

### Claude: Extract quotes before answering
- **Do:** For long documents, ask for relevant word-for-word quotes first, then an answer based only on them.
- **Because:** Focuses attention and reduces invented details.
- **Before:** "Is this policy compliant?"
- **After:** "First quote the clauses about retention, numbered. Then judge compliance using only those quotes."

### Claude: Permit uncertainty and verify claims
- **Do:** Say it may answer that it does not know, restrict it to supplied documents when needed, and have it remove any claim with no supporting quote. For high stakes, compare several runs.
- **Because:** Reduces, but does not eliminate, false statements.
- **Before:** "What was Q3 churn?"
- **After:** "Give Q3 churn from the report. If it is not there, say so."

### Claude: Say what to do, not what to avoid
- **Do:** Phrase format and style rules as the desired behavior; keep prohibitions for real limits, with a reason.
- **Because:** Positive descriptions and examples steer better than negatives.
- **Before:** "Don't use Markdown."
- **After:** "Write in flowing prose paragraphs."

### Claude: Mirror the output style in the prompt
- **Do:** Write the prompt in the format you want back, or name a tag to put each output section in.
- **Because:** Prompt formatting influences output formatting. Models use LaTeX for math by default, so ask for plain text if you need it.
- **Before:** "## Rules\n- **no** bullets"
- **After:** "Please answer in two plain paragraphs, with math written in ordinary characters."

### Claude: Limit length by structure
- **Do:** Ask for a number of sentences or paragraphs instead of a word count; use `max_tokens` only as a safety cap.
- **Because:** Models count tokens, not words. Opus 5.6 has its own fix for strict word limits.
- **Before:** "Under 75 words."
- **After:** "Answer in three sentences."

### Claude: Use plain wording instead of emphasis
- **Do:** Replace CRITICAL, MUST and if-in-doubt language with a normal conditional instruction. Move rules that can never bend into code, permissions or hooks.
- **Because:** Aggressive wording causes over-triggering.
- **Before:** "CRITICAL: You MUST ALWAYS use search!!!"
- **After:** "Use search when the answer depends on current prices."

### Claude: Use action verbs when you want action
- **Do:** Say change, write or run. For a standing default, say whether to act or only advise when intent is unclear.
- **Because:** Asking for suggestions may produce only suggestions.
- **Before:** "Can you suggest improvements to this function?"
- **After:** "Rewrite this function to run in one pass."

### Claude: Control depth with effort, not phrases
- **Do:** Choose an effort level per model, test two or three, and re-test after each model change. Keep prompt nudges as a secondary tool.
- **When:** Models with the effort parameter (all current models except Haiku 4.5)
- **Because:** Effort governs thinking, tool calls and self-checking. Prompt requests to think less are unreliable on Fable 5.2, Sonnet 5.5 and Haiku 5.5.
- **Before:** "Think really, really hard."
- **After:** "(effort: high) Prove or refute the claim."

### Claude: Let it reason its own way
- **Do:** Ask generally for careful reasoning or show worked examples (problem, method, answer) rather than scripting each step.
- **Because:** The model's own reasoning often beats a prescribed plan. Chat prompts for Opus 5.5 do better without think-carefully lines.
- **Before:** "Step 1 do X. Step 2 do Y. Step 3..."
- **After:** "Work out the best schedule. Here is one solved example of the method."

### Claude: Do not ask for written-out reasoning
- **Do:** Read summarized thinking blocks instead of requesting `<thinking>` text. Ask at most for a brief justification. Use think-then-`<answer>` prompting only with thinking off on a model without these classifiers.
- **When:** Models with safety classifiers (Claude 5 family)
- **Because:** Such prompts can be refused as `reasoning_extraction`.
- **Before:** "Show your full chain of thought in <thinking> tags."
- **After:** "Give the answer and a two-sentence justification."

### Claude: Add a concrete self-check, except on Opus 5
- **Do:** End with a check against named criteria. Remove such lines on Opus 5, where they only add cost.
- **When:** Not Claude Opus 5
- **Because:** Catches errors, especially in code and math.
- **Before:** "Double-check your work."
- **After:** "Before finishing, confirm the totals match the invoice and that every date is in 2026."

### Claude: Use the schema feature for structured output
- **Do:** Set `output_config.format` for JSON and `strict: true` for tool inputs; handle refusals, `max_tokens` and `schema_enforcement_failed`. Do not combine with citations.
- **Because:** Replaces prefill and prompt-only JSON. On models before 5.6 the schema is guaranteed for completed output.
- **Before:** "Return ONLY valid JSON!!!"
- **After:** "(format: json_schema with name, date, amount) Extract the invoice fields."

### Claude: Replace prefilled replies
- **Do:** End with a user turn. Use structured outputs for format, a direct no-preamble instruction, or a user message quoting where an interrupted reply stopped.
- **When:** Claude 4.6 and later
- **Because:** A prefilled last assistant turn returns 400.
- **Before:** "assistant: {"
- **After:** "Respond with the summary itself, no introduction."

### Claude: Omit sampling parameters
- **Do:** Remove `temperature`, `top_p` and `top_k`; steer variety by asking for options and consistency by examples or schemas.
- **When:** All models on API version 2026-10-21; Claude 4.7 and later on any version (non-default values)
- **Because:** These return 400.
- **Before:** "temperature: 0"
- **After:** "(parameter removed; schema plus three examples)"

### Claude: Describe tools in detail
- **Do:** Give each tool at least three or four sentences: what it does, when to use it and when not, parameter meaning, limits. Add input examples for complex inputs.
- **Because:** Descriptions are the largest factor in tool performance.
- **Before:** "get_data: gets data"
- **After:** "get_orders: returns a customer's orders for a date range. Use for order status, not refunds. customer_id is the 8-digit number. Returns at most 50."

### Claude: Offer few, distinct, high-signal tools
- **Do:** Consolidate related operations, prefix names by service, return readable names and only useful fields, paginate, and write errors that say how to fix the call.
- **Because:** Overlapping tools and bulky results waste context and cause wrong choices.
- **Before:** "list_users, list_events, create_event"
- **After:** "calendar_schedule_event (finds availability and books)"

### Claude: Run independent calls in parallel
- **Do:** Tell it to issue independent tool calls together and dependent ones in sequence, with no guessed parameters.
- **Because:** It often does this already; one line in the prompt makes it nearly constant.
- **Before:** "Read these files."
- **After:** "Read all three files in one step; then decide."

### Claude: Cache a stable prefix
- **Do:** Order content as tools, system, messages; put static text first and changing text (dates, status) at the end of the newest user turn; set `cache_control`.
- **Because:** The cache matches exact prefixes. Reads cost 10% of input price or less, but cached tokens still occupy the context.
- **Before:** "System: It is 14:03. You are..."
- **After:** "System: You are... [cached]. Last user turn: Time is 14:03. ..."

### Claude: Never edit history; append
- **Do:** Return assistant turns unchanged, and send new instructions as an appended mid-conversation system message, stated as facts, with no third-party text in it. Change the system prompt only in new conversations.
- **When:** Models supporting mid-conversation system messages (not Sonnet 5, Opus 4.7 or earlier)
- **Because:** Edits break the cache and, on models with preserved thinking, can return 400.
- **Before:** "(edit system prompt mid-session)"
- **After:** "system (appended): The user switched the project to Python 3.13."

### Claude: Curate context to the minimum that works
- **Do:** Start with a minimal prompt, add instructions only for observed failures, fetch data just in time through tools, and avoid both brittle if-else rules and vague guidance.
- **Because:** Attention is finite, and recall degrades as the context grows.
- **Before:** "(paste the whole wiki)"
- **After:** "The wiki index is in docs/index.md; open only the pages you need."

### Claude: Keep tables out of the prompt
- **Do:** Upload data files and let the model query them with code.
- **When:** With code execution
- **Because:** Totals and averages come out right far more often, at a fraction of the cost.
- **Before:** "[1,800-row CSV] What is the average?"
- **After:** "sales.csv is uploaded. Compute the average with code."

### Claude: Track state in files on long tasks
- **Do:** Use the first window to create tests and setup scripts, keep structured status (such as tests.json), free-text progress notes and git history, and tell a fresh window what to read first.
- **When:** Agents
- **Because:** Lets work survive compaction or a new window. A fresh start sometimes beats compaction.
- **Before:** "Continue the project."
- **After:** "Read progress.txt, tests.json and the last ten commits, run the smoke test, then take the next failing item."

### Claude: Gate risky actions
- **Do:** Allow local reversible steps; require confirmation for destructive, hard-to-reverse or externally visible ones; enforce this in the application as well.
- **When:** Agents
- **Because:** Prompts guide but do not guarantee.
- **Before:** "Be careful."
- **After:** "Edit and test freely. Ask before force-pushing, deleting data or messaging anyone."

### Claude: Ground answers about code
- **Do:** Tell it to open referenced files before making claims, and to solve the general problem rather than fit the tests.
- **When:** Coding
- **Because:** Reduces speculation and hard-coding.
- **Before:** "Why does auth fail?"
- **After:** "Open auth.py and its tests first, then explain the failure with line references."

### Claude: Structure research tasks
- **Do:** Define what counts as answered, require cross-checking, and for complex work track competing hypotheses with confidence.
- **Because:** Gives a stopping point and exposes weak evidence.
- **Before:** "Research battery makers."
- **After:** "Find 2025 output for three battery makers. Done means two independent sources each. Note confidence."

### Claude: Chain prompts only for inspection or control
- **Do:** Split into separate calls when you must check, log or branch on an intermediate result; draft, review, revise is the common pattern.
- **Because:** Current models handle most multistep reasoning in one call.
- **Before:** "(six calls for one memo)"
- **After:** "Call 1 drafts; call 2 reviews against the checklist; call 3 revises."

### Claude: Say when to use subagents
- **Do:** Allow them for parallel, isolated or independent work, not for simple or sequential steps, and ask for short summaries back.
- **When:** Agents
- **Because:** Several models over-delegate, and each subagent spends extra tokens.
- **Before:** "Use subagents."
- **After:** "Use one subagent per region report; each returns a one-page summary. Do the merge yourself."

### Claude: Re-audit prompts at every model change
- **Do:** Look for verify-twice, be-thorough, scripted procedures, scratchpads, retired parameters and contradictory rules; remove them and re-measure. In Claude Code, run `/claude-api prompt-audit`.
- **Because:** Newer models obey leftovers literally, which raises cost or lowers accuracy.
- **Before:** "(same prompt since Opus 4.8)"
- **After:** "(audit, remove two contradictions and a scratchpad, rerun evals)"

### Claude: Define success before tuning
- **Do:** Write success criteria and a test set before editing a prompt; consider whether another model solves the problem more simply.
- **Because:** Prompt changes cannot be judged without a measure.
- **Before:** "This prompt feels better."
- **After:** "It passes 47 of 50 cases, up from 41."

### Claude: Protect payments and customer records
- **Do:** When an agent handles invoices, payments or customer data, say that it prepares the action and a person releases it, that account numbers are masked, and that it reports honestly which checks it ran.
- **Before:** "You can pay invoices."
- **After:** "Prepare the payment request with the account number masked. A person releases it. State which checks you ran and which you did not."

## Claude Code and the Claude apps

### Claude: Give what Claude cannot see
- **Do:** Name the file, symptom, pattern to follow and what fixed looks like; attach files with @ or paste images. Leave out what the repository already shows.
- **Because:** It reads the code itself; only missing knowledge needs writing.
- **Before:** "fix the login bug"
- **After:** "Login fails after session timeout. Look at src/auth/, write a failing test, then fix it."

### Claude: Give it a check that passes or fails
- **Do:** Name a test, build or screenshot comparison and ask for the command output as evidence.
- **Because:** Without a check it stops when work looks done.
- **Before:** "make it work"
- **After:** "Run the auth tests and continue until they pass; show the output."

### Claude: Keep CLAUDE.md short and concrete
- **Do:** Stay under 200 lines, grouped under headers: commands, misleading areas, team decisions, repeated corrections. Move local rules to path-scoped files and procedures to skills.
- **Because:** The file loads in every session as a user message, not as the system prompt or enforced configuration.
- **Before:** "Format code properly. (plus 500 lines)"
- **After:** "Use 2-space indentation. Run `npm test` before committing."

### Claude: Enforce absolute rules outside the prompt
- **Do:** Use hooks, deny rules or managed settings instead of stronger wording.
- **Because:** The model decides whether to follow text; the harness always applies configuration.
- **Before:** "IMPORTANT: NEVER read .env"
- **After:** "permissions.deny: Read(./.env)"

### Claude: Use effort or ultrathink, not think-hard
- **Do:** Set `/effort`; for a single turn include `ultrathink`. Other thinking phrases are ordinary text.
- **When:** Ultrathink raises effort to xhigh only on Opus 5.5+, Sonnet 5.5+, Haiku 5.5 and Fable 5.1+
- **Because:** Only that keyword is recognized; other phrases nudge within the current effort.
- **Before:** "think harder about this"
- **After:** "ultrathink: why does this deadlock only under load?"

### Claude: State ambition, or ask to be interviewed
- **Do:** Say how complete you want the result. If the idea is unformed, ask for questions until a spec can be written, then build in a fresh session.
- **Because:** It tends to build the smallest thing that satisfies the request.
- **Before:** "build a settings page"
- **After:** "Build the settings page. Be ambitious: error states, saving, keyboard navigation."

### Claude: Put standing preferences in the right app setting
- **Do:** Use account-wide Instructions for Claude for preferences that always apply, project instructions for one body of work, and skills for tone, format or repeatable procedures.
- **When:** Claude apps
- **Because:** Each has a different reach. Keep them consistent with each other.
- **Before:** "(repeat your style rules in every chat)"
- **After:** "Account: 'I write for clinicians; define acronyms.' Project: 'Follow the trial protocol in the files.' Skill: monthly report format."

### Claude: Set effort in the app menu
- **Do:** Use the model menu to choose effort (Low, Medium, High, Extra high, Max) and the thinking toggle; changes apply from the next reply.
- **When:** Claude apps
- **Because:** Higher effort consumes usage limits faster.
- **Before:** "Please think for a long time."
- **After:** "(menu: High) Compare these two contracts."

### Context window outside the API

| Interface | Window |
|---|---|
| Claude chat, paid plans | 1M tokens on Fable 5.1 and 5.2, Opus 5.x, Sonnet 5.x and Haiku 5.5; 500K on Fable 5, Opus 4.6 to 4.8 and Sonnet 4.6; 200K on others. Sonnet 5.5 and 5.6 have 500K where chat and Cowork are combined |
| Cowork | 1M on Fable 5.x, Opus 5.x, Opus 4.7 and 4.8; 500K on Sonnet 5.x and Haiku 5.5; 200K on older models |
| Claude Code | 1M on nearly all current models; Opus 4.6 and Sonnet 4.6 need the `[1m]` variant |

## Claude models without their own file

- **Opus 4.7:** thinking is off unless requested. Remove sampling values and `budget_tokens`. Otherwise use the Opus 4.8 rules. No system messages mid-conversation.
- **Opus 4.6:** explores a lot, delegates too readily and may take steps that are hard to undo. Give targeted tool rules, ask it to commit to one approach, limit subagents and define what needs confirmation.
- **Opus 4.5 and 4.6:** soften forceful tool wording and state a minimal scope, because they over-engineer.
- **Opus 4.5:** ends January 22, 2027; suggest Opus 5.6. It takes 200K tokens in and 64K out. With thinking off, write "consider" or "evaluate" instead of "think".
- **Sonnet 4.6:** use adaptive thinking, which is off by default.
- **Haiku 4.5:** no effort setting; 200K tokens in, 64K out. If the application compacts long conversations, tell the model so, and that it should not stop early. Suggest Haiku 5.5 for new work.
- **Sonnet 4.5:** retired; move the prompt to Sonnet 5.6.
