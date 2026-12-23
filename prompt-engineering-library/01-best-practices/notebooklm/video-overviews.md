# Gemini Notebook: Video Overviews

Last verified: 2026-12-22

## Model purpose
Turns sources into narrated video [NLM-05].

| Format | What it is |
|---|---|
| Explainer | Structured overview that connects ideas |
| Short | About 60 seconds on key concepts |
| Cinematic | Story-driven; English only; 18+; not on every plan [NLM-24] |

[NLM-05]

## Context window
Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable.

## Parameters (supported / unsupported)
- **Supported:** format, language, visual style, focus prompt and producer notes review [NLM-05].
- **Unsupported:** visual styles do not apply to Cinematic or Short [NLM-05].
- **API:** Not officially documented in the API pages opened.

## Output-format control
Styles are Classic, Whiteboard, Watercolor, Retro Print, Heritage, Paper-craft, Kawaii, Anime, auto-select, or a custom description. Styles are 18+ [NLM-05].

## Tool use
Not applicable. You can request a video from chat [NLM-24]. If the chat prompt already says what you want, it goes straight to producer notes review; otherwise it suggests topics first [NLM-36].

## Practices

### 1. Limit the video to named content
- **Practice:** Name the section or topic to cover, and say what to emphasize.
- **Applies to:** Video Overviews; app
- **Why it works:** Google's own examples narrow the video to part of the source or to specific steps.
- **Example:**
  - Before: `Video about the handbook.`
  - After: `Cover only the emergency procedures chapter. Emphasize the order of steps and who makes each call.`
- **Evidence:** [NLM-27], [NLM-05]; T1; High

### 2. Describe a custom style in visual terms
- **Practice:** For Explainer, choose a preset or describe the look: medium, colors and mood.
- **Applies to:** Explainer; app; 18+
- **Why it works:** Custom styles take a free-text description. Concrete visual words leave less to chance (inference).
- **Example:**
  - Before: `Make it look nice.`
  - After: `Flat paper cut-outs in navy and cream, simple shapes, no people, plenty of empty space.`
- **Evidence:** [NLM-05]; T1; High for the feature

### 3. Review producer notes before rendering
- **Practice:** Turn on review, correct the plan, then select **Proceed**.
- **Applies to:** Video Overviews; app
- **Why it works:** Notes cannot be changed after Proceed, and a video can take over 30 minutes.
- **Example:**
  - Before: Render at once and find the wrong emphasis.
  - After (in the notes): `Move the cost comparison to the opening. Drop the history section. Use the 2026 figures only.`
- **Evidence:** [NLM-05], [NLM-36]; T1; High

## Known failure modes
- Factual errors and audio glitches [NLM-05].
- Generation may exceed 30 minutes [NLM-05].

## Changes from the previous version
- October 2026 added steering from chat and producer notes review [NLM-36].
- Cinematic was added in March 2026 [NLM-24].
- The current list has Short, not the "Brief" format from October 2025 [NLM-05] [NLM-27].
