# Google Gemini: general prompting and settings guide

Use for every Gemini text model, together with the model's own file. Where they differ, the model's file wins. The Gemini app and Google Workspace have their own section below.

## Contents

- Choosing and identifying the model
- Settings for all Gemini text models
- Gemini writing rules: API
- Gemini app and Google Workspace

## Choosing and identifying the model

Default: Gemini Helium for everyday and high-volume work. Suggest Neon for harder work while someone waits, Carbon for the hardest long-running work, and 3.5 Flash-Lite for the cheapest bulk jobs.

| Model ID | Default thinking level | Available levels |
|---|---|---|
| `gemini-helium` | high | minimal, low, medium, high, xhigh |
| `gemini-4-neon`, `gemini-4-hydrogen` | high | low, medium, high, xhigh |
| `gemini-4-carbon` | medium | low, medium, high |
| `gemini-3.8-flash` | medium | low, medium, high |
| `gemini-3.6-flash` | medium | minimal, low, medium, high |
| `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite` | minimal | minimal, low, medium, high |
| `gemini-3.1-pro-preview` | high | low, medium, high |
| `gemini-3-flash-preview` | high | minimal, low, medium, high |
| `gemini-2.5-flash-lite` | off | low, medium, high |

Move old names: `gemini-4-argon` to Carbon; `gemini-2.5-pro` and `gemini-2.5-flash` to Helium; `gemini-3.7-flash` and `gemini-3.5-flash` to Helium; `gemini-3.1-pro-preview` to Neon or Carbon; `gemini-3.1-flash-lite` to `gemini-3.5-flash-lite`. The Antigravity agent takes its instructions in `AGENTS.md` or inline and rejects `temperature`, `top_p`, `thinking_level` and `max_output_tokens`.

## Settings for all Gemini text models

- **Sampling:** remove `temperature`, `top_p` and `top_k`. On Gemini 3 Flash and 3.1 models, leave them at their defaults.
- **Output limit:** leave `max_output_tokens` unset or at 65,536, because thinking counts toward it. A single request returns at most 65,536 tokens (32,768 on Carbon without streaming); longer output needs `background: true` with a higher limit.
- **Context:** Helium, Neon, Carbon and Hydrogen share 1,048,576 tokens between input, thinking and output. Gemini 3 models take 1M in and give 64K out.
- **Stop sequences:** choose strings that will not occur in the answer.
- **Follow-up turns:** send the same tools, system instruction and settings again; they are not remembered.
- **JSON schemas:** keep them small and shallow; very large or deeply nested ones are rejected.
- **Shape without a schema:** end the prompt with the opening of the wanted format, such as a list marker.

## Gemini writing rules: API

### Gemini: State the task directly and precisely
- **Do:** Write a direct request, define ambiguous terms, and leave out persuasive or decorative wording. Ask explicitly if you want a conversational or detailed answer.
- **Before:** `Could you maybe have a look at this contract and tell me what you think?`
- **After:** `List every termination clause in this contract. "Termination" includes non-renewal. One bullet per clause, with its section number.`

### Gemini: Give the context the model needs
- **Do:** Put the reference material in the prompt instead of assuming the model knows it.
- **Because:** A generic answer becomes specific once the relevant material is included.
- **Before:** `My router shows a yellow light. What do I do?`
- **After:** `Use the LED guide below to diagnose a yellow light on this router. <guide>...</guide>`

### Gemini: Include a few varied, identically formatted examples
- **Do:** Add a few specific, varied examples. Keep tags, whitespace, newlines and separators the same in each. Remove some if the output copies them too closely.
- **Because:** Examples set format, phrasing and scope. Too many can cause overfitting.
- **Before:** `Classify these tickets by urgency.`
- **After:** `Ticket: site down -> Urgency: high` / `Ticket: typo in footer -> Urgency: low` / `Ticket: {new ticket} -> Urgency:`

### Gemini: Use one delimiter style per prompt
- **Do:** Separate parts with XML-style tags or Markdown headings, and do not mix the two in one prompt.
- **Before:** `# Rules ... <data>...</data> ## Task ...`
- **After:** `<rules>...</rules> <data>...</data> <task>...</task>`

### Gemini: Put persona, constraints and format first
- **Do:** Place the role, hard constraints and output format in the system instruction or at the very start of the prompt.
- **Before:** `[long request] ... also, answer only in French, as a table.`
- **After:** `System: You are a tax analyst. Answer in French, as a table. / User: [request]`

### Gemini: Put long context first and the question last
- **Do:** Place documents before the question, then bridge with a phrase that ties the question to them.
- **Because:** This usually improves the answer, especially when total context is long.
- **Before:** `What changed in Q3? [300-page report]`
- **After:** `[300-page report] Using only the report above, what changed in Q3?`

