# Gemini Deep Research agents: prompting and settings guide

Use when the target is the Deep Research agent (`deep-research-preview-04-2026`) or Deep Research Max (`deep-research-max-preview-04-2026`) in the API. They search the web in several steps and return a cited report. The rules on the report, scope and missing data also suit Deep Research in the Gemini app.

## Gemini Deep Research settings

- **Agent:** standard runs about 80 searches, Max up to about 160 at higher cost.
- **Parameters:** `background: true` with `store: true`, `collaborative_planning`, `visualization`, `thinking_summaries`.
- **Not available:** structured outputs, custom functions, thinking level.
- **Tools:** web search, page reading and code are on by default; file search and remote MCP servers can be added.
- **Use a normal model instead** for chat, extraction or creative writing.

## Gemini Deep Research writing rules

### Gemini Deep Research: Specify the report
- **Do:** Give the sections, required tables, audience and tone.
- **Because:** The prompt is the only format control.
- **Before:** `Research heat pumps in France.`
- **After:** `Report for a non-technical board. 1. Summary. 2. Market size, as a table by year. 3. Subsidies in force. 4. Three risks. Executive tone.`

### Gemini Deep Research: Say what to do when data is missing
- **Do:** Tell the agent to label projections and to state when a figure is unavailable instead of estimating.
- **Before:** `Include 2026 figures.`
- **After:** `Include 2026 figures. If only forecasts exist, label them as such. If none exist, write "not available".`

### Gemini Deep Research: Put background and limits in the prompt
- **Do:** State what you already know, the scope and any constraints.
- **Before:** `Compare CRM vendors.`
- **After:** `We are a 40-person firm in France using Outlook. Compare CRMs with EU hosting under 50 euros per user. Exclude vendor X, already rejected.`

### Gemini Deep Research: Review the plan first
- **Do:** Turn on `collaborative_planning`, correct the plan, then approve it.
- **Because:** Tasks usually take up to about 20 minutes and cost real money, so scope errors should be caught early.
- **Before:** Launch at once and rerun when the scope is wrong
- **After:** `Drop the US section. Add a section on repair costs. Then proceed.`

### Gemini Deep Research: Ask for charts in words
- **Do:** Set `visualization` to `auto` and also request the charts in the prompt.
- **Because:** The setting allows charts, but only the prompt triggers them.
- **Before:** `visualization: "auto"` alone
- **After:** Same setting plus `Add a line chart of yearly sales.`

### Gemini Deep Research: Follow up in the same thread
- **Do:** Ask for clarification with `previous_interaction_id` instead of starting a new task.
- **Because:** It avoids repeating the research.
- **Before:** New task: `Explain subsidies again.`
- **After:** Same thread: `Expand section 3 with eligibility conditions.`
