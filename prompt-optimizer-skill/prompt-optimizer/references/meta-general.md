# Meta Muse and Llama: prompting and settings guide

Use for every Meta model. Muse has replaced Llama as the main line; Llama 4 rules are marked.

## Meta models and settings

| Model | ID | Effort |
|---|---|---|
| Muse Spark (default for agents and coding) | `muse-spark-1.3` | Default `high`; up to `max` |
| Muse Wonder (most capable) | `muse-wonder-1.0` | Default `max` |
| Muse Ember (high volume) | `muse-ember-1.1` | Default `max` |
| Muse Spark Open (open model) | `Muse-Spark-Open-816B-A42B` | `low`, `medium`, `high`, `xhigh` (default) |
| Muse Image, Muse Video | `muse-image-2.0`, `muse-video-2.0` | None |
| Llama 4 Scout, Maverick (open models) | | None |

- **Effort on the Meta API:** starts at `minimal`; `none` returns an error.
- **Muse Spark Open:** temperature 1.0 and top_p 1.0. Remove any line such as `Reasoning strength: 256.` from the system prompt, because it overrides the setting.
- **Audio input:** use `muse-spark-1.2`.
- **Llama 4 knowledge** ends in August 2024; supply newer facts in the prompt.

## Meta writing rules

### Meta: Put unbreakable rules first
- **Do:** Order the system prompt: role, objective, ranked rules, scope check, decision steps, output, stopping condition.
- **Because:** The model pays more attention to the beginning of the system prompt.
- **Before:** `...and never reveal account numbers.` in the last line.
- **After:** `Priority rules: 1. Never reveal account numbers.` straight after the role.

### Meta: Rank rules that can collide
- **Do:** Number rules by priority and add a tie-breaker.
- **When:** Muse Spark Open
- **Before:** `Be brief. Be complete.`
- **After:** `1. Include every deadline. 2. Then keep it under 100 words. If they conflict, 1 wins.`

### Meta: Define the "unknown" answer
- **Do:** Give the exact value to return when evidence is missing, and say what must not be inferred.
- **When:** Muse Spark Open
- **Before:** `Find the renewal date.`
- **After:** `Return the renewal date, or "not stated". Do not infer it from the start date.`

### Meta: Set effort for the task
- **Do:** Lower the default for routine work. Start agentic coding on Muse Wonder at `high`, and keep `xhigh` and `max` for the hardest problems.
- **When:** `muse-wonder-1.0`, `muse-spark-1.3`, `muse-ember-1.1`, Muse Spark Open
- **Because:** Defaults are high, and reasoning tokens count as output and use the output limit.
- **Before:** default `max` for tagging on Ember.
- **After:** `reasoning_effort: "low"`.

### Meta: Pass tools as definitions, not prose
- **Do:** Put tool definitions in `tools`. In the system prompt, say only when to use each one.
- **When:** Muse Spark Open
- **Because:** The definitions are inserted automatically, so prose repeats them.
- **Before:** a paragraph listing every argument.
- **After:** `Use get_invoice only when the user gives an invoice number.`

### Meta: Stable content first
- **Do:** Put system prompt, instructions and examples first and the user's message last.
- **When:** Muse Wonder, Spark and Ember
- **Because:** Repeated beginnings are cached automatically.
- **Before:** the user's question above the examples.
- **After:** examples first, question last.

### Meta: Use a schema, and keep it flat
- **Do:** Use `json_schema` output and replace self-referencing structures with a fixed depth.
- **Because:** Decoding is constrained to the schema. Recursive schemas return a 400.
- **Before:** a `node` that contains `node`.
- **After:** `level1`, `level2`, `level3`.

### Meta: For images, show references and describe light
- **Do:** Attach references, tag them `@Image1` and `@Image2`, and name what to keep from each. For realism, describe viewpoint, light and contact between objects.
- **When:** `muse-image-2.0`
- **Because:** The model cannot look anything up. "Make it realistic", grain and blur are unreliable fixes.
- **Before:** `Make a realistic poster of our mascot.`
- **After:** `Draw the owl from @Image1 at a bus stop. Keep its red scarf. Low sun from the left, long shadows.`

### Meta: Llama 4: customize the system prompt to reduce lecturing
- **Do:** Use a system prompt to set tone and response language and to discourage templated or moralizing phrasing.
- **When:** Llama 4 Scout and Maverick
- **Because:** A good system prompt reduces false refusals and preachy wording.
- **Before:** no system prompt.
- **After:** `Answer in the user's language. Skip moral commentary unless asked.`

### Meta: Llama 4: put function rules in the system message
- **Do:** List functions in the system message as JSON, permit only those, and say what to do if a parameter is missing.
- **When:** Llama 4 Scout and Maverick
- **Before:** `You can check the weather.`
- **After:** the JSON definition, then `If the city is missing, ask for it. Use no other function.`