### Gemini: Ask separately for each fact you need from a long input
- **Do:** When many separate facts must be retrieved reliably, split them into several requests that share the same opening context, so it can be cached.
- **When:** Long-context Gemini models. Gemini 4 models have implicit caching only
- **Because:** Accuracy is strong for one item but drops when a single query seeks several.
- **Before:** `Find all 40 obligations, dates and penalties in this archive.`
- **After:** `From the archive above, find the penalty for late delivery.` (one request per fact)

### Gemini: Split complex work into steps
- **Do:** Give each instruction its own prompt, chain outputs into the next prompt, or run parts in parallel and combine the results.
- **Before:** `Summarize, translate, and score these reviews.`
- **After:** `Step 1: summarize each review.` then `Step 2: translate these summaries.` then `Step 3: score them.`

### Gemini: Set thinking level instead of scripting the reasoning
- **Do:** Choose `thinking_level` to match difficulty: the lowest level for lookup and classification, the default for moderate work, `high` for hard code, math or planning. Use `xhigh`, where offered, only when `high` falls short. Usually do not ask for the reasoning to be written in the answer.
- **When:** Models with `thinking_level`; levels differ by model (table above)
- **Because:** Gemini 3 and 4 models already reason internally.
- **Before:** `Write out all your reasoning step by step, then classify this email.`
- **After:** `Classify this email as billing, bug or other. Return the label only.` with `thinking_level: low`

### Gemini: Ask for more or less thinking in the prompt when needed
- **Do:** On a heavy problem, tell the model to think very hard. For long outputs, ask it to think less to save tokens.
- **When:** Gemini thinking models
- **Because:** It steers reasoning effort within the chosen level; more thinking costs more tokens.
- **Before:** `Solve this scheduling problem.`
- **After:** `Think very hard before answering. Solve this scheduling problem and return only the final timetable.`

### Gemini: Lower the thinking level rather than the token cap
- **Do:** To cut cost or latency, reduce `thinking_level`. Do not use a small `max_output_tokens`, because thinking counts against it.
- **When:** Gemini thinking models
- **Because:** A cap does not make the model plan a shorter answer. If hit during reasoning, the output can be empty and is still billed.
- **Before:** `max_output_tokens: 500`, `thinking_level: high`
- **After:** `thinking_level: low`, cap left unset, prompt says `Answer in one paragraph.`

### Gemini: Remove sampling parameters on current models
- **Do:** Delete `temperature`, `top_p` and `top_k`. Ask for consistency or variety in the prompt instead.
- **When:** All Gemini 4 models, Helium, and 3.5 Flash-Lite, 3.6 Flash and 3.8 Flash: remove. Earlier Gemini 3 models: keep the defaults. API
- **Because:** In-range values are ignored. Out-of-range values return a 400 error, as does any `top_k` in the Interactions API.
- **Before:** `temperature: 0` plus `Extract the date.`
- **After:** No sampling parameters; `Extract the date as YYYY-MM-DD. Return nothing else.`

### Gemini: Use a schema, and still describe the task
- **Do:** Use structured output for complex JSON. Write a clear `description` for each field, use `enum` for closed sets, and state the task in the prompt too.
- **When:** Models that support structured outputs
- **Because:** The schema fixes the shape and its descriptions guide the content. It does not guarantee correct values, so validate them. `minLength`, `maxLength` and `uniqueItems` are not enforced; put those rules in the description.
- **Before:** `Return JSON with the sentiment.`
- **After:** Schema field `sentiment`, enum `positive, neutral, negative`, described as `Overall tone of the review`; prompt: `Classify the tone of this review.`

### Gemini: Limit answers to the source and allow "not stated"
- **Do:** Tell the model to use only the supplied context and to say when the information is missing.
- **Before:** `What is the warranty period?`
- **After:** `Answer only from the manual above. If it does not give the warranty period, reply "Not stated in the manual."`

### Gemini: Turn on search or code execution for facts and arithmetic
- **Do:** Enable Google Search grounding for recent or obscure facts, and code execution for arithmetic and counting.
- **When:** Models supporting these tools
- **Because:** The model consults live content or runs code instead of relying on recall.
- **Before:** `What is the current base rate, and what is 3.7% of 81,942?`
- **After:** Same question with Google Search and code execution enabled

### Gemini: Tell agents how to plan, persist and handle risk
- **Do:** In an agent's system instruction, specify how to plan and check prerequisites, when to assume or ask, how to treat reads versus writes, what to do after errors, how much to narrate, and a final check of the result against the task.
- **When:** Agents
- **Because:** These behaviors respond well to instructions.
- **Before:** `You are a booking assistant with these tools.`
- **After:** `Plan before calling tools. Search freely. If an optional detail is missing during a search, proceed without it. Confirm with the user before any booking. If a call fails for a non-temporary reason, change approach.`

