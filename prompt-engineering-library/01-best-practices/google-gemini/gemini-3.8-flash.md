# Gemini 3.8 Flash
Last verified: 2026-12-23

Exact ID: `gemini-3.8-flash`. Released 2 September 2026, no shutdown date announced [GEM-15]. **Google now recommends moving to Gemini Helium** [GEM-14]. Provider-wide practices are in [overview.md](overview.md).

Google's "What's new" page gives level-by-level advice but no other prompt-writing guidance [GEM-46].

## Model purpose
Long-running software engineering, autonomous agents and enterprise workflows at Flash speed and cost. [GEM-06]

## Context window
1,048,576 input tokens and 65,536 output tokens, as separate budgets. [GEM-06] [GEM-17]

## Reasoning or effort controls
`thinking_level`: `low`, `medium` (default), `high`. `minimal` returns an error. [GEM-06] [GEM-23]

- `low`: real-time chat, drafts, quick analysis. [GEM-46]
- `medium`: complex code and agents. [GEM-46]
- `high`: math and difficult multi-step work. [GEM-46]

## Parameters
- **Supported:** `thinking_level`, caching. [GEM-06]
- **Remove:** `temperature`, `top_p`, `top_k`. In-range values are ignored; out-of-range values return a 400. [GEM-22] Also remove `candidate_count` and prefilled model turns. [GEM-46]

## Output-format control
Structured outputs, including combined with tools (preview). Text output only. [GEM-06] [GEM-40]

## Tool use
Function calling, code execution, computer use, file search, Google Search, Google Maps and URL context. No Live API. [GEM-06]

## Practices
### 1. Replace `minimal` with `low`
- **Practice:** When moving a prompt from a model that used `minimal`, set `low` and test again.
- **Applies to:** `gemini-3.8-flash`, API
- **Why it works:** `minimal` is rejected; `low` is the lowest level available.
- **Example:**
  - Before: `thinking_level: minimal` with `Tag this ticket.`
  - After: `thinking_level: low` with `Tag this ticket as billing, bug or other. Return the tag only.`
- **Evidence:** [GEM-06], T1, High

### 2. Check four things before moving to Helium
- **Practice:** Raise or remove low output caps, choose a thinking level on purpose, remove explicit caching, and replace raw-JSON tool prompts with declared tools.
- **Applies to:** Prompts moving from `gemini-3.8-flash` to `gemini-helium`, API
- **Why it works:** Helium defaults to `high` instead of `medium`, shares one window for input and output, and does not support explicit caching.
- **Example:**
  - Before: ID changed; `max_output_tokens: 8192` kept, level unset
  - After: ID changed; cap removed; `thinking_level: medium`; retested
- **Evidence:** [GEM-16], T1, High

## Known failure modes
`thinking_level: minimal` returns an error [GEM-06]. It works in small steps and checks itself, so long tasks can use more tokens [GEM-46]. Text before a tool call can cause `Malformed_Function_Call` errors [GEM-46].

## Changes from the previous version
Gemini 3.6 Flash accepts `minimal`; 3.8 Flash does not. Both default to `medium` [GEM-23]. Requests to the older `gemini-3.7-flash` are routed to 3.8 Flash [GEM-15].
