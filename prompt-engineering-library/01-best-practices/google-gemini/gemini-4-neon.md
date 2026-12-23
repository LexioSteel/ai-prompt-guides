# Gemini 4 Neon
Last verified: 2026-12-23

Exact ID: `gemini-4-neon`. Released 18 November 2026, no shutdown date announced [GEM-15]. Paid API tier only [GEM-17]. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
Complex interactive software engineering, dense knowledge work and science when someone is waiting for the answer: multi-file refactoring, repository-wide debugging, analysis. It reasons more deeply than Helium, and finishes faster with fewer output tokens than Carbon. [GEM-14]

## Context window
- 1,048,576 tokens shared by input, thinking and output. [GEM-17]
- 65,536 output tokens per request by default. More requires `background: true` with a higher cap. [GEM-17] On Google Cloud, the SDK can also continue a long output by itself. [GEM-54]

## Reasoning or effort controls
`thinking_level`: `low`, `medium`, `high` (default), `xhigh`. `minimal` returns an error. [GEM-17]

- `low`: quick chat and high throughput. [GEM-17]
- `medium`: interactive coding, interface prototypes, latency-sensitive tool calls. [GEM-17]
- `high`: most work, including complex code and agents. [GEM-17]
- `xhigh`: only where `high` falls short; slower and more expensive. [GEM-17]

## Parameters
- **Supported:** `thinking_level`, `max_output_tokens`, `background`, `previous_interaction_id`. [GEM-17]
- **Remove:** `temperature`, `top_p`, `top_k`. In-range values are ignored and out-of-range values return a 400. [GEM-17]
- **Not supported:** explicit caching. Implicit caching starts at 4,096 prompt tokens. [GEM-17]

## Output-format control
Structured outputs, including combined with tools (preview). [GEM-17] [GEM-40]

## Tool use
Google Search, code execution, function calling, computer use and structured outputs [GEM-14]; Maps grounding is also supported [GEM-17]. Declare tools natively; raw-text JSON calls can fail with `MALFORMED_FUNCTION_CALL` [GEM-17].

Word, Excel, PowerPoint and OpenDocument files can be sent directly on Google Cloud [GEM-54].

## Practices
### 1. Keep high as the default and reserve xhigh
- **Practice:** Start with `high`. Try `xhigh` only on cases that `high` fails, and `medium` where the user is waiting.
- **Applies to:** `gemini-4-neon`, API
- **Why it works:** Google calls `high` the balanced setting; `xhigh` adds delay and cost.
- **Example:**
  - Before: `xhigh` for `Rename this function across the repo.`
  - After: `medium` for the rename; `xhigh` for `Find why these two services deadlock under load. High-effort attempts did not reproduce it.`
- **Evidence:** [GEM-17], [GEM-23], T1, High

### 2. Save tokens with the level, not the cap
- **Practice:** Delete old caps such as 8,192, or raise them to 65,536. For long multi-step outputs, use background mode with 131,072 or 262,144.
- **Applies to:** `gemini-4-neon`, API
- **Why it works:** The cap covers thinking and answer together, so a low one cuts the answer.
- **Example:**
  - Before: `max_output_tokens: 8192`, `thinking_level: high`
  - After: cap omitted, `thinking_level: medium`, prompt adds `Show only the changed lines.`
- **Evidence:** [GEM-17], T1, High

### 3. Escalate to Carbon when Neon stalls
- **Practice:** If Neon fails at `high` or `xhigh`, hand the same problem to Carbon with what was already tried.
- **Applies to:** `gemini-4-neon`, `gemini-4-carbon`, API
- **Why it works:** Carbon spends more thinking per turn and is meant for the hardest cases. Including failed attempts is an inference.
- **Example:**
  - Before: Third retry on Neon with `Try harder.`
  - After: To Carbon: `Find the root cause. Already ruled out: connection pool size, clock drift. Logs and failing test below.`
- **Evidence:** [GEM-14], T1, High

## Known failure modes
- Hard prompts can take several minutes: allow at least 15 minutes before timeout, or run in the background. [GEM-17]
- Output stops at 65,536 tokens in background mode if no cap is set. [GEM-17]
- Copying one thought signature across parallel function calls breaks the history. Return prior turns unchanged. [GEM-17]

## Changes from the previous version
- **From Carbon or Argon:** the default is `high` instead of `medium`, and `xhigh` is available. [GEM-17]
- **From 3.8 Flash and earlier:** one shared 1M window replaces separate input and output budgets; default thinking rises from `medium` to `high`; explicit caching and sampling parameters are gone. [GEM-17]
- **From 3.1 Pro:** Google recommends Neon, or Carbon for the hardest work. [GEM-14]
- Google claims fewer redundant file reads, fewer fabricated claims and less overreach by agents (vendor claim). [GEM-17]
