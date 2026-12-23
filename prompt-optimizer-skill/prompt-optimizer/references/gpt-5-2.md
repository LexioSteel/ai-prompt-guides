# GPT-5.2: prompting and settings guide

Use when the target is GPT-5.2 (`gpt-5.2`) or `gpt-5.2-pro`: complex reasoning and multi-step agent work. Combine with `gpt-general.md`.

## GPT-5.2 settings

- **Effort:** `none` (default), `low`, `medium`, `high`, `xhigh`.
- **Sampling:** `temperature`, `top_p` and `logprobs` return an error above `none`. Leave them out.
- **Length:** `text.verbosity` `low`, `medium` (default), `high`.
- **JSON:** always supply a schema, mark fields required or optional, and use null for missing values.
- **Tools:** describe each in one or two sentences: what it does and when to use it.
- **Context:** 400,000 tokens, 128,000 out.

## GPT-5.2 writing rules

### GPT-5.2: Set numeric length limits
- **Do:** Give concrete limits per answer type. Use about 3 to 6 sentences or up to 5 bullets for typical answers and 2 sentences or fewer for yes/no questions.
- **Because:** The model plans and structures more by default, so scope and length need stating.
- **Before:** "Be brief."
- **After:** "Yes/no questions: up to 2 sentences. Everything else: up to 5 sentences. Do not restate my question."

### GPT-5.2: Fence the scope
- **Do:** Ask for exactly what was requested: no extra features, components, colors or animations, and the simplest reading when unclear.
- **When:** Coding and front-end
- **Because:** It tends to overbuild.
- **Before:** "Add a settings page."
- **After:** "Add a settings page with two toggles, using existing components only. No new colors, icons or extra options."

### GPT-5.2: Outline long inputs before answering
- **Do:** Above roughly 10k tokens, ask it to outline the relevant sections, restate the constraints, tie claims to sections, and quote or closely paraphrase dates and clauses.
- **Before:** "What are our obligations?" plus a 60-page contract
- **After:** "List the sections relevant to supplier obligations, restate my constraints, then answer with a section number per obligation and exact wording for deadlines."

### GPT-5.2: Specify what to do when unsure
- **Do:** Allow 1 to 3 precise questions, or 2 to 3 interpretations with labeled assumptions. Without tools, answer recent-fact questions generally and say details may have changed. Forbid invented figures or references.
- **Because:** It handles ambiguity better when told how.
- **Before:** "What is the current fee?"
- **After:** "State the current fee only if it is in the attached schedule. Otherwise say it is not there and what may have changed."

### GPT-5.2: Self-check high-risk answers
- **Do:** For legal, financial, compliance or safety topics, ask it to look for unstated assumptions, ungrounded numbers and overconfident wording, then correct them.
- **Before:** "Is this clause compliant?"
- **After:** "Assess the clause. Before answering, find any assumption I did not state, any number without a source, and any overly certain wording, and fix them."

### GPT-5.2: Verify after writes, and run reads in parallel
- **Do:** Run independent reads together. After any write, restate what changed, where, and what was validated. Require verification for orders, billing or infrastructure.
- **When:** With tools
- **Before:** "Update the shipping address."
- **After:** "Update the address, read the record back, then report the order ID, old value and new value."

### GPT-5.2: Extract with null, not guesses
- **Do:** Set missing fields to null, re-scan the source before returning, and serialize each document separately with a stable ID.
- **When:** Extraction
- **Before:** "Extract the invoice fields."
- **After:** "Extract into the schema, one object per document ID. Use null when a field is absent, then re-scan once for missed fields."

### GPT-5.2: Set research depth at the start
- **Do:** State how far to follow leads, to resolve contradictions and cite, and when to stop. For research, ask it to cover plausible intents instead of asking clarifying questions.
- **When:** With web search
- **Because:** The stopping point is explicit: when added value drops off.
- **Before:** "Look into heat pump grants."
- **After:** "Cover homeowner and landlord grants, follow second-level leads, resolve conflicts, cite each figure, and stop when new sources only repeat known facts."

## GPT-5.2: what tends to go wrong

- Growing scope and overbuilt results.
- More tool calls than needed in interactive use.

## Moving a prompt to GPT-5.2

- From GPT-4o or GPT-4.1: effort `none`. From GPT-5: same level, with `minimal` changed to `none`. From GPT-5.1: same level. From o3: `medium` or `high`. Keep the prompt at first, then tune.
