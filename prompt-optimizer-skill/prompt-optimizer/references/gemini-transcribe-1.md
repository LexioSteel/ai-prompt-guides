# Gemini Transcribe 1: prompting and settings guide

Use when the target is `gemini-transcribe-1` for audio files, or `gemini-transcribe-live-1` for live audio. There is no free-form prompt; the result depends on the mode and hints below, which describe the file model.

## Gemini Transcribe 1 settings

- **Mode:** `verbatim` for exact words; smart transcription for clean, formatted text. Only `verbatim` offers speaker labels (up to 8) and word timestamps.
- **`custom_vocabulary`:** up to 1,000 terms.
- **`language_codes`:** the language, when known.
- **Length:** up to 8 hours per request, or 15 minutes with speaker labels. Split longer recordings, and use background mode from one hour.

## Gemini Transcribe 1 writing rules

### Gemini Transcribe 1: Choose the mode by what you need back
- **Do:** Use verbatim for quotes, timing or speakers, and smart for clean notes.
- **Because:** Smart mode rejects timestamps and speaker labels.
- **Before:** smart mode for an interview you will quote
- **After:** verbatim mode with speaker labels, split into parts of 15 minutes or less

### Gemini Transcribe 1: Supply only distinctive terms
- **Do:** List names, brands and technical words, not common ones.
- **Because:** The list steers recognition toward unusual terms.
- **Before:** `["meeting","budget","Kowalczyk"]`
- **After:** `["Kowalczyk","Ørsted","pgvector"]`

### Gemini Transcribe 1: Name the language when you know it
- **Do:** Send the language code in `language_codes`. Leave it empty for mixed or unknown languages.
- **Because:** A language hint improves accuracy; without one, the model detects the language.
- **Before:** French interview with no hint
- **After:** `language_codes: ["fr-FR"]`
