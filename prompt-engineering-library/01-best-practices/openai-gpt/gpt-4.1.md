# GPT-4.1 (`gpt-4.1`, `gpt-4.1-mini`)

Last verified: 2026-12-22

Status: **deprecated**, still available. Shutdown 2027-01-14; replacement `gpt-6-luna` [OAI-05]. `gpt-4.1-nano` is already shut down [OAI-04]. Useful mainly for reading or migrating old prompts.

## Model purpose
Non-reasoning model [OAI-04].

## Context window
1M tokens. Performance can drop when many items must be retrieved or the task needs state from the whole context [OAI-26].

## Reasoning or effort controls
None; remove reasoning-specific parameters [OAI-26].

## Parameters (supported / unsupported)
Consider `parallel_tool_calls: false` if parallel calls are wrong [OAI-27]. No sampling guidance was found in the two GPT-4.1 guides opened [OAI-26] [OAI-27].

## Output-format control
Suggested order: role and objective, instructions, reasoning steps, output format, examples, context, final step-by-step instruction [OAI-27].

## Tool use
Pass tools through the `tools` field, not in prompt text (2% gain on SWE-bench). Put complex usage examples in an `# Examples` section of the system prompt [OAI-26].

## Practices

### 1. Put instructions before and after long context
- **Practice:** Repeat the instructions at both ends. If only once, place them above the context.
- **Applies to:** `gpt-4.1` family, API
- **Why it works:** OpenAI found both ends best, and above better than below.
- **Example:**
  - Before: "<200 pages> Which clauses mention penalties?"
  - After: "List clauses that mention penalties. <200 pages> Reminder: list only clauses that mention penalties."
- **Evidence:** [OAI-26] [OAI-27], T1, High

### 2. Prompt for step-by-step reasoning
- **Practice:** End with a short reasoning instruction and refine it from observed failures.
- **Applies to:** `gpt-4.1` family only, API. Do not carry this into reasoning models.
- **Why it works:** It is not a reasoning model, so visible decomposition helps, at higher cost and latency.
- **Example:**
  - Before: "Which documents answer this?"
  - After: "First judge each document's relevance in one line. Then list the IDs that answer the question."
- **Evidence:** [OAI-26], T1, High

### 3. Add the three agent reminders
- **Practice:** State persistence (continue until solved), tool use (look up, do not guess), and optionally planning before and reflection after each call.
- **Applies to:** `gpt-4.1` family, agents, API
- **Why it works:** Planning alone raised the SWE-bench pass rate by about 4%.
- **Example:**
  - Before: "Fix the issue."
  - After: "Continue until the issue is fixed. Open files instead of guessing. Before each call, say what you expect to learn."
- **Evidence:** [OAI-26], T1, High

### 4. Correct behavior with one plain sentence, not capitals
- **Practice:** Add one clear sentence for the desired behavior. Avoid all-caps, bribes and tips. Check for conflicts, because the later instruction tends to win.
- **Applies to:** `gpt-4.1` family, API
- **Why it works:** It is very literal, and emphasis can make it apply a rule too strictly.
- **Example:**
  - Before: "NEVER EVER use jargon!!!"
  - After: "Use words a customer would use. If a technical term is unavoidable, define it."
- **Evidence:** [OAI-26] [OAI-27], T1, High

### 5. Give forced tool rules an exit
- **Practice:** If a tool call is required, also say to ask the user when inputs are missing.
- **Applies to:** `gpt-4.1` family, API
- **Why it works:** A bare "must call a tool" rule can produce invented or null arguments.
- **Example:**
  - Before: "You must call lookup_account before replying."
  - After: "Call lookup_account before replying. If you have no account number, ask for it instead."
- **Evidence:** [OAI-27], T1, High

### 6. Use Markdown or XML, not JSON, for document sets
- **Practice:** Start with Markdown. Use XML for wrapped or nested content, or one `ID | TITLE | CONTENT` line per document.
- **Applies to:** `gpt-4.1` family, API
- **Why it works:** JSON performed particularly poorly for large document sets in OpenAI's tests.
- **Example:**
  - Before: `[{"id":1,"title":"Lease","content":"..."}]`
  - After: `<doc id="1" title="Lease">...</doc>`
- **Evidence:** [OAI-27], T1, High

## Known failure modes
Sample phrases reused word for word; extra explanation or formatting; resistance to very long repetitive output (split the task) [OAI-27].

## Changes from the previous version
More literal than earlier GPT models, so prompts that relied on inferred intent need migrating [OAI-26].
