# Perplexity: overview

Last verified: 2026-12-23

**Read this first.** Most Perplexity prompting advice in circulation was written for the Sonar Chat Completions API. Perplexity's docs say support for that API ends on September 27, 2026, a date now past, and direct all new work to the **Agent API** [PPLX-06]. The former Sonar prompt guide URL now serves the migration page [PPLX-03]. This file covers the Agent API, the Search, Embeddings and Decisions APIs, and the consumer app.

**Freshness.** Rechecked on 2026-12-23: the prompt guide, models, effort and changelog pages were current, with changelog entries up to December 22, 2026 [PPLX-08]. Some other pages were stored copies from October.

## Current products and models

### Perplexity's own models

| ID | What it is | Status | Own file? |
|---|---|---|---|
| `perplexity/sonar` | Grounded search model, called through the Agent API [PPLX-04] | Listed [PPLX-04] | No: no prompting guidance specific to it was found |
| `pplx-decider-v1.3` (alias `pplx-decider-latest`) | 27B decision model, returns probabilities, not text [PPLX-19] | Current default [PPLX-19] | Yes: [pplx-decider-v1.3.md](pplx-decider-v1.3.md) |
| `pplx-decider-flash-v1.3` (alias `pplx-decider-flash-latest`) | 4B, high-volume version [PPLX-19] | Current [PPLX-19] | Covered in the same file: same request format, few differences |
| `guardian-1-decider` | Cybersecurity decision model; no `locate` questions [PPLX-19] | Current [PPLX-19] | Yes: [guardian-1-decider.md](guardian-1-decider.md) |
| `pplx-embed-v2-context-9b`, `pplx-embed-v2-context-0.6b` | Embeddings [PPLX-21] | Current [PPLX-21] | No: takes no prompt; see practice 16 |
| `pplx-embed-v1-0.6b`, `pplx-embed-v1-4b`, `pplx-embed-context-v1-0.6b`, `pplx-embed-context-v1-4b` | Earlier embeddings [PPLX-23] | Work today; to be phased out during 2027 [PPLX-23] | No |
| `sonar`, `sonar-pro`, `sonar-reasoning-pro`, `sonar-deep-research` | Old Chat Completions models | Support end date 2026-09-27 [PPLX-06] | No: superseded |

### Third-party models served by the Agent API [PPLX-04]

Prompt these using the originating provider's guidance. No separate files here, because Perplexity publishes no model-specific prompting advice for them on the pages opened.

- **Anthropic:** `anthropic/claude-fable-5-2`, `anthropic/claude-opus-5-6`, `anthropic/claude-opus-5-5`, `anthropic/claude-opus-5`, `anthropic/claude-sonnet-5-6`, `anthropic/claude-sonnet-5-5`, `anthropic/claude-sonnet-5`, `anthropic/claude-haiku-5-5`, `anthropic/claude-opus-4-8`, `anthropic/claude-opus-4-7`, `anthropic/claude-opus-4-6`, `anthropic/claude-sonnet-4-6`, `anthropic/claude-haiku-4-5`. Opus 4.5 and Sonnet 4.5 end on January 22, 2027. Fable 5.2 and Opus 5.6 are not available with zero data retention
- **OpenAI:** `openai/gpt-6.3-astra`, `openai/gpt-6.2-sol`, `openai/gpt-6.2-astra`, `openai/gpt-6.1-sol`, `openai/gpt-6.1-terra`, `openai/gpt-6-astra`, `openai/gpt-6-sol`, `openai/gpt-6-luna`, `openai/gpt-5.6-sol`, `openai/gpt-5.6-terra`, `openai/gpt-5.6-luna`, `openai/gpt-5.5`, and older models from 5.4 to 5.1
- **Google:** `google/gemini-helium`, `google/gemini-4-neon`, `google/gemini-4-carbon`, `google/gemini-4-hydrogen`, `google/gemini-3.8-flash`, `google/gemini-3.6-flash`, `google/gemini-3.5-flash-lite`, and older previews
  - The list also names Gemini 4 Argon, 3.7 Flash and 3.5 Flash. Google now sends requests for these to other models: see the [Gemini overview](../google-gemini/overview.md). Choose Carbon, 3.8 Flash or 3.6 Flash directly.
