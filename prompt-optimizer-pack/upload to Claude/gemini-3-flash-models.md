# Gemini 3.x Flash models: prompting and settings guide

Use when the target is Gemini 3.8 Flash, 3.6 Flash, 3.5 Flash-Lite or 3 Flash. Each has its own section. Suggest Gemini Helium for new work, except for the cheapest bulk jobs, where 3.5 Flash-Lite fits. Combine with `gemini-general.md`.

## Gemini 3.8 Flash (`gemini-3.8-flash`)

Long software work and agents at Flash speed.

- **`thinking_level`:** `low` for chat and drafts, `medium` (default) for code and agents, `high` for math. `minimal` returns an error.
- **Remove:** `temperature`, `top_p`, `top_k`, `candidate_count`, a prefilled model turn.
- **JSON:** structured outputs, also together with tools.
- **Watch for:** long tasks use many tokens because it checks itself in small steps. Text before a tool call can cause malformed calls, so do not ask for an introduction before tools.

### Gemini 3.8 Flash: Replace `minimal` with `low`
- **Do:** When moving a prompt from a model that used `minimal`, set `low` and test again.
- **Because:** `minimal` is rejected; `low` is the lowest level available.
- **Before:** `thinking_level: minimal` with `Tag this ticket.`
- **After:** `thinking_level: low` with `Tag this ticket as billing, bug or other. Return the tag only.`

## Gemini 3.6 Flash (`gemini-3.6-flash`)

Balanced speed and quality for agents and multimodal work.

- **`thinking_level`:** `minimal`, `low`, `medium` (default), `high`. Replace `thinking_budget`.
- **Remove:** `temperature`, `top_p`, `top_k`, `candidate_count`, a prefilled model turn.
- **Tools:** put images inside the function response, and separate inline instructions with a blank line. Do not ask for text before a tool call.

### Gemini 3.6 Flash: Write determinism as rules
- **Do:** Replace sampling settings with explicit rules in the system instruction.
- **Because:** The sampling settings no longer do anything.
- **Before:** `temperature: 0`, `Label this ticket.`
- **After:** `Use exactly one label: billing, bug, other. If two fit, choose the first in this list.`

### Gemini 3.6 Flash: Spell out the visual design
- **Do:** Give explicit layout, color, spacing and type rules for interface work.
- **Because:** Its code works, but its layout and styling are weak without guidance.
- **Before:** `Build a pricing page.`
- **After:** `Build a pricing page: 3 equal cards, 24 px gaps, one accent color #0B6, system font, no gradients.`

### Gemini 3.6 Flash: Limit exploration on routine edits
- **Do:** Say when no diagnostic scripts are needed.
- **Because:** It runs diagnostic scripts before changes more often than 3.5 Flash, which adds steps to simple front-end work.
- **Before:** `Change the button color.`
- **After:** `Change the button color in Button.css. Edit directly; no diagnostic scripts.`

## Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`)

Cheapest option for extraction, routing, classification and document reading.

- **`thinking_level`:** `minimal` (default), `low`, `medium`, `high`.
- **Remove:** `temperature`, `top_p`, `top_k`, `candidate_count`, a prefilled model turn.

### Gemini 3.5 Flash-Lite: Raise thinking for agents
- **Do:** Keep `minimal` for bulk extraction and routing. Use `medium` or `high` for subagents that call tools, run code or reason in several steps.
- **Because:** At low thinking, it can stop using tools too early.
- **Before:** `minimal`, `Find the bug and fix it.`
- **After:** `medium`, `Find the bug, fix it, run the tests, and stop only when they pass.`

### Gemini 3.5 Flash-Lite: Test both ends of the scale on documents
- **Do:** Run a sample of your documents at `minimal` and at `high`, then keep the cheaper one that is accurate enough.
- **Because:** The best level depends on how complex the documents are.
- **Before:** one level chosen by guess
- **After:** `Extract invoice number, date and total` on 20 invoices at both levels, compared with the correct values

## Gemini 3 Flash (`gemini-3-flash-preview`)

- **`thinking_level`:** `minimal`, `low`, `medium`, `high` (default).
- **Sampling:** leave `temperature`, `top_p` and `top_k` at their defaults.

### Gemini 3 Flash: State the current year for searches
- **Do:** Add a system instruction giving the current year and telling the model to use it in time-sensitive search queries.
- **Before:** `Find the latest filing deadlines.`
- **After:** `System: The current year is 2026. Use it when a search depends on dates. / User: Find the latest filing deadlines.`

### Gemini 3 Flash: State the knowledge cutoff
- **Do:** Tell the model that its knowledge ends in January 2025.
- **Before:** `Who leads the agency?`
- **After:** `System: Your knowledge ends in January 2025. Search before answering about later events. / User: Who leads the agency?`

### Gemini 3 Flash: Use a strict grounding clause
- **Do:** For document-only answers, say that the supplied context is the only permitted source and that missing information must be reported as unavailable.
- **Before:** `Use the policy below to answer.`
- **After:** `The policy below is your only source. Do not add outside knowledge or assumptions. If it does not answer the question, say so.`
