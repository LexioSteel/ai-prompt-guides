# Gemini Notebook (formerly NotebookLM): overview

Last verified: 2026-12-23

**Name.** Google renamed NotebookLM to **Gemini Notebook** on 2026-07-16. It is still the same standalone product, and old links redirect [NLM-01] [NLM-02]. The Google Cloud edition is documented as "Gemini Notebook for business" [NLM-30]. This folder keeps the old name.

**How this folder reads "model".** Gemini Notebook is a product, not a model family. As an editorial choice, each current feature with its own official prompting or customization guidance is treated as a "model" and has its own file. Other features are covered here.

Source IDs resolve in `sources-NLM.csv`. All sources are official Google pages (T1). Every example prompt was written for this library.

## Current features

There are no public model IDs to select: the chat help page describes no model picker [NLM-03].

| Feature | Status | File | Reason |
|---|---|---|---|
| Chat (custom style, goals, file creation) | Current; file creation, code and web search labelled experimental [NLM-03] | [chat.md](chat.md) | Style and goal guidance |
| Fast Research / Deep Research | Current; Deep Research 18+ [NLM-13] | [research.md](research.md) | Query guidance |
| Audio Overviews: Deep Dive, Brief, Immersive | Current; Immersive is beta, 18+, rolling out [NLM-04] [NLM-20] | [audio-overviews.md](audio-overviews.md) | Instruction guidance |
| Video Overviews: Cinematic, Explainer, Short | Current; Cinematic is 18+ and English only [NLM-05] | [video-overviews.md](video-overviews.md) | Steering guidance |
| Slide Decks | Current; 18+ [NLM-06] | [slide-decks.md](slide-decks.md) | Prompt examples and a tips article |
| Infographics | Current; 18+ [NLM-07] | [infographics.md](infographics.md) | Prompt guidance |
| Flashcards and Quizzes | Current [NLM-09] | [flashcards-quizzes.md](flashcards-quizzes.md) | Prompt guidance |
| Sites | Current; 18+; web first [NLM-11] [NLM-22] | [sites.md](sites.md) | Request pattern |
| Reports | Current [NLM-08] | None | Template editing only; no prompt guidance |
| Comics | Current [NLM-12] | None | Settings only; no prompt guidance |
| Mind Maps | Current; not in the mobile app [NLM-10] | None | No prompt or customization documented |
| Data Tables | **Unclear**, see Conflicts | None | Launch post gives use cases only |

### Features without their own file

- **Reports.** *Interactive* reports embed other Studio artifacts (web only). *Document* reports are text only. Pick a template or suggested format, then choose **Edit** beside its name to change the instructions before generating; editing is web only [NLM-08].
- **Comics.** Choose visual style, language, format and length. Use **Revise** to give edits page by page. Images come from Nano Banana 3 [NLM-12] [NLM-21].
- **Mind Maps.** Start from the Mind Map chip in chat. Selecting a node asks chat about that topic. To regenerate, delete the map first [NLM-10].
- **Podcast API (Enterprise).** A separate API with a `focus` prompt and a `SHORT` (4 to 5 minutes) or `STANDARD` (about 10 minutes) length. It is deprecated and closed to new customers, so do not build on it [NLM-38].
- **Data Tables.** The launch post has a free-text box describing the table you want. Its use cases name the grouping or columns, such as action items by owner and priority, or trials by year and sample size [NLM-28].

## Which Gemini model powers it

- **Chat:** Gemini 4 reasoning models for Google AI subscribers, starting 2026-12-09. The post does not say which model free users get [NLM-18]. In June 2026 Google said the product ran on Gemini 3.5 [NLM-19].
- **Images:** Nano Banana 3 for comics [NLM-21]; Nano Banana Pro for slide decks as of December 2025 [NLM-33]; Nano Banana for video styles as of October 2025 [NLM-27].
- Help pages for audio, video, slides and infographics name no model [NLM-04] [NLM-05] [NLM-06] [NLM-07].

## Limits

### Source limits
- Each source: up to 500,000 words, or 200 MB for uploads. No page limit [NLM-13] [NLM-16].
- Google Slides: up to 100 slides. Google Sheets: up to 100k tokens [NLM-13].
- Copy-protected PDFs fail to import [NLM-16].

### Consumer plans [NLM-14]

| | Free | Plus | Pro | Ultra 20 TB | Ultra 30 TB |
|---|---|---|---|---|---|
| Notebooks per user | 100 | 200 | 500 | 500 | 500 |
| Sources per notebook | 50 | 100 | 300 | 500 | 600 |

**Usage is compute-based.** Cost depends on prompt complexity, model, features and chat length. Quota refreshes every 5 hours, and weekly limits also apply. Plus gets 2x standard, Pro 4x, and Ultra 5x or 20x Pro [NLM-15].

### Work and school tiers [NLM-23]