- **xAI:** `xai/grok-4.7`, `xai/grok-4.6`, `xai/grok-4.5`, `xai/grok-4.3`, `xai/grok-4.20-reasoning`, `xai/grok-4.20-non-reasoning`
- **Hosted by Perplexity:** `perplexity/hydra-1-flash`, `perplexity/glm-5.3`, `perplexity/glm-5.3-flash`, `perplexity/deepseek-v4-pro-0813`, `perplexity/kimi-k3`, `perplexity/nemotron-3.5-super-120b-a12b`

Limits that change a request [PPLX-04]:
- `perplexity/hydra-1-flash`: for structured output, name every schema key in the prompt.
- `perplexity/deepseek-v4-pro-0813`: no structured output, and leave out `reasoning`. Leave it out for `xai/grok-4.20-reasoning` too.
- `openai/gpt-5.1`: rejects `xhigh` and `max` effort.

`max_output_tokens` is optional for every model, Claude included. If you set it, it limits the whole run [PPLX-04]. Before November 2026 Claude models needed it [PPLX-08].

### Effort levels (Agent API) [PPLX-07]

`effort` replaced `preset` in October 2026; `preset` survives as a deprecated alias [PPLX-08].

| `effort` | Model | Max steps | Reasoning | Tools | Replaces |
|---|---|---|---|---|---|
| `fast` | `openai/gpt-6-luna` | 1 | none | web_search | `sonar`, `sonar-pro` |
| `low` | `openai/gpt-6-luna` | 5 | minimal | web_search, fetch_url | `sonar-reasoning-pro` |
| `medium` | `openai/gpt-6-luna` | 15 | medium | web_search, fetch_url | none given |
| `high` | `openai/gpt-6.1-terra` | 40 | medium | web_search, fetch_url, sandbox, browser, code-driven tool calls | `sonar-deep-research` |
| `xhigh` | `openai/gpt-6.2-sol` | 300 | high | web_search, finance_search, sandbox, browser, code-driven tool calls | none given |
| `ultra` | `anthropic/claude-opus-5-5` leading three `openai/gpt-6.2-sol` agents | not listed | not listed | web_search, finance_search, sandbox, browser | none given |

These levels changed several times in December: `medium` moved to another model on December 17 and back on December 22 [PPLX-08]. Pin a dated version, such as `high@2026-12-10.0`, for stable results [PPLX-07].

The "Replaces" column comes from [PPLX-06].

### Consumer app

- Search and Computer are merging into one prompt box with an effort selector: **Instant** (the renamed Search), **Light, Standard, High, Ultra**, and **Custom**. Rollout is gradual, first on the web for Free and Pro users outside the US; elsewhere the older layout remains [PPLX-25].
- A specific model can be chosen only in Custom, not in Instant [PPLX-25].
- Models listed for Pro as of October 17, 2026: GPT-6.1 Sol, Gemini 3.8 Flash, Claude Sonnet 5.5, Kimi K3, GLM 5.3, Grok 4.7, Nemotron 3.5 Super VL. Max adds GPT-6 Astra, Gemini 4 Argon, Claude Opus 5.5 and Claude Fable 5.1. The in-app selector is authoritative [PPLX-26].
- Spaces are now called **Projects** in the help center [PPLX-28].

## Practices: API

### 1. Put lasting rules in `instructions` and the question in `input`
- **Practice:** Put role, tone, language, citation style, formatting and prohibitions in `instructions`. Put only the current task in `input`.
- **Applies to:** Agent API, all models
- **Why it works:** `instructions` applies on every turn, while `input` is the task and seeds the first search query [PPLX-01][PPLX-02]. Style rules mixed into `input` can therefore dilute the search (inference).
- **Example:**
  - Before: `input`: "You are a careful analyst. Use short sentences and cite domains. What did Ørsted report?"
  - After: `instructions`: "Careful energy analyst. Short sentences. Cite each figure by domain." `input`: "Ørsted offshore wind impairment charges, Q3 2026, in DKK"
- **Evidence:** [PPLX-01], [PPLX-02], T1, High

