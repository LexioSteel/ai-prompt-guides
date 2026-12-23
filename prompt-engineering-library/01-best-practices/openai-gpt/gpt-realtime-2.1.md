# GPT-Realtime 2.1 (`gpt-realtime-2.1`, `gpt-realtime-2.1-mini`) and 1.5 (`gpt-realtime-1.5`)

Last verified: 2026-12-23

Status: all three active [OAI-04]. One guide covers them. Its model table names 2.1 while much of its text still says `gpt-realtime-2`, which is deprecated [OAI-15] [OAI-05]. This file applies that text to 2.1 because the table lists 2.1 as the current model.

## Model purpose
- 2.1: complex spoken requests and tool selection. 2.1-mini: faster, cheaper voice with reasoning and tools; keep replies short and state when to call tools and what to confirm. 1.5: fast, non-reasoning speech to speech [OAI-15].

## Context window
2.1: 128,000 tokens; 32,000 maximum output; knowledge cutoff 2024-09-30. Structured Outputs is not supported [OAI-49]. 2.1-mini has the same limits and cutoff [OAI-53]. 1.5: 32,000 tokens and 4,096 maximum output, same cutoff [OAI-54].

## Reasoning or effort controls
`minimal` (commands, timers), `low` (recommended start: support, order lookup), `medium` (multi-step troubleshooting), `high` (precision workflows), `xhigh` (complex planning). Use the lowest that works. 1.5 does not reason [OAI-15].

## Parameters (supported / unsupported)
`speed` changes playback only; prompt for pacing [OAI-15]. Preambles and verbosity are prompt-controlled as far as the guide shows [OAI-15].

## Output-format control
Define length per situation (direct answer, clarifying question, tool result, troubleshooting, escalation) instead of "be concise" [OAI-15].

## Tool use
Refer only to tools actually in the tool list. The `commentary` channel carries preambles and tool calls; `final` carries the answer [OAI-15].

## Practices

### 1. Use short labeled sections
- **Practice:** Split the prompt into only the sections needed: role, tone, language, reasoning, preambles, verbosity, tools, unclear audio, entities, long context, escalation.
- **Applies to:** Realtime 2.1, 2.1-mini, 1.5, API
- **Why it works:** Separated rules are easier to check for conflicts, which cost more on 2.x models.
- **Example:**
  - Before: one long paragraph of behavior
  - After: "# Role ... # Tone ... # Tools ... # Unclear audio ..."
- **Evidence:** [OAI-15], T1, High

### 2. Write exact scopes, not blanket absolutes
- **Practice:** Attach each rule to a condition. Limit "always", "never" and "must".
- **Applies to:** Realtime 2.1 family, API
- **Why it works:** The model reads rules literally, so broad ones make it rigid.
- **Example:**
  - Before: "Always confirm before anything."
  - After: "Confirm before cancelling or charging. Do not confirm before looking something up."
- **Evidence:** [OAI-15], T1, High

### 3. Tie preambles to real work
- **Practice:** Allow one short spoken line before a tool call. Skip it for direct answers, confirmations, unclear audio and background noise. Ban filler such as "let me think".
- **Applies to:** Realtime 2.1 family, API
- **Why it works:** Filler adds perceived delay.
- **Example:**
  - Before: "Tell the user you are thinking."
  - After: "Before a lookup, say one line such as 'Checking your booking.' Otherwise answer at once."
- **Evidence:** [OAI-15], T1, High

### 4. Capture exact values one at a time
- **Practice:** Collect one value per turn, read numbers back digit by digit and emails character by character, and confirm before a tool uses them.
- **Applies to:** Realtime 2.1 family, API
- **Why it works:** It catches misheard digits and letters before they reach a system.
- **Example:**
  - Before: "Get their name, email and order number."
  - After: "Ask for the order number. Repeat each digit. After a yes, ask for the email and spell it back."
- **Evidence:** [OAI-15], T1, High

### 5. Define behavior for unclear audio and silence
- **Practice:** Ask a short clarifying question instead of guessing, and call no tools on unclear input. Provide a no-op wait tool and say not to speak after calling it.
- **Applies to:** Realtime 2.1 family, API
- **Why it works:** The model has a valid action other than talking or guessing (inference).
- **Example:**
  - Before: (no rule)
  - After: "If you did not catch it, ask 'Could you repeat that?' If it is only background noise, call wait_for_user and stay silent."
- **Evidence:** [OAI-15], T1, High

### 6. Gate writes and report only confirmed success
- **Practice:** Look up freely; summarize and get explicit consent before writes or purchases; claim success only after the tool succeeds; on failure explain briefly and offer an alternative instead of repeating the call.
- **Applies to:** Realtime 2.1 family, API
- **Why it works:** It blocks simulated tools and false success claims.
- **Example:**
  - Before: "Help the caller change flights."
  - After: "Search freely. Before changing, state the new flight and fee and wait for a yes. Say 'done' only after the tool confirms."
- **Evidence:** [OAI-15], T1, High

### 7. Control language and accent separately
- **Practice:** Set a default language, say not to switch because of accent or stray words, and name any target accent as delivery only.
- **Applies to:** Realtime 2.1 family and 1.5, API
- **Why it works:** Accent or a foreign word can otherwise trigger a language switch.
- **Example:**
  - Before: "Speak with a French accent."
  - After: "Speak English with a light French accent. Change language only if asked."
- **Evidence:** [OAI-15], T1, High

### 8. Label state in long sessions
- **Practice:** Mark current state, authoritative sources, stale background and policy.
- **Applies to:** Realtime 2.1 family, API
- **Why it works:** The model should not be expected to rank sources in a raw dump.
- **Example:**
  - Before: a pasted CRM export
  - After: "CURRENT: order shipped. AUTHORITATIVE: shipping table. OLD, do not quote: March notes."
- **Evidence:** [OAI-15], T1, High

### 9. Supply pronunciations and vary openers
- **Practice:** Map terms to spoken forms, and tell 1.5 to vary its openers and confirmations.
- **Applies to:** Realtime models, documented mainly with 1.5 examples, API
- **Why it works:** Brand and technical terms are mispronounced, and 1.5 repeats stock phrases.
- **Example:**
  - Before: "Our product is Xylo."
  - After: "Say 'Xylo' as 'ZY-loh'. Do not start two replies in a row with the same word."
- **Evidence:** [OAI-15], T1, High

## Known failure modes
Early tool calls; needless confirmations; invented tools; merged digits and letters; unwanted language switching; narrow rules that miss a slightly different input [OAI-15].

## Changes from the previous version
When migrating: restructure the prompt, start effort at `low`, audit tool names and schemas, replace stale examples with short ones (normal case, ambiguity, interruption, tool call, fallback), and compare conversations before and after [OAI-15].
