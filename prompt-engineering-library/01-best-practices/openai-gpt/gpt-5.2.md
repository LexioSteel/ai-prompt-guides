# GPT-5.2 (`gpt-5.2`, `gpt-5.2-pro`)

Last verified: 2026-12-22

Status: active, described as a previous flagship [OAI-04].

## Model purpose
Complex reasoning and multi-step agentic work; `gpt-5.2-pro` uses more compute for harder problems [OAI-10].

## Context window
400,000 tokens; 128,000 maximum output; knowledge cutoff 2025-08-31 [OAI-38].

## Reasoning or effort controls
`none` (default), `low`, `medium`, `high`, `xhigh`. `xhigh` was new in this version [OAI-10].

## Parameters (supported / unsupported)
- `temperature`, `top_p` and `logprobs` work only at effort `none`; other efforts return an error [OAI-10].
- `text.verbosity`: `low`, `medium` (default), `high` [OAI-10].

## Output-format control
Always supply a JSON schema for extraction, mark fields required or optional, and use null for missing values [OAI-10]. Prefer Structured Outputs where available (see [overview.md](overview.md)).

## Tool use
- Supports `apply_patch`, shell, custom tools with optional Lark grammars, and `allowed_tools` [OAI-10].
- Describe each tool in one or two sentences: what it does and when to use it [OAI-10].
- `/responses/compact` compresses state in long workflows. Compact after milestones, not every turn; keep prompts identical on resume; do not parse compacted items [OAI-10].

## Practices

### 1. Set numeric length limits
- **Practice:** Give concrete limits per answer type. The guide's own template uses about 3 to 6 sentences or up to 5 bullets for typical answers and 2 sentences or fewer for yes/no questions.
- **Applies to:** `gpt-5.2`, API
- **Why it works:** The model plans and structures more by default, so scope and length need stating.
- **Example:**
  - Before: "Be brief."
  - After: "Yes/no questions: up to 2 sentences. Everything else: up to 5 sentences. Do not restate my question."
- **Evidence:** [OAI-10], T1, High

### 2. Fence the scope
- **Practice:** Ask for exactly what was requested: no extra features, components, colors or animations, and the simplest reading when unclear.
- **Applies to:** `gpt-5.2`, coding and front-end, API
- **Why it works:** The guide reports a tendency to overbuild.
- **Example:**
  - Before: "Add a settings page."
  - After: "Add a settings page with two toggles, using existing components only. No new colors, icons or extra options."
- **Evidence:** [OAI-10], T1, High

### 3. Outline long inputs before answering
- **Practice:** Above roughly 10k tokens, ask it to outline the relevant sections, restate the constraints, tie claims to sections, and quote or closely paraphrase dates and clauses.
- **Applies to:** `gpt-5.2`, API
- **Why it works:** It re-grounds the answer in the relevant passages (inference).
- **Example:**
  - Before: "What are our obligations?" plus a 60-page contract
  - After: "List the sections relevant to supplier obligations, restate my constraints, then answer with a section number per obligation and exact wording for deadlines."
- **Evidence:** [OAI-10], T1, High

### 4. Specify what to do when unsure
- **Practice:** Allow 1 to 3 precise questions, or 2 to 3 interpretations with labeled assumptions. Without tools, answer recent-fact questions generally and say details may have changed. Forbid invented figures or references.
- **Applies to:** `gpt-5.2`, API
- **Why it works:** The guide reports better handling of ambiguity when given clarification prompts.
- **Example:**
  - Before: "What is the current fee?"
  - After: "State the current fee only if it is in the attached schedule. Otherwise say it is not there and what may have changed."
- **Evidence:** [OAI-10], T1, High

### 5. Self-check high-risk answers
- **Practice:** For legal, financial, compliance or safety topics, ask it to look for unstated assumptions, ungrounded numbers and overconfident wording, then correct them.
- **Applies to:** `gpt-5.2`, API
- **Why it works:** It names the exact defects to look for (inference).
- **Example:**
  - Before: "Is this clause compliant?"
  - After: "Assess the clause. Before answering, find any assumption I did not state, any number without a source, and any overly certain wording, and fix them."
- **Evidence:** [OAI-10], T1, High

### 6. Verify after writes, and run reads in parallel
- **Practice:** Run independent reads together. After any write, restate what changed, where, and what was validated. Require verification for orders, billing or infrastructure.
- **Applies to:** `gpt-5.2` with tools, API
- **Why it works:** It saves time on reads and leaves an audit trail on writes (inference).
- **Example:**
  - Before: "Update the shipping address."
  - After: "Update the address, read the record back, then report the order ID, old value and new value."
- **Evidence:** [OAI-10], T1, High

### 7. Extract with null, not guesses
- **Practice:** Set missing fields to null, re-scan the source before returning, and serialize each document separately with a stable ID.
- **Applies to:** `gpt-5.2`, extraction, API
- **Why it works:** Null is a valid answer, so there is no pressure to fill the field (inference).
- **Example:**
  - Before: "Extract the invoice fields."
  - After: "Extract into the schema, one object per document ID. Use null when a field is absent, then re-scan once for missed fields."
- **Evidence:** [OAI-10], T1, High

### 8. Set research depth at the start
- **Practice:** State how far to follow leads, to resolve contradictions and cite, and when to stop. For research, ask it to cover plausible intents instead of asking clarifying questions.
- **Applies to:** `gpt-5.2` with web search, API
- **Why it works:** The stopping point is explicit: when added value drops off.
- **Example:**
  - Before: "Look into heat pump grants."
  - After: "Cover homeowner and landlord grants, follow second-level leads, resolve conflicts, cite each figure, and stop when new sources only repeat known facts."
- **Evidence:** [OAI-10], T1, High

## Known failure modes
Scope drift and overbuilt scaffolding; more tool calls than GPT-5.1 in interactive flows [OAI-10].

## Changes from the previous version
- Compared with GPT-5 and GPT-5.1: clearer plans by default, more concise, stricter instruction following, more cautious [OAI-10].
- Migration: `gpt-4o` and `gpt-4.1` to `none`; GPT-5 at the same effort with `minimal` changed to `none`; GPT-5.1 effort unchanged; `o3` to `medium` or `high` [OAI-10]. Switch the model without changing the prompt, pin effort, run evals, then tune [OAI-10].
