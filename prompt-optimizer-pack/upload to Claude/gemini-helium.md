# Gemini Helium: prompting and settings guide

Use when the target is Gemini Helium (`gemini-helium`): fast, lower-cost work such as high-volume coding, parallel subagents, computer use, documents and video. Combine with `gemini-general.md`.

## Gemini Helium settings

- **`thinking_level`:** `minimal`, `low`, `medium`, `high` (default), `xhigh`. `minimal` for tagging, `low` or `medium` when speed or cost matters, `xhigh` only for hard multi-step problems. `minimal` works through the API only.
- **Remove:** `temperature`, `top_p`, `top_k`, `thinking_budget`, frequency and presence penalties, a prefilled model turn, explicit caching.
- **Output limit:** 65,536 tokens per request. More needs a higher `max_output_tokens` with `background: true`.
- **Video:** `processing` is `auto` by default; `static` samples evenly, `agentic` searches long recordings.
- **PDF:** only page images are read by default; add the text layer with `content_layers`.
- **JSON:** structured outputs, also together with tools.
- **History:** send `thought`, `processing_call` and `processing_result` steps back unchanged.

## Gemini Helium writing rules

### Gemini Helium: Start at high, then step down
- **Do:** Begin with `high`, test the other levels on your own cases with a generous `max_output_tokens`, and keep the lowest level that passes.
- **Because:** Lower levels save time and tokens; a generous cap stops truncation from distorting the comparison.
- **Before:** `thinking_level: xhigh` for every request
- **After:** `minimal` for tagging tickets, `medium` for small code edits, `high` for a multi-file bug, each checked on test cases

### Gemini Helium: Give Helium scoped work and let a stronger model plan
- **Do:** Use Neon or Carbon for the first planning turn, then pass bounded steps to Helium with `previous_interaction_id`, or run Helium as a parallel worker.
- **When:** `gemini-helium` with `gemini-4-neon` or `gemini-4-carbon`
- **Before:** `Migrate this whole service to the new API.`
- **After:** Carbon: `Write a migration plan split into independent file-level tasks, each with a pass condition.` Helium: `Do task 3 only. Edit billing.py, run its tests, report the result.`

### Gemini Helium: Never ask for tool calls as plain JSON text
- **Do:** Declare functions natively, or use structured outputs. Remove instructions such as "reply with a JSON tool call" when no tool is declared.
- **Because:** The model can return `MALFORMED_FUNCTION_CALL` when it is asked to imitate a call that was never declared.
- **Before:** `To search, output {"tool":"search","q":"..."}.`
- **After:** Declare `search(q: string)` as a function; prompt: `Search when the answer depends on facts from this year.`

### Gemini Helium: Request the PDF text layer when exact wording matters
- **Do:** Set `content_layers` to page images plus page text for contracts, tables of figures or quotations. Use text alone when layout is irrelevant.
- **Before:** PDF with default settings; `Quote clause 14.2 exactly.`
- **After:** `content_layers: ["page_image", "page_text"]`; same prompt

### Gemini Helium: Choose the video mode deliberately
- **Do:** Keep `auto` for mixed lengths. Force `static` when you need evenly spaced coverage and `agentic` to find moments in long recordings.
- **Because:** Agentic processing saves many tokens on long recordings.
- **Before:** Two-hour recording in `static`; `When is pricing discussed?`
- **After:** Same prompt with `processing: "agentic"`, plus `Give start and end timestamps.`

## Gemini Helium: what tends to go wrong

- Cut-off or empty answers when an old, low output limit is kept.
- `MALFORMED_FUNCTION_CALL` when the prompt describes a tool that was never declared.

## Moving a prompt to Gemini Helium

- From 3.8 Flash and earlier: the default level rises from `medium` to `high`, so choose it on purpose. Raise or remove output limits, and remove explicit caching, sampling values and raw-JSON tool prompts.
- From Hydrogen: `medium` thinks slightly more here; try one level lower.