| | Standard | More | Higher | Expanded | Highest |
|---|---|---|---|---|---|
| Notebooks per user | 100 | 200 | 500 | 500 | 500 |
| Sources per notebook | 50 | 100 | 300 | 400 | 600 |
| Chats per day | 50 | 200 | 500 | 1,000 | 5,000 |
| Audio Overviews per day | 3 | 6 | 20 | 40 | 200 |
| Reports, flashcards, quizzes, mind maps per day | 10 | 20 | 100 | 200 | 1,000 |
| Deep Research | 10/month | 3/day | 20/day | 30/day | 200/day |

Video limits are omitted because the table did not extract cleanly.

### Google Cloud edition (Gemini Notebook for business) [NLM-35]

| Item | Limit |
|---|---|
| Notebooks per user | 500 |
| Sources per notebook | 300 |
| Source size | 500 MB or 500,000 words |
| Queries per user per day | 500 |
| Audio, video, mind maps, reports | 20 each per user per day |
| Slide decks / slide edits | 15 / 45 per user per day |
| Infographics | 15 per user per day |
| Quizzes, flashcards | 100 each per user per day |

This edition does **not save chat history**: refreshing or reopening starts a new chat. Save answers you need to a note. Public sharing is not available [NLM-35].

## Grounding and citations

- Chat answers from your sources and attaches citations that link to the quoted passage [NLM-03].
- All sources are used unless you select a subset. Notes count only when selected. Conversation history is also used [NLM-16].
- If a source is very short, a citation may point to the whole document [NLM-16].
- Google reports 93% fewer total hallucinations and 21% more citations with Gemini 4 than with Gemini 3. This is Google's own benchmark [NLM-18].
- Google still warns that answers can be wrong [NLM-17].

## Languages

The product supports 80+ languages [NLM-17]. Set one output language under Settings on a computer; it applies to chat, reports, audio and video [NLM-37]. Audio has 80+ output languages, defaulting to your Google Account language [NLM-04]. Explainer and Short videos have different language lists; Cinematic is English only [NLM-05].

## API parameters

- The notebook, source and audio overview APIs are in **Preview** (v1alpha) and need a business license [NLM-30] [NLM-31] [NLM-32].
- The only prompt-like field in the API pages opened is `episodeFocus` for audio [NLM-30]. Those three pages describe no chat endpoint [NLM-30] [NLM-31] [NLM-32].
- Google also documents a separate standalone podcast API [NLM-35]. Its fields were not reviewed for this file.
- Temperature, top-p, stop sequences, prefilling, schemas, prompt caching: **Not applicable**; no such control appears in the pages opened.

## Product-wide practices

### 1. Name and select only the relevant sources
- **Practice:** Select the sources that matter, and name them in the question when several are selected.
- **Applies to:** Chat and Studio features with a source selector; app. In the audio API, pass `sourceIds`.
- **Why it works:** All sources are used by default, so narrowing them removes unrelated material (inference).
- **Example:**
  - Before: `What changed in the policy?`
  - After (two sources selected): `Compare "Travel Policy 2025" with "Travel Policy 2026". List each changed rule and who it affects.`
- **Evidence:** [NLM-13], [NLM-03], [NLM-30]; T1; High

### 2. Ask a focused question, not "summarize this"
- **Practice:** Ask about a specific topic, decision or comparison. If the product says it cannot answer, make the question more specific.
- **Applies to:** Chat; app
- **Why it works:** Google lists unclear questions, and answers missing from the sources, as causes of failed replies.
- **Example:**
  - Before: `Summarize this.`
  - After: `What three risks does the audit report rate as high, and what deadline does it set for each?`
- **Evidence:** [NLM-13], [NLM-16], [NLM-17]; T1; High

### 3. In Studio prompts, state audience, focus and style
- **Practice:** Use the customization box to say who it is for, what to cover and how it should look or sound.
- **Applies to:** Audio, Video, Slide Decks, Infographics, Flashcards and Quizzes; app
- **Why it works:** Without a focus, the feature decides what to emphasize (inference).
- **Example:**
  - Before: *(empty box)*
  - After: `For new nurses. Cover only dosage checks and escalation steps. Calm, practical tone.`
- **Evidence:** [NLM-06], [NLM-07], [NLM-09], [NLM-26], [NLM-27]; T1; High

### 4. Set format, length and language with the controls
- **Practice:** Choose format, length, orientation, difficulty and language in the settings. Keep the prompt for content.
- **Applies to:** All Studio features that show these settings; app
- **Why it works:** A dedicated setting is less ambiguous than prose (inference).
- **Example:**
  - Before: `Make a portrait infographic, not too detailed, in French, about onboarding.`
  - After (Portrait, Concise, French selected): `Show the five onboarding steps in order. Emphasize the day-one checklist.`
- **Evidence:** [NLM-05], [NLM-06], [NLM-07], [NLM-09] for the controls; T1; Medium, because splitting them this way is an inference

