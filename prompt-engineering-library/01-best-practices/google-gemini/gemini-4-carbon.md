# Gemini 4 Carbon
Last verified: 2026-12-23

Exact ID: `gemini-4-carbon`. Released 10 November 2026, no shutdown date announced [GEM-15]. Paid API tier; AI Ultra in AI Studio [GEM-14]. It replaces Gemini 4 Argon, whose requests have been routed here since 15 December 2026 [GEM-15]. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
Google's strongest reasoning model [GEM-18]. Best for long asynchronous work and deep verification: runs of several hours, deep research, formal proofs, security audits [GEM-14]. Google recommends cheaper models for routine edits and parallel subtasks [GEM-20].

## Context window
- 1,048,576 tokens shared by input, thinking and output. [GEM-18]
- One request returns up to 65,536 tokens when streaming and 32,768 when not. Longer output needs `background: true` with a higher cap. [GEM-18] [GEM-23] Google Cloud's guide confirms both figures. [GEM-55]

## Reasoning or effort controls
`thinking_level`: `low`, `medium` (default), `high`. There is no `xhigh`. [GEM-14] [GEM-23]

- `low`: classification, routing, targeted extraction. Quality can drop on hard problems. [GEM-18] [GEM-20]
- `medium`: most tasks, including complex code and agents. [GEM-18]
- `high`: root-cause debugging across files, security patches, formal math, up-front architecture. [GEM-20]

`thinking_budget` is deprecated; use `thinking_level`. [GEM-20]

## Parameters
- **Supported:** `thinking_level`, `max_output_tokens`, `background`, `previous_interaction_id`. [GEM-18]
- **Remove:** in-range `temperature` and `top_p` are ignored without a warning; out-of-range values, or any `top_k` in the Interactions API, return a 400. [GEM-20]
- **Not supported:** explicit caching. Implicit caching starts at 4,096 prompt tokens. [GEM-18]

## Output-format control
Structured outputs, including combined with tools (preview) [GEM-40]. Google reports stricter schema adherence than earlier models (vendor claim) [GEM-18].

## Tool use
Google Search, code execution, function calling, computer use and structured outputs [GEM-14]. It can also drive the managed Antigravity agent through `agent_config` [GEM-18].

A `system_input` step can change instructions or tools mid-conversation; see practice 26 in [overview.md](overview.md) [GEM-58].

## Practices
### 1. Agree on intent before a long run
- **Practice:** State a measurable goal, ask Carbon to raise questions about edge cases and success criteria, and have it confirm its tool access. Then let it run the whole plan, pausing only before irreversible steps.
- **Applies to:** `gemini-4-carbon`, API and Antigravity
- **Why it works:** Misunderstandings are cheaper to fix before hours of autonomous work (inference).
- **Example:**
  - Before: `Speed up our checkout service.`
  - After: `Goal: p95 checkout latency under 300 ms with all tests passing. First ask me anything unclear about scope and confirm you can run the load test. Then carry out the full plan. Ask before deleting data or deploying.`
- **Evidence:** [GEM-20], T1, High

### 2. Give it a way to check its own work
- **Practice:** Point it at tests, logs or screenshots. Have it write a repeatable check, record a baseline and iterate until the check passes. If nothing is measurable, ask for a benchmark first.
- **Applies to:** `gemini-4-carbon`, API and Antigravity
- **Why it works:** An objective signal tells the model when it is finished (inference).
- **Example:**
  - Before: `Fix the accessibility issues.`
  - After: `Write a script that scans every page and counts violations. Save the starting count. Fix one group of related issues at a time and rerun the script after each. Stop at zero.`
- **Evidence:** [GEM-20], T1, High

### 3. Show references instead of describing taste
- **Practice:** Attach one or two visual references, or have the model write a short design file with fonts, colors and layout rules before it builds.
- **Applies to:** `gemini-4-carbon`, API and Antigravity
- **Why it works:** A concrete reference replaces vague adjectives (inference).
- **Example:**
  - Before: `Make the dashboard look modern.`
  - After: `Match the spacing and type scale in the attached screenshot. First write DESIGN.md with fonts, palette and grid rules, then build the page from it.`
- **Evidence:** [GEM-20], T1, High

### 4. Use Carbon as lead and auditor, cheaper models as workers
- **Practice:** Keep Carbon at `medium` or `high` for architecture, interfaces and review. Delegate independent slices to a Flash-class model.
- **Applies to:** `gemini-4-carbon` as orchestrator, API and Antigravity
- **Why it works:** Expensive reasoning is reserved for decisions and verification (inference).
- **Example:**
  - Before: `Port all 40 modules.`
  - After: `Define the shared interfaces, then assign each module to a worker with its tests. Review every result against the interfaces before merging.`
- **Evidence:** [GEM-20], [GEM-14], T1, High
- **Note:** The guide predates Helium and names Hydrogen and Flash as workers. Google's current model page gives that role to Helium. [GEM-14]

### 5. Turn a finished session into better instructions
- **Practice:** After a long run, ask where it stalled and have it propose changes to `AGENTS.md` or a reusable skill. Review them before adopting.
- **Applies to:** `gemini-4-carbon`, Antigravity and coding agents
- **Why it works:** The next run starts with the lessons already written down (inference).
- **Example:**
  - Before: Start the next task with the same instructions
  - After: `Review this session. List the three points where you lost time and propose one line for AGENTS.md that would prevent each.`
- **Evidence:** [GEM-20], T1, High (the review step is an inference)

### 6. Use background mode for long outputs, and define scope by content
- **Practice:** For proofs or very long files, set `background: true` and 131,072 or 262,144 output tokens. List the required sections instead of a word count.
- **Applies to:** `gemini-4-carbon`, API
- **Why it works:** A single request stops at 65,536 tokens or less. The long-decode page, written when Argon was current, says length targets are not followed in this mode; the content list is an inference.
- **Example:**
  - Before: `Write a 100,000-word manual.`
  - After: `Write a manual covering these 24 topics. For each: purpose, setup, one worked example, three common errors.`
- **Evidence:** [GEM-18], [GEM-20], [GEM-08], T1, High for the settings

## Known failure modes
- Sampling changes seem to do nothing, because the values are silently ignored. [GEM-20]
- Hard prompts exceed client timeouts: allow at least 15 minutes, or use background mode. [GEM-18]
- A low output cap truncates the answer because thinking shares it. Google advises at least 32,768. [GEM-18]
- Long outputs arrive as several `model_output` steps. Join all of them. [GEM-18]

## Changes from the previous version
- **From Gemini 4 Argon (retired):** change the ID, expect more thinking tokens and longer waits, raise caps and timeouts. The levels and the `medium` default are the same. [GEM-18] [GEM-17]
- **From Gemini 3 and earlier:** also remove explicit caching and sampling parameters, and keep state with `previous_interaction_id`. [GEM-18]
