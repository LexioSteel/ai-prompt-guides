# Midjourney Video (`--video`)
Last verified: 2026-12-22

The current help page gives no video model name or version number, so none is stated here. [MJ-10] Shared practices are in [overview.md](overview.md).

## Model purpose
Animates a start image, from any Midjourney version or uploaded. [MJ-10]

## Context window
Not applicable. Input is a start image, an optional text prompt and an optional end frame. [MJ-10]

## Reasoning or effort controls
Not applicable. The nearest controls are resolution and batch size. Approximate GPU minutes: [MJ-10]

| | `--bs 4` (default) | `--bs 2` | `--bs 1` |
|---|---|---|---|
| SD 480p | 8 | 4 | 2 |
| HD 720p | 26 | 13 | 7 |

## Parameters (supported / unsupported)
Only `--motion low`, `--motion high`, `--raw`, `--loop`, `--end <url>` and `--bs 1/2/4` work; `--video` marks a Discord prompt that starts from your own image. Image parameters are removed when you animate a Midjourney image. [MJ-10]

## Output-format control
Structured output: Not applicable. Clips run 5 seconds; each of up to four extensions adds 4, for 21 at most. The shape follows the start image. [MJ-10]

## Tool use
Not applicable.

## Practices
### 1. Describe movement, not the picture
- **Practice:** Use the prompt to say how the subject and camera move.
- **Applies to:** Video; web and Discord
- **Why it works:** The prompt's documented role is to say how the image should move; if blank, Midjourney decides. [MJ-10] The start image already supplies the look (inference).
- **Example:** Before: `a beautiful red fox in a snowy forest` / After: `the fox turns its head toward the camera, snow drifts left, slow push in`
- **Evidence:** [MJ-10], T1, High

### 2. Match the motion setting to the shot
- **Practice:** Choose `--motion low` for subtle scenes and `--motion high` for large subject or camera movement.
- **Applies to:** Video
- **Why it works:** High motion moves more but can look glitchy or unrealistic. [MJ-10]
- **Example:** Before: `candle flickers --motion high` / After: `candle flickers, smoke curls upward --motion low`
- **Evidence:** [MJ-10], T1, High

### 3. Set the last frame deliberately
- **Practice:** Use `--loop` for a seamless repeat or `--end <url>` for a set destination.
- **Applies to:** Video
- **Why it works:** Loop reuses the start frame as the end; `--end` supplies another. [MJ-10]
- **Example:** Before: `waves, make it loop` / After: `waves roll in and pull back --loop`
- **Evidence:** [MJ-10], T1, High

### 4. Change the prompt between extensions
- **Practice:** Use Extend Manual when the next four seconds need a different action.
- **Applies to:** Video
- **Why it works:** Extend Auto repeats the original prompt; Manual lets you edit it. [MJ-10]
- **Example:** Before: one prompt listing three actions / After: `she opens the door`, then on extension `she steps into the rain`
- **Evidence:** [MJ-10], T1, High

### 5. Test in SD with one clip
- **Practice:** Use SD and `--bs 1` for tests, then raise either.
- **Applies to:** Video
- **Why it works:** That costs about 2 GPU minutes, compared with 26 for four HD clips. [MJ-10]
- **Example:** Before: `sail fills with wind`, HD, batch 4 / After: `sail fills with wind --bs 1` in SD
- **Evidence:** [MJ-10], T1, High for costs; the workflow is an (inference)

## Known failure modes
High motion can produce glitches. Extensions cost as much GPU time as the first generation. [MJ-10]

## Changes from the previous version
Not officially documented as of 2026-12-22 in the pages opened.
