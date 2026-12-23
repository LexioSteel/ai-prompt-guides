# Gemini 4 Live Translate
Last verified: 2026-12-23

Exact ID: `gemini-4-live-translate`. Released 2 December 2026 [GEM-15]. Live API over WebSockets only. [GEM-49]

## Model purpose
Live speech-to-speech translation in more than 70 languages. It only translates. [GEM-49]

## Context window
Not stated in tokens. Up to 60 minutes of continuous audio; a session closes after 120 seconds without client activity. [GEM-49]

## Reasoning or effort controls
None documented. [GEM-49]

## Parameters
- **`targetLanguageCode`:** language to translate into; default `en`. [GEM-49]
- **`echoTargetLanguage`:** repeat speech that is already in the target language; default off. [GEM-49]
- **`voiceName`:** a preset voice. Without it, the model imitates each speaker. [GEM-49]
- **`systemInstruction`:** optional, only in the first setup message. [GEM-49]
- **Not supported:** text, image or video input, tools, custom voices, changing the voice mid-session. [GEM-49]

## Output-format control
Audio only, with optional transcripts of input and output. [GEM-49]

## Tool use
None. [GEM-49]

## Practices
### 1. Use the system instruction as a glossary
- **Practice:** Give fixed terms, the level of formality and who is speaking to whom. Leave out everything that is not translation.
- **Applies to:** `gemini-4-live-translate`, API
- **Why it works:** Instructions that change the format or ask for other tasks may be ignored or lower quality.
- **Example:**
  - Before: `Translate and summarize each answer.`
  - After: `A doctor speaks to a patient. Use the formal form of address. Keep "Eliquis" unchanged. Translate "stroke" as "udar".`
- **Evidence:** [GEM-49], T1, High

### 2. Set everything before the session starts
- **Practice:** Put language, voice and glossary in the setup message, and start a new session to change them.
- **Applies to:** `gemini-4-live-translate`, API
- **Why it works:** Later messages cannot change the instructions.
- **Example:**
  - Before: a glossary sent halfway through the call
  - After: the glossary in `systemInstruction`; a new session for a new topic
- **Evidence:** [GEM-49], T1, High

### 3. Pick a preset voice for consistency
- **Practice:** Set `voiceName` when several people speak or pauses are long.
- **Applies to:** `gemini-4-live-translate`, API
- **Why it works:** The imitated voice can drift after long pauses or quick speaker changes.
- **Example:**
  - Before: panel discussion, no voice set
  - After: panel discussion, one preset voice
- **Evidence:** [GEM-49], T1, High

## Known failure modes
Strong accents, similar languages or fast switching can confuse language detection. Background noise can cause artifacts, more so with echo on. [GEM-49]

## Changes from the previous version
Google does not describe the changes. It lists it as the replacement for `gemini-3.5-live-translate-preview` [GEM-15].
