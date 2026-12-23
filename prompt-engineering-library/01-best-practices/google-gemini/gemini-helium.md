# Gemini Helium
Last verified: 2026-12-23

Exact ID: `gemini-helium`. Released 18 December 2026, no shutdown date announced [GEM-15]. Free and paid API tiers [GEM-14]. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
Fast, lower-cost Gemini for high-volume coding, parallel worker subagents, computer use, knowledge work, and document and video pipelines [GEM-14]. Google names it as the replacement for Gemini 4 Hydrogen and for 3.8, 3.6 and 3 Flash [GEM-14]. For problems that need deeper reasoning, it points to Neon or Carbon [GEM-14].

## Context window
- 1,048,576 tokens shared by input, thinking and output. [GEM-16]
- Output is capped at 65,536 tokens per request, streaming or not. Going past that needs a higher `max_output_tokens`, up to 1,048,576. Use `background: true`, or let a current SDK continue automatically [GEM-16] [GEM-21].

## Reasoning or effort controls
`thinking_level`: `minimal`, `low`, `medium`, `high` (default), `xhigh`. [GEM-16] [GEM-23]

- `minimal`: close to no thinking. Helium is the only Gemini 4-generation text model that accepts it [GEM-14] [GEM-23]. It is available through the API, not in Antigravity [GEM-21].
- `low`, `medium`: when latency or cost matters. [GEM-16]
- `high`: starting point. [GEM-16]
- `xhigh`: only for hard, multi-step problems. [GEM-16]

## Parameters
- **Supported:** `thinking_level`, `max_output_tokens`, `background`, `previous_interaction_id`. [GEM-16]
- **Remove:** `temperature` and `top_p` are ignored when in range and return a 400 error when out of range. `top_k` always returns a 400 in the Interactions API. [GEM-16]
- **Return a 400 on Google Cloud:** `thinking_budget`, frequency and presence penalties, and a prefilled model turn. [GEM-21]
- **Not supported:** explicit caching. Implicit caching starts automatically at 4,096 prompt tokens. [GEM-16]
- **Video:** `processing` is `auto` by default: short clips are sampled once, long videos are explored in several steps. `static` forces fixed 1 FPS sampling; `agentic` forces exploration. [GEM-16]
- **PDF:** only page images are sent by default. `content_layers` can add the extracted text. [GEM-16]

## Output-format control
Structured outputs, including combined with tools (preview). [GEM-40]

## Tool use
Google Search, code execution, function calling, computer use and structured outputs [GEM-14]. Declare tools through the API; see practice 3. Search and Maps grounding are not available on the free tier [GEM-16].

Google suggests planning with Neon or Carbon and giving Helium the execution steps [GEM-16] [GEM-21].

## Practices
### 1. Start at high, then step down
- **Practice:** Begin with `high`, test the other levels on your own cases with a generous `max_output_tokens`, and keep the lowest level that passes.
- **Applies to:** `gemini-helium`, API
- **Why it works:** Lower levels save time and tokens; a generous cap stops truncation from distorting the comparison.
- **Example:**
  - Before: `thinking_level: xhigh` for every request
  - After: `minimal` for tagging tickets, `medium` for small code edits, `high` for a multi-file bug, each checked on test cases
- **Evidence:** [GEM-16], [GEM-23], T1, High

### 2. Give Helium scoped work and let a stronger model plan
- **Practice:** Use Neon or Carbon for the first planning turn, then pass bounded steps to Helium with `previous_interaction_id`, or run Helium as a parallel worker.
- **Applies to:** `gemini-helium` with `gemini-4-neon` or `gemini-4-carbon`, API
- **Why it works:** The costly reasoning happens once and the many smaller steps run on the cheaper model (inference).
- **Example:**
  - Before: `Migrate this whole service to the new API.`
  - After: Carbon: `Write a migration plan split into independent file-level tasks, each with a pass condition.` Helium: `Do task 3 only. Edit billing.py, run its tests, report the result.`
- **Evidence:** [GEM-14], [GEM-16], [GEM-21], T1, High

### 3. Never ask for tool calls as plain JSON text
- **Practice:** Declare functions natively, or use structured outputs. Remove instructions such as "reply with a JSON tool call" when no tool is declared.
- **Applies to:** `gemini-helium`; also stated for Neon and Hydrogen, API
- **Why it works:** The model can return `MALFORMED_FUNCTION_CALL` when it is asked to imitate a call that was never declared.
- **Example:**
  - Before: `To search, output {"tool":"search","q":"..."}.`
  - After: Declare `search(q: string)` as a function; prompt: `Search when the answer depends on facts from this year.`
- **Evidence:** [GEM-16], [GEM-17], [GEM-19], [GEM-21], T1, High

### 4. Request the PDF text layer when exact wording matters
- **Practice:** Set `content_layers` to page images plus page text for contracts, tables of figures or quotations. Use text alone when layout is irrelevant.
- **Applies to:** `gemini-helium`, API
- **Why it works:** By default the model only sees rendered pages; the text layer gives it the characters as well (inference).
- **Example:**
  - Before: PDF with default settings; `Quote clause 14.2 exactly.`
  - After: `content_layers: ["page_image", "page_text"]`; same prompt
- **Evidence:** [GEM-16], T1, High (setting); the use case is an inference

### 5. Choose the video mode deliberately
- **Practice:** Keep `auto` for mixed lengths. Force `static` when you need evenly spaced coverage and `agentic` to find moments in long recordings.
- **Applies to:** `gemini-helium`, API
- **Why it works:** Google reports large token savings for agentic processing of long recordings. The choice of case for each mode is an inference.
- **Example:**
  - Before: Two-hour recording in `static`; `When is pricing discussed?`
  - After: Same prompt with `processing: "agentic"`, plus `Give start and end timestamps.`
- **Evidence:** [GEM-16], [GEM-21], T1, High

## Known failure modes
- `medium` is set slightly higher than on Hydrogen, so retest old `medium` workloads. [GEM-21]
- Truncated or empty answers when an old, low `max_output_tokens` is kept: thinking counts toward it. [GEM-16] [GEM-23]
- `MALFORMED_FUNCTION_CALL` from undeclared tools. [GEM-16]
- Lost continuity in stateless mode if `thought`, `processing_call` or `processing_result` steps are not sent back unchanged. [GEM-16]

## Changes from the previous version
- **From Gemini 4 Hydrogen:** change the ID; `minimal` is new; check the new video and PDF defaults [GEM-16]. Google reports the same top intelligence score as Hydrogen with over 40% fewer output tokens at the default level (vendor claim) [GEM-21].
- **From 3.8 Flash and earlier:** the default level rises from `medium` to `high`; raise low output caps; remove explicit caching, sampling parameters and raw-JSON tool prompts. [GEM-16]

