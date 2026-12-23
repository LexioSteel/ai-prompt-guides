# Perplexity: prompting and settings guide

Use for the Perplexity Agent API, Search API, embeddings, the Perplexity app and the Comet browser. For the decision models use `perplexity-decision-models.md`.

## Contents

- Perplexity: identifying the product
- Perplexity Agent API: effort levels
- Perplexity Agent API and Search API: writing rules
- Perplexity app and Comet: writing rules

## Perplexity: identifying the product

- **Agent API:** the current API for grounded answers. Move prompts for the old Sonar Chat Completions models here with the effort table below. `perplexity/sonar` is still available as a model inside the Agent API.
- **Search API:** returns ranked results, no written answer.
- **App:** one prompt box with an effort selector: Instant, Light, Standard, High, Ultra, Custom. Some accounts still show Search, Pro Search and Research. A specific model can be chosen only in Custom. Spaces are now called Projects.
- **Another company's model inside Perplexity** (Claude, GPT, Gemini, Grok): use this file for structure, and that model's own file for wording and limits.

## Perplexity Agent API: effort levels

| `effort` | Best for | Max steps | Tools | Use instead of |
|---|---|---|---|---|
| `fast` | One quick lookup | 1 | Web search | `sonar`, `sonar-pro` |
| `low` | Simple questions needing a few pages | 5 | Search, page reading | `sonar-reasoning-pro` |
| `medium` | Several sources | 15 | Search, page reading | |
| `high` | Deep research | 40 | Search, page reading, sandbox, browser | `sonar-deep-research` |
| `xhigh` | Exhaustive work, finance | 300 | Search, finance, sandbox, browser | |
| `ultra` | The hardest work, several agents | Not limited by you | Search, finance, sandbox, browser | |

- **`effort` is not `reasoning.effort`.** The second controls only the chosen model's thinking.
- **Without `effort`,** `max_steps` is 1. Set it higher for work with several steps.
- **To switch tools off,** set `max_tool_calls: 0`; an empty `tools` list does not do it.
- **For stable prompts,** because levels can change model over time, pin a dated level such as `high@2026-12-10.0`.
- **`preset`** is the old name of `effort`.
- **Dates:** insert the real date in your own instructions; `{{current_date}}` is not filled in there.
- **Sampling:** leave out `temperature` and `top_p`.
- **Output limit:** `max_output_tokens` covers the whole run; leave it out unless a cap is needed.

Model limits inside the Agent API:

- `perplexity/hydra-1-flash`: name every schema key in the prompt.
- `perplexity/deepseek-v4-pro-0813`: no structured output, and leave out `reasoning`.
- `xai/grok-4.20-reasoning`: leave out `reasoning`.
- `openai/gpt-5.1`: no `xhigh` or `max`.
- Choose Carbon, 3.8 Flash or 3.6 Flash instead of Gemini 4 Argon, 3.7 Flash or 3.5 Flash.

## Perplexity Agent API and Search API: writing rules

### Perplexity: Put lasting rules in `instructions` and the question in `input`
- **Do:** Put role, tone, language, citation style, formatting and prohibitions in `instructions`. Put only the current task in `input`.
- **Before:** `input`: "You are a careful analyst. Use short sentences and cite domains. What did Ørsted report?"
- **After:** `instructions`: "Careful energy analyst. Short sentences. Cite each figure by domain." `input`: "Ørsted offshore wind impairment charges, Q3 2026, in DKK"

### Perplexity: Know that custom `instructions` erase the effort level's prompt
- **Do:** With `effort` set, omit `instructions` unless you need app-specific behavior. If you do set it, restate the search, citation and completeness rules you still need.
- **When:** Agent API with `effort`
- **Because:** Your text replaces the built-in system prompt; it is not appended. The built-in prompts carry rules such as searching before answering, plain keyword queries, inline citations and always finishing with a full answer.
- **Before:** `effort: "medium"`, `instructions`: "Answer in French."
- **After:** `effort: "medium"`, `instructions`: "Answer in French. Search before answering, using plain keyword queries. Cite sources inline by result id. Always end with a complete answer."

