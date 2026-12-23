# Gemini 3.5 Flash-Lite
Last verified: 2026-12-23

Exact ID: `gemini-3.5-flash-lite`. Released 21 July 2026 [GEM-15]. Google's suggestion for the cheapest high-volume work [GEM-14]. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
High-throughput extraction, routing, classification and document parsing. [GEM-47]

## Context window
1M input tokens; 64K output tokens. [GEM-47]

## Reasoning or effort controls
`thinking_level`: `minimal` (default), `low`, `medium`, `high`. [GEM-47] [GEM-23]

## Parameters
Remove `temperature`, `top_p`, `top_k`, `candidate_count` and prefilled model turns, as for [3.6 Flash](gemini-3.6-flash.md). [GEM-47]

## Output-format control
System instructions or structured outputs. [GEM-47]

## Tool use
Built-in tools, code execution, search, MCP and computer use. [GEM-47]

## Practices
### 1. Raise thinking for agents
- **Practice:** Keep `minimal` for bulk extraction and routing. Use `medium` or `high` for subagents that call tools, run code or reason in several steps.
- **Applies to:** `gemini-3.5-flash-lite`, API
- **Why it works:** At low thinking, it can stop using tools too early.
- **Example:**
  - Before: `minimal`, `Find the bug and fix it.`
  - After: `medium`, `Find the bug, fix it, run the tests, and stop only when they pass.`
- **Evidence:** [GEM-47], T1, High

### 2. Test both ends of the scale on documents
- **Practice:** Run a sample of your documents at `minimal` and at `high`, then keep the cheaper one that is accurate enough.
- **Applies to:** `gemini-3.5-flash-lite`, API
- **Why it works:** The best level depends on how complex the documents are.
- **Example:**
  - Before: one level chosen by guess
  - After: `Extract invoice number, date and total` on 20 invoices at both levels, compared with the correct values
- **Evidence:** [GEM-47], T1, High

## Known failure modes
Stopping tool use early at low thinking levels. [GEM-47]

## Changes from the previous version
Compared with 3.1 Flash-Lite: better multi-turn instruction following and steadier persona. [GEM-47]
