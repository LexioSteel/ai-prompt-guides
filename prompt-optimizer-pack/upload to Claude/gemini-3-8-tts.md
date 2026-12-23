# Gemini 3.8 text to speech: prompting and settings guide

Use when the target is `gemini-3.8-flash-tts` (over 130 languages) or `gemini-3.8-flash-lite-tts` (over 100): turning a script into speech with one or two speakers.

## Gemini 3.8 TTS settings

- **`text`:** only the words to be spoken.
- **`speech_metadata.style`:** how the whole segment sounds. **`speech_metadata.speaker`:** who speaks.
- **Voices:** preset, designed from a description, or copied from a recording with recorded consent.
- **API version:** `v1beta`.

## Gemini 3.8 TTS writing rules

### Gemini 3.8 TTS: Keep directions out of the script
- **Do:** Put only spoken words in `text`. Put overall delivery in `style`.
- **Because:** The text is treated as a word-for-word script, so directions in it may be read aloud.
- **Before:** text: `(whispering, scared) Did you hear that?`
- **After:** style: `hushed, frightened`; text: `Did you hear that?`

### Gemini 3.8 TTS: Keep the style short and constant
- **Do:** First test with no style, since most requests need none. Then use one short phrase and repeat it unchanged across segments. Leave out instructions to keep the voice identical.
- **Because:** Long style blocks and consistency instructions make the voice drift.
- **Before:** `Warm 45-year-old radio host named Paul, always keep exactly the same timbre, never change...`
- **After:** `warm, unhurried`

### Gemini 3.8 TTS: Set identity with the voice, not the style
- **Do:** Choose or design a voice for age, gender and permanent accent, then send its voice ID.
- **Because:** These traits do not belong in the style field.
- **Before:** style: `elderly Scottish woman`
- **After:** Design a voice from `Elderly Scottish woman, low, slightly rough`, reuse its ID, style: `amused`

### Gemini 3.8 TTS: Use inline tags for momentary vocal sounds
- **Do:** Insert angle-bracket tags such as `<sigh>` or `<short pause>` where they happen. Use human sounds only. Keep the tags in English even in other languages.
- **Because:** Tags act at one point, while style covers the whole segment. Non-vocal effects are not recommended.
- **Before:** `She sighs. Fine, let's go. [door slams]`
- **After:** `<sigh> Fine, <short pause> let's go.`

### Gemini 3.8 TTS: Write the way people talk
- **Do:** Use hesitations, dashes and ellipses; capitalize a stressed word. Put overlapping reactions between vertical bars.
- **When:** Both; overlapping reactions work best on Flash
- **Because:** Punctuation and spelling carry the rhythm.
- **Before:** `I do not think that is a good idea.`
- **After:** `I... don't think that's a GOOD idea |mm-hm| not today.`

### Gemini 3.8 TTS: Send one item per speaker turn
- **Do:** For a dialogue, give each turn its own item with a speaker and optional style. Use at most two speakers with preset voices. For custom voices, generate each turn separately and join them.
- **Because:** Custom voices cannot be mixed in one multi-speaker request.
- **Before:** One text block: `Ana: Hi. Tom: Hello.`
- **After:** Item 1: speaker Ana, `Hi.` Item 2: speaker Tom, `Hello.`

## Moving a prompt to Gemini 3.8 TTS

- From older speech models: remove "Audio Profile" and "Director's Notes" blocks, which make the voice drift. Use a designed voice and a short style.