### Perplexity: Write `input` in the words the target pages would use
- **Do:** Name entities, the time range and the unit expected in the answer. Use vocabulary likely to appear on relevant pages, and add context to separate ambiguous terms.
- **When:** The same rule applies to Search API queries
- **Because:** The wording feeds retrieval, so vague input yields vague searches.
- **Before:** "How is Mercury doing?"
- **After:** "Mercury (US business banking startup): total customer deposits in USD, latest figure reported in 2026"

### Perplexity: Set hard limits on sources, dates and places with parameters, not prose
- **Do:** Use the `web_search` tool's `filters` and `user_location` for anything that must hold.
- **When:** Agent API `web_search`
- **Because:** Parameters are enforced on each call; prose limits can drift over turns.
- **Before:** `input`: "Only use nasa.gov and only pages from this year. Artemis schedule changes?"
- **After:** `input`: "Artemis III launch schedule changes and stated causes" with `filters: {"search_domain_filter": ["nasa.gov"], "search_after_date_filter": "01/01/2026"}`

Filter reference:

| Control | Rule |
|---|---|
| `search_domain_filter` | Up to 20 domains or URLs. Prefix `-` to exclude. Never mix allow and deny entries in one request |
| `search_recency_filter` | `hour`, `day`, `week`, `month`, `year` |
| `search_after_date_filter`, `search_before_date_filter` | Publication date, `MM/DD/YYYY` |
| `last_updated_after_filter`, `last_updated_before_filter` | Update date, `MM/DD/YYYY` |
| `user_location` | Beside `filters`, not inside it. `country` is an ISO two-letter code; coordinates need `country` too |
| `max_results` | 1 to 50 per call, shared across reformulated queries |
| `max_tokens`, `max_tokens_per_page` | Total and per-page search context caps; use them to tune depth |
| `search_type` | `fast` for routine loops, `web` for rare or hard questions. Effort levels default to `fast` |

### Perplexity: Give explicit permission to find nothing, and require near-misses to be disclosed
- **Do:** Tell the model to say when no relevant result was found, and to flag a result that matches only partly (another year, a parent company, a similar product) before using it.
- **Because:** Both rules reduce invented answers. Risk is highest for paywalled or login-only content, private documents, repeated off-target results, and very recent events.
- **Before:** "What was Acme GmbH's 2025 revenue?"
- **After:** "What was Acme GmbH's 2025 revenue? If no source gives it, say so. If you find only another year or the parent group's figure, state that mismatch first."

### Perplexity: Never ask for URLs in the answer text; read them from the response
- **Do:** Ask for citation markers or domain names in prose. Take links from the `search_results` items in the output, collecting all of them, since there is one per search.
- **When:** Including structured output
- **Because:** The model can mistype or paraphrase URLs, and links generated inside JSON may be broken or invented.
- **Before:** "List five studies with their full URLs."
- **After:** "List five studies: title, year, main finding, and the result id in brackets." Your code maps each id to its `url`.

### Perplexity: Ask for inline citations when you write your own instructions
- **Do:** Specify the marker format, tied to result ids. In parsers, expect `[1]` at `fast` and source-typed markers such as `[web:1]` at `low`, `medium` and `high`.
- **Because:** The search tool does not add citations by itself; the effort levels' built-in prompts request them, and custom instructions remove those prompts.
- **Before:** `instructions`: "Be concise."
- **After:** `instructions`: "Be concise. After each factual sentence, add the supporting result id in brackets, such as [2]."

### Perplexity: Cap list length
- **Do:** State the number of items wanted.
- **Because:** Otherwise the model chooses an arbitrary length.
- **Before:** "Which vendors sell vector databases?"
- **After:** "Top 5 vector database vendors by disclosed 2026 funding, one line each"

### Perplexity: Keep `instructions` short, and do not explain built-in tools
- **Do:** Remove tool tutorials, output schemas and retrieval limits from `instructions`. Use `response_format` and filters instead.
- **Because:** Instructions are reprocessed on each step, so extra text compounds. Built-in tools need no description of when or how to call them.
- **Before:** "You have a web_search tool. Call it whenever you need facts. Return JSON with keys..."
- **After:** "Pharma analyst. Prefer regulator sources. Flag uncertainty." plus `response_format`

