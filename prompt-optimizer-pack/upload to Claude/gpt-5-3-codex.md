# GPT-5.3-Codex: prompting and settings guide

Use when the target is GPT-5.3-Codex (`gpt-5.3-codex`): agentic coding. It ends April 1, 2027; suggest `gpt-6.2-sol` for new work. Combine with `gpt-general.md`.

## GPT-5.3-Codex settings

- **Effort:** `low`, `medium`, `high`, `xhigh`. `medium` for interactive coding; `high` or `xhigh` for the hardest long tasks.
- **Parallel reads:** set `parallel_tool_calls`.
- **Sampling:** leave it out.
- **History:** keep `phase` on assistant items, never on user messages. Leaving it out lowers quality noticeably.
- **Tools:** use OpenAI's exact `apply_patch`. Shorten tool output to about 10,000 tokens, half from the start and half from the end.
- **Output:** ask for concise final messages with a fixed file-reference format.
- **Context:** 400,000 tokens, 128,000 out.

## GPT-5.3-Codex writing rules

### GPT-5.3-Codex: Remove requests for upfront plans during a rollout
- **Do:** Delete inherited instructions that require a plan or preamble while the agent is working. If you want updates, set a cadence instead.
- **Because:** Such prompts can make it stop early.
- **Before:** "Always present a full plan and wait before coding."
- **After:** "Start working. Send 1 or 2 sentences every few steps with results and next step."

### GPT-5.3-Codex: Bias to action with hard safety limits
- **Do:** Ask for reasonable assumptions instead of clarifying questions, but forbid reverting others' changes and destructive git commands without approval.
- **When:** Coding agents
- **Before:** "Ask if anything is unclear."
- **After:** "Choose the most likely reading and note it. Never discard changes you did not make. No hard reset without my approval."

### GPT-5.3-Codex: Route work to dedicated tools
- **Do:** State which dedicated tool replaces which shell command, and batch file reads together.
- **Because:** A dedicated tool plus one line in the prompt stops it from using the shell for that work.
- **Before:** "You have shell access."
- **After:** "Use the git tool for all git work, never the shell. Read all files you need in one parallel batch."

### GPT-5.3-Codex: Lead reviews with findings by severity
- **Do:** For code review, ask for findings first, most severe at the top.
- **Before:** "Review this PR."
- **After:** "Review this PR. List defects by severity with file and line. Put the summary last, 2 sentences."

## GPT-5.3-Codex: what tends to go wrong

- Overthinking, a slow first action, updates that read like a log, and repeated phrases.
