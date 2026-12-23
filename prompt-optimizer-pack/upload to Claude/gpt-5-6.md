# GPT-5.6 Sol, Terra and Luna: prompting and settings guide

Use when the target is `gpt-5.6-sol` (strongest; also called `gpt-5.6`), `gpt-5.6-terra` (balance of quality and cost) or `gpt-5.6-luna` (high volume; default for ChatGPT Free and Go). Combine with `gpt-general.md`.

## GPT-5.6 settings

- **Effort:** `none`, `low`, `medium` (default), `high`, `xhigh`, `max`. `low` when speed matters; `max` only for the hardest work.
- **Pro mode:** `reasoning.mode: "pro"`, independent of effort.
- **Earlier reasoning:** `reasoning.context` keeps all turns by default; use `current_turn` when old reasoning no longer matters.
- **Length:** `text.verbosity` `low`, `medium` or `high`, plus the exact length in the prompt.
- **Remove:** `temperature`, `top_p`, `top_logprobs` when effort is above `none`. Replace `prompt_cache_retention` with `prompt_cache_options.ttl`.
- **JSON:** Structured Outputs.
- **Context:** 1,050,000 tokens in total, 128,000 out. Above 272,000 input tokens, prompts cost more.

## GPT-5.6 writing rules

### GPT-5.6: Make the prompt leaner
- **Do:** State each instruction once, expose only relevant tools, and remove one group of instructions at a time with evals. Keep examples that encode a requirement or fix a measured gap.
- **Because:** Removing repeated instructions, examples and tool text can improve results and cut tokens.
- **Before:** the refund limit stated in the role, the rules, and two tool descriptions
- **After:** "Refund limit: EUR 50 without approval." (once, in the rules)

### GPT-5.6: Tie autonomy to the type of request
- **Do:** Questions, reviews and plans: inspect and report only. Fix or build requests: make in-scope local changes and run non-destructive checks without asking. Confirm external writes, destructive actions, purchases and major scope growth. Avoid repeating "ask first".
- **When:** Agents
- **Because:** Repeated ask-first rules cause unnecessary approval requests.
- **Before:** "Always ask before doing anything. Ask first if unsure."
- **After:** "If I ask a question, do not change files. If I ask for a fix, edit and run the tests freely. Confirm before pushing, deleting or buying."

### GPT-5.6: Replace "be brief" with keep and cut lists
- **Do:** For short answers, say what must stay (conclusion, evidence, caveats, next step) and what can go (introductions, repetition, reassurance).
- **Because:** The model is already more concise than GPT-5.5, so broad brevity rules can make answers too short.
- **Before:** "Keep it very short."
- **After:** "Keep the verdict, the figure behind it and one caveat. Drop the introduction and any reassurance."

### GPT-5.6: Describe tone as behavior
- **Do:** Specify how direct to be, when to acknowledge a problem, and when to sign off, instead of labels such as "friendly".
- **Before:** "Be friendly and professional."
- **After:** "If something failed, say so in the first sentence. Offer the fix. No sign-off unless the case is closed."

### GPT-5.6: Do not prompt for Pro mode
- **Do:** Set Pro through the parameter. Leave out "use pro mode" and requests for several candidates. Keep goal, context, constraints, evidence needs and format.
- **When:** In Pro mode
- **Because:** The mode does its extra work internally; wording does not turn it on.
- **Before:** "Use pro mode. Draft five answers and choose the best."
- **After:** `reasoning.mode: "pro"` with "Decide whether clause 7 permits early exit. Cite the wording. State what would change your answer."

### GPT-5.6: Write a routing rule for programmatic tool calls
- **Do:** Name the stage, eligible tools, output schema, concurrency, retry and stop limits, and what stays as a direct call. Prefer direct calls when the return shape is unknown.
- **When:** With Programmatic Tool Calling
- **Before:** "Use code when helpful."
- **After:** "For the price-gathering stage only, call get_price in code for all SKUs, up to 10 at once, 1 retry, and return {sku, price}. Place orders by direct call."

## GPT-5.6: what tends to go wrong

- Answers that are too short because of stacked brevity rules.
- Too many approval requests because of repeated "ask first" rules.
- A field or caveat missing from the final message although the tool returned it; name the fields that must appear.

## Moving a prompt to GPT-5.6

- From GPT-5.5 or 5.4: keep the effort level, also try one level lower, and delete brevity rules.
