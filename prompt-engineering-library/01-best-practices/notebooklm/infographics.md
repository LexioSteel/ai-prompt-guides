# Gemini Notebook: Infographics

Last verified: 2026-12-22

## Model purpose
Summarizes sources in a single image. 18+ [NLM-07].

## Context window
Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable.

## Parameters (supported / unsupported)
- **Supported:** language, orientation (Square, Portrait, Landscape), detail (Concise, Standard, Detailed beta), visual style and prompt [NLM-07].
- **API:** Not officially documented in the API pages opened.

## Output-format control
- Exports as PNG [NLM-07].
- Styles listed in March 2026: Sketch Note, Kawaii, Professional, Scientific, Anime, Clay, Editorial, Instructional, Bento Grid and Bricks, with auto-select as default [NLM-24].

## Tool use
Not applicable.

## Practices

### 1. Specify color and the exact points to highlight
- **Practice:** Give a color theme and the number and type of facts to feature.
- **Applies to:** Infographics; app
- **Why it works:** Google says the prompt can guide style, color or focus, and its example sets a color and a count of key statistics.
- **Example:**
  - Before: `Infographic of the survey.`
  - After: `Green and grey palette. Feature the four largest changes since last year, each with its percentage. Leave out the methodology.`
- **Evidence:** [NLM-07]; T1; High

### 2. Choose the style preset by purpose
- **Practice:** Select a named style instead of auto-select when the look matters.
- **Applies to:** Infographics; app
- **Why it works:** Auto-select is the default, so the look is otherwise not yours to predict (inference).
- **Example:**
  - Before (auto-select): `Show the lab process.`
  - After (Scientific): `Show the five lab steps in order, with the temperature at each step.`
- **Evidence:** [NLM-24], [NLM-07]; T1; High for the feature

## Known failure modes
Visual or factual inaccuracies [NLM-07]. Check every number against the source.

## Changes from the previous version
The ten preset styles were added in March 2026 [NLM-24].
