# Mistral: overview

Last verified: 2026-12-23

Secondary provider: overview file only.

## Current models

| Model | Exact ID | Notes |
|---|---|---|
| Mistral Large 4 | `mistral-large-4-0` | Most capable for agentic coding and cybersecurity; always reasons [MIS-02] [MIS-03] |
| Mistral 5 Flash | `mistral-5-flash` | Public Preview since 2026-12-17; 1M context, 256K output [MIS-04] |
| Mistral 5 Nano | `mistral-5-nano` | Public Preview since 2026-12-17; 1M context, 256K output; high volume and low cost [MIS-05] |
| Mistral Medium 3.5 | `mistral-medium-3-5` | Adjustable reasoning [MIS-03]; absent from the models page opened [MIS-02] |
| Mistral Small 4 | `mistral-small-2603` | Instruct, reasoning and coding in one model [MIS-02] [MIS-03] |
| Ministral 3 (3B, 8B, 14B) | IDs not checked | Small text and vision models [MIS-02] |

Mistral also hosts third-party GLM and DeepSeek models, plus OCR, audio and embedding models [MIS-02]. Earlier Magistral reasoning models are deprecated [MIS-03].

## Controls

- **Reasoning effort:** Large 4 accepts `low`, `medium` and `high` (default `high`) and rejects `none`, `minimal`, `xhigh` and `max`. Small 4 and Medium 3.5 are documented with `high` and `none` [MIS-03]. Mistral 5 Flash and Nano accept `low`, `high` (default) and `max`, according to their official model cards [MIS-08] [MIS-09]. They do not list `medium` or `none`.
- **Sampling for Mistral 5:** the model cards recommend `temperature=1.0`, `top_p=1.0` and `min_p=0.005` [MIS-08] [MIS-09]. `min_p` is a vLLM setting for self-hosting.
- **Prefix (prefilling):** listed as a feature of Mistral 5 Flash and Nano [MIS-04] [MIS-05].

## Practices

### 1. Open with role and task
- **Practice:** Begin with one line naming the role and the task.
- **Applies to:** Mistral models generally, API
- **Why it works:** It points the model at the right domain and expected output.
- **Example:** Before: `Here is an email.` After: `You are a support triage assistant. Your task is to assign this email one queue.`
- **Evidence:** [MIS-01], T1, High

### 2. Write for a reader with no context
- **Practice:** Use headed sections, and include everything needed so a newcomer could do the task from the prompt alone.
- **Applies to:** Mistral models generally, API
- **Why it works:** The model sees only what the prompt supplies (inference).
- **Example:** Before: `Classify as usual.` After: `# Labels` (list), `# Rules` (list), `# Input` (text).
- **Evidence:** [MIS-01], T1, High

### 3. Format with Markdown or XML-style tags
- **Practice:** Mark sections with either style.
- **Applies to:** Mistral models generally, API
- **Why it works:** Both are readable, easy to parse and probably frequent in training data, according to Mistral.
- **Example:** Before: one long paragraph. After: `<policy>...</policy>` and `<question>...</question>`.
- **Evidence:** [MIS-01], T1, High

### 4. Show examples, as text or as past turns
- **Practice:** Add input and output pairs in the prompt, or as earlier user and assistant messages.
- **Applies to:** Mistral models generally, API
- **Why it works:** Examples improve understanding, accuracy and especially output format.
- **Example:** Before: `Return the language code.` After: the same line plus `Input: Guten Tag / Output: {"lang":"de"}`.
- **Evidence:** [MIS-01], T1, High

### 5. Replace vague words with measures
- **Practice:** Remove words such as "short", "many", "interesting" and "better", and state the measurable target.
- **Applies to:** Mistral models generally, API
- **Why it works:** Vague words leave the model to guess the threshold (inference).
- **Example:** Before: `Write a short, interesting intro.` After: `Write 2 sentences. Open with the cost figure.`
- **Evidence:** [MIS-01], T1, High

### 6. Turn overlapping rules into a decision tree
- **Practice:** When rules could both apply, write an ordered if/otherwise list with one outcome each.
- **Applies to:** Mistral models generally, API
- **Why it works:** Long system prompts collect small contradictions; an order removes them.
- **Example:** Before: `Refund loyal customers. Do not refund late requests.` After: `If the request is over 30 days old, decline. Otherwise, if the customer is loyal, refund. Otherwise, escalate.`
- **Evidence:** [MIS-01], T1, High

