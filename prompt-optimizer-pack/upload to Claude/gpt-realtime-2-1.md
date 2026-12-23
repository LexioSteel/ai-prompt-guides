# GPT-Realtime 2.1 and 1.5: prompting and settings guide

Use when the target is `gpt-realtime-2.1` (complex spoken requests and tools), `gpt-realtime-2.1-mini` (faster and cheaper) or `gpt-realtime-1.5` (fast, no reasoning).

## GPT-Realtime settings

- **Effort (2.1 and mini):** `minimal` for commands and timers, `low` as the start for support, `medium` for troubleshooting, `high` for precise workflows, `xhigh` for complex planning. 1.5 has no such setting.
- **Pacing:** `speed` changes playback only. Ask for pace, opening remarks and length in the prompt.
- **JSON:** Structured Outputs is not supported.
- **Length:** define it for each situation (direct answer, question, tool result, troubleshooting, hand-over) instead of "be concise".
- **Tools:** name only tools that are in the tool list.
- **Mini:** ask for short replies, and state when to call tools and what to confirm.
- **Context:** 2.1 and mini: 128,000 tokens, 32,000 out. 1.5: 32,000 tokens, 4,096 out.

## GPT-Realtime writing rules

### GPT-Realtime: Use short labeled sections
- **Do:** Split the prompt into only the sections needed: role, tone, language, reasoning, preambles, verbosity, tools, unclear audio, entities, long context, escalation.
- **Because:** Separated rules are easier to check for conflicts, which cost more on 2.x models.
- **Before:** one long paragraph of behavior
- **After:** "# Role ... # Tone ... # Tools ... # Unclear audio ..."

### GPT-Realtime: Write exact scopes, not blanket absolutes
- **Do:** Attach each rule to a condition. Limit "always", "never" and "must".
- **Because:** The model reads rules literally, so broad ones make it rigid.
- **Before:** "Always confirm before anything."
- **After:** "Confirm before cancelling or charging. Do not confirm before looking something up."

### GPT-Realtime: Tie preambles to real work
- **Do:** Allow one short spoken line before a tool call. Skip it for direct answers, confirmations, unclear audio and background noise. Ban filler such as "let me think".
- **Because:** Filler adds perceived delay.
- **Before:** "Tell the user you are thinking."
- **After:** "Before a lookup, say one line such as 'Checking your booking.' Otherwise answer at once."

### GPT-Realtime: Capture exact values one at a time
- **Do:** Collect one value per turn, read numbers back digit by digit and emails character by character, and confirm before a tool uses them.
- **Because:** It catches misheard digits and letters before they reach a system.
- **Before:** "Get their name, email and order number."
- **After:** "Ask for the order number. Repeat each digit. After a yes, ask for the email and spell it back."

### GPT-Realtime: Define behavior for unclear audio and silence
- **Do:** Ask a short clarifying question instead of guessing, and call no tools on unclear input. Provide a no-op wait tool and say not to speak after calling it.
- **Before:** (no rule)
- **After:** "If you did not catch it, ask 'Could you repeat that?' If it is only background noise, call wait_for_user and stay silent."

### GPT-Realtime: Gate writes and report only confirmed success
- **Do:** Look up freely; summarize and get explicit consent before writes or purchases; claim success only after the tool succeeds; on failure explain briefly and offer an alternative instead of repeating the call.
- **Because:** It blocks simulated tools and false success claims.
- **Before:** "Help the caller change flights."
- **After:** "Search freely. Before changing, state the new flight and fee and wait for a yes. Say 'done' only after the tool confirms."

### GPT-Realtime: Control language and accent separately
- **Do:** Set a default language, say not to switch because of accent or stray words, and name any target accent as delivery only.
- **Because:** Accent or a foreign word can otherwise trigger a language switch.
- **Before:** "Speak with a French accent."
- **After:** "Speak English with a light French accent. Change language only if asked."

### GPT-Realtime: Label state in long sessions
- **Do:** Mark current state, authoritative sources, stale background and policy.
- **Because:** The model should not be expected to rank sources in a raw dump.
- **Before:** a pasted CRM export
- **After:** "CURRENT: order shipped. AUTHORITATIVE: shipping table. OLD, do not quote: March notes."

### GPT-Realtime: Supply pronunciations and vary openers
- **Do:** Map terms to spoken forms, and tell 1.5 to vary its openers and confirmations.
- **Because:** Brand and technical terms are mispronounced, and 1.5 repeats stock phrases.
- **Before:** "Our product is Xylo."
- **After:** "Say 'Xylo' as 'ZY-loh'. Do not start two replies in a row with the same word."

## GPT-Realtime: what tends to go wrong

- Tools called too early, needless confirmations, invented tools, merged digits, unwanted language changes, and rules so narrow that a slightly different request slips through.

## Moving a prompt to GPT-Realtime 2.1

- Restructure into labeled sections, start at `low`, check tool names, and replace old examples with short ones: normal case, ambiguity, interruption, tool call, fallback.
