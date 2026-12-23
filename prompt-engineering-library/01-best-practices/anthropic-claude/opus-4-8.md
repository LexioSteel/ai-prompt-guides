# Claude Opus 4.8

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Long-horizon agentic work, knowledge work, vision and memory tasks. [ANT-12]
- Model ID `claude-opus-4-8`; Active (legacy), Opus 5.6 is current; released 2026-05-28; $5 / $25 per MTok; knowledge cutoff January 2026. [ANT-23]

## Context window

- 1M tokens in, 128K tokens out. [ANT-23]

## Reasoning or effort controls

- Thinking is off unless you set `thinking: {type: "adaptive"}`; can be disabled at any effort. [ANT-12] [ANT-45]
- Effort default high; xhigh recommended for coding and agents; high as the minimum for intelligence-sensitive work. [ANT-12]
- No per-message effort. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, adaptive or disabled thinking, forced `tool_choice`, structured outputs, mid-conversation system messages. [ANT-45] [ANT-53] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, prefill, non-default sampling values. [ANT-45] [ANT-04]
- At xhigh or max, start `max_tokens` at 64k. [ANT-12]

## Output-format control

- Reply length follows judged task complexity rather than a fixed style; prompt if you need a fixed length. [ANT-12]
- Structured outputs for JSON. [ANT-48]

## Tool use

- Favors reasoning over tool calls; higher effort or explicit when-and-how guidance increases tool use. [ANT-12]
- Computer use accepts images up to 2576px / 3.75MP; 1080p balances quality and cost. [ANT-12]

## Practices

### 1. Raise effort rather than prompt around shallow work
- **Practice:** Use xhigh for coding and agents and at least high for hard reasoning. If you must stay at low, add one line saying the task needs multistep reasoning.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API
- **Why it works:** It respects effort strictly and under-thinks at low.
- **Example:** Before: "(effort: low) Think harder." / After: "(effort: xhigh) Find the race condition in this queue."
- **Evidence:** [ANT-12], T1, High

### 2. State scope explicitly
- **Practice:** Say which items an instruction covers.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API
- **Why it works:** It reads literally and will not extend an instruction from one item to the rest.
- **Example:** Before: "Format the first section like this." / After: "Apply this format to every section."
- **Evidence:** [ANT-12], T1, High

### 3. Explain when to use tools
- **Practice:** Describe why, when and how to use a tool if it is underused, or raise effort.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API
- **Why it works:** It prefers reasoning to calling tools.
- **Example:** Before: "You have web search." / After: "Search the web for any price or version number before quoting it."
- **Evidence:** [ANT-12], T1, High

### 4. Encourage delegation where useful
- **Practice:** Say when to spawn several subagents in one turn and when to work directly.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API
- **Why it works:** It spawns few by default.
- **Example:** Before: "(no guidance)" / After: "Reading more than five files? Start one subagent per folder in the same turn. Otherwise do it yourself."
- **Evidence:** [ANT-12], T1, High

### 5. Steer thinking frequency
- **Practice:** If it thinks too often under a large system prompt, say thinking is for multistep problems only; measure the effect.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API, adaptive thinking on
- **Why it works:** Its thinking trigger is steerable by prompt.
- **Example:** Before: "(no rule)" / After: "Reason first only for multistep problems; otherwise answer directly."
- **Evidence:** [ANT-12], T1, High

### 6. Remove forced status scaffolding
- **Practice:** Delete rules such as summarizing every few tool calls; if needed, describe good updates with an example.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API
- **Why it works:** It already gives regular updates.
- **Example:** Before: "After every 3 calls, summarize." / After: "(removed) Updates should be one line: finding, next step."
- **Evidence:** [ANT-12], T1, High

### 7. Specify tone if you need warmth
- **Practice:** Ask for the voice you want, such as acknowledging the user's point first.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API
- **Why it works:** Its default is direct and opinionated with little validation.
- **Example:** Before: "Be nice." / After: "Use a friendly tone and acknowledge my idea before critiquing it."
- **Evidence:** [ANT-12], T1, High

### 8. Replace its house style with a spec
- **Practice:** Give palette, type and layout, or ask for about four distinct directions to choose from before building.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API, frontend and slides
- **Why it works:** It defaults to cream backgrounds, serif type and terracotta accents; do-not rules only shift it to another fixed palette.
- **Example:** Before: "Don't use cream." / After: "Use #0F172A on white, a geometric sans and 4px corners. Or: propose four directions and wait for my pick."
- **Evidence:** [ANT-12], T1, High

### 9. Separate finding from filtering in review
- **Practice:** Ask for every issue with confidence and severity, then filter; if single-pass, define the threshold concretely.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API, code review
- **Why it works:** It obeys report-only-important rules faithfully, which lowers measured recall.
- **Example:** Before: "Only flag important issues." / After: "Flag anything that could cause wrong behavior, a failing test or a misleading result; skip pure style."
- **Evidence:** [ANT-12], T1, High

### 10. Front-load interactive coding tasks
- **Practice:** Put task, intent and constraints in the first turn and reduce later interactions.
- **Applies to:** Claude Opus 4.8 (`claude-opus-4-8`), API, interactive coding
- **Why it works:** It reasons more after each user turn, so drip-fed specs cost more and can perform worse.
- **Example:** Before: "Add login. (later) Use OAuth. (later) No new deps." / After: "Add OAuth login with no new dependencies. Done means the auth tests pass."
- **Evidence:** [ANT-12], T1, High

## Known failure modes

- Under-thinking at low effort; under-use of tools and subagents; literal reading. [ANT-12]
- Persistent cream-and-serif design default. [ANT-12]
- Lower apparent review recall with conservative prompts. [ANT-12]

## Changes from the previous version

- Previous version: Claude Opus 4.7. Works on existing 4.7 prompts without changes. [ANT-12]
- Adds mid-conversation system messages, which Opus 4.7 lacks. [ANT-52]
- Lower minimum cacheable prompt: 1,024 tokens against 2,048. [ANT-49]
- Needs less frontend anti-generic prompting than earlier models. [ANT-12]
