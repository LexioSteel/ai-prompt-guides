# Gemini 4 Live Translate: prompting and settings guide

Use when the target is Gemini 4 Live Translate (`gemini-4-live-translate`): live speech translation in more than 70 languages. It only translates.

## Gemini 4 Live Translate settings

- **`targetLanguageCode`:** the language to translate into; default `en`.
- **`echoTargetLanguage`:** repeats speech already in the target language; off by default.
- **`voiceName`:** a preset voice. Without it, the model imitates each speaker.
- **`systemInstruction`:** optional, only in the first setup message.
- **Not available:** text, image or video input, tools, custom voices, a new voice mid-session.

## Gemini 4 Live Translate writing rules

### Gemini 4 Live Translate: Use the system instruction as a glossary
- **Do:** Give fixed terms, the level of formality and who is speaking to whom. Leave out everything that is not translation.
- **Because:** Instructions that change the format or ask for other tasks may be ignored or lower quality.
- **Before:** `Translate and summarize each answer.`
- **After:** `A doctor speaks to a patient. Use the formal form of address. Keep "Eliquis" unchanged. Translate "stroke" as "udar".`

### Gemini 4 Live Translate: Set everything before the session starts
- **Do:** Put language, voice and glossary in the setup message, and start a new session to change them.
- **Because:** Later messages cannot change the instructions.
- **Before:** a glossary sent halfway through the call
- **After:** the glossary in `systemInstruction`; a new session for a new topic

### Gemini 4 Live Translate: Pick a preset voice for consistency
- **Do:** Set `voiceName` when several people speak or pauses are long.
- **Because:** The imitated voice can drift after long pauses or quick speaker changes.
- **Before:** panel discussion, no voice set
- **After:** panel discussion, one preset voice