### 7. Supply counts instead of asking for them
- **Practice:** Compute lengths in code and pass them in.
- **Applies to:** Mistral models generally, API
- **Why it works:** Mistral advises against making language models count.
- **Example:** Before: `Split any title over 60 characters.` After: `{title: "...", chars: 74}` with the rule `Split when chars is over 60`.
- **Evidence:** [MIS-01], T1, High

### 8. Rate with words, not numbers
- **Practice:** Define a worded scale, and convert it to numbers afterwards.
- **Applies to:** Mistral models generally, API
- **Why it works:** Mistral reports better performance with worded scales.
- **Example:** Before: `Rate relevance 1 to 5.` After: `Relevance: Very low, Low, Neutral, Good or Very good`, each defined.
- **Evidence:** [MIS-01], T1, High

### 9. Ask only for output you need
- **Practice:** Request changes or required fields, not repeated content.
- **Applies to:** Mistral models generally, API
- **Why it works:** Models read tokens faster than they generate them.
- **Example:** Before: `Return the full corrected file.` After: `Return only the changed lines, with line numbers.`
- **Evidence:** [MIS-01], T1, High

### 10. Match temperature to the task, and tune one sampler
- **Practice:** Use 0 or very low values for classification and math, and higher values for creative work. Fix either temperature or top_p and adjust the other.
- **Applies to:** Mistral models generally, API. The examples on the page use older small models.
- **Why it works:** Low values favor likely tokens. Even 0 does not guarantee identical outputs.
- **Example:** Before: `temperature: 1` for ticket labels. After: `temperature: 0` for labels, `0.7` for slogans.
- **Evidence:** [MIS-06], T1, High

### 11. Start Large 4 at high effort and keep its thinking
- **Practice:** Set `reasoning_effort="high"`, lower it only if cost or speed matters, and append the full assistant message, thinking included, to the history.
- **Applies to:** `mistral-large-4-0`, API
- **Why it works:** High gives the best quality. Dropping the reasoning trace degrades later turns.
- **Example:** Before: history keeps only the answer text. After: history keeps the thinking chunk and the text chunk.
- **Evidence:** [MIS-03], T1, High

### 12. Share a prefix and a cache key
- **Practice:** Keep the start of the prompt identical and send one stable `prompt_cache_key` per conversation. Put no personal data in the key.
- **Applies to:** Mistral API
- **Why it works:** Cached input is normally billed at 10% of the standard price.
- **Example:** Before: the user's name in the first line. After: fixed instructions first, the user's name in the last message.
- **Evidence:** [MIS-07], T1, High

### 13. Break complex work into steps, or add a review pass
- **Practice:** Split a complex task into smaller steps or prompts. For important answers, add an evaluation step or a second model as judge.
- **Applies to:** Mistral models generally, API
- **Why it works:** Smaller steps are easier to solve, inspect and debug.
- **Example:** Before: `Write a full report on these notes.` After: `1. Summarize the notes. 2. List the open questions. 3. Answer each question from the notes only.`
- **Evidence:** [MIS-01], T1, High

### 14. Set effort per request on Mistral 5
- **Practice:** Send `reasoning_effort` on every call: `low` when speed matters, `max` for hard reasoning. For agents, write out the steps and define the tools.
- **Applies to:** `mistral-5-flash`, `mistral-5-nano`, API and self-hosted
- **Why it works:** The default is `high`, so simple calls otherwise pay for reasoning they do not need (inference).
- **Example:** Before: no setting, `Tag this ticket.` After: `reasoning_effort: "low"`, `Tag this ticket as billing, bug or other. Return the tag only.`
- **Evidence:** [MIS-09], [MIS-08], T1, High

## Conflicts

**Temperature.** The general sampling page suggests 0 or very low values for classification and math [MIS-06]. The Mistral 5 model cards recommend 1.0 [MIS-08] [MIS-09]. The model-specific cards win for Mistral 5 Flash and Nano.


The prompting page still shows step-by-step instructions as a technique [MIS-01], while the reasoning page moves that job to `reasoning_effort` [MIS-03]. For reasoning models, set effort first.