### 2. Know that custom `instructions` erase the effort level's prompt
- **Practice:** With `effort` set, omit `instructions` unless you need app-specific behavior. If you do set it, restate the search, citation and completeness rules you still need.
- **Applies to:** Agent API with `effort`
- **Why it works:** Your text replaces the built-in system prompt; it is not appended. The built-in prompts carry rules such as searching before answering, plain keyword queries, inline citations and always finishing with a full answer [PPLX-07].
- **Example:**
  - Before: `effort: "medium"`, `instructions`: "Answer in French."
  - After: `effort: "medium"`, `instructions`: "Answer in French. Search before answering, using plain keyword queries. Cite sources inline by result id. Always end with a complete answer."
- **Evidence:** [PPLX-01], [PPLX-02], [PPLX-07], T1, High

### 3. Write `input` in the words the target pages would use
- **Practice:** Name entities, the time range and the unit expected in the answer. Use vocabulary likely to appear on relevant pages, and add context to separate ambiguous terms.
- **Applies to:** Agent API; the same rule applies to Search API queries
- **Why it works:** The wording feeds retrieval, so vague input yields vague searches [PPLX-01].
- **Example:**
  - Before: "How is Mercury doing?"
  - After: "Mercury (US business banking startup): total customer deposits in USD, latest figure reported in 2026"
- **Evidence:** [PPLX-01], [PPLX-02], [PPLX-14], T1, High

### 4. Set hard limits on sources, dates and places with parameters, not prose
- **Practice:** Use the `web_search` tool's `filters` and `user_location` for anything that must hold.
- **Applies to:** Agent API `web_search`
- **Why it works:** Parameters are enforced on each call; prose limits can drift over turns [PPLX-01].
- **Example:**
  - Before: `input`: "Only use nasa.gov and only pages from this year. Artemis schedule changes?"
  - After: `input`: "Artemis III launch schedule changes and stated causes" with `filters: {"search_domain_filter": ["nasa.gov"], "search_after_date_filter": "01/01/2026"}`
- **Evidence:** [PPLX-01], [PPLX-02], [PPLX-11], T1, High

Filter reference [PPLX-11]:

| Control | Rule |
|---|---|
| `search_domain_filter` | Up to 20 domains or URLs. Prefix `-` to exclude. Never mix allow and deny entries in one request |
| `search_recency_filter` | `hour`, `day`, `week`, `month`, `year` |
| `search_after_date_filter`, `search_before_date_filter` | Publication date, `MM/DD/YYYY` |
| `last_updated_after_filter`, `last_updated_before_filter` | Update date, `MM/DD/YYYY` |
| `user_location` | Beside `filters`, not inside it. `country` is an ISO two-letter code; coordinates need `country` too |
| `max_results` | 1 to 50 per call, shared across reformulated queries |
| `max_tokens`, `max_tokens_per_page` | Total and per-page search context caps; the documented way to tune depth [PPLX-07] |
| `search_type` | `fast` for routine loops, `web` for rare or hard questions. Effort levels default to `fast` |

### 5. Give explicit permission to find nothing, and require near-misses to be disclosed
- **Practice:** Tell the model to say when no relevant result was found, and to flag a result that matches only partly (another year, a parent company, a similar product) before using it.
- **Applies to:** Agent API
- **Why it works:** Perplexity documents both rules as ways to reduce hallucination. Risk is highest for paywalled or login-only content, private documents, repeated off-target results, and very recent events [PPLX-01].
- **Example:**
  - Before: "What was Acme GmbH's 2025 revenue?"
  - After: "What was Acme GmbH's 2025 revenue? If no source gives it, say so. If you find only another year or the parent group's figure, state that mismatch first."
- **Evidence:** [PPLX-01], T1, High

### 6. Never ask for URLs in the answer text; read them from the response
- **Practice:** Ask for citation markers or domain names in prose. Take links from the `search_results` items in the output, collecting all of them, since there is one per search.
- **Applies to:** Agent API, including structured output
- **Why it works:** The model can mistype or paraphrase URLs, and links generated inside JSON may be broken or invented [PPLX-01][PPLX-12].
- **Example:**
  - Before: "List five studies with their full URLs."
  - After: "List five studies: title, year, main finding, and the result id in brackets." Your code maps each id to its `url`.
