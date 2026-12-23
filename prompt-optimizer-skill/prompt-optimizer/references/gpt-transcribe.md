# GPT-Transcribe: prompting and settings guide

Use when the target is `gpt-transcribe`: turning audio files into text. Move prompts for `whisper-1` and the `gpt-4o-transcribe` models here; those end February 26, 2027.

## GPT-Transcribe settings

- **`prompt`:** free text that describes the recording and shows the punctuation and filler-word handling you want.
- **`keywords`:** literal terms to expect, one per line, without `<`, `>` or line breaks inside a term; otherwise the whole request is rejected.
- **`languages`:** expected languages. Do not also send `language`.

## GPT-Transcribe writing rules

### GPT-Transcribe: Separate context from vocabulary
- **Do:** Describe the recording in `prompt` and list only relevant names and terms in `keywords`. For chunks of a long file, carry context forward in `prompt`.
- **Before:** prompt: "Transcribe accurately. Ozempiq, Dr Lindqvist, HbA1c"
- **After:** prompt: "Diabetes consultation, two speakers, keep filler words." keywords: Lindqvist, HbA1c

### GPT-Transcribe: Correct names in a second pass
- **Do:** Have a text model check the transcript against a list of correct spellings.
- **Before:** publishing the raw transcript
- **After:** "Correct only the spelling of names, using this list. Change nothing else."
