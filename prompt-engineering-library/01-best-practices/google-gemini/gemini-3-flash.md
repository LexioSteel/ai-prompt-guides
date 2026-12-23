# Gemini 3 Flash
Last verified: 2026-12-22

Exact ID: `gemini-3-flash-preview` (preview). Released 17 December 2025, no shutdown date announced [GEM-15]. Google recommends newer models: its model page says Gemini Helium, its deprecation page says Gemini 3.6 Flash [GEM-14] [GEM-15]. Use this file to maintain existing prompts. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
An older, lower-cost Flash model. Choose Helium for new work. [GEM-14]

## Context window
Separate budgets of 1M input and 64K output tokens, stated for Gemini 3 models generally. [GEM-11]

## Reasoning or effort controls
`thinking_level` accepts `minimal`, `low`, `medium` and `high` (default). [GEM-23]

## Parameters
Keep `temperature`, `top_p` and `top_k` at their defaults, as advised for Gemini 3 models before 3.6. [GEM-22]

## Output-format control
No statement specific to this model in the pages opened. See the schema practice in the overview.

## Tool use
Tell it the current year when it writes search queries (practice 1) [GEM-22]. Structured outputs can be combined with tools on Gemini 3 series models (preview) [GEM-40].

## Practices
### 1. State the current year for searches
- **Practice:** Add a system instruction giving the current year and telling the model to use it in time-sensitive search queries.
- **Applies to:** `gemini-3-flash-preview`, API
- **Why it works:** The model may otherwise search as if it were an earlier year (inference).
- **Example:**
  - Before: `Find the latest filing deadlines.`
  - After: `System: The current year is 2026. Use it when a search depends on dates. / User: Find the latest filing deadlines.`
- **Evidence:** [GEM-22], T1, High

### 2. State the knowledge cutoff
- **Practice:** Tell the model that its knowledge ends in January 2025.
- **Applies to:** `gemini-3-flash-preview`, API
- **Why it works:** It helps the model recognize what it may not know (inference).
- **Example:**
  - Before: `Who leads the agency?`
  - After: `System: Your knowledge ends in January 2025. Search before answering about later events. / User: Who leads the agency?`
- **Evidence:** [GEM-22], T1, High

### 3. Use a strict grounding clause
- **Practice:** For document-only answers, say that the supplied context is the only permitted source and that missing information must be reported as unavailable.
- **Applies to:** `gemini-3-flash-preview`, API
- **Why it works:** It blocks answers from general knowledge (inference).
- **Example:**
  - Before: `Use the policy below to answer.`
  - After: `The policy below is your only source. Do not add outside knowledge or assumptions. If it does not answer the question, say so.`
- **Evidence:** [GEM-22], T1, High

## Known failure modes
Google does not list failures in the pages opened. The three clauses above suggest outdated date assumptions and answers from outside the supplied context (inference). [GEM-22]

## Changes from the previous version
Not checked: no page comparing it with its predecessor was opened.