- **Evidence:** [PPLX-01], [PPLX-11], [PPLX-12], T1, High

### 7. Ask for inline citations when you write your own instructions
- **Practice:** Specify the marker format, tied to result ids. In parsers, expect `[1]` at `fast` and source-typed markers such as `[web:1]` at `low`, `medium` and `high`.
- **Applies to:** Agent API
- **Why it works:** The search tool does not add citations by itself [PPLX-11]; the effort levels' built-in prompts request them [PPLX-07], and custom instructions remove those prompts.
- **Example:**
  - Before: `instructions`: "Be concise."
  - After: `instructions`: "Be concise. After each factual sentence, add the supporting result id in brackets, such as [2]."
- **Evidence:** [PPLX-05], [PPLX-07], [PPLX-11], T1, High

### 8. Cap list length
- **Practice:** State the number of items wanted.
- **Applies to:** Agent API
- **Why it works:** Otherwise the model chooses an arbitrary length [PPLX-01].
- **Example:**
  - Before: "Which vendors sell vector databases?"
  - After: "Top 5 vector database vendors by disclosed 2026 funding, one line each"
- **Evidence:** [PPLX-01], T1, High

### 9. Keep `instructions` short, and do not explain built-in tools
- **Practice:** Remove tool tutorials, output schemas and retrieval limits from `instructions`. Use `response_format` and filters instead.
- **Applies to:** Agent API
- **Why it works:** Instructions are reprocessed on each step, so extra text compounds. Built-in tools need no description of when or how to call them [PPLX-01].
- **Example:**
  - Before: "You have a web_search tool. Call it whenever you need facts. Return JSON with keys..."
  - After: "Pharma analyst. Prefer regulator sources. Flag uncertainty." plus `response_format`
- **Evidence:** [PPLX-01], [PPLX-02], [PPLX-13], T1, High

### 10. Put custom-function guidance in the function definition
- **Practice:** Write a clear `description` and parameter schema for each function; this is where the model learns when to use it.
- **Applies to:** Agent API, `type: "function"`
- **Why it works:** Custom tools rely on their own description and schema [PPLX-01]. An empty description returns HTTP 400 [PPLX-16].
- **Example:**
  - Before: `name: "lookup"`, `description: "Looks things up"`
  - After: `name: "get_invoice_status"`, `description: "Returns the payment status of one invoice. Use when the user gives an invoice number."`, with `strict: true`
- **Evidence:** [PPLX-01], [PPLX-10], [PPLX-16], T1, High

Your code runs the function and sends back a `function_call_output` with the same `call_id`; keep any `thought_signature` when replaying items [PPLX-16].

### 11. Choose depth with `effort`, not with wording
- **Practice:** Start from an effort level. Move up a level for multi-hop or exhaustive work rather than writing "research thoroughly".
- **Applies to:** Agent API
- **Why it works:** The level sets the model, step budget, reasoning, tools and token limits together [PPLX-07]. Wording cannot raise a step cap (inference).
- **Example:**
  - Before: `effort: "fast"`, "Do very deep, exhaustive research on EU battery recycling rules"
  - After: `effort: "high"`, "EU battery recycling obligations for manufacturers: duties, deadlines and penalties, by regulation article"
- **Evidence:** [PPLX-06], [PPLX-07], [PPLX-13], T1, High

Settings that cause surprises:
- `effort` is not `reasoning.effort`; the latter controls only the chosen model's reasoning [PPLX-07].
- Without an effort level, `max_steps` defaults to 1. At the cap, the agent gets one final answer-only turn [PPLX-13].
- An empty `tools: []` does not switch off an effort level's tools; set `max_tool_calls: 0` [PPLX-01].
- Listing one tool changes only that tool's options; the level's other tools stay on [PPLX-07].
- Dynamic levels can change model over time. Pin a dated version, such as `fast@2026-10-16.0`, for stable prompts [PPLX-07].
- `{{current_date}}` is filled in only inside default instructions. In your own, insert the real date [PPLX-07].

