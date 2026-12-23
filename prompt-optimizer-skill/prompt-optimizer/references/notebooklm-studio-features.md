# NotebookLM Studio features: prompting guide

Use when the target is an Audio Overview, Video Overview, Slide Deck, Infographic, Flashcards, Quiz, Site or Research in NotebookLM (Gemini Notebook). Combine with `notebooklm-general.md`. The result to deliver is the text for the customization box, plus the controls to select.

## Contents

- NotebookLM Audio Overview
- NotebookLM Video Overview
- NotebookLM Slide Deck
- NotebookLM Infographic
- NotebookLM Flashcards and Quiz
- NotebookLM Site
- NotebookLM Research

## NotebookLM Audio Overview

- **Formats:** Deep Dive (two hosts), Brief (one speaker, under two minutes), Immersive (several speakers, music and effects).
- **Controls:** format, language, custom instructions. In the API: `episodeFocus`, `sourceIds`, `languageCode`.

### NotebookLM audio: Tell the hosts what to focus on and who is listening
- **Do:** Name the topics to cover and the listener's level of expertise.
- **When:** Deep Dive and Brief. Topic focus also applies to API `episodeFocus`
- **Because:** The instructions control both.
- **Before:** `Make it interesting.`
- **After:** `Cover only the methods and limitations sections. The listeners are statisticians, so skip basic definitions.`

### NotebookLM audio: Direct Immersive audio like a show
- **Do:** Give the show type, speakers, accents, tone, music and sound effects.
- **Because:** These are the elements this format lets you customize.
- **Before:** `Audio about the 1906 earthquake.`
- **After:** `A calm radio documentary with a narrator and two eyewitness voices. Low strings under the narration, street sounds between scenes. Follow the timeline in my notes.`

### NotebookLM audio: Say "immersive" when asking from chat
- **Do:** Include the word "immersive" in a chat request for this format.
- **When:** Immersive, requested in chat
- **Because:** The prompt must specify it.
- **Before:** `Make a podcast with sound effects.`
- **After:** `Create an immersive audio overview: a market-day Spanish lesson using my vocabulary list.`

### NotebookLM audio: Ask for a critique of your own work
- **Do:** Upload your draft and ask for constructive criticism instead of a summary.
- **Before:** `Discuss my essay.`
- **After:** `Critique this essay's argument. Spend most of the time on its two weakest points and how to repair them.`

## NotebookLM Video Overview

- **Formats:** Explainer (structured), Short (about 60 seconds), Cinematic (story-driven, English only).
- **Styles, Explainer only:** Classic, Whiteboard, Watercolor, Retro Print, Heritage, Paper-craft, Kawaii, Anime, automatic, or your own description.

### NotebookLM video: Limit the video to named content
- **Do:** Name the section or topic to cover, and say what to emphasize.
- **Because:** The video otherwise spreads thinly over the whole source.
- **Before:** `Video about the handbook.`
- **After:** `Cover only the emergency procedures chapter. Emphasize the order of steps and who makes each call.`

### NotebookLM video: Describe a custom style in visual terms
- **Do:** For Explainer, choose a preset or describe the look: medium, colors and mood.
- **When:** Explainer; 18+
- **Before:** `Make it look nice.`
- **After:** `Flat paper cut-outs in navy and cream, simple shapes, no people, plenty of empty space.`

### NotebookLM video: Review producer notes before rendering
- **Do:** Turn on review, correct the plan, then select **Proceed**.
- **Because:** Notes cannot be changed after Proceed, and a video can take over 30 minutes.
- **Before:** Render at once and find the wrong emphasis.
- **After** (in the notes)**:** `Move the cost comparison to the opening. Drop the history section. Use the 2026 figures only.`

## NotebookLM Slide Deck

- **Controls:** format, language, length, sources, outline review. Export as PDF or PPTX.
- **Revisions do not read the sources.** Write corrected facts into the instruction.

### NotebookLM slides: State audience, style and focus together
- **Do:** In one or two sentences, say who the deck is for, how it should look and what to stress.
- **Because:** These three parts shape the deck most.
- **Before:** `Make slides about the new CRM.`
- **After:** `A deck for sales staff new to the CRM. Clean, high-contrast style. Focus on logging a call, step by step.`

### NotebookLM slides: Describe the visual style concretely
- **Do:** Name the medium, background, colors and lettering, and say if it applies to every slide.
- **Because:** Any visual style can be described, and these details define it.
- **Before:** `Make it creative.`
- **After:** `Blueprint style on every slide: dark blue background, thin white line drawings, small handwritten labels.`

### NotebookLM slides: Attach a brandbook and point to it
- **Do:** Add brand guidelines or an existing deck as a source, and tell the prompt to use it for styling.
- **Because:** The deck can follow the colors and look described there.
- **Before:** `Use our brand colors.`
- **After:** `Summarize our 2026 launches. Take content from "Launch log" and use "Brand guide" only for colors, type and layout.`

