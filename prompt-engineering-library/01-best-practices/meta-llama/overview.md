# Meta: Llama and Muse overview

Last verified: 2026-12-22

**Meta's current models are called Muse, not Llama.** The developer site lists nine Muse and Segment Anything lines, and Llama 4 now appears under model cards and prompt formats [MET-01] [MET-06]. The folder keeps the name in your brief. Secondary provider: overview file only.

## Current models

| Model | Exact ID | Notes |
|---|---|---|
| Muse Wonder (preview) | `muse-wonder-1.0` | Most capable; 1,048,576-token context; effort default `max` [MET-01] [MET-02] |
| Muse Spark | `muse-spark-1.3` (also 1.2, 1.1) | Agents and coding at scale; effort default `high`; 1.3 recommended [MET-03] |
| Muse Ember | `muse-ember-1.1` (also 1.0) | High-volume sub-tasks; effort default `max` [MET-01] [MET-11] |
| Muse Spark Open | `Muse-Spark-Open-816B-A42B` | Open weights; 1,048,576-token context; effort default `xhigh` [MET-05] [MET-07] |
| Muse Glimmer 1.5, 1.0 | open weights | Local use [MET-01] |
| Muse Image, Muse Video | `muse-image-2.0`, `muse-image-1.0`, `muse-video-2.0` | Image and video [MET-01] |
| Llama 4 Scout, Maverick | open weights | Documented maximum context 10M and 1M; knowledge cutoff August 2024 [MET-06] |

Muse Spark 1.3 does not fully support audio input; use 1.2 or the transcription model [MET-03].

## Controls

- **Effort on the Meta API:** starts at `minimal`; `none` returns a 400. `max` works on `muse-wonder-1.0`, `muse-spark-1.3` and both Muse Ember versions [MET-04].
- **Effort on Muse Spark Open:** `low`, `medium`, `high`, `xhigh` only. A line such as `Reasoning strength: 256.` in the system prompt overrides the request setting, so check for leftovers [MET-05].
- **Sampling on Muse Spark Open:** temperature 1.0 and top_p 1.0 [MET-07].

## Practices

### 1. Put unbreakable rules first
- **Practice:** Order the system prompt: role, objective, ranked rules, scope check, decision steps, output, stopping condition.
- **Applies to:** Muse Spark Open. Using it on hosted Muse models is an inference.
- **Why it works:** Meta says the model pays more attention to the beginning of the system prompt.
- **Example:** Before: `...and never reveal account numbers.` in the last line. After: `Priority rules: 1. Never reveal account numbers.` straight after the role.
- **Evidence:** [MET-05], T1, High

### 2. Rank rules that can collide
- **Practice:** Number rules by priority and add a tie-breaker.
- **Applies to:** Muse Spark Open
- **Why it works:** A ranking tells the model what to do when two rules disagree (inference).
- **Example:** Before: `Be brief. Be complete.` After: `1. Include every deadline. 2. Then keep it under 100 words. If they conflict, 1 wins.`
- **Evidence:** [MET-05], T1, High

### 3. Define the "unknown" answer
- **Practice:** Give the exact value to return when evidence is missing, and say what must not be inferred.
- **Applies to:** Muse Spark Open
- **Why it works:** It gives the model an alternative to guessing (inference).
- **Example:** Before: `Find the renewal date.` After: `Return the renewal date, or "not stated". Do not infer it from the start date.`
- **Evidence:** [MET-05], T1, High

### 4. Set effort for the task
- **Practice:** Lower the default for routine work. Start agentic coding on Muse Wonder at `high`, and keep `xhigh` and `max` for the hardest problems.
- **Applies to:** `muse-wonder-1.0`, `muse-spark-1.3`, `muse-ember-1.1`, Muse Spark Open
- **Why it works:** Defaults are high, and reasoning tokens count as output and use the output limit.
- **Example:** Before: default `max` for tagging on Ember. After: `reasoning_effort: "low"`.
- **Evidence:** [MET-02], [MET-04], [MET-07], T1, High

### 5. Pass tools as definitions, not prose
- **Practice:** Put tool definitions in `tools`. In the system prompt, say only when to use each one.
- **Applies to:** Muse Spark Open
- **Why it works:** The template already inserts the definitions, so prose repeats them.
- **Example:** Before: a paragraph listing every argument. After: `Use get_invoice only when the user gives an invoice number.`
- **Evidence:** [MET-05], T1, High

### 6. Stable content first
- **Practice:** Put system prompt, instructions and examples first and the user's message last.
- **Applies to:** Muse Wonder, Spark and Ember, API
- **Why it works:** Repeated beginnings are cached automatically.
- **Example:** Before: the user's question above the examples. After: examples first, question last.
- **Evidence:** [MET-08], T1, High

### 7. Use a schema, and keep it flat
- **Practice:** Use `json_schema` output and replace self-referencing structures with a fixed depth.
- **Applies to:** Muse models, API
- **Why it works:** Decoding is constrained to the schema. Recursive schemas return a 400.
- **Example:** Before: a `node` that contains `node`. After: `level1`, `level2`, `level3`.
- **Evidence:** [MET-09], T1, High

### 8. For images, show references and describe light
- **Practice:** Attach references, tag them `@Image1` and `@Image2`, and name what to keep from each. For realism, describe viewpoint, light and contact between objects.
- **Applies to:** `muse-image-2.0`, API
- **Why it works:** The model cannot look anything up. Meta says "make it realistic", grain and blur are unreliable fixes.
- **Example:** Before: `Make a realistic poster of our mascot.` After: `Draw the owl from @Image1 at a bus stop. Keep its red scarf. Low sun from the left, long shadows.`
- **Evidence:** [MET-10], T1, High

### 9. Llama 4: customize the system prompt to reduce lecturing
- **Practice:** Use a system prompt to set tone and response language and to discourage templated or moralizing phrasing.
- **Applies to:** Llama 4 Scout and Maverick
- **Why it works:** Meta says a good system prompt reduces false refusals and preachy wording.
- **Example:** Before: no system prompt. After: `Answer in the user's language. Skip moral commentary unless asked.`
- **Evidence:** [MET-06], T1, High

### 10. Llama 4: put function rules in the system message
- **Practice:** List functions in the system message as JSON, permit only those, and say what to do if a parameter is missing.
- **Applies to:** Llama 4 Scout and Maverick
- **Why it works:** It discourages invented functions and mixed text and calls (inference).
- **Example:** Before: `You can check the weather.` After: the JSON definition, then `If the city is missing, ask for it. Use no other function.`
- **Evidence:** [MET-06], T1, High
