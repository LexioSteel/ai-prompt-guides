# GPT-5.4 nano (`gpt-5.4-nano`)

Last verified: 2026-12-23

Status: **deprecated**, still available. Shutdown 2027-04-01; replacement `gpt-6-luna` [OAI-05]. Do not start new work on it.

## Model purpose
High-throughput tasks where speed and cost matter most [OAI-09].

## Context window
400,000 tokens; 128,000 maximum output; knowledge cutoff 2025-08-31 [OAI-46].

## Reasoning or effort controls
`none` (default), `low`, `medium`, `high`, `xhigh` [OAI-46]. Computer use and tool search are not supported [OAI-46].

## Parameters (supported / unsupported)
As in [gpt-5.4.md](gpt-5.4.md); no nano-specific differences are stated [OAI-09].

## Output-format control
Use closed outputs only: labels, enums or short JSON [OAI-09].

## Tool use
Avoid multi-step orchestration [OAI-09].

## Practices

### 1. Keep the task narrow and route the rest
- **Practice:** Give one bounded decision with a closed answer set, and send ambiguous or planning-heavy inputs to a stronger model.
- **Applies to:** `gpt-5.4-nano`, API
- **Why it works:** The guide restricts it to narrow, bounded work.
- **Example:**
  - Before: "Read this message and handle it."
  - After: "Return exactly one label: billing, bug, other, unclear." (Send every `unclear` to a larger model.)
- **Evidence:** [OAI-09], T1, High

The task, rule, steps, edge cases, format, example order in [gpt-5.4-mini.md](gpt-5.4-mini.md) also applies [OAI-09].

## Known failure modes
Multi-step orchestration, ambiguity and planning [OAI-09].

## Changes from the previous version
Recommended target, with prompt tuning, for `gpt-4.1-nano` prompts [OAI-09].
