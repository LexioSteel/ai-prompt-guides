# GPT-5.6 family (`gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`)

Last verified: 2026-12-23

Status: all three active, listed under "More models" [OAI-04]. The alias `gpt-5.6` routes to `gpt-5.6-sol` [OAI-11]. OpenAI publishes one guide for the family, so this is one file. In ChatGPT, GPT-5.6 Sol is selectable and GPT-5.6 Luna is the default for Free and Go [OAI-21].

## Model purpose
Sol: flagship of the family. Terra: balances intelligence and cost. Luna: efficient high-volume work [OAI-11].

## Context window
Sol: 1,050,000 tokens; 128,000 maximum output; knowledge cutoff 2026-02-16. Prompts over 272K input tokens cost more [OAI-30]. Terra and Luna have the same window, output limit and cutoff [OAI-43] [OAI-44].

## Reasoning or effort controls
- `none`, `low`, `medium` (default), `high`, `xhigh`, `max` [OAI-11].
- `low` for latency-sensitive work; `high` or `xhigh` for a measured gain; `max` only for the hardest quality-first tasks, compared against `xhigh` [OAI-11].
- When migrating from GPT-5.5 or 5.4, keep the current effort as baseline and also test one level lower [OAI-11].
- `reasoning.mode: "pro"` runs more internal work before one answer. It is independent of effort and uses the same model ID [OAI-11].
- `reasoning.context` defaults to `all_turns`; use `current_turn` when earlier reasoning is no longer relevant [OAI-11].

## Parameters (supported / unsupported)
- `text.verbosity`: `low`, `medium`, `high` [OAI-11].
- Replace `prompt_cache_retention` with `prompt_cache_options.ttl` [OAI-11].
- Sampling: the GPT-6 guide's rule is to remove `temperature`, `top_p` and `top_logprobs` when effort is not `none` [OAI-07]. No sampling rule was found in the GPT-5.6 guide [OAI-11].

## Output-format control
Use `text.verbosity` for the default detail level and the prompt for task-specific length and structure [OAI-11]. Structured Outputs is supported [OAI-30].

## Tool use
- Programmatic Tool Calling suits bounded stages where code filters, joins, ranks or validates many results. Use direct calls when one call is enough, each result changes the next decision, approval is needed, or citations must survive [OAI-11].
- Document return fields, types and errors in tool descriptions [OAI-11].

## Practices

### 1. Make the prompt leaner
- **Practice:** State each instruction once, expose only relevant tools, and remove one group of instructions at a time with evals. Keep examples that encode a requirement or fix a measured gap.
- **Applies to:** GPT-5.6 family, API
- **Why it works:** OpenAI reports, directionally, that removing repeated instructions, examples and tool text can raise scores and cut tokens.
- **Example:**
  - Before: the refund limit stated in the role, the rules, and two tool descriptions
  - After: "Refund limit: EUR 50 without approval." (once, in the rules)
- **Evidence:** [OAI-11], T1, High

### 2. Tie autonomy to the type of request
- **Practice:** Questions, reviews and plans: inspect and report only. Fix or build requests: make in-scope local changes and run non-destructive checks without asking. Confirm external writes, destructive actions, purchases and major scope growth. Avoid repeating "ask first".
- **Applies to:** GPT-5.6 family, agents, API
- **Why it works:** Repeated ask-first rules cause unnecessary approval requests.
- **Example:**
  - Before: "Always ask before doing anything. Ask first if unsure."
  - After: "If I ask a question, do not change files. If I ask for a fix, edit and run the tests freely. Confirm before pushing, deleting or buying."
- **Evidence:** [OAI-11], T1, High

### 3. Replace "be brief" with keep and cut lists
- **Practice:** For short answers, say what must stay (conclusion, evidence, caveats, next step) and what can go (introductions, repetition, reassurance).
- **Applies to:** GPT-5.6 family, API
- **Why it works:** The model is already more concise than GPT-5.5, so broad brevity rules can make answers too short.
- **Example:**
  - Before: "Keep it very short."
  - After: "Keep the verdict, the figure behind it and one caveat. Drop the introduction and any reassurance."
- **Evidence:** [OAI-11], T1, High

### 4. Describe tone as behavior
- **Practice:** Specify how direct to be, when to acknowledge a problem, and when to sign off, instead of labels such as "friendly".
- **Applies to:** GPT-5.6 family, API
- **Why it works:** Observable behavior leaves less to interpret (inference).
- **Example:**
  - Before: "Be friendly and professional."
  - After: "If something failed, say so in the first sentence. Offer the fix. No sign-off unless the case is closed."
- **Evidence:** [OAI-11], T1, High

### 5. Do not prompt for Pro mode
- **Practice:** Set Pro through the parameter. Leave out "use pro mode" and requests for several candidates. Keep goal, context, constraints, evidence needs and format.
- **Applies to:** GPT-5.6 models in Pro mode, API
- **Why it works:** The mode does its extra work internally; wording does not turn it on.
- **Example:**
  - Before: "Use pro mode. Draft five answers and choose the best."
  - After: `reasoning.mode: "pro"` with "Decide whether clause 7 permits early exit. Cite the wording. State what would change your answer."
- **Evidence:** [OAI-11], T1, High

### 6. Write a routing rule for programmatic tool calls
- **Practice:** Name the stage, eligible tools, output schema, concurrency, retry and stop limits, and what stays as a direct call. Prefer direct calls when the return shape is unknown.
- **Applies to:** GPT-5.6 family with Programmatic Tool Calling, API
- **Why it works:** Generated code needs known data shapes and bounds (inference).
- **Example:**
  - Before: "Use code when helpful."
  - After: "For the price-gathering stage only, call get_price in code for all SKUs, up to 10 at once, 1 retry, and return {sku, price}. Place orders by direct call."
- **Evidence:** [OAI-11], T1, High

## Known failure modes
- Over-short answers from stacked brevity rules; excess approval requests from repeated ask-first rules [OAI-11].
- Correct tool data reported with a missing field or caveat; test `program_output` and the final message separately [OAI-11].
- Cyber and biology classifiers may pause or block legitimate dual-use work [OAI-11].

## Changes from the previous version
Compared with GPT-5.5 [OAI-11]: more concise by default; `max` effort and Pro mode as a parameter; persisted reasoning across turns; explicit cache breakpoints. Cache writes cost 1.25 times the input rate.
