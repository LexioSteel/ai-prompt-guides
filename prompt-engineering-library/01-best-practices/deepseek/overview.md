# DeepSeek: overview

Last verified: 2026-12-23

Secondary provider: overview file only.

## Current models

| Model | Exact ID | Notes |
|---|---|---|
| DeepSeek V4.1 Flash | `deepseek-flash` | Version V4.1-Flash-1214; 1M context, 384K output; vision [DSK-01] |
| DeepSeek V4 Pro | `deepseek-v4-pro` | Version V4-Pro-0813; 1M context, 384K output; no vision [DSK-01] |

`deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` are old names that now route to V4.1 Flash [DSK-01].

## Controls

- **Thinking:** on by default at `high`. Real levels are `low`, `high` and `max`. `medium` and `xhigh` are treated as `high` [DSK-02].
- **In thinking mode:** `temperature`, `presence_penalty` and `frequency_penalty` have no effect and give no error [DSK-02].
- **`top_p`:** Flash uses it only in thinking mode, between 0.95 and 1.0. V4 Pro uses it only in non-thinking mode [DSK-02].

## Practices

### 1. Change effort, not temperature, while thinking is on
- **Practice:** Steer with `low`, `high` or `max`, or turn thinking off for simple work. Remove temperature from thinking requests.
- **Applies to:** `deepseek-flash`, `deepseek-v4-pro`, API
- **Why it works:** Temperature is silently ignored, so it only appears to work.
- **Example:** Before: thinking on, `temperature: 0`. After: thinking on, `reasoning_effort: "max"`, plus an exact output format.
- **Evidence:** [DSK-02], T1, High

### 2. Set temperature by task when thinking is off
- **Practice:** Use 0.0 for code and math, 1.0 for data work, 1.3 for conversation and translation, 1.5 for creative writing.
- **Applies to:** DeepSeek API, non-thinking mode only (see Conflict)
- **Why it works:** These are DeepSeek's own values by use case.
- **Example:** Before: `temperature: 0` for a poem. After: `temperature: 1.5` for a poem, `0.0` for a function.
- **Evidence:** [DSK-03], T1, High

### 3. Say "json" and show the shape
- **Practice:** With JSON mode on, include the word "json" and an example object, set `max_tokens` high enough, and handle blank replies.
- **Applies to:** DeepSeek API with `response_format: json_object`
- **Why it works:** DeepSeek requires both. Output it cannot read as JSON comes back as spaces.
- **Example:** Before: `Extract the invoice.` After: `Extract the invoice as json, like {"number":"A-1","total":0.0}.`
- **Evidence:** [DSK-04], T1, High

### 4. Force an opening with prefix completion
- **Practice:** End the messages with an assistant message marked `prefix: true` that holds the first characters you want, using the beta base URL.
- **Applies to:** DeepSeek API (beta)
- **Why it works:** The model continues from your text. Current Claude models reject this technique, so do not port it.
- **Example:** Before: `Only output SQL.` After: the same request plus the assistant prefix `SELECT`.
- **Evidence:** [DSK-05], T1, High

### 5. Return reasoning when tools are present
- **Practice:** If the request has `tools`, send back `reasoning_content` from all earlier turns. Without tools, leave it out.
- **Applies to:** `deepseek-flash`, `deepseek-v4-pro`, thinking mode, API
- **Why it works:** Missing reasoning in a tool conversation returns a 400. Without tools it is ignored.
- **Example:** Before: append only `content`. After: append the whole assistant message.
- **Evidence:** [DSK-02], T1, High

### 6. Put the document before the question
- **Practice:** Keep the system prompt and document identical and first, and change only the question at the end.
- **Applies to:** DeepSeek API
- **Why it works:** Caching is automatic and matches repeated beginnings.
- **Example:** Before: `Question: ... Report: ...` After: `Report: ... Question: ...`
- **Evidence:** [DSK-06], T1, High

### 7. Use strict mode for tool arguments
- **Practice:** Set `strict: true` on every function when arguments must match the schema.
- **Applies to:** DeepSeek API (beta), thinking and non-thinking modes
- **Why it works:** The model follows the function's JSON schema.
- **Example:** Before: `Always give a valid date.` After: a `date` field in a strict schema.
- **Evidence:** [DSK-07], T1, High

### 8. Give the date, place and language in their own message
- **Practice:** Put a `latest_reminder` message directly before the user message, in the form `<date>,<weekday>,<location>,<platform>,<language>`. Keep earlier ones in the history.
- **Applies to:** DeepSeek API, Chat Completions and Messages; not Responses
- **Why it works:** DeepSeek's own chat gives the model this context the same way. Keeping old ones preserves the cache.
- **Example:** Before: system prompt `Today is 23 December 2026.` After: `{"role": "latest_reminder", "content": "2026-12-23,Wednesday,Paris,Web,English"}` before the question.
- **Evidence:** [DSK-08], T1, High

## Community advice on wording

DeepSeek publishes no general prompting guide: its full documentation index has none. This section fills the gap from communities, as an authorized exception. Confidence is Low throughout, and none of it was tested in a controlled way.

### 9. State the result and how you will judge it
- **Practice:** Give the wanted output, the acceptance criteria and the output language. Keep the system prompt short.
- **Applies to:** DeepSeek V4 family, app and API
- **Why it works:** The community guide favors clear goals over long role-play. Users report that V4.1 needs more guidance than top models on large builds.
- **Example:** Before: `You are a world-class analyst. Review this.` After: `List the three largest cost risks in this budget. Each needs a figure and a page number. Answer in English.`
- **Evidence:** [COM-09] [COM-11], Community exception, Low

### 10. Set hard limits outside the prompt
- **Practice:** When it must only look, say so and also remove write access.
- **Applies to:** DeepSeek V4 family in coding agents
- **Why it works:** A user reports that it often fixes a bug when asked only to find it.
- **Example:** Before: `Find the bug, do not fix it.` After: the same request in a read-only session.
- **Evidence:** [COM-11], Community exception, Low

### 11. For proofs and hard reasoning, ask again
- **Practice:** After the first answer, ask for a rigorous version and a check of each step.
- **Applies to:** DeepSeek V4 Pro at `max` effort
- **Why it works:** One user got the best mathematics this way.
- **Example:** Before: accept the first proof. After: `Now write a rigorous proof. Justify every step.`
- **Evidence:** [COM-11], Community exception, Low

**Where communities disagree:** one guide says to avoid examples [COM-09]; another recommends them, mainly for tone [COM-10]. Start without, and add one or two if the format is wrong. One puts long documents first and the instruction last [COM-09], which also suits caching [DSK-06]; the other puts role and task first and repeats the task at the end [COM-10]. Prefer the first for repeated documents.

## Conflict

The temperature table [DSK-03] does not mention thinking mode, which is now the default and ignores temperature [DSK-02]. The model-specific page wins: the table applies only with thinking off.

## Not officially documented as of 2026-12-23

DeepSeek has no official position on roles, XML tags or number of examples. The former prompt library address returned "not found". See the community section above.
