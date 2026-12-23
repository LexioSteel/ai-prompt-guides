# GPT-5.4 mini (`gpt-5.4-mini`)

Last verified: 2026-12-23

Status: active, listed under "More models" [OAI-04].

## Model purpose
High-volume coding, computer use and subagent work that still needs strong reasoning [OAI-04] [OAI-09].

## Context window
400,000 tokens, not the 1M of GPT-5.4; 128,000 maximum output; knowledge cutoff 2025-08-31 [OAI-45].

## Reasoning or effort controls
`none` (default), `low`, `medium`, `high`, `xhigh` [OAI-45].

## Parameters (supported / unsupported)
As in [gpt-5.4.md](gpt-5.4.md); no mini-specific differences are stated [OAI-09].

## Output-format control
Prefer a scoped end instruction (what to stop after) to a blanket "output nothing else" [OAI-09].

## Tool use
Do not rely on a schema alone to convey a tool workflow; write out the order of steps [OAI-09].

## Practices

### 1. Put critical rules first and spell out order
- **Practice:** Use this order: task, critical rule, exact step sequence, edge cases, output format, one correct example.
- **Applies to:** `gpt-5.4-mini` and `gpt-5.4-nano`, API
- **Why it works:** The model is more literal, makes fewer assumptions, and is weaker on implicit workflows.
- **Example:**
  - Before: "Process the refund using the tools and be careful."
  - After: "Task: process one refund. Rule: never refund above the paid amount. Steps: 1. get_order 2. compare amounts 3. refund 4. report. If the order is missing, stop after step 1 and say so. Output: {order_id, amount, status}. Example: {\"order_id\":\"A1\",\"amount\":12,\"status\":\"refunded\"}"
- **Evidence:** [OAI-09], T1, High

### 2. Define behavior under ambiguity
- **Practice:** Say what to do when inputs are missing or conflicting, and whether follow-up questions are wanted.
- **Applies to:** `gpt-5.4-mini`, API
- **Why it works:** It will not reliably infer an unstated edge-case policy.
- **Example:**
  - Before: "Tag each email."
  - After: "Tag each email. If two tags fit, use the first in the list. Do not ask questions."
- **Evidence:** [OAI-09], T1, High

### 3. Separate acting from reporting
- **Practice:** Instruct it first to perform the action, then to report the result.
- **Applies to:** `gpt-5.4-mini`, API with tools
- **Why it works:** It keeps the model from describing an action in place of doing it (inference).
- **Example:**
  - Before: "Update the record and summarize."
  - After: "First call update_record. After it returns, report the new value in one line."
- **Evidence:** [OAI-09], T1, High

## Known failure modes
Skipping implied next steps, inconsistent handling of unspecified edge cases, and unwanted follow-up questions, all addressed by explicit instructions [OAI-09].

## Changes from the previous version
The guide recommends it, with prompt tuning, as the target for `o4-mini` and `gpt-4.1-mini` prompts [OAI-09].
