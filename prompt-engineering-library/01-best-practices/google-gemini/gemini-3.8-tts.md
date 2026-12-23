# Gemini 3.8 text-to-speech models
Last verified: 2026-12-23

| Model | ID | Released | Status [GEM-15] |
|---|---|---|---|
| Gemini 3.8 Flash TTS | `gemini-3.8-flash-tts` | 22 Sep 2026 | Current, no shutdown date |
| Gemini 3.8 Flash-Lite TTS | `gemini-3.8-flash-lite-tts` | 22 Sep 2026 | Current, no shutdown date |

One guide covers both. It was checked against its full text on 2026-12-23 [GEM-33]. The older `gemini-3.1-flash-tts-preview` shuts down on 30 January 2027 [GEM-15].

## Model purpose
Turning a script into speech, with one or two speakers. Flash covers over 130 languages and Flash-Lite over 100. [GEM-33]

## Context window
Not stated on the page opened. [GEM-33]

## Reasoning or effort controls
None documented. [GEM-33]

## Parameters
- `text`: the words to be spoken. `speech_metadata.style`: sustained delivery. `speech_metadata.speaker`: who speaks. [GEM-33]
- Voices are preset, designed from a description, or replicated from a recording with recorded consent. [GEM-33]

## Output-format control
WAV by default, or raw audio when streaming; telephone formats are available. [GEM-33]

## Tool use
None. Text in, audio out. [GEM-33]

## Practices
### 1. Keep directions out of the script
- **Practice:** Put only spoken words in `text`. Put overall delivery in `style`.
- **Applies to:** Both 3.8 TTS models, API
- **Why it works:** The text is treated as a word-for-word script, so directions in it may be read aloud.
- **Example:**
  - Before: text: `(whispering, scared) Did you hear that?`
  - After: style: `hushed, frightened`; text: `Did you hear that?`
- **Evidence:** [GEM-33], T1, High

### 2. Keep the style short and constant
- **Practice:** First test with no style, since most requests need none. Then use one short phrase and repeat it unchanged across segments. Leave out instructions to keep the voice identical.
- **Applies to:** Both 3.8 TTS models, API
- **Why it works:** Long style blocks and consistency instructions make the voice drift.
- **Example:**
  - Before: `Warm 45-year-old radio host named Paul, always keep exactly the same timbre, never change...`
  - After: `warm, unhurried`
- **Evidence:** [GEM-33], T1, High

### 3. Set identity with the voice, not the style
- **Practice:** Choose or design a voice for age, gender and permanent accent, then send its voice ID.
- **Applies to:** Both 3.8 TTS models, API
- **Why it works:** Google says these traits do not belong in the style field.
- **Example:**
  - Before: style: `elderly Scottish woman`
  - After: Design a voice from `Elderly Scottish woman, low, slightly rough`, reuse its ID, style: `amused`
- **Evidence:** [GEM-33], T1, High

### 4. Use inline tags for momentary vocal sounds
- **Practice:** Insert angle-bracket tags such as `<sigh>` or `<short pause>` where they happen. Use human sounds only. Keep the tags in English even in other languages.
- **Applies to:** Both 3.8 TTS models, API
- **Why it works:** Tags act at one point, while style covers the whole segment. Non-vocal effects are not recommended.
- **Example:**
  - Before: `She sighs. Fine, let's go. [door slams]`
  - After: `<sigh> Fine, <short pause> let's go.`
- **Evidence:** [GEM-33], T1, High

### 5. Write the way people talk
- **Practice:** Use hesitations, dashes and ellipses; capitalize a stressed word. Put overlapping reactions between vertical bars.
- **Applies to:** Both; overlapping reactions work best on Flash
- **Why it works:** Punctuation and spelling carry the rhythm.
- **Example:**
  - Before: `I do not think that is a good idea.`
  - After: `I... don't think that's a GOOD idea |mm-hm| not today.`
- **Evidence:** [GEM-33], T1, High

### 6. Send one item per speaker turn
- **Practice:** For a dialogue, give each turn its own item with a speaker and optional style. Use at most two speakers with preset voices. For custom voices, generate each turn separately and join them.
- **Applies to:** Both 3.8 TTS models, API
- **Why it works:** Custom voices cannot be mixed in one multi-speaker request.
- **Example:**
  - Before: One text block: `Ana: Hi. Tom: Hello.`
  - After: Item 1: speaker Ana, `Hi.` Item 2: speaker Tom, `Hello.`
- **Evidence:** [GEM-33], T1, High

## Known failure modes
Voice drift from long style text; a 404 error when the request does not use API version `v1beta`; directions spoken aloud; unused stored voices deleted after a year. [GEM-33]

## Changes from the previous version
Prompts built for earlier TTS models with "Audio Profile" and "Director's Notes" blocks now cause drift. Replace them with a designed voice and a short style. Voice design and replication are new. [GEM-33]
