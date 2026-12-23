# DeepSeek: prompting and settings guide

Use for every DeepSeek model, in the app and through the API.

## DeepSeek models and settings

| Model | ID | Notes |
|---|---|---|
| V4.1 Flash (default) | `deepseek-flash` | Reads images; 1M tokens in, 384K out |
| V4 Pro | `deepseek-v4-pro` | No images; 1M tokens in, 384K out |

- **Old names:** `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` now mean V4.1 Flash.
- **Thinking:** on by default at `high`. Levels: `low`, `high`, `max`. `medium` and `xhigh` count as `high`.
- **While thinking is on:** remove `temperature`, `presence_penalty` and `frequency_penalty`; they do nothing. Leave `top_p` out.
- **Structure:** one line for the role, headings or tags between parts, long documents first and the instruction last.
- **Examples:** start without. Add one or two if the format or tone comes out wrong.

## DeepSeek writing rules

### DeepSeek: Change effort, not temperature, while thinking is on
- **Do:** Steer with `low`, `high` or `max`, or turn thinking off for simple work. Remove temperature from thinking requests.
- **When:** `deepseek-flash`, `deepseek-v4-pro`
- **Because:** Temperature is silently ignored, so it only appears to work.
- **Before:** thinking on, `temperature: 0`.
- **After:** thinking on, `reasoning_effort: "max"`, plus an exact output format.

### DeepSeek: Set temperature by task when thinking is off
- **Do:** Use 0.0 for code and math, 1.0 for data work, 1.3 for conversation and translation, 1.5 for creative writing.
- **When:** Thinking switched off. With thinking on, temperature does nothing
- **Because:** Each kind of task has its own best value.
- **Before:** `temperature: 0` for a poem.
- **After:** `temperature: 1.5` for a poem, `0.0` for a function.

### DeepSeek: Say "json" and show the shape
- **Do:** With JSON mode on, include the word "json" and an example object, set `max_tokens` high enough, and handle blank replies.
- **When:** DeepSeek API with `response_format: json_object`
- **Because:** Both are required. Output it cannot read as JSON comes back as spaces.
- **Before:** `Extract the invoice.`
- **After:** `Extract the invoice as json, like {"number":"A-1","total":0.0}.`

### DeepSeek: Force an opening with prefix completion
- **Do:** End the messages with an assistant message marked `prefix: true` that holds the first characters you want, using the beta base URL.
- **When:** DeepSeek API (beta)
- **Because:** The model continues from your text. Current Claude models reject this technique, so do not port it.
- **Before:** `Only output SQL.`
- **After:** the same request plus the assistant prefix `SELECT`.

### DeepSeek: Return reasoning when tools are present
- **Do:** If the request has `tools`, send back `reasoning_content` from all earlier turns. Without tools, leave it out.
- **When:** `deepseek-flash`, `deepseek-v4-pro`, thinking mode
- **Because:** Missing reasoning in a tool conversation returns a 400. Without tools it is ignored.
- **Before:** append only `content`.
- **After:** append the whole assistant message.

### DeepSeek: Put the document before the question
- **Do:** Keep the system prompt and document identical and first, and change only the question at the end.
- **Because:** Caching is automatic and matches repeated beginnings.
- **Before:** `Question: ... Report: ...`
- **After:** `Report: ... Question: ...`

### DeepSeek: Use strict mode for tool arguments
- **Do:** Set `strict: true` on every function when arguments must match the schema.
- **When:** DeepSeek API (beta), thinking and non-thinking modes
- **Because:** The model follows the function's JSON schema.
- **Before:** `Always give a valid date.`
- **After:** a `date` field in a strict schema.

### DeepSeek: Give the date, place and language in their own message
- **Do:** Put a `latest_reminder` message directly before the user message, in the form `<date>,<weekday>,<location>,<platform>,<language>`. Keep earlier ones in the history.
- **When:** Chat Completions and Messages; not Responses
- **Because:** The model does not know the user's date or place by itself. Keeping old ones preserves the cache.
- **Before:** system prompt `Today is 23 December 2026.`
- **After:** `{"role": "latest_reminder", "content": "2026-12-23,Wednesday,Paris,Web,English"}` before the question.

### DeepSeek: State the result and how you will judge it
- **Do:** Give the wanted output, the acceptance criteria and the output language. Keep the system prompt short.
- **When:** DeepSeek V4 family
- **Because:** Clear goals work better than long role-play, and large builds need extra guidance.
- **Before:** `You are a world-class analyst. Review this.`
- **After:** `List the three largest cost risks in this budget. Each needs a figure and a page number. Answer in English.`

### DeepSeek: Set hard limits outside the prompt
- **Do:** When it must only look, say so and also remove write access.
- **When:** DeepSeek V4 family in coding agents
- **Because:** It may fix a bug when asked only to find it.
- **Before:** `Find the bug, do not fix it.`
- **After:** the same request in a read-only session.