### 12. Do not rely on temperature for repeatability
- **Practice:** Drop `temperature` and `top_p` as determinism tools. Constrain the output with a schema instead.
- **Applies to:** Agent API. Both are silently ignored for the GPT-5, o1 and o3 families, including `openai/gpt-5.6-sol`. The page read does not state the behavior for GPT-6 models
- **Why it works:** Even where supported, temperature 0 does not guarantee identical output [PPLX-05]. Using a schema as the substitute is an inference.
- **Example:**
  - Before: `temperature: 0`, "Return the same format every time"
  - After: `response_format` with a JSON Schema
- **Evidence:** [PPLX-05], T1, High

### 13. Use JSON Schema, and also describe the shape in the prompt
- **Practice:** Set `response_format` to `json_schema`, list every must-have field in `required`, and state the expected structure in the prompt.
- **Applies to:** Agent API
- **Why it works:** Describing the structure improves schema adherence. Fields left out of `required` may return `null` [PPLX-12].
- **Example:**
  - Before: "Give me the company's CEO and headcount as JSON"
  - After: "Return an object with `ceo` (string) and `headcount` (integer or null if not found)" plus a matching schema with both fields required
- **Evidence:** [PPLX-12], T1, High

Limits: JSON Schema is the only supported format, and the old regex option has no equivalent [PPLX-05][PPLX-12]. The first call with a new schema can take 10 to 30 seconds and may time out [PPLX-12].

### 14. Order content for prompt caching
- **Practice:** Put stable material (rules, documents) first and in its own earlier message. Put the changing question in the latest message. Reuse one `prompt_cache_key` per workload.
- **Applies to:** Agent API; the message-level behavior is documented for OpenAI and Anthropic models
- **Why it works:** A cache read needs an exact match from the start of the prompt. Changing a question that shares a message with the document rewrites the whole message [PPLX-09].
- **Example:**
  - Before: one message: "Question: what is the notice period? Document: <contract>"
  - After: message 1: "<contract>"; message 2: "What is the notice period?"
- **Evidence:** [PPLX-09], T1, High

Some models charge more for cache writes than for normal input. For one-off prompts, use `explicit` mode with no marks to avoid write charges [PPLX-09].

### 15. Resend what must persist in multi-turn runs
- **Practice:** Use `previous_response_id` by default. Replay turns in `input` only to summarize, redact or drop history. Resend the instructions, tools and settings you want applied.
- **Applies to:** Agent API
- **Why it works:** The docs say to keep sending any new instructions, tools or settings with a follow-up. They do not say whether earlier instructions carry over [PPLX-18], so resending is the safe choice (inference).
- **Example:**
  - Before: follow-up with only `previous_response_id` and "Now compare with Spain"
  - After: the same, plus the original `instructions` and `tools`
- **Evidence:** [PPLX-17], [PPLX-18], T1, High for the mechanism, inference for the resend advice

### 16. Label embedding inputs as query or document
- **Practice:** With v2 models, send `input_type: "query"` or `"document"`. Do not add instruction prefixes with v1 models. Send chunks in reading order, grouped by document.
- **Applies to:** `pplx-embed-v2-context-9b`, `pplx-embed-v2-context-0.6b`; prefix rule for the v1 models
- **Why it works:** v2 rejects requests without `input_type` [PPLX-21]. v1 models are documented as needing no prefix [PPLX-22].
- **Example:**
  - Before: `input: ["Represent this for retrieval: refund policy"]`
  - After: `input: ["refund policy"], input_type: "query"`
- **Evidence:** [PPLX-21], [PPLX-22], [PPLX-23], T1, High

v1 and v2 vectors are not interchangeable, so moving to v2 means re-indexing. At 1,024 dimensions, the two v2 sizes share a vector space, so 0.6b queries can search a 9b index [PPLX-21].

### 17. Search API: split broad topics into precise sub-queries
- **Practice:** Send up to five related, specific queries in one request, and raise `max_results` accordingly.
- **Applies to:** Search API (`POST /search`), which returns ranked results and no generated answer
- **Why it works:** Specific queries with context, time frame and precise terms return more relevant results [PPLX-14]. `max_results` caps the combined list, not each query [PPLX-15].
- **Example:**
  - Before: `query: "heat pumps"`
  - After: `query: ["air source heat pump cold climate COP field study 2025", "heat pump installation subsidy France 2026", "heat pump sales Europe 2026 statistics"], max_results: 20`
