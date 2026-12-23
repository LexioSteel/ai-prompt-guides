# NotebookLM (Gemini Notebook): general guide

Use for every prompt written for NotebookLM, which Google now calls Gemini Notebook. Then open `notebooklm-chat.md` for questions and file creation, or `notebooklm-studio-features.md` for audio, video, slides, infographics, flashcards, sites and research.

## NotebookLM: how it differs from a chatbot

- Answers come from the sources uploaded to the notebook, with citations. Outside facts must be added as a source or requested as a web search.
- There is no temperature, schema, effort setting or model choice. Do not recommend any.
- Format, length, difficulty, orientation and language are controls in the interface. The text box is for content, audience and style.
- One output language is set for the whole notebook under Settings.

## NotebookLM: which feature fits

| The user wants | Use |
|---|---|
| Answers, comparisons, tables, files (PDF, DOCX, XLSX, CSV, PPTX, charts) | Chat |
| New sources on a topic | Fast Research for known documents, Deep Research for an open question |
| Something to listen to | Audio Overview |
| Something to watch | Video Overview |
| Slides | Slide Deck |
| One image that sums it up | Infographic |
| Study material | Flashcards or Quiz |
| An interactive page or tracker | Site |
| A written report | Report: choose a template, then Edit to change its instructions |
| A comic | Comic: set style, format and length with the controls, then Revise page by page |

If there is no Data Table option, ask chat for a table or an XLSX file.

## NotebookLM writing rules

### NotebookLM: Name and select only the relevant sources
- **Do:** Select the sources that matter, and name them in the question when several are selected.
- **When:** Chat and Studio features with a source selector. In the audio API, pass `sourceIds`
- **Before:** `What changed in the policy?`
- **After** (two sources selected)**:** `Compare "Travel Policy 2025" with "Travel Policy 2026". List each changed rule and who it affects.`

### NotebookLM: Ask a focused question, not "summarize this"
- **Do:** Ask about a specific topic, decision or comparison. If the product says it cannot answer, make the question more specific.
- **Because:** Unclear questions, and answers missing from the sources, cause failed replies.
- **Before:** `Summarize this.`
- **After:** `What three risks does the audit report rate as high, and what deadline does it set for each?`

### NotebookLM: In Studio prompts, state audience, focus and style
- **Do:** Use the customization box to say who it is for, what to cover and how it should look or sound.
- **When:** Audio, Video, Slide Decks, Infographics, Flashcards and Quizzes
- **Before:** *(empty box)*
- **After:** `For new nurses. Cover only dosage checks and escalation steps. Calm, practical tone.`

### NotebookLM: Set format, length and language with the controls
- **Do:** Choose format, length, orientation, difficulty and language in the settings. Keep the prompt for content.
- **When:** All Studio features that show these settings
- **Before:** `Make a portrait infographic, not too detailed, in French, about onboarding.`
- **After** (Portrait, Concise, French selected)**:** `Show the five onboarding steps in order. Emphasize the day-one checklist.`

### NotebookLM: Put the facts in the sources
- **Do:** Add missing background as a source or note before asking. Do not rely on the product knowing it.
- **Because:** Answers are based on uploaded sources, so missing information may be unavailable.
- **Before:** `Does our plan meet the new regulation?` (regulation not uploaded)
- **After** (regulation added)**:** `Using the regulation and our plan, list each requirement and the plan section that meets it. Mark any requirement with no match.`

### NotebookLM: Check what was actually imported
- **Do:** Confirm the needed content survived import. Add images, footnotes, comments or linked pages separately.
- **Because:** Web sources import page text only, not images, embedded video or nested pages. YouTube imports only the transcript. Drive imports skip footnotes and comments.
- **Before:** `Explain the chart on this web page.` (only the URL added)
- **After** (chart image uploaded)**:** `Explain the trend in "sales-chart.png" and relate it to the article's second section.`
