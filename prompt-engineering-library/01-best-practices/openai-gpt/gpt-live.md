# GPT-Live (`gpt-live-1.2`, `gpt-live-1.1`)

Last verified: 2026-12-23

Status: both active; `gpt-live-1` is deprecated [OAI-04], shutting down 2027-06-01 [OAI-05]. One guide covers all three [OAI-16].

## Model purpose
Full-duplex voice (it can listen and speak at once). 1.2 adds live video input; 1.1 is multilingual [OAI-04].

## Context window
The model page for 1.2 states no context window, output limit or cutoff. It takes audio, text and video and returns audio and text; function calling is supported [OAI-50].

## Reasoning or effort controls
No effort setting appears in the prompting guide. Complex work is delegated to a backend [OAI-16].

## Parameters (supported / unsupported)
- `session.instructions`: conversation prompt. `session.thinking.append`: silent context. `session.instructions.append` with a `<say>` block: verbatim reading. `session.commentary.append`: updates it may paraphrase [OAI-16].
- `session.speech_eagerness`: `low`, `medium` (start here), `high` [OAI-16].

## Output-format control
Spoken only; control pace, register and length in the prompt [OAI-16].

## Tool use
Delegate to the backend. For `gpt-live-1`, the template uses a special thinking token in place of the plain phrase "Delegate to the backend" [OAI-16].

## Practices

### 1. Keep the conversation prompt short and move workflow to the backend
- **Practice:** Put wording, turn-taking and handoff rules in the live prompt and multi-step procedures in backend instructions. Keep the template's Backchannel, Interruption and Delegation headings.
- **Applies to:** GPT-Live models, API
- **Why it works:** It separates fast conversation from slower work (inference).
- **Example:**
  - Before: the full booking procedure in the voice prompt
  - After: Live: "Greet, collect date and party size, then delegate to the backend." Backend: the booking procedure
- **Evidence:** [OAI-16], T1, High

### 2. List backend capabilities and exact triggers
- **Practice:** Say what the backend can do and which requests trigger it, including corrections to work in progress. Forbid guessing results while waiting.
- **Applies to:** GPT-Live models, API
- **Why it works:** Saying "I'm checking" does not mean backend work started.
- **Example:**
  - Before: "Use the backend if needed."
  - After: "Delegate when the caller asks about availability, or books, changes or cancels. If they correct a date, delegate again. Give no availability until results arrive."
- **Evidence:** [OAI-16], T1, High

### 3. Specify turn-taking
- **Practice:** Set behavior for interruptions, pauses, complete codes and backchannel frequency, and say whether silence may prompt a follow-up.
- **Applies to:** GPT-Live models, API
- **Why it works:** It may answer during a pause or fill silence unless told otherwise.
- **Example:**
  - Before: "Be a good listener."
  - After: "Stop at once when interrupted. Wait for all four digits before replying. Do not follow up on silence."
- **Evidence:** [OAI-16], T1, High

### 4. Keep injected context small
- **Practice:** Summarize structured data before appending it, and use a verbatim block only for wording that must be exact.
- **Applies to:** GPT-Live models, API
- **Why it works:** Large context updates can increase hallucinations.
- **Example:**
  - Before: appending a full JSON order
  - After: "Order 88: two items, arriving Friday, paid."
- **Evidence:** [OAI-16], T1, High

### 5. For video, say what to watch for and when to speak
- **Practice:** Name the visual event and the speaking trigger.
- **Applies to:** `gpt-live-1.2`, API
- **Why it works:** Continuous video needs a condition for speaking (inference).
- **Example:**
  - Before: "Watch my screen."
  - After: "Watch the cart total. Speak only when it changes, and say which line caused it."
- **Evidence:** [OAI-16], T1, High

## Known failure modes
Brief overlap after an interruption; stopping speech does not cancel backend work; wording varies between runs [OAI-16].

## Changes from the previous version
From Realtime: split conversation from backend instructions, keep only the needed rules for wording, interruptions and action order, and test the simpler prompt on representative conversations [OAI-16]. The guide does not say how 1.2 and 1.1 differ in prompting [OAI-16].
