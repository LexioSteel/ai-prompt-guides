# GPT-6.2 Astra and GPT-6.2 Sol: prompting and settings guide

Use when the target is GPT-6.2 Astra (`gpt-6.2-astra`), for the most demanding tasks, or GPT-6.2 Sol (`gpt-6.2-sol`), for everyday work, coding and agents at lower cost. The writing rules are the same for both. Combine with `gpt-general.md`.

## GPT-6.2 settings

- **Effort:** `low`, `medium`, `high`, `xhigh`, `max`. Start at `medium`. Replace `none` or `minimal` with `low`; `none` returns an error. On Sol, `medium` is the best value: higher levels add a little quality for far more tokens and waiting.
- **Remove:** `temperature`, `top_p`, `top_logprobs`, `logprobs`, and `message.output_text.logprobs` in `include`. `service_tier: flex` is not supported.
- **Pro mode:** `reasoning.mode: "pro"` for the hardest single answers.
- **Length:** the default is already concise. Say where detail is needed.
- **Tools:** the Responses API is required.
- **Context:** 922,000 tokens in, 128,000 out.

## GPT-6.2 writing rules

### GPT-6.2 Astra and Sol: Put reusable instructions in the first developer message
- **Do:** Place stable instructions in a `developer` message as the first `input` item, not in top-level `instructions`.
- **Because:** From GPT-6.2, top-level `instructions` are appended after `input`, so they are not cached and are billed at the uncached rate on every request.
- **Before:** `instructions="<3,000-token policy>"`, `input="Customer question"`
- **After:** `input=[developer: "<3,000-token policy>", user: "Customer question"]`

### GPT-6.2 Astra and Sol: Never rewrite earlier turns
- **Do:** Append to the conversation. Do not edit the prefix, downgrade the model, or change the end user mid-thread.
- **Because:** Such edits drop the earlier reasoning items, which can lower quality and raise token use.
- **Before:** editing turn 1 to add a new rule at turn 9
- **After:** appending at turn 9: "From now on, quote prices in EUR. All earlier rules still apply."

### GPT-6.2 Astra and Sol: Revisit "be concise"
- **Do:** Remove inherited brevity rules, then state audience and tone. Ask for a final answer that stands alone, without shorthand from its reasoning or updates.
- **Because:** The model is more concise and direct by default than its predecessor.
- **Before:** "Be concise. Keep it short."
- **After:** "The reader has not seen your working. Write a self-contained answer for a finance manager and define any label you coined."

### GPT-6.2 Astra and Sol: Authorize assumptions on long tasks
- **Do:** Tell it to take authorized next steps and state its assumptions, stopping only for a significant scope change, a blocker, a decision that is the user's, or an irreversible action. An async question tool lets it ask while continuing unrelated work.
- **When:** Agents
- **Because:** When intent is unclear it may propose a next step and wait.
- **Before:** "Refactor the billing module."
- **After:** "Refactor the billing module end to end. Choose sensible defaults and list them at the end. Stop only before a schema change or a deletion."

### GPT-6.2 Astra and Sol: Describe project conventions
- **Do:** Ask it to reuse existing logic, prefer readable over dense code, avoid needless abstraction, and add tests only when needed or requested.
- **When:** Coding
- **Before:** "Add CSV export."
- **After:** "Add CSV export using the existing writer in `utils/`. Match its naming. One clear function, no new class, no new tests."

### GPT-6.2 Astra and Sol: Specify imagery and typography, or supply a reference
- **Do:** Name the type of imagery and typography. Include text only when it informs, helps navigation or was requested. For visual work, attach a reference or give it the image tool so it can build, render and compare.
- **When:** Front-end
- **Before:** "Make a nice hotel page."
- **After:** "Hotel page: realistic daylight photos of rooms, serif headings, sans body. No slogans. Match the attached mockup, render, compare, fix."

## GPT-6.2: what tends to go wrong

- It stops to confirm when the intent is ambiguous.
- It loses earlier reasoning when earlier turns are edited.

## Moving a prompt to GPT-6.2

- From GPT-5.5 or earlier: move `instructions` into the first `developer` message, delete brevity rules, and replace `prompt_cache_retention` with `prompt_cache_options.ttl`.