### Perplexity: Put custom-function guidance in the function definition
- **Do:** Write a clear `description` and parameter schema for each function; this is where the model learns when to use it.
- **When:** `type: "function"`
- **Because:** Custom tools rely on their own description and schema. An empty description returns HTTP 400.
- **Before:** `name: "lookup"`, `description: "Looks things up"`
- **After:** `name: "get_invoice_status"`, `description: "Returns the payment status of one invoice. Use when the user gives an invoice number."`, with `strict: true`

Your code runs the function and sends back a `function_call_output` with the same `call_id`; keep any `thought_signature` when replaying items.

### Perplexity: Choose depth with `effort`, not with wording
- **Do:** Start from an effort level. Move up a level for multi-hop or exhaustive work rather than writing "research thoroughly".
- **Before:** `effort: "fast"`, "Do very deep, exhaustive research on EU battery recycling rules"
- **After:** `effort: "high"`, "EU battery recycling obligations for manufacturers: duties, deadlines and penalties, by regulation article"

Also know:
- At the `max_steps` cap, the agent gets one final answer-only turn.
- Listing one tool changes only that tool's options; the level's other tools stay on.

### Perplexity: Do not rely on temperature for repeatability
- **Do:** Drop `temperature` and `top_p` as determinism tools. Constrain the output with a schema instead.
- **Because:** Even where supported, temperature 0 does not guarantee identical output.
- **Before:** `temperature: 0`, "Return the same format every time"
- **After:** `response_format` with a JSON Schema

### Perplexity: Use JSON Schema, and also describe the shape in the prompt
- **Do:** Set `response_format` to `json_schema`, list every must-have field in `required`, and state the expected structure in the prompt.
- **Because:** Describing the structure improves schema adherence. Fields left out of `required` may return `null`.
- **Before:** "Give me the company's CEO and headcount as JSON"
- **After:** "Return an object with `ceo` (string) and `headcount` (integer or null if not found)" plus a matching schema with both fields required

Limits: JSON Schema is the only supported format, and the old regex option has no equivalent. The first call with a new schema can take 10 to 30 seconds and may time out.

### Perplexity: Order content for prompt caching
- **Do:** Put stable material (rules, documents) first and in its own earlier message. Put the changing question in the latest message. Reuse one `prompt_cache_key` per workload.
- **When:** OpenAI and Anthropic models inside the Agent API
- **Because:** A cache read needs an exact match from the start of the prompt. Changing a question that shares a message with the document rewrites the whole message.
- **Before:** one message: "Question: what is the notice period? Document: <contract>"
- **After:** message 1: "<contract>"; message 2: "What is the notice period?"

Some models charge more for cache writes than for normal input. For one-off prompts, use `explicit` mode with no marks to avoid write charges.

### Perplexity: Resend what must persist in multi-turn runs
- **Do:** Use `previous_response_id` by default. Replay turns in `input` only to summarize, redact or drop history. Resend the instructions, tools and settings you want applied.
- **Before:** follow-up with only `previous_response_id` and "Now compare with Spain"
- **After:** the same, plus the original `instructions` and `tools`

### Perplexity: Label embedding inputs as query or document
- **Do:** With v2 models, send `input_type: "query"` or `"document"`. Do not add instruction prefixes with v1 models. Send chunks in reading order, grouped by document.
- **When:** `pplx-embed-v2-context-9b`, `pplx-embed-v2-context-0.6b`; prefix rule for the v1 models
- **Because:** v2 rejects requests without `input_type`. v1 models need no prefix.
- **Before:** `input: ["Represent this for retrieval: refund policy"]`
- **After:** `input: ["refund policy"], input_type: "query"`

v1 and v2 vectors are not interchangeable, so moving to v2 means re-indexing. At 1,024 dimensions, the two v2 sizes share a vector space, so 0.6b queries can search a 9b index.

