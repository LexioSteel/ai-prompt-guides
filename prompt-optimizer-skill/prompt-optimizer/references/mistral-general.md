# Mistral: prompting and settings guide

Use for every Mistral model.

## Contents

- Mistral models and settings
- Mistral writing rules

## Mistral models and settings

| Model | ID | Reasoning effort | Temperature |
|---|---|---|---|
| Large 4 (default for hard work) | `mistral-large-4-0` | `low`, `medium`, `high` (default); others are rejected | Low for exact tasks |
| Mistral 5 Flash, Mistral 5 Nano | `mistral-5-flash`, `mistral-5-nano` | `low`, `high` (default), `max` | 1.0, with `top_p` 1.0 |
| Medium 3.5 | `mistral-medium-3-5` | `high` or `none` | Low for exact tasks |
| Small 4 | `mistral-small-2603` | `high` or `none` | Low for exact tasks |

- Mistral 5 Flash and Nano take 1M tokens and give up to 256K. Nano suits high volume.
- Self-hosted Mistral 5: also set `min_p` to 0.005.
- Prefilling a reply (Prefix) is available on Mistral 5 Flash and Nano.
- For reasoning models, set the effort instead of writing "think step by step".
- Move Magistral prompts to Large 4 or Small 4.

## Mistral writing rules

### Mistral: Open with role and task
- **Do:** Begin with one line naming the role and the task.
- **Because:** It points the model at the right domain and expected output.
- **Before:** `Here is an email.`
- **After:** `You are a support triage assistant. Your task is to assign this email one queue.`

### Mistral: Write for a reader with no context
- **Do:** Use headed sections, and include everything needed so a newcomer could do the task from the prompt alone.
- **Before:** `Classify as usual.`
- **After:** `# Labels` (list), `# Rules` (list), `# Input` (text).

### Mistral: Format with Markdown or XML-style tags
- **Do:** Mark sections with either style.
- **Because:** Both are readable, and easy for the model to parse.
- **Before:** one long paragraph.
- **After:** `<policy>...</policy>` and `<question>...</question>`.

### Mistral: Show examples, as text or as past turns
- **Do:** Add input and output pairs in the prompt, or as earlier user and assistant messages.
- **Because:** Examples improve understanding, accuracy and especially output format.
- **Before:** `Return the language code.`
- **After:** the same line plus `Input: Guten Tag / Output: {"lang":"de"}`.

### Mistral: Replace vague words with measures
- **Do:** Remove words such as "short", "many", "interesting" and "better", and state the measurable target.
- **Before:** `Write a short, interesting intro.`
- **After:** `Write 2 sentences. Open with the cost figure.`

### Mistral: Turn overlapping rules into a decision tree
- **Do:** When rules could both apply, write an ordered if/otherwise list with one outcome each.
- **Because:** Long system prompts collect small contradictions; an order removes them.
- **Before:** `Refund loyal customers. Do not refund late requests.`
- **After:** `If the request is over 30 days old, decline. Otherwise, if the customer is loyal, refund. Otherwise, escalate.`

### Mistral: Supply counts instead of asking for them
- **Do:** Compute lengths in code and pass them in.
- **Because:** Language models count unreliably.
- **Before:** `Split any title over 60 characters.`
- **After:** `{title: "...", chars: 74}` with the rule `Split when chars is over 60`.

### Mistral: Rate with words, not numbers
- **Do:** Define a worded scale, and convert it to numbers afterwards.
- **Because:** Worded scales give more reliable ratings.
- **Before:** `Rate relevance 1 to 5.`
- **After:** `Relevance: Very low, Low, Neutral, Good or Very good`, each defined.

### Mistral: Ask only for output you need
- **Do:** Request changes or required fields, not repeated content.
- **Because:** Models read tokens faster than they generate them.
- **Before:** `Return the full corrected file.`
- **After:** `Return only the changed lines, with line numbers.`

### Mistral: Match temperature to the task, and tune one sampler
- **When:** Large 4, Medium 3.5 and Small 4. On Mistral 5 Flash and Nano, keep temperature and top_p at 1.0
- **Do:** Use 0 or very low values for classification and math, and higher values for creative work. Fix either temperature or top_p and adjust the other.
- **Because:** Low values favor likely tokens. Even 0 does not guarantee identical outputs.
- **Before:** `temperature: 1` for ticket labels.
- **After:** `temperature: 0` for labels, `0.7` for slogans.

### Mistral: Start Large 4 at high effort and keep its thinking
- **Do:** Set `reasoning_effort="high"`, lower it only if cost or speed matters, and append the full assistant message, thinking included, to the history.
- **When:** `mistral-large-4-0`
- **Because:** High gives the best quality. Dropping the reasoning trace degrades later turns.
- **Before:** history keeps only the answer text.
- **After:** history keeps the thinking chunk and the text chunk.

### Mistral: Share a prefix and a cache key
- **Do:** Keep the start of the prompt identical and send one stable `prompt_cache_key` per conversation. Put no personal data in the key.
- **Because:** Cached input is normally billed at 10% of the standard price.
- **Before:** the user's name in the first line.
- **After:** fixed instructions first, the user's name in the last message.

### Mistral: Break complex work into steps, or add a review pass
- **Do:** Split a complex task into smaller steps or prompts. For important answers, add an evaluation step or a second model as judge.
- **Because:** Smaller steps are easier to solve, inspect and debug.
- **Before:** `Write a full report on these notes.`
- **After:** `1. Summarize the notes. 2. List the open questions. 3. Answer each question from the notes only.`

### Mistral: Set effort per request on Mistral 5
- **Do:** Send `reasoning_effort` on every call: `low` when speed matters, `max` for hard reasoning. For agents, write out the steps and define the tools.
- **When:** `mistral-5-flash`, `mistral-5-nano`, API and self-hosted
- **Before:** no setting, `Tag this ticket.`
- **After:** `reasoning_effort: "low"`, `Tag this ticket as billing, bug or other. Return the tag only.`
