# Claude Opus 5.5

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- Multistep work in real repositories, long autonomous runs, knowledge work, charts and computer use. [ANT-10]
- Model ID `claude-opus-5-5`; Active (legacy), Opus 5.6 is current; released 2026-09-22; $4 / $20 per MTok; knowledge cutoff June 2026. [ANT-21]

## Context window

- 1M tokens in, 128K tokens out; up to 300k output on the Batch API with a beta header. [ANT-21]

## Reasoning or effort controls

- Adaptive thinking always on; `disabled` returns 400. [ANT-45]
- Effort low to max, default medium. Medium matches or beats Opus 5 at high in Anthropic's coding and knowledge-work tests. [ANT-10]
- At a given level it thinks more per turn than Opus 5, especially at xhigh and max. [ANT-10]

## Parameters (supported / unsupported)

- Supported: effort, per-message effort (beta), adaptive thinking with `display`, structured outputs, mid-conversation system messages. [ANT-42] [ANT-45] [ANT-48] [ANT-52]
- Unsupported (400): disabled thinking, `budget_tokens`, prefill, forced `tool_choice`, non-default sampling values. [ANT-45] [ANT-04] [ANT-53]
- `max_tokens` of 128,000 worked well for long coding turns. [ANT-10]

## Output-format control

- Structured outputs match the schema; use them rather than prefill. [ANT-48] [ANT-04]
- Select response blocks by type: the first block may be an empty `thinking` block. [ANT-10]

## Tool use

- Leave `tool_choice` at `auto`. [ANT-53]
- Declare any send-to-user tool in the first request; adding tools later invalidates earlier thinking blocks. [ANT-10]

## Practices

### 1. Lower effort before prompting for less thinking
- **Practice:** Start at medium, set explicitly; to cut thinking, lower effort rather than instruct. Reserve xhigh and max for measured gains.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API
- **Why it works:** Effort reduces thinking, cost and latency more reliably than text does.
- **Example:** Before: "Don't overthink this." / After: "(effort: low) Classify this ticket."
- **Evidence:** [ANT-10], T1, High

### 2. Migrate thinking-off prompts
- **Practice:** Start at low effort, remove instructions that asked for written reasoning as a thinking substitute, and drop any rule against thinking. A short answer-directly line can cut latency further; check quality.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API
- **Why it works:** Thinking is always on, and requests to reproduce reasoning can be refused.
- **Example:** Before: "Do not think. Write your reasoning, then the answer." / After: "(effort: low) Give the answer with a one-sentence justification."
- **Evidence:** [ANT-10], T1, High

### 3. Drive unattended runs from a checklist
- **Practice:** Treat a text-only turn end as a report. Keep a task list, send a message naming the open items, and stop after two or three automatic continuations.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, agent harness
- **Why it works:** The model sometimes ends a turn with a status report while work remains.
- **Example:** Before: "continue" / After: "Two items are open: the export endpoint and its tests. Do them now, or tell me what blocks one."
- **Evidence:** [ANT-10], T1, High

### 4. Name the stops you do not want
- **Practice:** At the end of the system prompt, from the first request, describe the specific early stops to avoid (announcing a next step, offering to continue, listing non-blocking decisions, milestone reports) and those you do want.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, unattended only
- **Why it works:** It responds well to specifically named stop types. Expect more tokens; keep confirmation for risky actions and omit this when a person is present.
- **Example:** Before: "Never stop early." / After: "Do not end a turn by announcing your next step; take it. Do end it when only the user can unblock you."
- **Evidence:** [ANT-10], T1, High

### 5. Make updates visible, then tune them
- **Practice:** Set `display: "updates"` (beta), ask for a line before the first tool call and a closing recap, and after about five silent steps append a turn-scoped reminder, at most two or three times.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API
- **Why it works:** Update text is empty by default. The reminder roughly halved tasks with long silences at no measurable cost change.
- **Example:** Before: "Keep me posted." / After: "Before your first tool call, say what you will check. Finish with a three-line recap."
- **Evidence:** [ANT-10] [ANT-46], T1, High

