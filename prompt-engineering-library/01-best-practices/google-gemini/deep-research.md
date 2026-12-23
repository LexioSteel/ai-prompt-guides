# Gemini Deep Research agents
Last verified: 2026-12-23

| Agent | ID | Status [GEM-15] |
|---|---|---|
| Deep Research | `deep-research-preview-04-2026` | Preview, no shutdown date |
| Deep Research Max | `deep-research-max-preview-04-2026` | Preview, no shutdown date |

The guide was checked against its full text on 2026-12-23 [GEM-37]. This file covers the API agents, not Deep Research in the Gemini app.

## Model purpose
Multi-step web research that returns a cited report: market analysis, due diligence, literature reviews. Max searches more widely, at higher cost. For chat, extraction or creative writing, use a standard model. [GEM-37]

## Context window
Not stated in tokens. Large image and PDF inputs can overflow it. [GEM-37]

## Reasoning or effort controls
Choose the agent: roughly 80 searches for Deep Research, up to about 160 for Max. No thinking level is documented. [GEM-37]

## Parameters
`background: true` (needs `store: true`), `collaborative_planning`, `visualization`, `thinking_summaries`. Interactions API only. [GEM-37]

## Output-format control
Describe the format in the prompt. Structured outputs are not supported. [GEM-37]

## Tool use
Web search, URL reading and code execution are on by default. You can add file search and remote MCP servers, but not custom functions. [GEM-37]

## Practices
### 1. Specify the report
- **Practice:** Give the sections, required tables, audience and tone.
- **Applies to:** Both agents, API
- **Why it works:** The prompt is the only format control.
- **Example:**
  - Before: `Research heat pumps in France.`
  - After: `Report for a non-technical board. 1. Summary. 2. Market size, as a table by year. 3. Subsidies in force. 4. Three risks. Executive tone.`
- **Evidence:** [GEM-37], T1, High

### 2. Say what to do when data is missing
- **Practice:** Tell the agent to label projections and to state when a figure is unavailable instead of estimating.
- **Applies to:** Both agents, API
- **Why it works:** It prevents silent gap-filling (inference).
- **Example:**
  - Before: `Include 2026 figures.`
  - After: `Include 2026 figures. If only forecasts exist, label them as such. If none exist, write "not available".`
- **Evidence:** [GEM-37], T1, High

### 3. Put background and limits in the prompt
- **Practice:** State what you already know, the scope and any constraints.
- **Applies to:** Both agents, API
- **Why it works:** The agent does not spend searches on what you know (inference).
- **Example:**
  - Before: `Compare CRM vendors.`
  - After: `We are a 40-person firm in France using Outlook. Compare CRMs with EU hosting under 50 euros per user. Exclude vendor X, already rejected.`
- **Evidence:** [GEM-37], T1, High

### 4. Review the plan first
- **Practice:** Turn on `collaborative_planning`, correct the plan, then approve it.
- **Applies to:** Both agents, API
- **Why it works:** Tasks usually take up to about 20 minutes and cost real money, so scope errors should be caught early.
- **Example:**
  - Before: Launch at once and rerun when the scope is wrong
  - After: `Drop the US section. Add a section on repair costs. Then proceed.`
- **Evidence:** [GEM-37], T1, High

### 5. Ask for charts in words
- **Practice:** Set `visualization` to `auto` and also request the charts in the prompt.
- **Applies to:** Both agents, API
- **Why it works:** The setting allows charts, but only the prompt triggers them.
- **Example:**
  - Before: `visualization: "auto"` alone
  - After: Same setting plus `Add a line chart of yearly sales.`
- **Evidence:** [GEM-37], T1, High

### 6. Follow up in the same thread
- **Practice:** Ask for clarification with `previous_interaction_id` instead of starting a new task.
- **Applies to:** Both agents, API
- **Why it works:** It avoids repeating the research.
- **Example:**
  - Before: New task: `Explain subsidies again.`
  - After: Same thread: `Expand section 3 with eligibility conditions.`
- **Evidence:** [GEM-37], T1, High

## Known failure modes
- Uploaded files and web pages can carry hostile instructions. Check the citations. [GEM-37]
- Research stops after 60 minutes at most. [GEM-37]

## Changes from the previous version
These agents replaced `deep-research-pro-preview-12-2025`, shut down on 23 October 2026. [GEM-15]
