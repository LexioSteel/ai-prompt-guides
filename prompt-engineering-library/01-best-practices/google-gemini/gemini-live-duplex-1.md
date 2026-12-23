# Gemini Live Duplex 1
Last verified: 2026-12-22

Exact ID: `gemini-live-duplex-1`. Released 16 December 2026, no shutdown date announced [GEM-15]. Free and paid tiers, Live Interactions API only [GEM-30].

## Model purpose
Conversation in which the model listens and speaks at the same time, watches video, reacts briefly and can interject: live critique, brainstorming, screen co-working, camera coaching. For strict multi-step tools, phone scripts or broad language coverage, Google points to Gemini Live 1. [GEM-30]

## Context window
Not stated on the page opened. [GEM-30]

## Reasoning or effort controls
`thinking_level`: `low`, `medium` (default), `high`. `minimal` returns an error. A background model reasons and runs tools while the voice keeps talking. [GEM-30]

## Parameters
- `store: false` is required. [GEM-30]
- The system instruction, search setting and behavior settings cannot change during a session. [GEM-30]
- No manual turn detection, sensitivity settings, mid-session text, files or documents. [GEM-30]

## Output-format control
Speech at 24 kHz. [GEM-30]

## Tool use
Google Search and custom functions. Keep client tools under about 15 to 20 seconds and schemas short. [GEM-30]

## Practices
### 1. Write a peer or coach, not a phone menu
- **Practice:** Describe a companion with a job, and limit replies to one or two sentences.
- **Applies to:** `gemini-live-duplex-1`, API
- **Why it works:** The model is built for overlapping, natural speech; scripted flows belong on Live 1.
- **Example:**
  - Before: `Say: Welcome. Press or say 1 for...`
  - After: `You are a cooking coach watching my pan. Speak up when something needs attention. One or two short sentences at a time.`
- **Evidence:** [GEM-30], T1, High

### 2. Keep the system instruction short
- **Practice:** Remove everything that does not change behavior.
- **Applies to:** `gemini-live-duplex-1`, API
- **Why it works:** Google says very long instructions reduce spontaneous reactions to video.
- **Example:**
  - Before: Three pages of company policy
  - After: Eight lines covering role, what to watch for, when to interrupt, and what to avoid
- **Evidence:** [GEM-30], T1, High

### 3. Set backchannel and interruption with Google's fixed strings
- **Practice:** Copy the exact strings from the documentation. Put them after the persona, separated by a blank line, backchannel first. Do not contradict them in the persona.
- **Applies to:** `gemini-live-duplex-1`, API
- **Why it works:** The model recognizes the exact wording, but treats it as soft steering.
- **Example:**
  - Before: `Never interrupt me` in the persona with interruption set to HIGH
  - After: Persona without interruption rules, then backchannel HIGH and interruption LOW for a warm listener
- **Evidence:** [GEM-30], T1, High

### 4. Ask for a greeting in the system instruction
- **Practice:** State that the model should open the conversation, and start streaming audio as soon as you connect.
- **Applies to:** `gemini-live-duplex-1`, API
- **Why it works:** Text turns during a session are not supported, so they cannot trigger a greeting.
- **Example:**
  - Before: Send the text `Say hello` after connecting
  - After: System: `Open by asking what I am working on.`
- **Evidence:** [GEM-30], T1, High

### 5. Verify actions from events, not from speech
- **Practice:** Check the function-call events before treating an action as done.
- **Applies to:** `gemini-live-duplex-1`, API
- **Why it works:** Slow tools can make the model announce results early, and calls can be delayed or skipped.
- **Example:**
  - Before: Mark a booking complete because the model said so
  - After: Mark it complete after the `function_call` and its result arrive
- **Evidence:** [GEM-30], T1, High

## Known failure modes
- Loud surroundings can trigger false interruptions. [GEM-30]
- Without echo cancellation, the model's own voice can be heard as the user's. [GEM-30]
- Silence with no audio stream stalls the model; an idle session ends after 60 seconds. [GEM-30]
- Optimized for English with preset voices; other languages may vary. [GEM-30]

## Changes from the previous version
First model of this type in the pages opened; no comparison given.