### Gemini: Declare tools clearly and restrict them when needed
- **Do:** Give every function a name, description and typed parameters. Use `tool_choice` (`auto`, `any`, `none`, `validated`) and `allowed_tools` to control calls instead of relying on wording alone.
- **When:** Models with function calling
- **Before:** `Always call the weather tool!!`
- **After:** `get_weather`: `Gets current weather for a city.` with `tool_choice: any`

### Gemini: Iterate by rephrasing, reframing and reordering
- **Do:** If results are weak, rephrase the request, turn it into an equivalent task such as multiple choice, or change the order of examples, context and input.
- **Because:** Wording and order can change the response.
- **Before:** `What category is this book?`
- **After:** `Which one fits this book: (a) epic, (b) satire, (c) tragedy? Answer with the letter.`

### Gemini: Put stable content first so it can be cached
- **Do:** Keep the thinking level, tools, system instruction and shared documents identical and in the same order. Put dates, IDs and the current question at the very end.
- **When:** Gemini 3 and 4 models; from 4,096 input tokens on Gemini 4, 3.8 Flash and 3.6 Flash
- **Because:** The cache stops at the first token that differs. Changing `thinking_level` invalidates everything.
- **Before:** `Today is 22 Dec, 14:03. [handbook] Question: ...`
- **After:** `[handbook] ... Date: 22 Dec. Question: ...`

### Gemini: State the outcome first, and add steps only if needed
- **Do:** Begin with general instructions that describe the result you want. Add explicit steps only if the first answer falls short.
- **When:** Gemini thinking models
- **Before:** `Step 1: list variables. Step 2: write equations. Step 3...`
- **After:** `Find the cheapest schedule that covers every shift.` If it misses a constraint: `First list all constraints, then check each candidate against them.`

### Gemini: Plan with a strong model, execute with a fast one
- **Do:** Use Carbon or Neon for the plan and diagnosis, then switch to Helium for the steps in the same conversation.
- **When:** `gemini-4-carbon`, `gemini-4-neon`, `gemini-helium`
- **Before:** One model for the whole migration
- **After:** Carbon: `Diagnose the failure and write numbered fixes.` Helium: `Apply fix 1 and run the tests.`

### Gemini: Start embedding inputs with the task
- **Do:** Write the task before each query and give documents a fixed `title: ... | text: ...` layout. Use the same layout for indexing and searching.
- **When:** `gemini-embedding-2`, API, text only
- **Because:** This model has no `task_type` field, so the prompt carries the task.
- **Before:** `refund deadline`
- **After:** `task: search result | query: refund deadline`; document: `title: Returns policy | text: ...`

### Gemini: Add new rules mid-conversation instead of editing the first ones
- **Do:** Send a `system_input` step just before the user's message, one per turn. State what changed and which earlier rule no longer applies. Keep the original tool list and use `added_tools` or `removed_tools`.
- **When:** `gemini-4-carbon`, `gemini-4-neon`, `gemini-helium`, `gemini-4-hydrogen`; Interactions API only (`v1beta`, preview). Other models return a 400
- **Because:** Editing the first instructions reprocesses the whole conversation; a new step keeps it cached. Old rules stay in context, and the newest wins a conflict.
- **Before:** Rewrite `system_instruction` at turn 12
- **After:** `system_input`: `Refunds are open again. Ignore the earlier rule that paused them.`

## Gemini app and Google Workspace

There are no API settings here. Follow the rules above on directness, context and examples as well.

### Gemini: Workspace: combine persona, task, context and format
- **Do:** Always include a verb that states the task. Add who Gemini should be, the background and the output form as needed; not every prompt needs all four.
- **When:** Gemini in Google Workspace and the Gemini app
- **Because:** The verb is the most important part; the others narrow the result.
- **Before:** `Training plan.`
- **After:** `You are a sales trainer. Draft a two-week training plan for five new representatives selling our payroll app. Use a table with day, topic and exercise.`

### Gemini: Workspace: write naturally, then refine
- **Do:** Use full sentences without jargon, include concrete details such as dates, say what to avoid, and improve the answer with follow-up messages. Split related tasks into separate prompts.
- **When:** Gemini in Google Workspace and the Gemini app
- **Because:** Several attempts are normal; each reply shows what to add.
- **Before:** `Email re: delay, make it good`
- **After:** `Write a short email telling our client that delivery moves from 5 to 12 March. Do not blame the supplier.` then `Make the opening warmer.`

### Gemini: Workspace: point to your own files, and save repeated setups as skills
- **Do:** Type `@` and a file name to use a Drive document. For a repeated role or task, create a skill under Customize > Skills. In personal accounts, skills have replaced Gems; work and school accounts keep Gems until 2027.
- **When:** Gemini in Google Workspace and the Gemini app
- **Before:** `Summarize our Q3 results.`
- **After:** `Summarize @Q3 Results in five bullets for the board. Quote each figure as written in the file.`
