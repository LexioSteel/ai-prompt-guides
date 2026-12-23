# Gemini Notebook: Slide Decks

Last verified: 2026-12-22

## Model purpose
Builds a slide deck from your sources. 18+ [NLM-06].

## Context window
Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable.

## Parameters (supported / unsupported)
- **Supported:** format, language, length, sources, description and outline review [NLM-06].
- **Unsupported:** sources are not considered during slide revisions [NLM-06].
- **API:** Not officially documented in the API pages opened.
- Google said in December 2025 that Ultra could make longer decks [NLM-33].

## Output-format control
Export as PDF or PPTX [NLM-06]. Style is set in the prompt or by a brandbook added as a source [NLM-33].

## Tool use
Not applicable. You can request a deck from chat [NLM-06]. If the chat prompt already says what you want, it goes straight to outline review; otherwise it suggests topics first [NLM-36].

## Practices

### 1. State audience, style and focus together
- **Practice:** In one or two sentences, say who the deck is for, how it should look and what to stress.
- **Applies to:** Slide Decks; app
- **Why it works:** Google's model prompt contains exactly these three parts.
- **Example:**
  - Before: `Make slides about the new CRM.`
  - After: `A deck for sales staff new to the CRM. Clean, high-contrast style. Focus on logging a call, step by step.`
- **Evidence:** [NLM-06]; T1; High

### 2. Describe the visual style concretely
- **Practice:** Name the medium, background, colors and lettering, and say if it applies to every slide.
- **Applies to:** Slide Decks; app
- **Why it works:** Google says you can define any visual style, and its examples specify these details.
- **Example:**
  - Before: `Make it creative.`
  - After: `Blueprint style on every slide: dark blue background, thin white line drawings, small handwritten labels.`
- **Evidence:** [NLM-33]; T1; High

### 3. Attach a brandbook and point to it
- **Practice:** Add brand guidelines or an existing deck as a source, and tell the prompt to use it for styling.
- **Applies to:** Slide Decks; app
- **Why it works:** The deck can follow the documented colors and look.
- **Example:**
  - Before: `Use our brand colors.`
  - After: `Summarize our 2026 launches. Take content from "Launch log" and use "Brand guide" only for colors, type and layout.`
- **Evidence:** [NLM-33]; T1; High

### 4. Turn numbers into comparisons people can picture
- **Practice:** Ask for statistics to be shown in real-world terms.
- **Applies to:** Slide Decks with numeric sources; app
- **Why it works:** Google says the tool can turn data into metaphors and infographics. Check these, since they draw on model knowledge beyond your sources.
- **Example:**
  - Before: `Show the water use data.`
  - After: `White background. One key figure per slide, each compared with an everyday object, with the original number shown.`
- **Evidence:** [NLM-33]; T1; High

### 5. Correct the outline before rendering
- **Practice:** Turn on outline review, give all feedback at once, then select **Proceed**.
- **Applies to:** Slide Decks generated now; app. Not available with Generate later.
- **Why it works:** The outline cannot be refined after Proceed.
- **Example:**
  - Before: Render first, then find the order is wrong.
  - After (in review): `Merge slides 3 and 4. Put the recommendation on slide 2. Add a slide on risks before the close.`
- **Evidence:** [NLM-06], [NLM-36]; T1; High

### 6. Batch revisions and include the facts
- **Practice:** Enter edits for all slides before regenerating. Write any corrected fact into the instruction.
- **Applies to:** Slide Decks, Revise; app
- **Why it works:** Each regeneration creates a new deck and counts toward a quota. Revisions do not look at your sources.
- **Example:**
  - Before: `Fix the revenue number using the report.`
  - After: `Slide 4: change revenue to "$4.2M". Slide 6: move the chart left and enlarge its labels.`
- **Evidence:** [NLM-06]; T1; High

## Known failure modes
- Visual or factual errors [NLM-06].
- A revision that asks for source facts may fail, because sources are ignored at that stage [NLM-06] (inference).

## Changes from the previous version
- March 2026 added per-slide revision and PPTX export [NLM-24].
- October 2026 added steering from chat and outline review before rendering [NLM-36].
