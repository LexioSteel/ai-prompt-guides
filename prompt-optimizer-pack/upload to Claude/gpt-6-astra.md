# GPT-6 Astra and the GPT-6 and 6.1 family: prompting and settings guide

Use when the target is GPT-6 Astra (`gpt-6-astra`), which also powers GPT-6 Pro in ChatGPT. Use the same writing rules as a starting point for `gpt-6-sol`, `gpt-6-luna`, `gpt-6.1-sol` and `gpt-6.1-terra`; their settings are in `gpt-general.md`. Combine with that file.

## GPT-6 Astra settings

- **Effort:** `low`, `medium`, `high`, `xhigh`, `max`. No `none`; use `low`. From GPT-5.6, keep the same level.
- **Effort mid-conversation:** send a `configuration_update` item.
- **Remove:** `temperature`, `top_p`, `top_logprobs`, `logprobs`.
- **Tools:** the Responses API is required.
- **Context:** 1,050,000 tokens in total, 128,000 out.

## GPT-6 Astra writing rules

### GPT-6 Astra: Tell it to act, and define what needs approval
- **Do:** Say that requests phrased as "can you" are instructions to do the work, that routine reversible steps need no approval, and that authorized preparation should be complete before it asks. Reserve approval for destructive or irreversible steps.
- **Because:** It is more likely than earlier models to ask for clarification, and may stop even when the user wanted it to proceed.
- **Before:** "Can you clean up the failing pipeline?"
- **After:** "Fix the failing pipeline. Read logs, edit, and open a draft PR without asking. Ask only before merging or deleting, with everything else already done."

### GPT-6 Astra: Audit skills and AGENTS.md for conflicts
- **Do:** State that user instructions override a skill. When a skill makes it pause or change direction, require it to name the file, quote the line, and separate the rule from its own interpretation.
- **When:** Agents with instruction files
- **Because:** It follows long instructions well but is sensitive to context, so unclear or conflicting guidance can cause early pauses.
- **Before:** (12 skill files, no priority stated)
- **After:** "My request outranks any skill file. If a skill makes you stop, cite the file and sentence, and say which part is your interpretation."

### GPT-6 Astra: Specify the prose style
- **Do:** Ask for short paragraphs with one idea each and the main point first. Limit lists to parallel, sequential or comparison content, with no nesting. Ban your own list of stock phrases, coined labels and closing summaries.
- **Because:** Its default is detailed, heavily formatted, and repeats phrasing across sessions.
- **Before:** "Write clearly."
- **After:** "Start with the answer. Paragraphs of up to 4 sentences. Use a list only for steps or comparisons. No closing recap. Plain words for a reader without IT background."

### GPT-6 Astra: Say when to delegate to subagents
- **Do:** State when delegation is wanted (saves time or improves quality) and require messages between agents to be readable by people.
- **When:** In multi-agent harnesses
- **Because:** It may delegate less often than you want.
- **Before:** (subagent tool present, no instruction)
- **After:** "When three or more files can be checked independently, give each to a subagent. Write hand-offs in full sentences."

### GPT-6 Astra: Bound testing
- **Do:** Ask for tests only where the change needs them. Broaden or repeat only after a new change, a failure or an open concern. Skip tests that merely mirror a small reversible change.
- **When:** Coding
- **Because:** It tends to test more broadly than a small task needs.
- **Before:** "Test thoroughly."
- **After:** "Run the tests for the module you changed, once. Run the full suite only if one fails."

## GPT-6 Astra: what tends to go wrong

- Early pauses caused by unclear or conflicting instruction files.
- Repetitive prose full of lists.
- Too little delegation and too much testing.

## Moving a prompt to GPT-6 Astra

- From GPT-5.6 Sol: add a clear permission to act, because it asks more often. Replace effort `none` with `low`.
