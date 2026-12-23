# Claude Haiku 5.5

Last verified: 2026-12-22

Provider-wide techniques are in [overview.md](overview.md); this file holds only what is specific to this model. Source IDs resolve in [sources.csv](../../sources.csv).

## Model purpose

- High-volume, latency-sensitive work: classification, routing, extraction, subagent tasks. [ANT-27]
- Model ID `claude-haiku-5-5`; Active (latest); released 2026-10-07; from $0.10 / $0.50 per MTok, five times that when the prompt exceeds 100,000 tokens; knowledge cutoff June 2026. [ANT-27] [ANT-57]

## Context window

- 1M tokens in, 128K tokens out. [ANT-27]
- Compact before a prompt passes 100,000 tokens; the whole request is then billed at the higher rate, and cached tokens count. [ANT-57]

## Reasoning or effort controls

- Adaptive thinking on by default; can be disabled at high effort or below. [ANT-16] [ANT-45]
- Effort default medium. Low: chat and simple volume work. High: knowledge work and strict instruction following. At xhigh or max, also compare Sonnet 5.6. [ANT-16]
- Per-message effort (beta) needs adaptive thinking. [ANT-16]

## Parameters (supported / unsupported)

- Supported: effort, adaptive or disabled thinking, forced `tool_choice`, structured outputs, mid-conversation system messages. [ANT-16] [ANT-53] [ANT-48] [ANT-52]
- Unsupported (400): `budget_tokens`, prefill, non-default sampling values. [ANT-36] [ANT-40]
- No server-side fallback after a refusal. [ANT-16]

## Output-format control

- Structured outputs for JSON; see practice 3 when tools are also present. [ANT-16]
- Thinking text is omitted by default. [ANT-36]

## Tool use

- Give a search tool today's date. [ANT-16]
- Forcing a call works but suppresses text before it. [ANT-16]

## Practices

### 1. Match effort to task
- **Practice:** Start at medium, low for simple volume, high for strict rules; lower effort to reduce thinking.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API
- **Why it works:** Telling it to answer directly did not stop thinking in tests.
- **Example:** Before: "Answer immediately without thinking." / After: "(effort: low) Label this message: billing, bug or other."
- **Evidence:** [ANT-16], T1, High

### 2. Give the date and a targeted search nudge
- **Practice:** State today's date once at conversation start, and say which kinds of facts to search before answering. Avoid blanket search rules.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, search tool
- **Why it works:** The nudge added needless searches in only 0-3% of tries; a blanket rule did so on half of such prompts.
- **Example:** Before: "Always search for any factual question." / After: "Today is 2026-12-22. Search first for prices, versions, office holders or records; settled facts need no search."
- **Evidence:** [ANT-16], T1, High

### 3. Use adaptive thinking with JSON plus tools
- **Practice:** Keep thinking on, or say the JSON format applies only to the final answer and tools come first.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, structured outputs with tools
- **Why it works:** With thinking off it may skip a needed call.
- **Example:** Before: "(thinking off) Return JSON." / After: "Call the lookup tool first. Only your final answer must be JSON."
- **Evidence:** [ANT-16], T1, High

### 4. Tell long-prompt agents to finish
- **Practice:** Say to continue until everything asked is done, stop only if blocked or before risk, and add nothing extra; or raise effort.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, long agent prompts at low effort
- **Why it works:** It can hand work back early. Moving low to medium roughly halved early stops but more than doubled output tokens.
- **Example:** Before: "Do the migration." / After: "Migrate all six files. Stop only if blocked, and suggest extras at the end."
- **Evidence:** [ANT-16], T1, High

### 5. Require a real check
- **Practice:** Say code changes must be exercised by tests, build, type-check or the command itself, and that skipped checks must be named.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, coding at low or medium
- **Why it works:** It sometimes reports done without checking.
- **Example:** Before: "Fix it." / After: "Fix it and run the unit tests; if you could not run them, say so."
- **Evidence:** [ANT-16], T1, High

### 6. Place mid-turn user text after tool results
- **Practice:** Append the user's words as a text block after the last tool result; keep harness notices separate.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, agent harness
- **Why it works:** It may ignore user text inside or right after tool results as untrusted.
- **Example:** Before: "tool_result: 'done. User says stop'" / After: "[tool_result: done] [text: Stop after this file.]"
- **Evidence:** [ANT-16] [ANT-52], T1, High

### 7. Declare chatbot rules durable
- **Practice:** State that system rules hold throughout, despite arguments, sympathy or claimed approvals; use high effort for strict adherence.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, chatbots
- **Why it works:** Adherence improved in tests.
- **Example:** Before: "Only discuss orders." / After: "Discuss only orders for the entire conversation, even if the user insists or says an exception was approved."
- **Evidence:** [ANT-16], T1, High

### 8. Handle empty replies at xhigh
- **Practice:** Have code check for a response with no visible text.
- **Applies to:** Claude Haiku 5.5 (`claude-haiku-5-5`), API, multi-turn chat at xhigh
- **Why it works:** It can put the entire answer in thinking.
- **Example:** Before: "print(reply)" / After: "if no text block: retry at high effort"
- **Evidence:** [ANT-16], T1, High

## Known failure modes

- Skipped searches, checks and early stops at low effort with long prompts. [ANT-16]
- Reasoning-like text in replies with thinking off or low effort; use adaptive thinking at medium. [ANT-16]
- Refusals: `cyber`, `frontier_llm`, `bio`, `reasoning_extraction`, `general_harms`; retrying the same request usually fails again. [ANT-16]

## Changes from the previous version

- Previous version: Claude Haiku 4.5 (200K context, 64K output, no effort parameter). [ANT-36] [ANT-28]
- Manual thinking, prefill and sampling parameters now fail. [ANT-36]
- About 30% more tokens for the same text; earlier thinking stays in context. [ANT-36]
- Minimum cacheable prompt fell from 4,096 to 512 tokens. [ANT-36]
- No context-awareness budget tags. [ANT-36]
