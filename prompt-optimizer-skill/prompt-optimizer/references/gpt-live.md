# GPT-Live: prompting and settings guide

Use when the target is GPT-Live 1.2 (`gpt-live-1.2`, with live video) or 1.1 (`gpt-live-1.1`): voice models that listen and speak at the same time. `gpt-live-1` ends June 1, 2027.

## GPT-Live settings

- **`session.instructions`:** the conversation prompt.
- **`session.thinking.append`:** silent context. **`session.instructions.append`** with a `<say>` block: text read word for word. **`session.commentary.append`:** updates it may rephrase.
- **`session.speech_eagerness`:** `low`, `medium` (start here), `high`.
- **Effort:** there is no such setting. Hand complex work to a backend.
- **Output:** speech only. Control pace, register and length in the prompt.

## GPT-Live writing rules

### GPT-Live: Keep the conversation prompt short and move workflow to the backend
- **Do:** Put wording, turn-taking and handoff rules in the live prompt and multi-step procedures in backend instructions. Use the headings Backchannel, Interruption and Delegation.
- **Before:** the full booking procedure in the voice prompt
- **After:** Live: "Greet, collect date and party size, then delegate to the backend." Backend: the booking procedure

### GPT-Live: List backend capabilities and exact triggers
- **Do:** Say what the backend can do and which requests trigger it, including corrections to work in progress. Forbid guessing results while waiting.
- **Because:** Saying "I'm checking" does not mean backend work started.
- **Before:** "Use the backend if needed."
- **After:** "Delegate when the caller asks about availability, or books, changes or cancels. If they correct a date, delegate again. Give no availability until results arrive."

### GPT-Live: Specify turn-taking
- **Do:** Set behavior for interruptions, pauses, complete codes and backchannel frequency, and say whether silence may prompt a follow-up.
- **Because:** It may answer during a pause or fill silence unless told otherwise.
- **Before:** "Be a good listener."
- **After:** "Stop at once when interrupted. Wait for all four digits before replying. Do not follow up on silence."

### GPT-Live: Keep injected context small
- **Do:** Summarize structured data before appending it, and use a verbatim block only for wording that must be exact.
- **Because:** Large context updates can increase hallucinations.
- **Before:** appending a full JSON order
- **After:** "Order 88: two items, arriving Friday, paid."

### GPT-Live: For video, say what to watch for and when to speak
- **Do:** Name the visual event and the speaking trigger.
- **Before:** "Watch my screen."
- **After:** "Watch the cart total. Speak only when it changes, and say which line caused it."

## GPT-Live: what tends to go wrong

- A short overlap after an interruption. Stopping the speech does not cancel backend work, so say what should be cancelled.

## Moving a prompt to GPT-Live

- From GPT-Realtime: split the prompt into conversation rules and backend instructions, and keep only the rules for wording, interruptions and order of actions.