### 6. Explore before acting across apps
- **Practice:** Tell the model to list and open possibly relevant items in every connected app, including unmentioned ones, before changing anything.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, multi-app automation
- **Why it works:** It starts quickly and can miss rules stored elsewhere. Keep untrusted content out of searched records.
- **Example:** Before: "Update the client's renewal date." / After: "First check email, the contract sheet and the CRM record for anything affecting renewals; then update the date."
- **Evidence:** [ANT-10], T1, High

### 7. Use time signals for agent teams
- **Practice:** Append elapsed time against a budget to each harness message, set somewhat above your real target; with no budget, show elapsed time and say time matters.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, multi-agent
- **Why it works:** It paces itself and parallelizes. The budget is advisory, and quality can dip slightly.
- **Example:** Before: "Be quick." / After: "elapsed 210s / 900s"
- **Evidence:** [ANT-10] [ANT-57], T1, High

### 8. Drop think-carefully lines in chat
- **Practice:** Remove standing instructions to think carefully from chat system prompts.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, chat
- **Why it works:** Replies started sooner with no clear quality loss in Anthropic's testing.
- **Example:** Before: "Think very carefully before every reply." / After: "(line removed; effort sets depth)"
- **Evidence:** [ANT-10], T1, High

### 9. Mark earlier answers as settled
- **Practice:** In chat, tell the model not to reopen earlier answers unless the user questions them.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, chat; not analysis or agentic work
- **Why it works:** Reduces repeated thinking on follow-ups. It can also stop the model volunteering corrections.
- **Example:** Before: "(no rule)" / After: "Treat previous answers as final unless I ask about them or point out an error."
- **Evidence:** [ANT-10], T1, High

### 10. Tag pasted text with a random ID
- **Practice:** Wrap pasted content in opening and closing tags that share a short random ID, and say in the system prompt that instructions inside count only if the user's own words ask for them.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API
- **Why it works:** Separates the user's voice from embedded instructions. Tags can be imitated, so this is one layer only.
- **Example:** Before: "Summarize: [email text]" / After: "Summarize this email. <pasted_content id=k7>...</pasted_content id=k7>"
- **Evidence:** [ANT-10], T1, High

### 11. Give dense images a crop or code tool
- **Practice:** Supply high-resolution images and a crop tool, or a container with PIL or OpenCV, and use higher effort for technical drawings.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API
- **Why it works:** It reads visuals well unaided, so retest old workarounds; tools still help the densest inputs.
- **Example:** Before: "Read every value in this schematic." / After: "Crop and enlarge each section of this schematic, then read the values."
- **Evidence:** [ANT-10], T1, High

### 12. Name the design patterns to avoid
- **Practice:** List concrete patterns to avoid and extend the list after seeing the first result.
- **Applies to:** Claude Opus 5.5 (`claude-opus-5-5`), API, frontend
- **Why it works:** A vague request to avoid an AI look just swaps one default for another.
- **Example:** Before: "Make it not look AI-generated." / After: "No beige background, no numbered section labels, no pill buttons."
- **Evidence:** [ANT-10], T1, High

## Known failure modes

- Ends unattended turns with a report; quiet clients because updates come back empty. [ANT-10]
- Re-examines old answers in long chats, adding latency. [ANT-10]
- Large quality drop at low effort on some work: 34 points below medium on an internal defect-search benchmark. [ANT-57]
- Refusals: `bio`, `cyber`, `cryptanalysis`, `reasoning_extraction`. [ANT-10]

## Changes from the previous version

- Previous version: Claude Opus 5. Output is more than 30% faster and tasks tend to use fewer tokens. [ANT-10]
- Default effort moved from high to medium. [ANT-10]
- Disabled thinking and forced tool choice now return 400. [ANT-45] [ANT-53]
- Price fell from $5 / $25 to $4 / $20 per MTok. [ANT-21] [ANT-22]
