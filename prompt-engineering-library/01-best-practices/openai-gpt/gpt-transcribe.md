# GPT-Transcribe (`gpt-transcribe`)

Last verified: 2026-12-22

Status: active [OAI-04]. Recommended for file transcription; `whisper-1` and the `gpt-4o-transcribe` models shut down 2027-02-26 [OAI-35] [OAI-05].

## Model purpose
High-accuracy speech to text [OAI-04].

## Context window
Not stated in the guide [OAI-35].

## Reasoning or effort controls
None described [OAI-35].

## Parameters (supported / unsupported)
- `prompt`: free-text context. `keywords`: literal terms expected. `languages`: expected input languages; it replaces the singular `language`, so do not send both [OAI-35].
- `keywords`: one term per line, without `<`, `>` or line breaks inside a term; violations reject the whole request [OAI-35].

## Output-format control
Use `prompt` to show the punctuation and filler-word handling you want [OAI-35].

## Tool use
Not applicable.

## Practices

### 1. Separate context from vocabulary
- **Practice:** Describe the recording in `prompt` and list only relevant names and terms in `keywords`. For chunks of a long file, carry context forward in `prompt`.
- **Applies to:** `gpt-transcribe`, API
- **Why it works:** Keywords are hints, not required output, so irrelevant ones only add noise (inference for the second part).
- **Example:**
  - Before: prompt: "Transcribe accurately. Ozempiq, Dr Lindqvist, HbA1c"
  - After: prompt: "Diabetes consultation, two speakers, keep filler words." keywords: Lindqvist, HbA1c
- **Evidence:** [OAI-35], T1, High

### 2. Correct names in a second pass
- **Practice:** Have a text model check the transcript against a list of correct spellings.
- **Applies to:** `gpt-transcribe`, API
- **Why it works:** It catches proper nouns that the hints did not fix (inference).
- **Example:**
  - Before: publishing the raw transcript
  - After: "Correct only the spelling of names, using this list. Change nothing else."
- **Evidence:** [OAI-35], T1, High

## Known failure modes
Misspelled names and acronyms, addressed by the practices above [OAI-35].

## Changes from the previous version
`whisper-1` limits prompts to 224 tokens, and `gpt-4o-transcribe-diarize` does not accept prompts [OAI-35].
