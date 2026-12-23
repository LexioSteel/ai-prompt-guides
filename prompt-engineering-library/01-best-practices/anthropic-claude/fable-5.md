# Claude Fable 5

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Complex, ambiguous, long-running end-to-end work; testing only simple tasks undersells it. [ANT-08]
- Not intended for offensive cybersecurity or life-sciences work, which can be refused. [ANT-08]
- Model ID `claude-fable-5`; Active (legacy), Fable 5.2 is current; released 2026-06-09; $10 / $50 per MTok; knowledge cutoff January 2026. [ANT-19]

## Context window

- 1M tokens in, 128K tokens out. [ANT-19]

## Reasoning or effort controls

- Adaptive thinking always on; `disabled` returns 400. [ANT-45]
- Effort default high; xhigh for the most demanding, medium or low for routine work. [ANT-08]
- No per-message effort. [ANT-42]

## Parameters (supported / unsupported)

- Supported: effort, adaptive thinking with `display`, forced `tool_choice`, structured outputs, mid-conversation system messages. [ANT-45] [ANT-53] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, disabled thinking, prefill, non-default sampling values. [ANT-45] [ANT-04]
- Raise client timeouts and stream; single requests can run many minutes. [ANT-08]

## Output-format control

- A short brevity instruction works as well as listing each verbose pattern. [ANT-08]
- Structured outputs for JSON. [ANT-48]

## Tool use

- Dispatches parallel subagents readily and reliably; prefer asynchronous communication. [ANT-08]
- A send-to-user tool needs a system-prompt instruction or it is rarely called. [ANT-08]

## Practices

### 1. Tell it to act once informed
- **Practice:** Say to act when it has enough information, not to re-derive facts or reopen decisions, and to recommend rather than survey.
- **Applies to:** Claude Fable 5 (`claude-fable-5`), API; the source page also covers Claude Mythos 5
- **Why it works:** It can overplan ambiguous tasks.
- **Example:** Before: "Consider all options." / After: "Once you know enough, start. Recommend one option and give the reason."
- **Evidence:** [ANT-08], T1, High

### 2. Steer briefly
- **Practice:** Give one short instruction (result first, be selective, stay readable) instead of enumerating behaviors.
- **Applies to:** Claude Fable 5, API
- **Why it works:** Instruction following is strong enough to generalize.
- **Example:** Before: "No long intros, no option lists, no root-cause essays, no..." / After: "Lead with the outcome and keep only details that change my next step."
- **Evidence:** [ANT-08], T1, High

### 3. Block unrequested tidying
- **Practice:** At higher effort, say no extra features, refactors, abstractions or defensive code beyond the task.
- **Applies to:** Claude Fable 5, API, coding
- **Why it works:** High effort encourages extras.
- **Example:** Before: "Fix the bug properly." / After: "Fix this bug with the simplest change; leave surrounding code alone."
- **Evidence:** [ANT-08], T1, High

### 4. Define the only reasons to pause
- **Practice:** Name destructive actions, real scope changes and input only the user has.
- **Applies to:** Claude Fable 5, API
- **Why it works:** No longer list is needed.
- **Example:** Before: "Check with me often." / After: "Pause only to delete data, change scope, or get something only I know."
- **Evidence:** [ANT-08], T1, High

### 5. Audit progress claims
- **Practice:** Before each report, have it match every claim to a tool result from the session and flag anything unverified.
- **Applies to:** Claude Fable 5, API, long runs
- **Why it works:** Nearly eliminated fabricated status reports in testing.
- **Example:** Before: "Report progress." / After: "For each claim, cite the command output that proves it; mark the rest unverified."
- **Evidence:** [ANT-08], T1, High

### 6. State boundaries
- **Practice:** Say that describing a problem calls for an assessment, not a fix, and that evidence must support a state-changing command.
- **Applies to:** Claude Fable 5, API
- **Why it works:** It occasionally takes unrequested actions.
- **Example:** Before: "The server seems slow." / After: "The server seems slow. Diagnose only; do not restart anything."
- **Evidence:** [ANT-08], T1, High

