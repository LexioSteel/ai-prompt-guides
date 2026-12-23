# Gemini 4 Hydrogen
Last verified: 2026-12-22

Exact ID: `gemini-4-hydrogen`. Released 12 November 2026, no shutdown date announced [GEM-15]. **Google now recommends moving to Gemini Helium** [GEM-14]. Use this file to maintain existing prompts. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
Everyday coding, web apps, document pipelines and parallel subagents [GEM-20]. It is the default model of the managed Antigravity agent [GEM-14] [GEM-19].

## Context window
1,048,576 tokens shared by input, thinking and output; 65,536 output tokens per request unless `background: true` is used with a higher cap. [GEM-19]

## Reasoning or effort controls
`thinking_level`: `low`, `medium`, `high` (default), `xhigh`. `minimal` returns an error. [GEM-19]

## Parameters
- **Remove:** `temperature`, `top_p`, `top_k`. In-range values are ignored; out-of-range values return a 400. [GEM-19]
- **Not supported:** explicit caching. Implicit caching starts at 4,096 prompt tokens. [GEM-19]

## Output-format control
Structured outputs, including combined with tools (preview). [GEM-19] [GEM-40]

## Tool use
Function calling and agentic video understanding. Search and Maps grounding require a paid tier. [GEM-19]

## Practices
### 1. Do not use xhigh on simple prompts
- **Practice:** Start with `high` and reserve `xhigh` for hard, multi-step problems.
- **Applies to:** `gemini-4-hydrogen`, API
- **Why it works:** Google warns that `xhigh` can overthink simple prompts and adds delay and tokens.
- **Example:**
  - Before: `xhigh` with `Fix the typo in the header.`
  - After: `low` with the same prompt; `xhigh` only for `Find the race condition in this scheduler.`
- **Evidence:** [GEM-19], T1, High

### 2. Declare tools natively
- **Practice:** Do not ask for tool calls as raw JSON text. Declare the function, or use structured outputs.
- **Applies to:** `gemini-4-hydrogen`, API
- **Why it works:** Undeclared calls can produce `MALFORMED_FUNCTION_CALL`.
- **Example:**
  - Before: `Return {"action":"lookup","id":...} to look up an order.`
  - After: Declare `lookup_order(id)`; prompt: `Look up the order before answering status questions.`
- **Evidence:** [GEM-19], T1, High

## Known failure modes
- Low output caps kept from older models truncate answers. [GEM-19]
- Changed or duplicated thought signatures break client-managed histories. [GEM-19]

## Changes from the previous version
From 3.8 Flash: default thinking rises from `medium` to `high`; sampling parameters and explicit caching are gone. Google says it flags missing context instead of guessing and runs searches in parallel (vendor claim). [GEM-19]
