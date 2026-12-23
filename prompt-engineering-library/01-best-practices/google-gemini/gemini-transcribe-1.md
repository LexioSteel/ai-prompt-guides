# Gemini Transcribe 1
Last verified: 2026-12-23

Exact IDs: `gemini-transcribe-1` for files and `gemini-transcribe-live-1` for live audio [GEM-48]. Released 10 December 2026 [GEM-15]. Limits below are for the file model.

## Model purpose
Speech to text for long recordings, with automatic language detection for up to 93 languages. [GEM-48]

## Context window
1,048,576 input and 262,144 output tokens. Audio: up to 8 hours per request, or 15 minutes with speaker labels. [GEM-48]

## Reasoning or effort controls
None; thinking is not supported. [GEM-48]

## Parameters
- **`custom_vocabulary`:** up to 1,000 terms. It works together with speaker labels and timestamps. [GEM-48]
- **Speaker labels:** up to 8 speakers, `verbatim` mode only. [GEM-48]
- **Word timestamps:** `verbatim` mode only. [GEM-48]
- **Smart transcription:** formats the text and applies spoken edits; optional `source_text` up to 64 KiB. Cannot be combined with speaker labels or timestamps. [GEM-48]

## Output-format control
Choose the mode; there is no free-form formatting prompt on the page opened. [GEM-48]

## Tool use
None. Batch, caching and the Live API are also unsupported on the file model. [GEM-48]

## Practices
### 1. Choose the mode by what you need back
- **Practice:** Use verbatim for quotes, timing or speakers, and smart for clean notes.
- **Applies to:** `gemini-transcribe-1`, API
- **Why it works:** Smart mode rejects timestamps and speaker labels.
- **Example:**
  - Before: smart mode for an interview you will quote
  - After: verbatim mode with speaker labels, split into parts of 15 minutes or less
- **Evidence:** [GEM-48], T1, High

### 2. Supply only distinctive terms
- **Practice:** List names, brands and technical words, not common ones.
- **Applies to:** `gemini-transcribe-1`, API
- **Why it works:** The list steers recognition toward unusual terms.
- **Example:**
  - Before: `["meeting","budget","Kowalczyk"]`
  - After: `["Kowalczyk","Ørsted","pgvector"]`
- **Evidence:** [GEM-56], T1, High

### 3. Name the language when you know it
- **Practice:** Send the language code in `language_codes`. Leave it empty for mixed or unknown languages.
- **Applies to:** `gemini-transcribe-1`, API
- **Why it works:** Google says a language hint improves accuracy; without one, the model detects the language.
- **Example:**
  - Before: French interview with no hint
  - After: `language_codes: ["fr-FR"]`
- **Evidence:** [GEM-56], T1, High

## Known failure modes
For recordings of an hour or more, run in the background to avoid timeouts. [GEM-56]
Recordings longer than 15 minutes with speaker labels exceed the limit; split them. [GEM-48]

## Changes from the previous version
Same request format as `gemini-3.5-transcribe`; only the model name changes. Longer audio is accepted, and custom vocabulary can now be combined with speaker labels. [GEM-48]
