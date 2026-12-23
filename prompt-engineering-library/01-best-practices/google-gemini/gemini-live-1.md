# Gemini Live 1
Last verified: 2026-12-22

Exact ID: `gemini-live-1`. Released 16 December 2026, no shutdown date announced [GEM-15]. Production model for real-time voice and video [GEM-32]. For overlapping, peer-like conversation see [gemini-live-duplex-1.md](gemini-live-duplex-1.md).

**Dating of the guidance.** The model page is current but gives no advice on wording. The practices come from the Live API best-practices page, last updated 15 September 2026, which names 3.8 Live and 3.1 Flash Live. Google recommends Live 1 as their replacement; applying the practices to Live 1 is an inference.

## Model purpose
Voice agents that need dependable multi-step tool use, scripted phone workflows and more than 70 languages. [GEM-30] [GEM-32]

## Context window
131,072 input tokens and 65,536 output tokens. [GEM-32]

## Reasoning or effort controls
`thinking_level`: `minimal` or unset for quick turns; `low`, `medium` or `high` for background reasoning and tools. With thinking on, the model can speak short progress updates. [GEM-32]

## Parameters
- `store: false` is required in Live Interactions sessions. [GEM-32]
- Media must be sent inline, not as file URIs. [GEM-32]
- Implicit caching only. [GEM-32]

## Output-format control
Audio and text transcripts. Structured outputs are not supported. [GEM-32]

## Tool use
Function calling and Google Search. No code execution, file search, Maps or URL context. [GEM-32]

## Practices
### 1. Order the system instruction: persona, rules, guardrails
- **Practice:** Write the persona first (name, role, traits), then conversation rules in the order they should happen, then what to avoid. Use one persona per agent.
- **Applies to:** Live API models
- **Why it works:** Google specifies this order; the model is expected to follow the rules in sequence.
- **Example:**
  - Before: `Be helpful, never give medical advice, you're Ana, ask for the booking number.`
  - After: `Persona: Ana, calm clinic receptionist. Rules: 1. Greet. 2. Ask for the booking number. 3. Offer to change or cancel. Guardrails: If asked for medical advice, offer a call back from a nurse.`
- **Evidence:** [GEM-31], T1, High

### 2. Separate one-time steps from loops
- **Practice:** Mark which steps happen once and which can repeat for as long as the caller wants.
- **Applies to:** Live API models
- **Why it works:** It stops the agent from asking for the same details again (inference).
- **Example:**
  - Before: `Collect their name and answer questions.`
  - After: `Once: collect the caller's name. Then loop: answer questions for as long as the caller has them.`
- **Evidence:** [GEM-31], T1, High

### 3. Give each tool its own sentence and trigger
- **Practice:** Write one sentence per tool in the flow, and state in its definition when it must be called.
- **Applies to:** Live API models
- **Why it works:** The model works best on tasks with single function calls.
- **Example:**
  - Before: `Use the tools to handle bookings.`
  - After: `After the caller gives a booking number, call get_booking. Only after they confirm a new time, call move_booking.`
- **Evidence:** [GEM-31], T1, High

### 4. Fix the output language explicitly
- **Practice:** If the language must not change, say so in the system instruction. If you give an accent, also give the language. Google suggests the word "unmistakably" when an instruction is not followed precisely.
- **Applies to:** Live API models
- **Why it works:** Audio models otherwise switch to the caller's language.
- **Example:**
  - Before: `Speak with a Parisian accent.`
  - After: `Speak French with a Parisian accent. Respond unmistakably in French, even if the caller uses another language.`
- **Evidence:** [GEM-31], T1, High

### 5. Tell it to speak first
- **Practice:** The model waits for input. If it should open the call, include an instruction to greet, with user details if you have them.
- **Applies to:** Live API models
- **Why it works:** Without a prompt there is nothing to answer.
- **Example:**
  - Before: Session opens in silence
  - After: `Begin by greeting Mr. Petit and asking whether he is calling about tomorrow's delivery.`
- **Evidence:** [GEM-31], T1, High

### 6. Chain short prompts and show good and bad replies
- **Practice:** Split long instructions into stages, and give examples of what the agent should and should not say.
- **Applies to:** Live API models
- **Why it works:** Google advises chaining over long, multi-page prompts.
- **Example:**
  - Before: One six-page script
  - After: A separate short prompt for intake, troubleshooting and closing. In each: `Say: "I can move that for you." Do not say: "As an AI..."`
- **Evidence:** [GEM-31], T1, High

## Known failure modes
- Requests with file URIs, or `model` turns in the history on the older socket API, are not supported. [GEM-32]
- Interrupted audio keeps playing unless the client clears its buffer. [GEM-31]
- Disconnected sessions are lost after 1 hour; active ones last up to 24 hours. [GEM-32]

## Changes from the previous version
Recommended upgrade from Gemini 4 Live, 3.8 Live and 3.8 Live Extended Thinking. It combines fast and thinking modes in one model, and drops history seeding on the older socket API. [GEM-32]