- **Evidence:** [PPLX-14], [PPLX-15], T1, High

`max_results` runs from 1 to 20, default 10. Do not send `model` or `messages` [PPLX-15].

## Practices: app (Search/Instant, Computer, Deep Research, Projects, Comet)

### 18. State the task, context, audience and output format
- **Practice:** Name the action, not just the topic. Say who it is for, supply files or name the connected tools, and specify the format.
- **Applies to:** Perplexity app: Search/Instant, Computer
- **Why it works:** Vague requests get vague results [PPLX-24]. The task, not just the topic, tells Computer what to do [PPLX-31].
- **Example:**
  - Before: "Our Q3 churn"
  - After: "Using the attached churn export, find the three segments with the largest Q3 rise. Write a one-page brief for our sales director: a table, then two recommendations."
- **Evidence:** [PPLX-24], [PPLX-30], [PPLX-31], T1, High

### 19. Keep one goal per request, and number the steps when there are several
- **Practice:** Ask for one outcome at a time. If it needs several steps, list them in order.
- **Applies to:** Perplexity app: Search/Instant, Computer; Comet
- **Why it works:** The help center warns against asking for too much at once [PPLX-30]. Comet's guide recommends ordered steps, and splitting tasks that come back incomplete [PPLX-29].
- **Example:**
  - Before: "Research CRMs, write a policy, and plan our offsite"
  - After: "1. Find five CRMs with EU data hosting. 2. Compare price per seat. 3. Recommend one for a team of 12."
- **Evidence:** [PPLX-24], [PPLX-29], [PPLX-30], [PPLX-31], T1, High

### 20. Refine in the same session; start fresh when the goal changes
- **Practice:** Correct with specific follow-ups (shorter, table, more depth on section 2). Open a new task for a new goal.
- **Applies to:** Perplexity app, especially Computer
- **Why it works:** Perplexity recommends this to use credits carefully [PPLX-31].
- **Example:**
  - Before: a new session repeating the whole brief with "but shorter"
  - After: in the same session: "Cut to 200 words and turn section 2 into a table"
- **Evidence:** [PPLX-24], [PPLX-29], [PPLX-31], T1, High

### 21. Give Deep Research a focused question plus your own files
- **Practice:** Ask one focused question, attach relevant documents, then narrow with follow-ups.
- **Applies to:** Deep Research in the app
- **Why it works:** It can analyze your material alongside web sources [PPLX-24]. It refines its own research plan as it reads [PPLX-27], so a clear target matters more than a list of searches (inference).
- **Example:**
  - Before: "Tell me everything about hydrogen"
  - After: "Is green hydrogen cost-competitive for EU ammonia plants by 2030? Use my attached cost model as the baseline and note where published estimates disagree."
- **Evidence:** [PPLX-24], [PPLX-27], T1, High

Perplexity picks the models for Deep Research automatically [PPLX-26]. Use Model Council instead when you want to see where several models agree and differ [PPLX-32].

### 22. Move repeated instructions into a Project or a Skill
- **Practice:** Put standing rules in Project instructions (up to 8,000 characters). Turn a recurring workflow, tone or format into a Skill.
- **Applies to:** Projects (formerly Spaces), Computer
- **Why it works:** Project instructions apply to every query run in the Project [PPLX-28]. Skills avoid retyping the same guidance [PPLX-31].
- **Example:**
  - Before: pasting "metric units, British English, cite primary sources" into each prompt
  - After: that line saved once as the Project's instructions
- **Evidence:** [PPLX-28], [PPLX-31], T1, High

### 23. In Comet, point at the exact page
- **Practice:** Reference tabs with `@tab`, or select the text first, and say which source to use. Add constraints or a role if answers are generic.
- **Applies to:** Comet browser assistant
- **Why it works:** Explicit references resolve confusion about which open page you mean [PPLX-29].
- **Example:**
  - Before: "Compare these plans"
  - After: "Compare the annual price and data cap in @tab1 and @tab2 only. Two-row table."
- **Evidence:** [PPLX-29], T1, High. The page is undated with a 2025 footer, so it is older than the other sources

