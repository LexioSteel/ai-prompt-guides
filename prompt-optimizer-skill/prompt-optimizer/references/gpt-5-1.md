# GPT-5.1: prompting and settings guide

Use when the target is GPT-5.1 (`gpt-5.1`): coding and agents. It ends April 1, 2027; suggest `gpt-6.2-sol` for new work. Combine with `gpt-general.md`.

## GPT-5.1 settings

- **Effort:** `none` (default), `low`, `medium`, `high`. At `none` the model does not reason at all.
- **Length:** `verbosity`, plus a written length rule.
- **Sampling:** leave it out.
- **Tools:** use the named `apply_patch` and `shell` tools. Describe a tool in its definition; put when to use it, and what to do about missing inputs, in the prompt.
- **Context:** 400,000 tokens, 128,000 out.

## GPT-5.1 writing rules

### GPT-5.1: Demand completeness explicitly
- **Do:** Tell the agent to carry work end to end and not leave the user to ask for the obvious next step.
- **Because:** It can otherwise stop early or answer too briefly.
- **Before:** "Suggest a fix."
- **After:** "Fix it, run the tests, and report. Do not stop at a proposal."

### GPT-5.1: At `none`, prompt for planning
- **Do:** Ask it to plan before each tool call, check arguments, reflect on results, and continue until the request is resolved.
- **When:** At effort `none`
- **Before:** "Find a table for four tonight."
- **After:** "Before each call, state the arguments and why. After it, say whether the request is met. Continue until a table is confirmed or none exists."

### GPT-5.1: Scale the final answer to the size of the change
- **Do:** A few sentences for small changes, per-file summaries for large ones, and no full code bodies or logs unless requested.
- **When:** Coding
- **Before:** "Explain what you did."
- **After:** "Under 10 changed lines: 2 sentences. More than 3 files: one line per file. No code blocks."

### GPT-5.1: Use milestone plans for medium or larger tasks
- **Do:** Ask for 2 to 5 outcome-level milestones, exactly one in progress, and none left open at the end.
- **When:** Coding agents
- **Before:** "Make a detailed todo list."
- **After:** "Plan 3 milestones, each a working result. Keep one in progress. End with all closed."

## GPT-5.1: what tends to go wrong

- Extra tool calls on simple questions; swings between wordy and hesitant; the wrong regional units. State the units.

## Moving a prompt to GPT-5.1

- From GPT-5: replace `minimal` with `none`, remove conflicting instructions and stress completeness.
