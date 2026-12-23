# Gemini Notebook: Chat

Last verified: 2026-12-23

## Model purpose
Answers questions from your sources with linked citations. It can also search the web, run code and create files; Google calls these features experimental [NLM-03].

## Context window
Google enabled a 1 million token window in chat on all plans in October 2025 [NLM-34]. Google gives no separate figure for the Gemini 4 version. Two guides updated since then still give 1 million tokens on every plan [COM-05] [COM-06] (Community exception, Low), so use that as a working figure. In practice, users say it holds a lot of material but works best on a few chapters or sources at a time [COM-07] (Community exception, Low): select only the sources a question needs.

## Reasoning or effort controls
Not officially documented as of 2026-12-22. The help page describes no model or thinking selector [NLM-03].

## Parameters (supported / unsupported)
- **Supported, in Configure Chat:** style (Default, Learning Guide, Custom) and response length [NLM-03]; turning a connected app off for one notebook [NLM-29].
- **Supported, elsewhere:** source selection [NLM-03]; a control that fully disables web search [NLM-18].
- **Sampling, stop sequences, prefill:** Not applicable.
- **API:** the notebook, source and audio pages describe no chat method [NLM-30] [NLM-31] [NLM-32].

## Output-format control
- File types: PDF, DOCX, Markdown, TXT, CSV, JSON, XLSX, PPTX, charts (PNG, SVG) and images (PNG, JPG, GIF) [NLM-03].
- Files can be edited after generation [NLM-19].
- Saving an answer to a note keeps its tables and citations [NLM-03].

## Tool use
- **Code:** each notebook has a cloud computer that writes and runs code. The July post lists Ultra and some Workspace tiers, with Pro to follow [NLM-01].
- **Web:** used only when you explicitly direct it [NLM-18].
- **Connected apps:** used automatically when your prompt mentions a connected app; web only [NLM-29].
- **Studio:** you can request audio, video, reports and other artifacts from chat [NLM-24].

## Practices

### 1. Write a custom goal with role, behavior and output
- **Practice:** In Configure Chat > Custom, describe the role, how it should behave and what each answer should deliver.
- **Applies to:** Chat; app; all users
- **Why it works:** The setting shapes the notebook's replies, so you need not repeat it each time (inference). Google's own examples pair a role with a behavior.
- **Example:**
  - Before: `Be helpful and professional.`
  - After: `Act as a skeptical grant reviewer. For each idea I raise, name the weakest assumption, cite the source passage behind your concern, then suggest one fix.`
- **Evidence:** [NLM-34], [NLM-03]; T1; High

### 2. Ask for several perspectives in one goal
- **Practice:** When you want balance, define named viewpoints and have each answer cover all of them.
- **Applies to:** Chat, Custom style; app
- **Why it works:** Separate viewpoints surface objections a single voice may skip (inference).
- **Example:**
  - Before: `Give me feedback on the plan.`
  - After: `Answer every question from three viewpoints, labelled Finance, Operations and Customer. End with where they disagree.`
- **Evidence:** [NLM-34]; T1; High

### 3. Use Learning Guide for study, Default for research
- **Practice:** Choose Learning Guide to learn a concept, and Default for general research and brainstorming.
- **Applies to:** Chat; app
- **Why it works:** Google describes each style as best for that use.
- **Example:**
  - Before (Default): `Teach me photosynthesis.`
  - After (Learning Guide): `Help me understand the light reactions in chapter 4. I already know what ATP is.`
- **Evidence:** [NLM-03]; T1; High

### 4. Say explicitly when to search the web
- **Practice:** Tell chat to search the web when you want outside facts. Turn web search off for sources-only work.
- **Applies to:** Chat; app
- **Why it works:** Even when enabled, web search runs only on explicit direction.
- **Example:**
  - Before: `Is this market estimate still right?`
  - After: `Search the web for 2026 estimates of this market. Compare them with the figure in my report, and label which facts come from the web.`
- **Evidence:** [NLM-18]; T1; High

### 5. Name the file type and its contents
- **Practice:** State the file type, structure and source data. Request edits after it is generated.
- **Applies to:** Chat with file creation; app; availability varies by plan
- **Why it works:** Chat supports many output types, and Google says outputs accept detailed instructions.
- **Example:**
  - Before: `Analyze the sales data.`
  - After: `Create an XLSX file from the three regional CSVs. One sheet per region, plus a summary sheet with totals and month-on-month change.`
- **Evidence:** [NLM-19], [NLM-03]; T1; High

### 6. Name the connected app
- **Practice:** Mention the connected app by name in the prompt.
- **Applies to:** Chat; web app
- **Why it works:** A mentioned app that is connected and enabled is used automatically.
- **Example:**
  - Before: `Find the latest brief.`
  - After: `Use <connected app name> to find the latest project brief, then compare its goals with my sources.`
- **Evidence:** [NLM-29] (stored copy from 2026-10-16); T1; High

### 7. Reword creative requests as source-based tasks
- **Practice:** If chat says it cannot answer a creative request, rephrase it so the sources support the task.
- **Applies to:** Chat; app
- **Why it works:** Chat works from your sources, so open-ended invention may fail.
- **Example:**
  - Before: `Write a new ending for my story.`
  - After: `Based on the conflicts set up in chapters 1 to 8, propose three endings and cite the scenes each one resolves.`
- **Evidence:** [NLM-03]; T1; High

## Known failure modes
- Refusals from safety flags, vague questions or facts missing from the sources [NLM-16].
- Citation to a whole document when the source is very short [NLM-16].
- Errors in experimental outputs; double-check them [NLM-03].

## Changes from the previous version
- **December 2026:** Gemini 4 for subscribers. Google reports it was preferred nearly 9 times in 10 over Gemini 3, that code for totals and trends is about twice as reliable, and that long sessions are handled better. A web search off switch was added for everyone [NLM-18].
- **June 2026:** code execution, file outputs, and source discovery inside chat [NLM-19].
- **October 2025:** 1M-token window, over 6x longer conversation memory, and goals for all users [NLM-34].