### Perplexity: Search API: split broad topics into precise sub-queries
- **Do:** Send up to five related, specific queries in one request, and raise `max_results` accordingly.
- **When:** Search API (`POST /search`), which returns ranked results and no generated answer
- **Because:** Specific queries with context, time frame and precise terms return more relevant results. `max_results` caps the combined list, not each query.
- **Before:** `query: "heat pumps"`
- **After:** `query: ["air source heat pump cold climate COP field study 2025", "heat pump installation subsidy France 2026", "heat pump sales Europe 2026 statistics"], max_results: 20`

`max_results` runs from 1 to 20, default 10. Do not send `model` or `messages`.

### Perplexity: Write Agent API skills as routing triggers
- **Do:** Say in the description when to load the skill and when not to, name the skill in your prompt, and set `max_steps` high enough for loading plus the work.
- **When:** Agent API skills
- **Because:** The model sees only the name and description until it loads the skill, and loading uses one step. Without `max_steps`, a request gets only one.
- **Before:** description "Brand guidelines"; no `max_steps`
- **After:** description "Use for customer-facing slides and emails. Not for internal notes."; `max_steps: 8`; prompt "Follow the brand-voice skill."

## Perplexity app and Comet: writing rules

### Perplexity: State the task, context, audience and output format
- **Do:** Name the action, not just the topic. Say who it is for, supply files or name the connected tools, and specify the format.
- **When:** Perplexity app: Search/Instant, Computer
- **Because:** Vague requests get vague results. The task, not just the topic, tells Computer what to do.
- **Before:** "Our Q3 churn"
- **After:** "Using the attached churn export, find the three segments with the largest Q3 rise. Write a one-page brief for our sales director: a table, then two recommendations."

### Perplexity: Keep one goal per request, and number the steps when there are several
- **Do:** Ask for one outcome at a time. If it needs several steps, list them in order.
- **When:** Perplexity app: Search/Instant, Computer; Comet
- **Because:** Too many asks at once give a weaker result. In Comet, use ordered steps, and split a task that comes back incomplete.
- **Before:** "Research CRMs, write a policy, and plan our offsite"
- **After:** "1. Find five CRMs with EU data hosting. 2. Compare price per seat. 3. Recommend one for a team of 12."

### Perplexity: Refine in the same session; start fresh when the goal changes
- **Do:** Correct with specific follow-ups (shorter, table, more depth on section 2). Open a new task for a new goal.
- **When:** Perplexity app, especially Computer
- **Because:** This uses fewer credits.
- **Before:** a new session repeating the whole brief with "but shorter"
- **After:** in the same session: "Cut to 200 words and turn section 2 into a table"

### Perplexity: Give Deep Research a focused question plus your own files
- **Do:** Ask one focused question, attach relevant documents, then narrow with follow-ups.
- **Before:** "Tell me everything about hydrogen"
- **After:** "Is green hydrogen cost-competitive for EU ammonia plants by 2030? Use my attached cost model as the baseline and note where published estimates disagree."

Perplexity picks the models for Deep Research automatically. Use Model Council instead when you want to see where several models agree and differ.

### Perplexity: Move repeated instructions into a Project or a Skill
- **Do:** Put standing rules in Project instructions (up to 8,000 characters). Turn a recurring workflow, tone or format into a Skill.
- **When:** Projects (formerly Spaces), Computer
- **Because:** Project instructions apply to every query run in the Project. Skills avoid retyping the same guidance.
- **Before:** pasting "metric units, British English, cite primary sources" into each prompt
- **After:** that line saved once as the Project's instructions

### Perplexity: In Comet, point at the exact page
- **Do:** Reference tabs with `@tab`, or select the text first, and say which source to use. Add constraints or a role if answers are generic.
- **When:** Comet browser assistant
- **Because:** Explicit references resolve confusion about which open page you mean.
- **Before:** "Compare these plans"
- **After:** "Compare the annual price and data cap in @tab1 and @tab2 only. Two-row table."

### Perplexity: Describe images and videos as scenes
- **Do:** Images: subject, style, colors, mood, setting and intended use. Videos: scene, action and mood, with one concept per clip.
- **When:** Image and video generation in the app
- **Because:** Videos are short, so one concept fits.
- **Before:** "A coffee ad video"
- **After:** "Steam rises from a cup on a rainy windowsill, slow push-in, warm calm mood, for a 1:1 social post"