### 24. Describe images and videos as scenes
- **Practice:** Images: subject, style, colors, mood, setting and intended use. Videos: scene, action and mood, with one concept per clip.
- **Applies to:** Image and video generation in the app
- **Why it works:** Videos are short, so one concept fits [PPLX-24].
- **Example:**
  - Before: "A coffee ad video"
  - After: "Steam rises from a cup on a rainy windowsill, slow push-in, warm calm mood, for a 1:1 social post"
- **Evidence:** [PPLX-24], T1, High

### 25. Write Agent API skills as routing triggers
- **Practice:** Say in the description when to load the skill and when not to, name the skill in your prompt, and set `max_steps` high enough for loading plus the work.
- **Applies to:** Agent API skills
- **Why it works:** The model sees only the name and description until it loads the skill, and loading uses one step. Without `max_steps`, a request gets only one.
- **Example:**
  - Before: description "Brand guidelines"; no `max_steps`
  - After: description "Use for customer-facing slides and emails. Not for internal notes."; `max_steps: 8`; prompt "Follow the brand-voice skill."
- **Evidence:** [PPLX-37], T1, High. Read from an October copy.

### 26. Take links from the results, not from the JSON
- **Practice:** Leave link fields out of your schema and collect sources from `search_results` in the response.
- **Applies to:** Agent API with `response_format`
- **Why it works:** Links written inside JSON can be malformed or invented.
- **Example:**
  - Before: schema with `source_url`
  - After: schema with `claim` and `source_name`; links read from `search_results`
- **Evidence:** [PPLX-35], [PPLX-01], T1, High

## What is not officially documented

As of 2026-12-22, the pages opened contain no Perplexity guidance on few-shot examples, chain-of-thought wording, XML tags, emphatic wording or response prefilling. The current prompt guide says `instructions` is re-read each turn and `input` seeds the first query. `instructions` applies on every turn, and the guide says a grounding rule placed there covers the first search and every follow-up [PPLX-01]. Older advice on these points described the Sonar API; do not assume it still applies.

## Conflicts found

| Topic | Conflict | How handled |
|---|---|---|
| Sonar status | Support ends 2026-09-27 [PPLX-06], yet `perplexity/sonar` is listed as a current Agent API model [PPLX-04] | Different things: the old endpoint and its four models ended; one Sonar model remains in the Agent API |
| Decider version | Quickstart and changelog say v1.2 [PPLX-20][PPLX-08]; the Decisions page says v1.3 [PPLX-19] | The Decisions page is newer; used v1.3 |
| Turning tools off | An October copy of the prompt guide named `tools_disabled: true`; the current one gives `max_tool_calls: 0` [PPLX-01] | Used the current page |
| Retired Gemini models | The current list still includes Gemini 4 Argon, 3.7 Flash and 3.5 Flash [PPLX-04], which Google reroutes | Use the models Google routes them to |
| Embeddings version | Two reference pages list only v1 [PPLX-22][PPLX-23]; the cookbook documents v2 [PPLX-21] | The v1 copies date from October; treated v2 as current |
| `max_results` | 1 to 50 in the Agent API tool [PPLX-11], 1 to 20 in the Search API [PPLX-15] | Separate products; both are correct in context |
| App modes | Older pages describe Search, Pro Search and Research modes [PPLX-26][PPLX-27]; the newest describes effort levels [PPLX-25] | Rollout is gradual, so both may be seen |
| Deep Research limits | Rolling usage limits [PPLX-27] versus no separate monthly limit, drawing on Instant usage [PPLX-25] | Preferred the newer page where the new layout is live |

## Documentation index

- Full index: https://docs.perplexity.ai/llms.txt [PPLX-33]
- Prompt guide: https://docs.perplexity.ai/docs/agent-api/prompt-guide [PPLX-01]
- Effort levels: https://docs.perplexity.ai/docs/agent-api/effort [PPLX-07]
- Models: https://docs.perplexity.ai/docs/agent-api/models [PPLX-04]
- Changelog: https://docs.perplexity.ai/docs/resources/changelog [PPLX-08]
- Sonar migration, field by field: https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/how-to [PPLX-05]
- App tips: https://www.perplexity.ai/help-center/en/articles/13645819-tips-for-getting-better-answers-from-perplexity [PPLX-24]
