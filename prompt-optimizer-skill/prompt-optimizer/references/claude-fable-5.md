# Claude Fable 5: prompting and settings guide

Use when the target is Claude Fable 5 (`claude-fable-5`) or Claude Mythos 5 (`claude-mythos-5`): complex, ambiguous, long-running work from start to finish. Fable 5.2 is newer and cheaper. Combine with `claude-general.md`.

## Contents

- Fable 5 settings
- Fable 5 writing rules
- Fable 5: what tends to go wrong
- Moving a prompt to Fable 5

## Fable 5 settings

- **Effort:** `low` to `max`, default `high`; `xhigh` for the most demanding work, `medium` or `low` for routine work. Thinking is always on.
- **Remove, because they return an error:** disabled thinking, `budget_tokens`, a prefilled reply, sampling values.
- **Allowed:** forced `tool_choice`.
- **Timeouts:** stream, and allow many minutes per request.
- **JSON:** structured outputs.
- **Context:** 1M tokens in, 128K out.

## Fable 5 writing rules

### Fable 5: Tell it to act once informed
- **Do:** Say to act when it has enough information, not to re-derive facts or reopen decisions, and to recommend rather than survey.
- **Because:** It can overplan ambiguous tasks.
- **Before:** "Consider all options."
- **After:** "Once you know enough, start. Recommend one option and give the reason."

### Fable 5: Steer briefly
- **Do:** Give one short instruction (result first, be selective, stay readable) instead of enumerating behaviors.
- **Because:** Instruction following is strong enough to generalize.
- **Before:** "No long intros, no option lists, no root-cause essays, no..."
- **After:** "Lead with the outcome and keep only details that change my next step."

### Fable 5: Block unrequested tidying
- **Do:** At higher effort, say no extra features, refactors, abstractions or defensive code beyond the task.
- **When:** Coding
- **Because:** High effort encourages extras.
- **Before:** "Fix the bug properly."
- **After:** "Fix this bug with the simplest change; leave surrounding code alone."

### Fable 5: Define the only reasons to pause
- **Do:** Name destructive actions, real scope changes and input only the user has.
- **Because:** No longer list is needed.
- **Before:** "Check with me often."
- **After:** "Pause only to delete data, change scope, or get something only I know."

### Fable 5: Audit progress claims
- **Do:** Before each report, have it match every claim to a tool result from the session and flag anything unverified.
- **When:** Long runs
- **Because:** Prevents almost all invented status reports.
- **Before:** "Report progress."
- **After:** "For each claim, cite the command output that proves it; mark the rest unverified."

### Fable 5: State boundaries
- **Do:** Say that describing a problem calls for an assessment, not a fix, and that evidence must support a state-changing command.
- **Because:** It occasionally takes unrequested actions.
- **Before:** "The server seems slow."
- **After:** "The server seems slow. Diagnose only; do not restart anything."

### Fable 5: Delegate asynchronously
- **Do:** Encourage subagents for independent parts, keep the lead working, and keep long-lived subagents for related subtasks.
- **Because:** Avoids waiting on the slowest and reuses cached context.
- **Before:** "Do it all yourself."
- **After:** "Give each service to a subagent and keep working on the shared schema meanwhile."

### Fable 5: Give it a memory folder
- **Do:** Provide notes storage: one lesson per file, summary line on top, record what worked and why, update rather than duplicate, delete wrong notes.
- **Because:** It performs notably better when it can consult past lessons.
- **Before:** "Remember this."
- **After:** "Save this as its own file in notes/, one-line summary first, with the reason it mattered."

### Fable 5: Add an autonomy reminder to pipelines
- **Do:** Say nobody is available, reversible steps need no permission, and a closing promise must be executed.
- **When:** Autonomous
- **Because:** Deep in long sessions it can state intent without acting.
- **Before:** "(no rule)"
- **After:** "No one can answer now. If your last paragraph says you will do something, do it before ending."

### Fable 5: Hide context countdowns
- **Do:** Do not show remaining tokens; if you must, reassure it that context is ample.
- **Because:** Countdowns prompt it to wrap up or suggest a new session.
- **Before:** "Tokens left: 210,000"
- **After:** "(nothing shown)"

### Fable 5: Give the reason
- **Do:** State the larger goal, the audience and what the result enables.
- **Because:** Intent lets it connect relevant information itself.
- **Before:** "List our API limits."
- **After:** "I am writing a sales FAQ for customers who hit limits. List our API limits in that light."

### Fable 5: Request a re-grounded final message
- **Do:** Say the final summary is for someone who saw none of the work: full sentences, no arrows, no private labels.
- **Because:** Long sessions produce dense shorthand.
- **Before:** "Summarize."
- **After:** "I have been away all night. Tell me the result first, then what you need from me, in full sentences."

### Fable 5: Provide a send-to-user tool and explain it
- **Do:** Add a tool that shows text verbatim and tell the model to use it only for content the user must read exactly.
- **When:** Async agents
- **Because:** Tool inputs are never summarized; the tool is rarely used without the instruction.
- **Before:** "send_to_user defined, not mentioned"
- **After:** "Use send_to_user for finished snippets I must copy, never for narration."

### Fable 5: Schedule independent verification
- **Do:** For long builds, set an interval at which fresh-context subagents check work against the specification.
- **When:** Long runs
- **Because:** Fresh verifiers tend to outperform self-critique.
- **Before:** "Check your work."
- **After:** "After each module, have a new subagent compare it with SPEC.md."

### Fable 5: Prune old skills
- **Do:** Review skills and prompts written for earlier models and delete over-prescriptive steps.
- **Because:** They can degrade its output.
- **Before:** "(40-step procedure)"
- **After:** "(goal, constraints, definition of done)"

## Fable 5: what tends to go wrong

- Too much planning, dense shorthand, and occasional actions nobody asked for.
- Early stopping in very long sessions.
- Refusals on cybersecurity, biology and requests to write out its reasoning, including some harmless ones.

## Moving a prompt to Fable 5

- From Claude Opus 4.8: thinking is always on. Remove step-by-step procedures and requests for written reasoning.
