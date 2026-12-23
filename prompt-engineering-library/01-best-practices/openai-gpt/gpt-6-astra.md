# GPT-6 Astra (`gpt-6-astra`)

Last verified: 2026-12-22

Status: active, listed under "More models" [OAI-04]. In ChatGPT it powers GPT-6 Pro, and it is included in Work and Codex for Plus and Pro [OAI-21].

The guide says its sample prompts are a starting point for the whole GPT-6 family (`gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-sol`, `gpt-6-luna`), to be evaluated on the chosen model; it describes behavior only for Astra [OAI-07]. Settings for the other four are in [overview.md](overview.md).

## Model purpose
The most demanding work [OAI-07]; complex coding and professional work [OAI-04].

## Context window
1,050,000 tokens; 128,000 maximum output; knowledge cutoff 2026-04-30 [OAI-37].

## Reasoning or effort controls
- `low`, `medium`, `high`, `xhigh`, `max` [OAI-37]. `none` is not supported; use `low`. From `minimal`, start at `low` and compare. From GPT-5.6, keep the current effort where supported [OAI-07].
- Change effort mid-conversation with a `configuration_update` item so the cached prefix survives [OAI-07].

## Parameters (supported / unsupported)
Remove `temperature`, `top_p`, `top_logprobs` (and `logprobs` in Chat Completions) whenever effort is not `none`, which for this model is always [OAI-07].

## Output-format control
See practice 3.

## Tool use
- Tool calling requires the Responses API [OAI-07].
- Async tools (`async: true`, result returned later by `call_id`) and mid-turn steering over WebSocket are available on supported models, which the guide does not list [OAI-07].

## Practices

### 1. Tell it to act, and define what needs approval
- **Practice:** Say that requests phrased as "can you" are instructions to do the work, that routine reversible steps need no approval, and that authorized preparation should be complete before it asks. Reserve approval for destructive or irreversible steps.
- **Applies to:** `gpt-6-astra` (sample prompts suggested for the family), API
- **Why it works:** It is more likely than earlier models to ask for clarification, and may stop even when the user wanted it to proceed.
- **Example:**
  - Before: "Can you clean up the failing pipeline?"
  - After: "Fix the failing pipeline. Read logs, edit, and open a draft PR without asking. Ask only before merging or deleting, with everything else already done."
- **Evidence:** [OAI-07], T1, High

### 2. Audit skills and AGENTS.md for conflicts
- **Practice:** State that user instructions override a skill. When a skill makes it pause or change direction, require it to name the file, quote the line, and separate the rule from its own interpretation.
- **Applies to:** `gpt-6-astra`, agents with instruction files
- **Why it works:** It follows long instructions well but is sensitive to context, so unclear or conflicting guidance can cause early pauses.
- **Example:**
  - Before: (12 skill files, no priority stated)
  - After: "My request outranks any skill file. If a skill makes you stop, cite the file and sentence, and say which part is your interpretation."
- **Evidence:** [OAI-07], T1, High

### 3. Specify the prose style
- **Practice:** Ask for short paragraphs with one idea each and the main point first. Limit lists to parallel, sequential or comparison content, with no nesting. Ban your own list of stock phrases, coined labels and closing summaries.
- **Applies to:** `gpt-6-astra` (suggested for the family), API
- **Why it works:** Its default is detailed, heavily formatted, and repeats phrasing across sessions.
- **Example:**
  - Before: "Write clearly."
  - After: "Start with the answer. Paragraphs of up to 4 sentences. Use a list only for steps or comparisons. No closing recap. Plain words for a reader without IT background."
- **Evidence:** [OAI-07], T1, High

### 4. Say when to delegate to subagents
- **Practice:** State when delegation is wanted (saves time or improves quality) and require messages between agents to be readable by people.
- **Applies to:** `gpt-6-astra` in multi-agent harnesses, API
- **Why it works:** It may delegate less often than you want.
- **Example:**
  - Before: (subagent tool present, no instruction)
  - After: "When three or more files can be checked independently, give each to a subagent. Write hand-offs in full sentences."
- **Evidence:** [OAI-07], T1, High

### 5. Bound testing
- **Practice:** Ask for tests only where the change needs them. Broaden or repeat only after a new change, a failure or an open concern. Skip tests that merely mirror a small reversible change.
- **Applies to:** `gpt-6-astra`, coding, API
- **Why it works:** It tends to test more broadly than a small task needs.
- **Example:**
  - Before: "Test thoroughly."
  - After: "Run the tests for the module you changed, once. Run the full suite only if one fails."
- **Evidence:** [OAI-07], T1, High

## Known failure modes
Early pauses from ambiguous or conflicting instruction files; list-heavy, repetitive prose; under-delegation; over-testing [OAI-07].

## Changes from the previous version
More coherent over long tasks than GPT-5.6 Sol, and more likely to ask [OAI-07]. `none` effort removed [OAI-07]. Real-time misalignment monitoring applies to this model [OAI-07].
