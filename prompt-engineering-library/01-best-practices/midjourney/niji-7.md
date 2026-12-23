# Niji 7 (`--niji 7`)
Last verified: 2026-12-22

Superseded by [Niji 8](niji-8.md). It remains in Midjourney's current compatibility table. [MJ-01]

## Model purpose
Anime model launched January 9, 2026, with better coherence, fine detail and prompt following. [MJ-06] The announcement also cites better text and style-reference performance. [MJ-14]

## Context window
Not applicable as a token window. Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable. No Niji 7-specific equivalent was found.

## Parameters (supported / unsupported)
The Version table lists `--niji 7` within the V7 column. [MJ-01] Parameter-level support for Niji 7 is not separately stated there. Multi-prompts (`::`): the support list ends at Niji 6. [MJ-31] Personalization has a Niji 7 Global Profile. [MJ-20]

## Output-format control
Structured output: Not applicable.

## Tool use
Not applicable.

## Practices
### 1. Replace mood-only prompts with concrete description
- **Practice:** Name the character, clothing, pose and setting instead of relying on atmosphere words.
- **Applies to:** Niji 7
- **Why it works:** It reads prompts literally, so broad or "vibey" wording may not behave as in earlier Niji versions. [MJ-06]
- **Example:** Before: `melancholy summer memories` / After: `a boy with a straw hat sits alone at a rural bus stop, long evening shadows, cicadas on the post`
- **Evidence:** [MJ-06], T1, High

### 2. Prefer it for repeatable characters
- **Practice:** Use Niji 7 with a fixed description when the same character should recur; use Niji 8 for variety.
- **Applies to:** Niji 7 compared with Niji 8
- **Why it works:** Closer following helps specific or repeatable characters, [MJ-06] and the same words tended to return the same character. [MJ-13]
- **Example:** Before: `witch --niji 8` for a recurring character / After: `young witch, white bob, one gold earring, black cape --niji 7`
- **Evidence:** [MJ-06], [MJ-13], T1, High

## Known failure modes
Low variety from short prompts [MJ-13] and weak response to mood-only prompts. [MJ-06] The cleaner, flatter look [MJ-06] may not suit painterly work (inference).

## Changes from the previous version
Compared with Niji 6: more coherent and literal, with a cleaner, flatter look. [MJ-06]
