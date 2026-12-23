# xAI Grok: overview

Last verified: 2026-12-23

xAI documentation has moved from docs.x.ai to docs.grok.com. This is a secondary provider, so it has an overview file only.

## Current models

| Model | Exact ID | Notes |
|---|---|---|
| Grok 4.7 | `grok-4.7` | Coding, agents and knowledge work; text and image input; 500k-token context [XAI-01] [XAI-04] |
| Grok 4.6, Grok 4.5 | `grok-4.6`, `grok-4.5` | Reasoning models [XAI-02] |
| Grok 4.3 | `grok-4.3` | The only one listed that can turn reasoning off [XAI-02] |
| Grok 4.20 multi-agent | `grok-4.20-multi-agent` | Effort sets the number of agents, not depth [XAI-02] |
| Image 2.0 | `grok-imagine-image-2.0` | Image generation and editing [XAI-01] |
| Video 1.5 | `grok-imagine-video-1.5` | Video generation [XAI-01] |

Grok 4.7's knowledge cutoff is May 2026; turn on web search for current facts [XAI-03] [XAI-04]. The Grok 4.7 page names the company SpaceXSI; this library keeps "xAI", as in your brief.

## Controls

- **Reasoning effort:** `low`, `medium`, `high`, and `xhigh` (4.6 and later). Default is `high` on 4.7, 4.6 and 4.5, and `low` on 4.3. `none` works only on 4.3 and returns a 400 elsewhere [XAI-02].
- **Unsupported:** `presence_penalty` and `frequency_penalty` on current models; `stop` on reasoning models. Chat Completions returns a 400; the Responses API accepts them and ignores them [XAI-02].
- **Endpoint:** use the Responses API. Chat Completions is deprecated and has no field for encrypted reasoning [XAI-03].

## Practices

### 1. State task, constraints and format directly
- **Practice:** Write the task, its constraints and the output format in plain terms, and tune the prompt for Grok instead of reusing one tuned for another model.
- **Applies to:** Current Grok text models, API
- **Why it works:** A prompt tuned elsewhere can understate what Grok does (inference from the evaluation guidance).
- **Example:** Before: `Look at this log.` After: `Find the first error in this log. Return the timestamp, the service name and a one-sentence cause.`
- **Evidence:** [XAI-03], T1, High

### 2. Set reasoning effort on every request
- **Practice:** Send the effort level explicitly, compare levels on quality, tokens and time, and record the level with each result.
- **Applies to:** `grok-4.7`, `grok-4.6`, `grok-4.5`, `grok-4.3`, API
- **Why it works:** Defaults differ by model, so an unset value changes behavior when you switch models.
- **Example:** Before: no setting. After: `reasoning.effort: "low"` for tagging, `"high"` for a proof.
- **Evidence:** [XAI-02], [XAI-03], T1, High

### 3. Keep temperature 0.7 and top_p 0.95
- **Practice:** Set both explicitly and stay close to these values. Do not use temperature 0 to get consistency.
- **Applies to:** Current Grok text models, API
- **Why it works:** xAI says Grok models respond poorly to other sampling settings.
- **Example:** Before: `temperature: 0`. After: `temperature: 0.7, top_p: 0.95`, plus a strict output format.
- **Evidence:** [XAI-03], T1, High

### 4. Put stable content first and only append
- **Practice:** Place system prompt and reference documents first, give each conversation its own `prompt_cache_key`, and never edit or reorder earlier turns.
- **Applies to:** Current Grok models, API
- **Why it works:** Caching matches an unchanged beginning, so an edit there loses the saving.
- **Example:** Before: today's date at the top of the system prompt. After: the date in the newest user message.
- **Evidence:** [XAI-03] [XAI-06], T1, High. Watch `cached_tokens`: a steady zero points to the key or the message order.

