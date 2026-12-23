# GPT-5.1 (`gpt-5.1`)

Last verified: 2026-12-23

Status: **deprecated**, still available. Shutdown 2027-04-01; replacement `gpt-6.2-sol` [OAI-05]. The guide is dated 2025-11-13 and marked archived and possibly outdated [OAI-24].

## Model purpose
Coding and agentic tasks [OAI-04].

## Context window
400,000 tokens; 128,000 maximum output; knowledge cutoff 2024-09-30 [OAI-47].

## Reasoning or effort controls
Accepts `none` (default), `low`, `medium` and `high` [OAI-47]. `none` forces no reasoning tokens, so usage resembles GPT-4.1. It is recommended over GPT-5's `minimal`, which sometimes ended runs too early [OAI-24].

## Parameters (supported / unsupported)
`verbosity` is supported [OAI-24]. Sampling parameters are not covered in the guide [OAI-24].

## Output-format control
Combine `verbosity` with a written length rule [OAI-24].

## Tool use
- Named `apply_patch` and `shell` tools. In testing, `apply_patch` failed 35% less often than a named function [OAI-24].
- Describe the tool in its definition; put when-to-use and missing-parameter rules in the prompt [OAI-24].

## Practices

### 1. Demand completeness explicitly
- **Practice:** Tell the agent to carry work end to end and not leave the user to ask for the obvious next step.
- **Applies to:** `gpt-5.1`, API
- **Why it works:** The guide lists persistence and completeness as what to emphasize when moving from GPT-5.
- **Example:**
  - Before: "Suggest a fix."
  - After: "Fix it, run the tests, and report. Do not stop at a proposal."
- **Evidence:** [OAI-24], T1, High

### 2. At `none`, prompt for planning
- **Practice:** Ask it to plan before each tool call, check arguments, reflect on results, and continue until the request is resolved.
- **Applies to:** `gpt-5.1` at effort `none`, API
- **Why it works:** There are no reasoning tokens, so planning must happen in the visible output (inference).
- **Example:**
  - Before: "Find a table for four tonight."
  - After: "Before each call, state the arguments and why. After it, say whether the request is met. Continue until a table is confirmed or none exists."
- **Evidence:** [OAI-24], T1, High

### 3. Scale the final answer to the size of the change
- **Practice:** A few sentences for small changes, per-file summaries for large ones, and no full code bodies or logs unless requested.
- **Applies to:** `gpt-5.1`, coding, API
- **Why it works:** It gives length a measurable trigger (inference).
- **Example:**
  - Before: "Explain what you did."
  - After: "Under 10 changed lines: 2 sentences. More than 3 files: one line per file. No code blocks."
- **Evidence:** [OAI-24], T1, High

### 4. Use milestone plans for medium or larger tasks
- **Practice:** Ask for 2 to 5 outcome-level milestones, exactly one in progress, and none left open at the end.
- **Applies to:** `gpt-5.1`, coding agents, API
- **Why it works:** Outcome milestones track progress without micro-steps (inference).
- **Example:**
  - Before: "Make a detailed todo list."
  - After: "Plan 3 milestones, each a working result. Keep one in progress. End with all closed."
- **Evidence:** [OAI-24], T1, High

### 5. Debug prompts by metaprompting
- **Practice:** Give the model the prompt and logged failures and ask which lines cause each failure. In a second step ask for a small revision with notes, then rerun the cases.
- **Applies to:** `gpt-5.1`; the technique is not model-specific (inference)
- **Why it works:** Diagnosis is separated from rewriting, so the fix stays small (inference).
- **Example:**
  - Before: "Improve this prompt."
  - After: "Here are the prompt and 6 failures. Quote the line behind each failure. Do not rewrite yet."
- **Evidence:** [OAI-24], T1, High

## Known failure modes
Excess tool calls on simple questions, swings between verbose and hesitant, and wrong regional units, all in the guide's worked example [OAI-24].

## Changes from the previous version
Compared with GPT-5: adds `none`, uses fewer tokens on easy inputs, and is easier to steer in tone and format. Remove conflicting instructions and use the named `apply_patch` tool [OAI-24].
