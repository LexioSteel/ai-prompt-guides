# Gemini Live 1: prompting and settings guide

Use when the target is Gemini Live 1 (`gemini-live-1`): voice agents with dependable tool use, scripted phone calls and more than 70 languages. Move prompts for `gemini-4-live`, the 3.8 Live models and 3.1 Flash Live here. For overlapping, peer-like conversation use `gemini-live-duplex-1.md`.

## Gemini Live 1 settings

- **`thinking_level`:** `minimal` or unset for quick turns; `low`, `medium` or `high` for reasoning and tools in the background.
- **Required:** `store: false`. Send media inline, not as file links.
- **Tools:** function calling and Google Search only. No structured outputs.
- **Context:** 131,072 tokens in, 65,536 out.

## Gemini Live 1 writing rules

### Gemini Live 1: Order the system instruction: persona, rules, guardrails
- **Do:** Write the persona first (name, role, traits), then conversation rules in the order they should happen, then what to avoid. Use one persona per agent.
- **Because:** The model follows the rules in the order given.
- **Before:** `Be helpful, never give medical advice, you're Ana, ask for the booking number.`
- **After:** `Persona: Ana, calm clinic receptionist. Rules: 1. Greet. 2. Ask for the booking number. 3. Offer to change or cancel. Guardrails: If asked for medical advice, offer a call back from a nurse.`

### Gemini Live 1: Separate one-time steps from loops
- **Do:** Mark which steps happen once and which can repeat for as long as the caller wants.
- **Before:** `Collect their name and answer questions.`
- **After:** `Once: collect the caller's name. Then loop: answer questions for as long as the caller has them.`

### Gemini Live 1: Give each tool its own sentence and trigger
- **Do:** Write one sentence per tool in the flow, and state in its definition when it must be called.
- **Because:** The model works best on tasks with single function calls.
- **Before:** `Use the tools to handle bookings.`
- **After:** `After the caller gives a booking number, call get_booking. Only after they confirm a new time, call move_booking.`

### Gemini Live 1: Fix the output language explicitly
- **Do:** If the language must not change, say so in the system instruction. If you give an accent, also give the language. Use the word "unmistakably" when an instruction is not followed precisely.
- **Because:** Audio models otherwise switch to the caller's language.
- **Before:** `Speak with a Parisian accent.`
- **After:** `Speak French with a Parisian accent. Respond unmistakably in French, even if the caller uses another language.`

### Gemini Live 1: Tell it to speak first
- **Do:** The model waits for input. If it should open the call, include an instruction to greet, with user details if you have them.
- **Because:** Without a prompt there is nothing to answer.
- **Before:** Session opens in silence
- **After:** `Begin by greeting Mr. Petit and asking whether he is calling about tomorrow's delivery.`

### Gemini Live 1: Chain short prompts and show good and bad replies
- **Do:** Split long instructions into stages, and give examples of what the agent should and should not say.
- **Because:** A chain works better than one long prompt of several pages.
- **Before:** One six-page script
- **After:** A separate short prompt for intake, troubleshooting and closing. In each: `Say: "I can move that for you." Do not say: "As an AI..."`
