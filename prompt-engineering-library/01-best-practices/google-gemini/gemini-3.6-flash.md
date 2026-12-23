# Gemini 3.6 Flash
Last verified: 2026-12-23

Exact ID: `gemini-3.6-flash`. Still available; **Google recommends moving to Gemini Helium** [GEM-14]. Provider-wide practices are in [overview.md](overview.md).

## Model purpose
Balanced speed and intelligence for agents and multimodal work: code, charts, layouts and multi-step tasks with fewer steps than 3.5 Flash. [GEM-47]

## Context window
1M input tokens; 64K output tokens. [GEM-47]

## Reasoning or effort controls
`thinking_level`: `medium` by default [GEM-47]; `minimal`, `low` and `high` are also accepted [GEM-23]. Replace `thinking_budget`. [GEM-47]

## Parameters
- **Supported:** `thinking_level`. [GEM-47]
- **Remove:** `temperature`, `top_p`, `top_k` and `candidate_count`. The Interactions API ignores in-range temperature and top_p without a warning; `top_k` or out-of-range values return a 400. [GEM-47]
- **Prefilling:** a final `model` turn returns a 400. [GEM-47]

## Output-format control
Use a system instruction or structured outputs to set the format or suppress introductions, not a prefilled answer. [GEM-47]

## Tool use
Built-in tools and computer use. Put images and other media inside the function response, and separate inline instructions with a blank line. [GEM-47]

## Practices
### 1. Write determinism as rules
- **Practice:** Replace sampling settings with explicit rules in the system instruction.
- **Applies to:** `gemini-3.6-flash`, `gemini-3.5-flash-lite`, API
- **Why it works:** The sampling settings no longer do anything.
- **Example:**
  - Before: `temperature: 0`, `Label this ticket.`
  - After: `Use exactly one label: billing, bug, other. If two fit, choose the first in this list.`
- **Evidence:** [GEM-47], T1, High

### 2. Spell out the visual design
- **Practice:** Give explicit layout, color, spacing and type rules for interface work.
- **Applies to:** `gemini-3.6-flash`, API
- **Why it works:** Its code works, but reviewers preferred earlier models for layout and styling.
- **Example:**
  - Before: `Build a pricing page.`
  - After: `Build a pricing page: 3 equal cards, 24 px gaps, one accent color #0B6, system font, no gradients.`
- **Evidence:** [GEM-47], T1, High

### 3. Limit exploration on routine edits
- **Practice:** Say when no diagnostic scripts are needed.
- **Applies to:** `gemini-3.6-flash`, API
- **Why it works:** It runs diagnostic scripts before changes more often than 3.5 Flash, which adds steps to simple front-end work. The wording is an inference.
- **Example:**
  - Before: `Change the button color.`
  - After: `Change the button color in Button.css. Edit directly; no diagnostic scripts.`
- **Evidence:** [GEM-47], T1, High

## Known failure modes
Weaker visual styling; extra exploratory steps on routine front-end work; `Malformed_Function_Call` errors linked to text before a tool call. [GEM-47]

## Changes from the previous version
Compared with 3.5 Flash: fewer reasoning steps and tool calls, fewer unwanted edits, better instruction following. [GEM-47]
