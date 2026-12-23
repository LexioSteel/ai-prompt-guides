# xAI Grok: prompting and settings guide

Use for every Grok model: text, voice, image and video.

## Grok models

| Model | ID | Notes |
|---|---|---|
| Grok 4.7 (default) | `grok-4.7` | Coding, agents, knowledge work; text and images; 500,000 tokens of context |
| Grok 4.6, 4.5 | `grok-4.6`, `grok-4.5` | Reasoning models |
| Grok 4.3 | `grok-4.3` | The only one that can switch reasoning off |
| Grok 4.20 multi-agent | `grok-4.20-multi-agent` | Effort sets the number of agents, not the depth |
| Image 2.0 | `grok-imagine-image-2.0` | Images and edits |
| Video 1.5 | `grok-imagine-video-1.5` | Video |

## Grok settings

- **Reasoning effort:** `low`, `medium`, `high`, and `xhigh` on 4.6 and later. The default is `high`, but `low` on 4.3. `none` works only on 4.3.
- **Sampling:** `temperature` 0.7 and `top_p` 0.95.
- **Remove:** `presence_penalty`, `frequency_penalty`, and `stop` on reasoning models.
- **API:** the Responses API.
- **Current facts:** turn on web search.
- **Tags, examples, roles:** follow `01-universal-rules.md`.

## Grok writing rules

### Grok: State task, constraints and format directly
- **Do:** Write the task, its constraints and the output format in plain terms, and tune the prompt for Grok instead of reusing one tuned for another model.
- **Before:** `Look at this log.`
- **After:** `Find the first error in this log. Return the timestamp, the service name and a one-sentence cause.`

### Grok: Set reasoning effort on every request
- **Do:** Send the effort level explicitly, compare levels on quality, tokens and time, and record the level with each result.
- **When:** `grok-4.7`, `grok-4.6`, `grok-4.5`, `grok-4.3`
- **Because:** Defaults differ by model, so an unset value changes behavior when you switch models.
- **Before:** no setting.
- **After:** `reasoning.effort: "low"` for tagging, `"high"` for a proof.

### Grok: Keep temperature 0.7 and top_p 0.95
- **Do:** Set both explicitly and stay close to these values. Do not use temperature 0 to get consistency.
- **Because:** Grok models respond poorly to other sampling settings.
- **Before:** `temperature: 0`.
- **After:** `temperature: 0.7, top_p: 0.95`, plus a strict output format.

### Grok: Put stable content first and only append
- **Do:** Place system prompt and reference documents first, give each conversation its own `prompt_cache_key`, and never edit or reorder earlier turns.
- **Because:** Caching matches an unchanged beginning, so an edit there loses the saving.
- **Before:** today's date at the top of the system prompt.
- **After:** the date in the newest user message.

### Grok: Return the reasoning items between turns
- **Do:** Pass encrypted reasoning back unchanged, either with `previous_response_id` or by appending every output item to the next input.
- **When:** Grok reasoning models, Responses API
- **Because:** The model continues its earlier reasoning. Dropping it is also the most common cause of cache misses.
- **Before:** history holds only the visible answers.
- **After:** history holds the full `output` array plus tool results.

### Grok: Give a judge a rubric, reasons and random order
- **Do:** When Grok grades answers, supply a specific rubric with scored examples, ask for reasoning before the score, and randomize the order of pairs.
- **Before:** `Which answer is better?`
- **After:** `Score each answer 1 to 5 for accuracy using the rubric. Explain first, then score.` Run it twice with the order swapped.

### Grok: Structure a voice agent prompt in five sections
- **Do:** Write in the second person under Markdown headings, in this order: role, objective, conversation flow, guardrails and escalation, communication style. Keep a separate critical-rules section very short.
- **When:** Grok speech-to-speech, API (`instructions` in `session.update`)
- **Because:** Short, consistent rules are easier to follow; too many critical rules dilute each other.
- **Before:** one paragraph of behavior.
- **After:** `## Role`, `## Objective`, `## Conversation Flow`, `## Guardrails`, `## Style`, each with short bullets.

### Grok: Control words, not sound, in voice prompts
- **Do:** Ask for spoken words only, one or two short sentences per turn, and codes read character by character then confirmed. Rewrite requests about accent, pacing or background sound as rules about wording. Set the greeting in its own configuration field.
- **When:** Grok speech-to-speech
- **Because:** The prompt governs what is said, not how the voice sounds.
- **Before:** `Speak slowly and warmly. Start with "Hi, this is Ana".`
- **After:** `Use short, friendly sentences. Confirm every booking code digit by digit.` The greeting goes in its field.

### Grok: Give a voice agent its facts, tool rules and exits
- **Do:** Write key facts word for word, name only tools that exist, let it use read-only tools freely, require confirmation before any change, and list when to transfer to a person. Include a caring route to human help for someone in crisis.
- **When:** Grok speech-to-speech
- **Because:** Naming missing tools and vague rules are the listed pitfalls.
- **Before:** `Help with refunds.`
- **After:** `Look up the order without asking. Confirm the amount before refunding. If the caller asks for a person, or you fail twice, say so and use transfer_call.`

### Grok: Describe one photograph in prose
- **Do:** Start with the subject and setting, then details, light, color and composition, in four to six sentences. Name materials and counts, describe what is there instead of what is not, and state each texture once.
- **When:** `grok-imagine-image-2.0`
- **Because:** Textures repeated in general terms spread to other parts of the picture.
- **Before:** `Realistic perfume ad, no clutter, not blurry.`
- **After:** `A square glass perfume bottle stands on wet slate. Its brass cap is brushed. Soft window light from the left. Eye-level view, bottle centered, empty space above.`

### Grok: Edit small faults, regenerate wrong subjects
- **Do:** If one to three details are wrong, send an edit that leads with the change and adds one sentence listing what to keep. If the subject is wrong, generate again.
- **When:** `grok-imagine-image-2.0`
- **Before:** the full prompt again with "more realistic".
- **After:** `Make the cap matte black. Keep the bottle, angle, crop and slate.`
