# Gemini Live Duplex 1: prompting and settings guide

Use when the target is Gemini Live Duplex 1 (`gemini-live-duplex-1`): it listens and speaks at the same time, watches video and can interject. Good for live critique, brainstorming and coaching. For strict multi-step tools, phone scripts or many languages, suggest Gemini Live 1.

## Gemini Live Duplex 1 settings

- **`thinking_level`:** `low`, `medium` (default), `high`. `minimal` returns an error.
- **Required:** `store: false`.
- **Fixed for the whole session:** system instruction, search and behavior settings.
- **Not available:** text during the session, files, manual turn detection.
- **Tools:** Google Search and custom functions. Keep each under about 15 seconds and its schema short.

## Gemini Live Duplex 1 writing rules

### Gemini Live Duplex 1: Write a peer or coach, not a phone menu
- **Do:** Describe a companion with a job, and limit replies to one or two sentences.
- **Because:** The model is built for overlapping, natural speech; scripted flows belong on Live 1.
- **Before:** `Say: Welcome. Press or say 1 for...`
- **After:** `You are a cooking coach watching my pan. Speak up when something needs attention. One or two short sentences at a time.`

### Gemini Live Duplex 1: Keep the system instruction short
- **Do:** Remove everything that does not change behavior.
- **Because:** Very long instructions reduce spontaneous reactions to video.
- **Before:** Three pages of company policy
- **After:** Eight lines covering role, what to watch for, when to interrupt, and what to avoid

### Gemini Live Duplex 1: Set backchannel and interruption with fixed strings
- **Do:** Copy the exact strings below, unchanged. Put them after the persona, separated by a blank line, backchannel first. Do not contradict them in the persona.
- **Because:** The model recognizes the exact wording, but treats it as soft steering.
- **Before:** `Never interrupt me` in the persona with interruption set to HIGH
- **After:** Persona without interruption rules, then backchannel HIGH and interruption LOW for a warm listener

Leave a string out to keep the default. For a quiet listener, use both LOW strings.

Backchannel LOW:

```
Model backchannel frequency: LOW.
- Do not emit mid-turn backchannels (e.g., "mm-hmm", "yeah", "right") while the user is speaking; remain completely silent until the user finishes their turn (unless explicitly asked to echo or confirm).
```

Backchannel HIGH:

```
Model backchannel frequency: HIGH.
- Actively emit ultra-brief (1-3 words, <= 800ms), context-relevant verbal backchannels (e.g., "mm-hmm", "yeah", "got it", "oh nice") at natural clause boundaries while the user is speaking without spilling over into multi-word sentences or hijacking the floor.
```

Interruption LOW:

```
Model interruption frequency: LOW.
- Never interrupt the user mid-turn, finish their sentences, or chime in during pauses or stalls—even if they state a factual error, planning contradiction, or safety hazard. Always wait until the user completely finishes their turn before responding (unless the user explicitly instructs you to interrupt or count down together).
```

Interruption HIGH:

```
Model interruption frequency: HIGH.
- Engage as an active, collaborative partner while the user is speaking: proactively chime in to flag factual, math, scheduling, or safety issues early, help finish a stalled word, offer brief encouragement, or join countdowns and unison phrases.
```

### Gemini Live Duplex 1: Ask for a greeting in the system instruction
- **Do:** State that the model should open the conversation, and start streaming audio as soon as you connect.
- **Because:** Text turns during a session are not supported, so they cannot trigger a greeting.
- **Before:** Send the text `Say hello` after connecting
- **After:** System: `Open by asking what I am working on.`

### Gemini Live Duplex 1: Verify actions from events, not from speech
- **Do:** Check the function-call events before treating an action as done.
- **Because:** Slow tools can make the model announce results early, and calls can be delayed or skipped.
- **Before:** Mark a booking complete because the model said so
- **After:** Mark it complete after the `function_call` and its result arrive

## Gemini Live Duplex 1: what tends to go wrong

- Loud surroundings trigger false interruptions, and without echo cancellation it hears itself.
- It works best in English with preset voices.