### 7. Delegate asynchronously
- **Practice:** Encourage subagents for independent parts, keep the lead working, and keep long-lived subagents for related subtasks.
- **Applies to:** Claude Fable 5, API
- **Why it works:** Avoids waiting on the slowest and reuses cached context.
- **Example:** Before: "Do it all yourself." / After: "Give each service to a subagent and keep working on the shared schema meanwhile."
- **Evidence:** [ANT-08], T1, High

### 8. Give it a memory folder
- **Practice:** Provide notes storage: one lesson per file, summary line on top, record what worked and why, update rather than duplicate, delete wrong notes.
- **Applies to:** Claude Fable 5, API
- **Why it works:** It performs notably better when it can consult past lessons.
- **Example:** Before: "Remember this." / After: "Save this as its own file in notes/, one-line summary first, with the reason it mattered."
- **Evidence:** [ANT-08], T1, High

### 9. Add an autonomy reminder to pipelines
- **Practice:** Say nobody is available, reversible steps need no permission, and a closing promise must be executed.
- **Applies to:** Claude Fable 5, API, autonomous
- **Why it works:** Deep in long sessions it can state intent without acting.
- **Example:** Before: "(no rule)" / After: "No one can answer now. If your last paragraph says you will do something, do it before ending."
- **Evidence:** [ANT-08], T1, High

### 10. Hide context countdowns
- **Practice:** Do not show remaining tokens; if you must, reassure it that context is ample.
- **Applies to:** Claude Fable 5, API
- **Why it works:** Countdowns prompt it to wrap up or suggest a new session.
- **Example:** Before: "Tokens left: 210,000" / After: "(nothing shown)"
- **Evidence:** [ANT-08], T1, High

### 11. Give the reason
- **Practice:** State the larger goal, the audience and what the result enables.
- **Applies to:** Claude Fable 5, API
- **Why it works:** Intent lets it connect relevant information itself.
- **Example:** Before: "List our API limits." / After: "I am writing a sales FAQ for customers who hit limits. List our API limits in that light."
- **Evidence:** [ANT-08], T1, High

### 12. Request a re-grounded final message
- **Practice:** Say the final summary is for someone who saw none of the work: full sentences, no arrows, no private labels.
- **Applies to:** Claude Fable 5, API
- **Why it works:** Long sessions produce dense shorthand.
- **Example:** Before: "Summarize." / After: "I have been away all night. Tell me the result first, then what you need from me, in full sentences."
- **Evidence:** [ANT-08], T1, High

### 13. Provide a send-to-user tool and explain it
- **Practice:** Add a tool that shows text verbatim and tell the model to use it only for content the user must read exactly.
- **Applies to:** Claude Fable 5, API, async agents
- **Why it works:** Tool inputs are never summarized; the tool is rarely used without the instruction.
- **Example:** Before: "send_to_user defined, not mentioned" / After: "Use send_to_user for finished snippets I must copy, never for narration."
- **Evidence:** [ANT-08], T1, High

### 14. Schedule independent verification
- **Practice:** For long builds, set an interval at which fresh-context subagents check work against the specification.
- **Applies to:** Claude Fable 5, API, long runs
- **Why it works:** Fresh verifiers tend to outperform self-critique.
- **Example:** Before: "Check your work." / After: "After each module, have a new subagent compare it with SPEC.md."
- **Evidence:** [ANT-08], T1, High

### 15. Prune old skills
- **Practice:** Review skills and prompts written for earlier models and delete over-prescriptive steps.
- **Applies to:** Claude Fable 5, API
- **Why it works:** They can degrade its output.
- **Example:** Before: "(40-step procedure)" / After: "(goal, constraints, definition of done)"
- **Evidence:** [ANT-08], T1, High

## Known failure modes

- Overplanning, dense shorthand, occasional unrequested actions. [ANT-08]
- Rare early stopping and context-budget anxiety in very long sessions. [ANT-08]
- Refusals for cyber, biology and reasoning extraction, including some benign work. [ANT-08]

## Changes from the previous version

- Compared with Claude Opus 4.8 (first Fable model): longer turns, stronger instruction following, vision, review and delegation. [ANT-08]
- Thinking is always on rather than off by default. [ANT-45]
- Prompts asking for reproduced reasoning may be refused. [ANT-08]