### NotebookLM slides: Turn numbers into comparisons people can picture
- **Do:** Ask for statistics to be shown in real-world terms.
- **When:** Slide Decks with numeric sources
- **Because:** The tool can turn data into metaphors and infographics. Check these, since they draw on model knowledge beyond your sources.
- **Before:** `Show the water use data.`
- **After:** `White background. One key figure per slide, each compared with an everyday object, with the original number shown.`

### NotebookLM slides: Correct the outline before rendering
- **Do:** Turn on outline review, give all feedback at once, then select **Proceed**.
- **When:** Slide Decks generated now. Not available with Generate later
- **Because:** The outline cannot be refined after Proceed.
- **Before:** Render first, then find the order is wrong.
- **After** (in review)**:** `Merge slides 3 and 4. Put the recommendation on slide 2. Add a slide on risks before the close.`

### NotebookLM slides: Batch revisions and include the facts
- **Do:** Enter edits for all slides before regenerating. Write any corrected fact into the instruction.
- **When:** Slide Decks, Revise
- **Because:** Each regeneration creates a new deck and counts toward a quota. Revisions do not look at your sources.
- **Before:** `Fix the revenue number using the report.`
- **After:** `Slide 4: change revenue to "$4.2M". Slide 6: move the chart left and enlarge its labels.`

## NotebookLM Infographic

- **Controls:** language, orientation (Square, Portrait, Landscape), detail (Concise, Standard, Detailed), style.
- **Styles:** Sketch Note, Kawaii, Professional, Scientific, Anime, Clay, Editorial, Instructional, Bento Grid, Bricks.

### NotebookLM infographic: Specify color and the exact points to highlight
- **Do:** Give a color theme and the number and type of facts to feature.
- **Because:** The prompt can guide style, color, focus and the number of key statistics.
- **Before:** `Infographic of the survey.`
- **After:** `Green and grey palette. Feature the four largest changes since last year, each with its percentage. Leave out the methodology.`

### NotebookLM infographic: Choose the style preset by purpose
- **Do:** Select a named style instead of auto-select when the look matters.
- **Before** (auto-select)**:** `Show the lab process.`
- **After** (Scientific)**:** `Show the five lab steps in order, with the temperature at each step.`

## NotebookLM Flashcards and Quiz

- **Controls:** quantity (fewer, standard, more) and difficulty (easy, medium, hard). An exact number of items cannot be set.

### NotebookLM study material: Give an outline plus audience, style and focus
- **Do:** List the topics to cover, then say who is studying and what kind of question you want.
- **Because:** An outline, audience, style and focus are the most useful content for the prompt.
- **Before:** `Quiz me on biology.`
- **After:** `For first-year students. Cover: 1) membrane transport, 2) enzyme regulation, 3) the cell cycle. Ask applied scenarios, not definitions.`

### NotebookLM study material: Follow up on missed cards
- **Do:** Mark cards "Got it" or "Missed it", rerun the missed ones, then generate a new set on those topics.
- **Because:** Progress is saved and missed cards can be rerun.
- **Before:** Regenerate the same full deck.
- **After:** `Only osmosis and active transport. Contrast the two in every card.`

## NotebookLM Site

- Requested in chat. Put every requirement in the first request. Visitors to a shared site see only their own inputs.

### NotebookLM site: Ask to "make a site" and describe its use
- **Do:** Start with an explicit request for a site. Then state the type, its parts and what people will do with it.
- **Because:** This request, followed by a description, starts the feature.
- **Before:** `Visualize the sales data.`
- **After:** `Make a site: a quarterly sales dashboard. Filter by region and product, show a trend chart, and list the ten largest changes below it.`

### NotebookLM site: Ask for inputs that save
- **Do:** Request checkboxes, notes or text fields when you will return to the site.
- **Because:** Sites save selections and inputs. On a shared site, each person sees only their own.
- **Before:** `Make a site listing the project tasks.`
- **After:** `Make a site to track my project tasks: a checkbox, due date and notes field for each, grouped by phase.`

## NotebookLM Research

- **Fast Research** lists candidate sources from the web or Drive. **Deep Research** takes a few minutes and writes a cited report from the web.

### NotebookLM research: Match the mode to the question
- **Do:** Use Fast Research to collect known kinds of documents. Use Deep Research for an open question that needs synthesis.
- **Because:** Deep Research writes a report; Fast Research only lists candidates.
- **Before** (Deep)**:** `WHO air quality guideline PDF`
- **After** (Fast)**:** the same query. (Deep): `How have cities measured the health effect of low-emission zones since 2020, and where do results disagree?`

### NotebookLM research: Phrase Deep Research as a question
- **Do:** Enter a research question, not keywords. Add scope such as period, region or type of evidence.
- **When:** Deep Research; 18+
- **Before:** `heat pumps`
- **After:** `What do 2022-2026 field studies in cold climates report about heat pump efficiency, and what explains the differences?`

### NotebookLM research: Review, then import selectively
- **Do:** Check cited and uncited results, import only what you trust, and do it before leaving.
- **Because:** Unimported results are discarded on exit, and imported sources ground later answers.
- **Before:** Import everything and ask: `What is the consensus?`
- **After:** Import the six primary studies and ask: `Where do these six studies agree, and which one is the outlier?`
