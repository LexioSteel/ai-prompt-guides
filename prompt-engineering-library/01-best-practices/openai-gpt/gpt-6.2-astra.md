# GPT-6.2 Astra (`gpt-6.2-astra`)

Last verified: 2026-12-22

Status: active, listed under "More models"; superseded as flagship by `gpt-6.3-astra` [OAI-04]. The same guide covers GPT-6.2 Sol, see [gpt-6.2-sol.md](gpt-6.2-sol.md).

## Model purpose
The most demanding tasks [OAI-06]; reasoning for coding, computer use and document editing [OAI-04].

## Context window
1,050,000 tokens; 922,000 maximum input; 128,000 maximum output; knowledge cutoff 2026-05-18 [OAI-36].

## Reasoning or effort controls
- Start new integrations at `medium`. Replace `none` or `minimal` with `low` [OAI-06]. `none` returns HTTP 400 [OAI-13].
- Higher effort is suggested for persistence on long tasks [OAI-06].
- Pro mode is available on supported GPT-6 models [OAI-13].

## Parameters (supported / unsupported)
- Omit `temperature`, `top_p`, `top_logprobs`; in Chat Completions also `logprobs`; in Responses remove `message.output_text.logprobs` from `include` [OAI-06].
- `service_tier: flex` is not supported. Standard, Fast and Batch are; Ultrafast is US-only [OAI-06].

## Output-format control
Say where detail is needed rather than asking for brevity; the default is already concise [OAI-06].

## Tool use
Tool calling requires the Responses API [OAI-06].

## Practices

### 1. Put reusable instructions in the first developer message
- **Practice:** Place stable instructions in a `developer` message as the first `input` item, not in top-level `instructions`.
- **Applies to:** GPT-6.2 and later models, Responses API
- **Why it works:** From GPT-6.2, top-level `instructions` are appended after `input`, so they are not cached and are billed at the uncached rate on every request.
- **Example:**
  - Before: `instructions="<3,000-token policy>"`, `input="Customer question"`
  - After: `input=[developer: "<3,000-token policy>", user: "Customer question"]`
- **Evidence:** [OAI-06] [OAI-12], T1, High

### 2. Never rewrite earlier turns
- **Practice:** Append to the conversation. Do not edit the prefix, downgrade the model, or change the end user mid-thread.
- **Applies to:** GPT-6.2 and later models, Responses API
- **Why it works:** Such edits drop the earlier reasoning items, which can lower quality and raise token use.
- **Example:**
  - Before: editing turn 1 to add a new rule at turn 9
  - After: appending at turn 9: "From now on, quote prices in EUR. All earlier rules still apply."
- **Evidence:** [OAI-06], T1, High

### 3. Revisit "be concise"
- **Practice:** Remove inherited brevity rules, then state audience and tone. Ask for a final answer that stands alone, without shorthand from its reasoning or updates.
- **Applies to:** `gpt-6.2-astra`, suggested for the GPT-6.2 family, API
- **Why it works:** The model is more concise and direct by default than its predecessor.
- **Example:**
  - Before: "Be concise. Keep it short."
  - After: "The reader has not seen your working. Write a self-contained answer for a finance manager and define any label you coined."
- **Evidence:** [OAI-06], T1, High

### 4. Authorize assumptions on long tasks
- **Practice:** Tell it to take authorized next steps and state its assumptions, stopping only for a significant scope change, a blocker, a decision that is the user's, or an irreversible action. An async question tool lets it ask while continuing unrelated work.
- **Applies to:** `gpt-6.2-astra`, suggested for the GPT-6.2 family, agents, API
- **Why it works:** When intent is unclear it may propose a next step and wait.
- **Example:**
  - Before: "Refactor the billing module."
  - After: "Refactor the billing module end to end. Choose sensible defaults and list them at the end. Stop only before a schema change or a deletion."
- **Evidence:** [OAI-06], T1, High

### 5. Describe project conventions
- **Practice:** Ask it to reuse existing logic, prefer readable over dense code, avoid needless abstraction, and add tests only when needed or requested.
- **Applies to:** `gpt-6.2-astra`, suggested for the GPT-6.2 family, coding, API
- **Why it works:** It leans toward very efficient code, which may not match the project's style (inference from the guide's description).
- **Example:**
  - Before: "Add CSV export."
  - After: "Add CSV export using the existing writer in `utils/`. Match its naming. One clear function, no new class, no new tests."
- **Evidence:** [OAI-06], T1, High

### 6. Specify imagery and typography, or supply a reference
- **Practice:** Name the type of imagery and typography. Include text only when it informs, helps navigation or was requested. For visual work, attach a reference or give it the image tool so it can build, render and compare.
- **Applies to:** `gpt-6.2-astra`, suggested for the GPT-6.2 family, front-end, API
- **Why it works:** Concrete visual inputs replace generic defaults and filler text (inference).
- **Example:**
  - Before: "Make a nice hotel page."
  - After: "Hotel page: realistic daylight photos of rooms, serif headings, sans body. No slogans. Match the attached mockup, render, compare, fix."
- **Evidence:** [OAI-06], T1, High

## Known failure modes
- Pausing to confirm when intent is ambiguous [OAI-06].
- Loss of reasoning items after prefix edits [OAI-06].

## Changes from the previous version
Compared with earlier models [OAI-06]: more concise by default; reasoning items dropped on prefix edits; top-level `instructions` appended after `input`. When coming from GPT-5.5 or earlier, replace `prompt_cache_retention` with `prompt_cache_options.ttl`.
