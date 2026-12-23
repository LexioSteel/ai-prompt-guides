# GPT-5.3-Codex (`gpt-5.3-codex`)

Last verified: 2026-12-22

Status: **deprecated**, still available [OAI-39]. Shutdown 2027-04-01; replacement `gpt-6.2-sol` [OAI-05]. Guide dated 2026-02-25 [OAI-25].

## Model purpose
Agentic coding [OAI-04].

## Context window
400,000 tokens; 128,000 maximum output; knowledge cutoff 2025-08-31 [OAI-39].

## Reasoning or effort controls
`low`, `medium`, `high`, `xhigh` [OAI-39]. `medium` for interactive coding; `high` or `xhigh` for the hardest long tasks [OAI-25].

## Parameters (supported / unsupported)
`parallel_tool_calls` is recommended for parallel reads [OAI-25]. Sampling parameters are not covered in the guide [OAI-25].

## Output-format control
Ask for concise final messages in plain-text structure with a fixed file-reference format [OAI-25].

## Tool use
- Preserve `phase` on assistant items; leaving it out causes significant degradation. Never add it to user messages [OAI-25].
- Use OpenAI's exact `apply_patch` implementation. Truncate tool output to about 10k tokens, half from the start and half from the end [OAI-25].
- Give custom tools clear names, when/why/how instructions and visually distinct output [OAI-25].

## Practices

### 1. Remove requests for upfront plans during a rollout
- **Practice:** Delete inherited instructions that require a plan or preamble while the agent is working. If you want updates, set a cadence instead.
- **Applies to:** `gpt-5.3-codex`, API
- **Why it works:** Such prompts can make it stop early.
- **Example:**
  - Before: "Always present a full plan and wait before coding."
  - After: "Start working. Send 1 or 2 sentences every few steps with results and next step."
- **Evidence:** [OAI-25], T1, High. The same guide also recommends a short plan before the first tool call for user updates, so test both.

### 2. Bias to action with hard safety limits
- **Practice:** Ask for reasonable assumptions instead of clarifying questions, but forbid reverting others' changes and destructive git commands without approval.
- **Applies to:** `gpt-5.3-codex`, coding agents, API
- **Why it works:** It pairs autonomy with the few actions that cannot be undone (inference).
- **Example:**
  - Before: "Ask if anything is unclear."
  - After: "Choose the most likely reading and note it. Never discard changes you did not make. No hard reset without my approval."
- **Evidence:** [OAI-25], T1, High

### 3. Route work to dedicated tools
- **Practice:** State which dedicated tool replaces which shell command, and batch file reads together.
- **Applies to:** `gpt-5.3-codex`, API
- **Why it works:** In OpenAI's testing, a dedicated git tool plus a prompt directive fully stopped git use in the terminal.
- **Example:**
  - Before: "You have shell access."
  - After: "Use the git tool for all git work, never the shell. Read all files you need in one parallel batch."
- **Evidence:** [OAI-25], T1, High

### 4. Lead reviews with findings by severity
- **Practice:** For code review, ask for findings first, most severe at the top.
- **Applies to:** `gpt-5.3-codex`, API
- **Why it works:** The reader reaches the blocking issue first (inference).
- **Example:**
  - Before: "Review this PR."
  - After: "Review this PR. List defects by severity with file and line. Put the summary last, 2 sentences."
- **Evidence:** [OAI-25], T1, High

## Known failure modes
Overthinking and slow first actions, log-like updates, and repeated phrases; the guide's fix is metaprompting plus evals [OAI-25].

## Changes from the previous version
Mid-rollout updates became promptable, and `phase` was introduced [OAI-25].