### 5. Put the facts in the sources
- **Practice:** Add missing background as a source or note before asking. Do not rely on the product knowing it.
- **Applies to:** All features; app and API
- **Why it works:** Answers are based on uploaded sources, so missing information may be unavailable.
- **Example:**
  - Before: `Does our plan meet the new regulation?` (regulation not uploaded)
  - After (regulation added): `Using the regulation and our plan, list each requirement and the plan section that meets it. Mark any requirement with no match.`
- **Evidence:** [NLM-17], [NLM-13]; T1; High

### 6. Check what was actually imported
- **Practice:** Confirm the needed content survived import. Add images, footnotes, comments or linked pages separately.
- **Applies to:** All features; app
- **Why it works:** Web sources import page text only, not images, embedded video or nested pages. YouTube imports only the transcript. Drive imports skip footnotes and comments.
- **Example:**
  - Before: `Explain the chart on this web page.` (only the URL added)
  - After (chart image uploaded): `Explain the trend in "sales-chart.png" and relate it to the article's second section.`
- **Evidence:** [NLM-13]; T1; High

### 7. Regenerate Studio outputs after sources change
- **Practice:** Regenerate any slide deck, audio or report after you update or delete a source.
- **Applies to:** All Studio outputs; app
- **Why it works:** Source changes do not alter outputs that already exist.
- **Example:**
  - Before: Update the budget sheet and share last week's deck.
  - After: Update the sheet, then generate a new deck: `Same audience as before. Use the revised Q3 budget figures.`
- **Evidence:** [NLM-13]; T1; High

### 8. Verify through the citations
- **Practice:** Open the citations behind any claim you will reuse, and double-check created files.
- **Applies to:** Chat and all generated outputs; app
- **Why it works:** Citations open the passage in context, and Google says outputs can be inaccurate.
- **Example:**
  - Before: `What is the penalty clause?` then paste the answer.
  - After: `What is the penalty clause, and which section states it?` then open the citation.
- **Evidence:** [NLM-03], [NLM-17]; T1; High

### 9. Keep one notebook per project
- **Practice:** Use a separate notebook for each project, plus one general notebook for broad knowledge.
- **Applies to:** App
- **Why it works:** Each notebook's answers draw on its own sources (inference).
- **Example:**
  - Before: One notebook holding tax records, a thesis and recipes.
  - After: A "Thesis" notebook, asked: `Where do my interview notes contradict chapter 2?`
- **Evidence:** [NLM-25]; T1 (2024, may be dated); Medium

### 10. Schedule heavy generations
- **Practice:** Check the expected-cost bar, and choose **Generate later** for costly outputs that are not urgent.
- **Applies to:** Studio; web app
- **Why it works:** Limits are compute-based. Google offers this option when you are limited; it may take a couple of hours.
- **Example:**
  - Before: Generate a long deck now and use up the quota before chatting.
  - After: Queue the same deck with **Generate later** and keep chatting.
- **Evidence:** [NLM-15]; T1; High for the feature. Whether it reduces cost is not stated.

## Not officially documented as of 2026-12-22

The pages opened give no advice on delimiters, few-shot examples, step-by-step prompting, instruction order, emphatic wording, negative instructions or self-check steps. See `matrix-NLM.csv`. This covers the pages opened, not every Google page; unread pages are listed in `notes-NLM.md`.

## Conflicts found

1. **Usage limits.** The usage page describes compute-based limits with 5-hour refreshes and weekly caps [NLM-15]. The plans page still mentions daily and monthly quotas [NLM-14], and the work page lists per-day counts [NLM-23]. Check Settings > Usage for your account.
2. **Sources only, or web too.** The chat page says chat uses only your sources, yet lists web search as a capability [NLM-03]. The December post reconciles them: web search runs only when you explicitly ask, and can be turned off [NLM-18].
3. **Data Tables.** Launched in December 2025 [NLM-28] and still in the work limits table [NLM-23], but missing from the navigation of the current help center [NLM-03] and from the business edition's output list [NLM-35]. No official notice of removal was found. If the tile is missing, ask chat for a table or an XLSX or CSV file.
4. **Video formats.** The 2025 "Brief" format [NLM-27] is not on the current list, which has "Short" [NLM-05].

5. **Upload size.** Consumer uploads are capped at 200 MB [NLM-13]; the business edition allows 500 MB [NLM-35].
6. **Saved chats.** The March 2026 update says chat history saves automatically [NLM-24]; the business edition does not save it [NLM-35].

## Official documentation index

- [Help: chat](https://support.google.com/gemininotebook/answer/16179559?hl=en), whose navigation links every other help page [NLM-03]
- [Plans](https://support.google.com/gemininotebook/answer/16213268?hl=en) [NLM-14] and [usage limits](https://support.google.com/gemininotebook/answer/17670842?hl=en&co=GENIE.Platform%3DDesktop) [NLM-15]
- [Work and school accounts](https://support.google.com/gemininotebook/answer/16337734?hl=en) [NLM-23]
- [Business edition overview](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/overview) [NLM-35]
- [Notebook API](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks) [NLM-32], [sources API](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks-sources) [NLM-31], [audio API](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-audio-overview) [NLM-30]