### 5. Return the reasoning items between turns
- **Practice:** Pass encrypted reasoning back unchanged, either with `previous_response_id` or by appending every output item to the next input.
- **Applies to:** Grok reasoning models, Responses API
- **Why it works:** The model continues its earlier reasoning. Dropping it is also the most common cause of cache misses.
- **Example:** Before: history holds only the visible answers. After: history holds the full `output` array plus tool results.
- **Evidence:** [XAI-03], T1, High

### 6. Give a judge a rubric, reasons and random order
- **Practice:** When Grok grades answers, supply a specific rubric with scored examples, ask for reasoning before the score, and randomize the order of pairs.
- **Applies to:** Current Grok models, API
- **Why it works:** It reduces order effects and vague scoring (inference).
- **Example:** Before: `Which answer is better?` After: `Score each answer 1 to 5 for accuracy using the rubric. Explain first, then score.` Run it twice with the order swapped.
- **Evidence:** [XAI-03], T1, High

### 7. Structure a voice agent prompt in five sections
- **Practice:** Write in the second person under Markdown headings, in this order: role, objective, conversation flow, guardrails and escalation, communication style. Keep a separate critical-rules section very short.
- **Applies to:** Grok speech-to-speech, API (`instructions` in `session.update`)
- **Why it works:** Short, consistent rules are easier to follow; too many critical rules dilute each other.
- **Example:** Before: one paragraph of behavior. After: `## Role`, `## Objective`, `## Conversation Flow`, `## Guardrails`, `## Style`, each with short bullets.
- **Evidence:** [XAI-05], T1, High

### 8. Control words, not sound, in voice prompts
- **Practice:** Ask for spoken words only, one or two short sentences per turn, and codes read character by character then confirmed. Rewrite requests about accent, pacing or background sound as rules about wording. Set the greeting in its own configuration field.
- **Applies to:** Grok speech-to-speech, API
- **Why it works:** The prompt governs what is said, not how the voice sounds.
- **Example:** Before: `Speak slowly and warmly. Start with "Hi, this is Ana".` After: `Use short, friendly sentences. Confirm every booking code digit by digit.` The greeting goes in its field.
- **Evidence:** [XAI-05], T1, High

### 9. Give a voice agent its facts, tool rules and exits
- **Practice:** Write key facts word for word, name only tools that exist, let it use read-only tools freely, require confirmation before any change, and list when to transfer to a person. Include a caring route to human help for someone in crisis.
- **Applies to:** Grok speech-to-speech, API
- **Why it works:** Naming missing tools and vague rules are the listed pitfalls.
- **Example:** Before: `Help with refunds.` After: `Look up the order without asking. Confirm the amount before refunding. If the caller asks for a person, or you fail twice, say so and use transfer_call.`
- **Evidence:** [XAI-05], T1, High

### 10. Describe one photograph in prose
- **Practice:** Start with the subject and setting, then details, light, color and composition, in four to six sentences. Name materials and counts, describe what is there instead of what is not, and state each texture once.
- **Applies to:** `grok-imagine-image-2.0`, API
- **Why it works:** Textures repeated in general terms spread to other parts of the picture.
- **Example:** Before: `Realistic perfume ad, no clutter, not blurry.` After: `A square glass perfume bottle stands on wet slate. Its brass cap is brushed. Soft window light from the left. Eye-level view, bottle centered, empty space above.`
- **Evidence:** [XAI-07], T1, High

### 11. Edit small faults, regenerate wrong subjects
- **Practice:** If one to three details are wrong, send an edit that leads with the change and adds one sentence listing what to keep. If the subject is wrong, generate again.
- **Applies to:** `grok-imagine-image-2.0`, API
- **Why it works:** Pasting the whole prompt into an edit invites unwanted changes (inference).
- **Example:** Before: the full prompt again with "more realistic". After: `Make the cap matte black. Keep the bottle, angle, crop and slate.`
- **Evidence:** [XAI-07], T1, High

## Not covered or not confirmed

- The Grok 4.7 page gives specifications but no prompting advice or list of failure modes [XAI-04].
- XML tags, few-shot examples, role prompts and prefilling: no guidance in the pages opened.
