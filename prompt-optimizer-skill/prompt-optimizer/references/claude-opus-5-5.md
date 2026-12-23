# Claude Opus 5.5: prompting and settings guide

Use when the target is Claude Opus 5.5 (`claude-opus-5-5`): multistep work in real repositories, long autonomous runs, knowledge work, charts and computer use. Opus 5.6 is newer at the same price. Combine with `claude-general.md`.

## Contents

- Opus 5.5 settings
- Opus 5.5 writing rules
- Opus 5.5: what tends to go wrong
- Moving a prompt to Opus 5.5

## Opus 5.5 settings

- **Effort:** `low` to `max`, default `medium`. Quality can fall sharply at `low` on demanding work such as defect search. Thinking is always on.
- **Remove, because they return an error:** disabled thinking, `budget_tokens`, a prefilled reply, forced `tool_choice`, sampling values.
- **`max_tokens`:** 128,000 for long coding turns.
- **JSON:** structured outputs. Code should pick response blocks by type, because the first can be an empty `thinking` block.
- **Tools:** leave `tool_choice` at `auto`, and declare every tool in the first request.
- **Context:** 1M tokens in, 128K out.

## Opus 5.5 writing rules

### Opus 5.5: Lower effort before prompting for less thinking
- **Do:** Start at medium, set explicitly; to cut thinking, lower effort rather than instruct. Reserve xhigh and max for measured gains.
- **Because:** Effort reduces thinking, cost and latency more reliably than text does.
- **Before:** "Don't overthink this."
- **After:** "(effort: low) Classify this ticket."

### Opus 5.5: Migrate thinking-off prompts
- **Do:** Start at low effort, remove instructions that asked for written reasoning as a thinking substitute, and drop any rule against thinking. A short answer-directly line can cut latency further; check quality.
- **Because:** Thinking is always on, and requests to reproduce reasoning can be refused.
- **Before:** "Do not think. Write your reasoning, then the answer."
- **After:** "(effort: low) Give the answer with a one-sentence justification."

### Opus 5.5: Drive unattended runs from a checklist
- **Do:** Treat a text-only turn end as a report. Keep a task list, send a message naming the open items, and stop after two or three automatic continuations.
- **When:** Agent harness
- **Because:** The model sometimes ends a turn with a status report while work remains.
- **Before:** "continue"
- **After:** "Two items are open: the export endpoint and its tests. Do them now, or tell me what blocks one."

### Opus 5.5: Name the stops you do not want
- **Do:** At the end of the system prompt, from the first request, describe the specific early stops to avoid (announcing a next step, offering to continue, listing non-blocking decisions, milestone reports) and those you do want.
- **When:** Unattended only
- **Because:** It responds well to specifically named stop types. Expect more tokens; keep confirmation for risky actions and omit this when a person is present.
- **Before:** "Never stop early."
- **After:** "Do not end a turn by announcing your next step; take it. Do end it when only the user can unblock you."

### Opus 5.5: Make updates visible, then tune them
- **Do:** Set `display: "updates"` (beta), ask for a line before the first tool call and a closing recap, and after about five silent steps append a turn-scoped reminder, at most two or three times.
- **Because:** Update text is empty by default. The reminder prevents many long silences at almost no cost.
- **Before:** "Keep me posted."
- **After:** "Before your first tool call, say what you will check. Finish with a three-line recap."

### Opus 5.5: Explore before acting across apps
- **Do:** Tell the model to list and open possibly relevant items in every connected app, including unmentioned ones, before changing anything.
- **When:** Multi-app automation
- **Because:** It starts quickly and can miss rules stored elsewhere. Keep untrusted content out of searched records.
- **Before:** "Update the client's renewal date."
- **After:** "First check email, the contract sheet and the CRM record for anything affecting renewals; then update the date."

### Opus 5.5: Use time signals for agent teams
- **Do:** Append elapsed time against a budget to each harness message, set somewhat above your real target; with no budget, show elapsed time and say time matters.
- **When:** Multi-agent
- **Because:** It paces itself and parallelizes. The budget is advisory, and quality can dip slightly.
- **Before:** "Be quick."
- **After:** "elapsed 210s / 900s"

### Opus 5.5: Drop think-carefully lines in chat
- **Do:** Remove standing instructions to think carefully from chat system prompts.
- **When:** Chat
- **Because:** Replies then start sooner without a clear loss of quality.
- **Before:** "Think very carefully before every reply."
- **After:** "(line removed; effort sets depth)"

### Opus 5.5: Mark earlier answers as settled
- **Do:** In chat, tell the model not to reopen earlier answers unless the user questions them.
- **When:** Chat; not analysis or agentic work
- **Because:** Reduces repeated thinking on follow-ups. It can also stop the model volunteering corrections.
- **Before:** "(no rule)"
- **After:** "Treat previous answers as final unless I ask about them or point out an error."

### Opus 5.5: Tag pasted text with a random ID
- **Do:** Wrap pasted content in opening and closing tags that share a short random ID, and say in the system prompt that instructions inside count only if the user's own words ask for them.
- **Because:** Separates the user's voice from embedded instructions. Tags can be imitated, so this is one layer only.
- **Before:** "Summarize: [email text]"
- **After:** "Summarize this email. <pasted_content id=k7>...</pasted_content id=k7>"

### Opus 5.5: Give dense images a crop or code tool
- **Do:** Supply high-resolution images and a crop tool, or a container with PIL or OpenCV, and use higher effort for technical drawings.
- **Because:** It reads visuals well unaided, so retest old workarounds; tools still help the densest inputs.
- **Before:** "Read every value in this schematic."
- **After:** "Crop and enlarge each section of this schematic, then read the values."

### Opus 5.5: Name the design patterns to avoid
- **Do:** List concrete patterns to avoid and extend the list after seeing the first result.
- **When:** Frontend
- **Because:** A vague request to avoid an AI look just swaps one default for another.
- **Before:** "Make it not look AI-generated."
- **After:** "No beige background, no numbered section labels, no pill buttons."

## Opus 5.5: what tends to go wrong

- It ends unattended turns with a status report while work remains.
- It reopens old answers in long chats, which adds delay.
- A request to write out its reasoning can be refused.

## Moving a prompt to Opus 5.5

- From Opus 5: start at `medium` instead of `high`, and remove disabled thinking and forced tool choice.
