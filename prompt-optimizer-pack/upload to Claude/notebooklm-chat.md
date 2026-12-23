# NotebookLM chat: prompting guide

Use when the target is chat in NotebookLM (Gemini Notebook): questions about the sources, web search on request, code and file creation. Combine with `notebooklm-general.md`.

## NotebookLM chat settings

- **Configure Chat:** style (Default, Learning Guide or Custom) and response length. A standing role or behavior belongs in Custom, not in every question.
- **Sources:** select only those a question needs. It holds a lot, but answers best on a few at a time.
- **Web search:** runs only when the prompt asks for it.
- **Files it can create:** PDF, DOCX, Markdown, TXT, CSV, JSON, XLSX, PPTX, charts (PNG, SVG) and images. Availability depends on the plan.
- **Studio outputs:** audio, video, slides and others can also be requested here.

## NotebookLM chat writing rules

### NotebookLM chat: Write a custom goal with role, behavior and output
- **Do:** In Configure Chat > Custom, describe the role, how it should behave and what each answer should deliver.
- **Before:** `Be helpful and professional.`
- **After:** `Act as a skeptical grant reviewer. For each idea I raise, name the weakest assumption, cite the source passage behind your concern, then suggest one fix.`

### NotebookLM chat: Ask for several perspectives in one goal
- **Do:** When you want balance, define named viewpoints and have each answer cover all of them.
- **When:** Chat, Custom style
- **Before:** `Give me feedback on the plan.`
- **After:** `Answer every question from three viewpoints, labelled Finance, Operations and Customer. End with where they disagree.`

### NotebookLM chat: Use Learning Guide for study, Default for research
- **Do:** Choose Learning Guide to learn a concept, and Default for general research and brainstorming.
- **Because:** Each style is built for that use.
- **Before** (Default)**:** `Teach me photosynthesis.`
- **After** (Learning Guide)**:** `Help me understand the light reactions in chapter 4. I already know what ATP is.`

### NotebookLM chat: Say explicitly when to search the web
- **Do:** Tell chat to search the web when you want outside facts. Turn web search off for sources-only work.
- **Because:** Even when enabled, web search runs only on explicit direction.
- **Before:** `Is this market estimate still right?`
- **After:** `Search the web for 2026 estimates of this market. Compare them with the figure in my report, and label which facts come from the web.`

### NotebookLM chat: Name the file type and its contents
- **Do:** State the file type, structure and source data. Request edits after it is generated.
- **When:** Chat with file creation; availability varies by plan
- **Because:** Chat supports many output types, and they accept detailed instructions.
- **Before:** `Analyze the sales data.`
- **After:** `Create an XLSX file from the three regional CSVs. One sheet per region, plus a summary sheet with totals and month-on-month change.`

### NotebookLM chat: Name the connected app
- **Do:** Mention the connected app by name in the prompt.
- **Because:** A mentioned app that is connected and enabled is used automatically.
- **Before:** `Find the latest brief.`
- **After:** `Use <connected app name> to find the latest project brief, then compare its goals with my sources.`

### NotebookLM chat: Reword creative requests as source-based tasks
- **Do:** If chat says it cannot answer a creative request, rephrase it so the sources support the task.
- **Because:** Chat works from your sources, so open-ended invention may fail.
- **Before:** `Write a new ending for my story.`
- **After:** `Based on the conflicts set up in chapters 1 to 8, propose three endings and cite the scenes each one resolves.`

## NotebookLM chat: what tends to go wrong

- "I can't answer" for vague questions or facts missing from the sources. Make the question more specific or add a source.
