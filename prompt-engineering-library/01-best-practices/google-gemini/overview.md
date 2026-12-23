# Google Gemini: overview
Last verified: 2026-12-23

**Start here:** use Gemini Helium for everyday and high-volume work, Neon for harder interactive work, Carbon for the hardest long-running work, and 3.5 Flash-Lite for the cheapest high-volume jobs [GEM-14]. NotebookLM has its own folder.

## Models
IDs and use come from Google's "Choosing a model" page [GEM-14]. Release and shutdown dates come from its deprecations page [GEM-15]. Both pages include models released in the past week.

### Recommended now
| Model | Exact ID | Released | Own file? |
|---|---|---|---|
| Gemini Helium | `gemini-helium` | 18 Dec 2026 | [own file](gemini-helium.md) |
| Gemini 4 Neon | `gemini-4-neon` | 18 Nov 2026 | [own file](gemini-4-neon.md) |
| Gemini 4 Carbon | `gemini-4-carbon` | 10 Nov 2026 | [own file](gemini-4-carbon.md) |
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | 21 Jul 2026 | [own file](gemini-3.5-flash-lite.md) |
| Gemini Decision 2 | `gemini-decision-2` | 15 Dec 2026 | [own file](gemini-decision-2.md) |
| Nano Banana 3 | `gemini-nano-banana-3` | 8 Dec 2026 | [family file](nano-banana.md) |
| Gemini Omni 1.2 Flash | `gemini-omni-1.2-flash` | 5 Nov 2026 | [own file](gemini-omni-flash.md) |
| Lyria 4 | `lyria-4` | 15 Dec 2026 | [family file](lyria.md) |
| Genie 4 | `genie-4` | 19 Nov 2026 | [own file](genie-4.md) |
| Gemini Live 1 | `gemini-live-1` | 16 Dec 2026 | [own file](gemini-live-1.md) |
| Gemini Live Duplex 1 | `gemini-live-duplex-1` | 16 Dec 2026 | [own file](gemini-live-duplex-1.md) |
| Gemini 4 Live Translate | `gemini-4-live-translate` | 2 Dec 2026 | [own file](gemini-4-live-translate.md) |
| Gemini 3.8 Flash TTS and Flash-Lite TTS | `gemini-3.8-flash-tts`, `gemini-3.8-flash-lite-tts` | 22 Sep 2026 | [shared file](gemini-3.8-tts.md) |
| Gemini Transcribe 1 and Transcribe Live 1 | `gemini-transcribe-1`, `gemini-transcribe-live-1` | 10 Dec 2026 | [own file](gemini-transcribe-1.md) |
| Deep Research and Max | `deep-research-preview-04-2026`, `deep-research-max-preview-04-2026` | 21 Apr 2026 | [shared file](deep-research.md) |
| Antigravity Agent | `antigravity-preview-09-2026` | 17 Sep 2026 | No: the full guide covers settings, not prompt wording. Instructions go in `AGENTS.md` or inline; `temperature`, `top_p`, `thinking_level` and `max_output_tokens` return a 400 [GEM-50] |
| Gemini Robotics ER 2 | `gemini-robotics-er-2-preview`, `gemini-robotics-er-2-streaming-preview` | 30 Jul 2026 | [own file](gemini-robotics-er-2.md) |
| Gemini Embedding 2 | `gemini-embedding-2` | 22 Apr 2026 | No: one rule, practice 25 [GEM-57] |

### Still available, but Google suggests a newer model
| Model | Exact ID | Move to | Own file? |
|---|---|---|---|
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | Helium | [own file](gemini-4-hydrogen.md) |
| Gemini 3.8 Flash | `gemini-3.8-flash` | Helium | [own file](gemini-3.8-flash.md) |
| Gemini 3.6 Flash | `gemini-3.6-flash` | Helium | [own file](gemini-3.6-flash.md) |
| Gemini 3 Flash | `gemini-3-flash-preview` | Helium or 3.6 Flash | [own file](gemini-3-flash.md) |
| Gemini 3.1 Pro | `gemini-3.1-pro-preview` | Neon or Carbon | No specific guidance found |
| Gemini 3.1 Flash-Lite | `gemini-3.1-flash-lite` | 3.5 Flash-Lite; shuts down 7 May 2027 | No specific guidance found |
| Gemini 2.5 Flash-Lite | `gemini-2.5-flash-lite` | Helium or 3.5 Flash-Lite | No: earlier users only |
| Gemini Decision 1 | `gemini-decision-1` | Decision 2 | Covered in the Decision 2 file |
| Older live models | `gemini-4-live`, `gemini-3.8-live`, `gemini-3.8-live-extended-thinking`, `gemini-3.1-flash-live-preview` | Live 1 | No: covered by the Live 1 file |
| Gemini 3.5 Live Translate | `gemini-3.5-live-translate-preview` | 4 Live Translate | No |
| Gemini 3.5 Transcribe | `gemini-3.5-transcribe`, `gemini-3.5-transcribe-live` | Transcribe 1 | No |
| Older image models | `gemini-nano-banana-2.1`, `gemini-3-pro-image`, `gemini-3.1-flash-image`, `gemini-3.1-flash-lite-image`, `gemini-2.5-flash-image` | See the family file | [family file](nano-banana.md) |
| Older Lyria models | `lyria-3.5`, `lyria-3-clip-preview`, `lyria-3-pro-preview` | See the family file | [family file](lyria.md) |
| Gemini 3.1 Flash TTS | `gemini-3.1-flash-tts-preview` | 3.8 TTS; shuts down 30 Jan 2027 | No |
| Gemini Embedding | `gemini-embedding-001` | Embedding 2; shuts down 14 May 2028 | No |

### Retired or rerouted: do not use in new prompts
- `gemini-4-argon`: routed to Carbon since 15 December 2026; blocked for new projects. [GEM-15]
- `gemini-2.5-pro` and `gemini-2.5-flash`: shut down 1 December 2026; routed to 3.8 Flash and 3.5 Flash-Lite. [GEM-15]
- `gemini-3.7-flash` and `gemini-3.5-flash`: routed to 3.8 Flash and 3.6 Flash. [GEM-15]
- `gemini-omni-1.1-flash`: routed to 1.2 since 10 December 2026. [GEM-15]
- `lyria-realtime-exp`: shut down 15 December 2026, no rerouting. [GEM-15]
- Veo 3.1 previews, Imagen 3 and 4, and the Gemini 2.0 Flash family: shut down. [GEM-15]

Gemini 2.5 speech and live models still have shutdown dates ahead: `gemini-2.5-flash-preview-tts` and `gemini-2.5-pro-preview-tts` on 30 January 2027, `gemini-2.5-flash-native-audio-preview-12-2025` on 31 March 2027 [GEM-15]. Move to 3.8 TTS and Live 1.

### Thinking levels
Source: [GEM-23], except where noted.

| Model | Default | Levels |
|---|---|---|
| `gemini-helium` | high | minimal, low, medium, high, xhigh |
| `gemini-4-neon`, `gemini-4-hydrogen` | high | low, medium, high, xhigh |
| `gemini-4-carbon` | medium | low, medium, high |
| `gemini-3.8-flash` | medium | low, medium, high |
| `gemini-3.6-flash` | medium | minimal, low, medium, high |
| `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite` | minimal | minimal, low, medium, high |
| `gemini-3.1-pro-preview` | high | low, medium, high |
| `gemini-3-flash-preview`, `gemini-robotics-er-2-preview` | high | minimal, low, medium, high |
| `gemini-2.5-flash-lite` | off | low, medium, high |
| Image and live models | see their files | see their files |

### Context windows
- Helium, Neon, Carbon and Hydrogen share 1,048,576 tokens across input, thinking and output. [GEM-16] [GEM-17] [GEM-18] [GEM-19]
- Gemini 3 models have separate budgets of 1M input and 64K output tokens. [GEM-11] [GEM-14]
- One request returns up to 65,536 tokens (32,768 for Carbon without streaming). For more, use background mode. [GEM-23]

## Provider-wide practices
These come from API documentation unless an entry says otherwise. Practices 22 to 24 are for Gemini in the app and Workspace.

Much of the current prompting page still says "Gemini 3" and has no section for Helium, Neon or Carbon [GEM-22]. Applying those entries to Gemini 4 models is an inference; model-specific advice is in each model's file.

### 1. State the task directly and precisely
- **Practice:** Write a direct request, define ambiguous terms, and leave out persuasive or decorative wording. Ask explicitly if you want a conversational or detailed answer.
- **Applies to:** Stated for Gemini 3 models, API
- **Why it works:** Precise wording leaves less for the model to interpret (inference).
- **Example:**
  - Before: `Could you maybe have a look at this contract and tell me what you think?`
  - After: `List every termination clause in this contract. "Termination" includes non-renewal. One bullet per clause, with its section number.`
- **Evidence:** [GEM-22], T1, High

### 2. Give the context the model needs
- **Practice:** Put the reference material in the prompt instead of assuming the model knows it.
- **Applies to:** All Gemini text models, API; the page is written for the API
- **Why it works:** Google's example shows a generic answer becoming specific once the device guide is included.
- **Example:**
  - Before: `My router shows a yellow light. What do I do?`
  - After: `Use the LED guide below to diagnose a yellow light on this router. <guide>...</guide>`
- **Evidence:** [GEM-22], T1, High

### 3. Include a few varied, identically formatted examples
- **Practice:** Add a few specific, varied examples. Keep tags, whitespace, newlines and separators the same in each. Remove some if the output copies them too closely.
- **Applies to:** All Gemini text models, API; the page is written for the API
- **Why it works:** Examples set format, phrasing and scope. Too many can cause overfitting.
- **Example:**
  - Before: `Classify these tickets by urgency.`
  - After: `Ticket: site down -> Urgency: high` / `Ticket: typo in footer -> Urgency: low` / `Ticket: {new ticket} -> Urgency:`
- **Evidence:** [GEM-22], T1, High

### 4. Use one delimiter style per prompt
- **Practice:** Separate parts with XML-style tags or Markdown headings, and do not mix the two in one prompt.
- **Applies to:** Stated for Gemini 3 models, API
- **Why it works:** Consistent boundaries distinguish instructions from data (inference).
- **Example:**
  - Before: `# Rules ... <data>...</data> ## Task ...`
  - After: `<rules>...</rules> <data>...</data> <task>...</task>`
- **Evidence:** [GEM-22], T1, High

### 5. Put persona, constraints and format first
- **Practice:** Place the role, hard constraints and output format in the system instruction or at the very start of the prompt.
- **Applies to:** Stated for Gemini 3 models, API
- **Why it works:** They govern everything that follows (inference).
- **Example:**
  - Before: `[long request] ... also, answer only in French, as a table.`
  - After: `System: You are a tax analyst. Answer in French, as a table. / User: [request]`
- **Evidence:** [GEM-22], T1, High

### 6. Put long context first and the question last
- **Practice:** Place documents before the question, then bridge with a phrase that ties the question to them.
- **Applies to:** All long-context Gemini models, API
- **Why it works:** Google says this usually improves performance, especially when total context is long.
- **Example:**
  - Before: `What changed in Q3? [300-page report]`
  - After: `[300-page report] Using only the report above, what changed in Q3?`
- **Evidence:** [GEM-11], [GEM-22], T1, High

### 7. Ask separately for each fact you need from a long input
- **Practice:** When many separate facts must be retrieved reliably, split them into several requests that share the same opening context, so it can be cached.
- **Applies to:** Long-context Gemini models, API. Gemini 4 models have implicit caching only [GEM-44]
- **Why it works:** Accuracy is strong for one item but drops when a single query seeks several.
- **Example:**
  - Before: `Find all 40 obligations, dates and penalties in this archive.`
  - After: `From the archive above, find the penalty for late delivery.` (one request per fact)
- **Evidence:** [GEM-11], T1, High

### 8. Split complex work into steps
- **Practice:** Give each instruction its own prompt, chain outputs into the next prompt, or run parts in parallel and combine the results.
- **Applies to:** All Gemini text models, API; the page is written for the API
- **Why it works:** Each call has one job, so failures are easier to locate (inference).
- **Example:**
  - Before: `Summarize, translate, and score these reviews.`
  - After: `Step 1: summarize each review.` then `Step 2: translate these summaries.` then `Step 3: score them.`
- **Evidence:** [GEM-22], T1, High

### 9. Set thinking level instead of scripting the reasoning
- **Practice:** Choose `thinking_level` to match difficulty: the lowest level for lookup and classification, the default for moderate work, `high` for hard code, math or planning. Use `xhigh`, where offered, only when `high` falls short. Usually do not ask for the reasoning to be written in the answer.
- **Applies to:** Models with `thinking_level`, API; levels differ by model (table above)
- **Why it works:** Gemini 3 and 4 models already reason internally.
- **Example:**
  - Before: `Write out all your reasoning step by step, then classify this email.`
  - After: `Classify this email as billing, bug or other. Return the label only.` with `thinking_level: low`
- **Evidence:** [GEM-23], [GEM-22], T1, High

### 10. Ask for more or less thinking in the prompt when needed
- **Practice:** On a heavy problem, tell the model to think very hard. For long outputs, ask it to think less to save tokens.
- **Applies to:** Gemini thinking models, API
- **Why it works:** It steers reasoning effort within the chosen level; more thinking costs more tokens.
- **Example:**
  - Before: `Solve this scheduling problem.`
  - After: `Think very hard before answering. Solve this scheduling problem and return only the final timetable.`
- **Evidence:** [GEM-22], [GEM-23], T1, High

### 11. Lower the thinking level rather than the token cap
- **Practice:** To cut cost or latency, reduce `thinking_level`. Do not use a small `max_output_tokens`, because thinking counts against it.
- **Applies to:** Gemini thinking models, API
- **Why it works:** A cap does not make the model plan a shorter answer. If hit during reasoning, the output can be empty and is still billed.
- **Example:**
  - Before: `max_output_tokens: 500`, `thinking_level: high`
  - After: `thinking_level: low`, cap left unset, prompt says `Answer in one paragraph.`
- **Evidence:** [GEM-23], T1, High

### 12. Remove sampling parameters on current models
- **Practice:** Delete `temperature`, `top_p` and `top_k`. Ask for consistency or variety in the prompt instead.
- **Applies to:** All Gemini 4 models, Helium, and 3.5 Flash-Lite, 3.6 Flash and 3.8 Flash: remove. Earlier Gemini 3 models: keep the defaults. API
- **Why it works:** In-range values are ignored. Out-of-range values return a 400 error, as does any `top_k` in the Interactions API. The prompt-side substitute is an inference.
- **Example:**
  - Before: `temperature: 0` plus `Extract the date.`
  - After: No sampling parameters; `Extract the date as YYYY-MM-DD. Return nothing else.`
- **Evidence:** [GEM-22], T1, High

### 13. Use a schema, and still describe the task
- **Practice:** Use structured output for complex JSON. Write a clear `description` for each field, use `enum` for closed sets, and state the task in the prompt too.
- **Applies to:** Models that support structured outputs, API
- **Why it works:** The schema fixes the shape and its descriptions guide the content. It does not guarantee correct values, so validate them. `minLength`, `maxLength` and `uniqueItems` are not enforced; put those rules in the description.
- **Example:**
  - Before: `Return JSON with the sentiment.`
  - After: Schema field `sentiment`, enum `positive, neutral, negative`, described as `Overall tone of the review`; prompt: `Classify the tone of this review.`
- **Evidence:** [GEM-40], T1, High

### 14. Limit answers to the source and allow "not stated"
- **Practice:** Tell the model to use only the supplied context and to say when the information is missing.
- **Applies to:** Published for Gemini 3 Flash; broader use is an inference. API
- **Why it works:** It rules out filling gaps from outside knowledge (inference).
- **Example:**
  - Before: `What is the warranty period?`
  - After: `Answer only from the manual above. If it does not give the warranty period, reply "Not stated in the manual."`
- **Evidence:** [GEM-22], T1, High

### 15. Turn on search or code execution for facts and arithmetic
- **Practice:** Enable Google Search grounding for recent or obscure facts, and code execution for arithmetic and counting.
- **Applies to:** Models supporting these tools, API
- **Why it works:** The model consults live content or runs code instead of relying on recall.
- **Example:**
  - Before: `What is the current base rate, and what is 3.7% of 81,942?`
  - After: Same question with Google Search and code execution enabled
- **Evidence:** [GEM-22], T1, High

### 16. Tell agents how to plan, persist and handle risk
- **Practice:** In an agent's system instruction, specify how to plan and check prerequisites, when to assume or ask, how to treat reads versus writes, what to do after errors, how much to narrate, and a final check of the result against the task.
- **Applies to:** Agentic workflows on Gemini 3, API
- **Why it works:** These are the behaviors Google says you can steer.
- **Example:**
  - Before: `You are a booking assistant with these tools.`
  - After: `Plan before calling tools. Search freely. If an optional detail is missing during a search, proceed without it. Confirm with the user before any booking. If a call fails for a non-temporary reason, change approach.`
- **Evidence:** [GEM-22], T1, High

### 17. Declare tools clearly and restrict them when needed
- **Practice:** Give every function a name, description and typed parameters. Use `tool_choice` (`auto`, `any`, `none`, `validated`) and `allowed_tools` to control calls instead of relying on wording alone.
- **Applies to:** Models with function calling, API
- **Why it works:** The model chooses from the declaration, and the mode enforces what prose can only request (inference).
- **Example:**
  - Before: `Always call the weather tool!!`
  - After: `get_weather`: `Gets current weather for a city.` with `tool_choice: any`
- **Evidence:** [GEM-10], T1, High

### 18. Iterate by rephrasing, reframing and reordering
- **Practice:** If results are weak, rephrase the request, turn it into an equivalent task such as multiple choice, or change the order of examples, context and input.
- **Applies to:** All Gemini text models, API; the page is written for the API
- **Why it works:** Google notes that wording and order can change the response.
- **Example:**
  - Before: `What category is this book?`
  - After: `Which one fits this book: (a) epic, (b) satire, (c) tragedy? Answer with the letter.`
- **Evidence:** [GEM-22], T1, High

### 19. Put stable content first so it can be cached
- **Practice:** Keep the thinking level, tools, system instruction and shared documents identical and in the same order. Put dates, IDs and the current question at the very end.
- **Applies to:** Gemini 3 and 4 models, API; from 4,096 input tokens on Gemini 4, 3.8 Flash and 3.6 Flash
- **Why it works:** The cache stops at the first token that differs. Changing `thinking_level` invalidates everything.
- **Example:**
  - Before: `Today is 22 Dec, 14:03. [handbook] Question: ...`
  - After: `[handbook] ... Date: 22 Dec. Question: ...`
- **Evidence:** [GEM-44], T1, High

### 20. State the outcome first, and add steps only if needed
- **Practice:** Begin with general instructions that describe the result you want. Add explicit steps only if the first answer falls short.
- **Applies to:** Gemini thinking models, API; the page's examples use an older 2.5 Pro
- **Why it works:** The model plans its own route; steps then correct a specific weakness (inference).
- **Example:**
  - Before: `Step 1: list variables. Step 2: write equations. Step 3...`
  - After: `Find the cheapest schedule that covers every shift.` If it misses a constraint: `First list all constraints, then check each candidate against them.`
- **Evidence:** [GEM-42], T1, Medium (only the opening of the page could be read)

### 21. Plan with a strong model, execute with a fast one
- **Practice:** Use Carbon or Neon for the plan and diagnosis, then switch to Helium for the steps in the same conversation.
- **Applies to:** `gemini-4-carbon`, `gemini-4-neon`, `gemini-helium`, API
- **Why it works:** Deep reasoning is paid for only where it matters (inference).
- **Example:**
  - Before: One model for the whole migration
  - After: Carbon: `Diagnose the failure and write numbered fixes.` Helium: `Apply fix 1 and run the tests.`
- **Evidence:** [GEM-14], [GEM-16], T1, High

### 22. Workspace: combine persona, task, context and format
- **Practice:** Always include a verb that states the task. Add who Gemini should be, the background and the output form as needed; not every prompt needs all four.
- **Applies to:** Gemini in Google Workspace and the Gemini app
- **Why it works:** Google calls the verb the most important part; the others narrow the result.
- **Example:**
  - Before: `Training plan.`
  - After: `You are a sales trainer. Draft a two-week training plan for five new representatives selling our payroll app. Use a table with day, topic and exercise.`
- **Evidence:** [GEM-45], [GEM-41], T1, High

### 23. Workspace: write naturally, then refine
- **Practice:** Use full sentences without jargon, include concrete details such as dates, say what to avoid, and improve the answer with follow-up messages. Split related tasks into separate prompts.
- **Applies to:** Gemini in Google Workspace and the Gemini app
- **Why it works:** Google describes prompting as a conversation in which several attempts are normal.
- **Example:**
  - Before: `Email re: delay, make it good`
  - After: `Write a short email telling our client that delivery moves from 5 to 12 March. Do not blame the supplier.` then `Make the opening warmer.`
- **Evidence:** [GEM-45], [GEM-41], T1, High

### 24. Workspace: point to your own files, and save repeated setups as skills
- **Practice:** Type `@` and a file name to use a Drive document. For a repeated role or task, create a skill under Customize > Skills. Personal accounts lost Gems on 2026-12-17; business accounts keep them until March 2027 and education until June 2027 [GEM-61].
- **Applies to:** Gemini in Google Workspace and the Gemini app
- **Why it works:** The answer rests on your material instead of general knowledge (inference).
- **Example:**
  - Before: `Summarize our Q3 results.`
  - After: `Summarize @Q3 Results in five bullets for the board. Quote each figure as written in the file.`
- **Evidence:** [GEM-45], [GEM-61], [GEM-62], T1, High

### 25. Start embedding inputs with the task
- **Practice:** Write the task before each query and give documents a fixed `title: ... | text: ...` layout. Use the same layout for indexing and searching.
- **Applies to:** `gemini-embedding-2`, API, text only
- **Why it works:** This model has no `task_type` field, so the prompt carries the task.
- **Example:**
  - Before: `refund deadline`
  - After: `task: search result | query: refund deadline`; document: `title: Returns policy | text: ...`
- **Evidence:** [GEM-57], T1, High

### 26. Add new rules mid-conversation instead of editing the first ones
- **Practice:** Send a `system_input` step just before the user's message, one per turn. State what changed and which earlier rule no longer applies. Keep the original tool list and use `added_tools` or `removed_tools`.
- **Applies to:** `gemini-4-carbon`, `gemini-4-neon`, `gemini-helium`, `gemini-4-hydrogen`; Interactions API only (`v1beta`, preview). Other models return a 400
- **Why it works:** Editing the first instructions reprocesses the whole conversation; a new step keeps it cached. Old rules stay in context, and the newest wins a conflict.
- **Example:**
  - Before: Rewrite `system_instruction` at turn 12
  - After: `system_input`: `Refunds are open again. Ignore the earlier rule that paused them.`
- **Evidence:** [GEM-58], T1, High

## Other settings
- **Stop sequences:** `stop_sequences` halts generation. Choose strings unlikely to occur in the answer. [GEM-22]
- **Length:** one token is about four characters, and 100 tokens is roughly 60-80 words. [GEM-02]
- **Answer prefix:** ending the prompt with the opening of the wanted format, such as a list marker, steers the shape of the answer. [GEM-22]
- **Thought summaries:** off by default. Set `thinking_summaries: "auto"` to see why a prompt fails. They can be empty. [GEM-23]
- **Multi-turn state:** with `store: true` and `previous_interaction_id` the server keeps the thoughts. Without it, resend every thought block unchanged. [GEM-23]
- **Follow-up turns:** resend the same tools, system instruction and generation settings; the chain does not keep them. [GEM-44]
- **Schema limits:** very large or deeply nested schemas are rejected with a 400 error [GEM-40]. An older version of the page says output follows the schema's key order [GEM-09].
- **Structured outputs with tools:** in preview for Gemini 3 and 4 models. [GEM-40]
- **Long outputs:** if background mode is on but `max_output_tokens` is unset, output still stops at 65,536 tokens. [GEM-17] [GEM-19]

## Conflicts found
1. **Temperature.** The prompting page still explains low and high temperature, and suggests raising it after a fallback answer. Its own note says current models ignore the setting. Follow the note. [GEM-22]
2. **Caching.** The older long-context page recommends context caching as its main optimization. Gemini 4 models only cache automatically. Follow the caching page. [GEM-11] [GEM-44]
3. **Carbon output without streaming.** Google's developer guide says 65,536 tokens. The "What's new" and thinking pages say 32,768. Assume the lower figure. [GEM-20] [GEM-18] [GEM-23]
4. **Replacement for Gemini 3 Flash.** One page says Helium, the other 3.6 Flash. Helium is newer. [GEM-14] [GEM-15]
5. **Negatives in image prompts.** The general guide says to describe what you want, not what to avoid. The Nano Banana 3 guide uses exclusions such as "zero drop shadow" for cut-outs. Use exclusions only for that. [GEM-27] [GEM-24]
6. **Speech prompts.** Older guidance used "Audio Profile" and "Director's Notes" blocks. The 3.8 page says these cause voice drift. Follow the 3.8 page. [GEM-33]
7. **Audio references in video.** The Omni 1.2 announcement and prompt guide say they work. The current API page and Google Cloud say they do not. Follow the API page. [GEM-43] [GEM-34] [GEM-35] [GEM-53]
8. **Robotics thinking level.** Examples use `high`, the limitations suggest `medium`. Test both. [GEM-39]
9. **Reference tags in video prompts.** The DeepMind guide was written for Omni 1.1. The current API page says tags such as `<FIRST_FRAME>` are deprecated. Use plain sentences. [GEM-34] [GEM-35]

## Coverage gaps
On 2026-12-23 the Google AI Studio and Google Cloud pages cited here were downloaded as full text and the exact names and numbers in these files compared with them, except the PDF and blog sources. Still not read: the last section of the [Workspace guide](https://services.google.com/fh/files/misc/workspace_with_gemini_prompting_guide.pdf) [GEM-45], and Google Cloud's [prompt strategies](https://docs.cloud.google.com/gemini/platform/models/prompts/prompt-design-strategies), which overlaps with [GEM-22].

Google Cloud's thinking guide adds two tips: start with a general goal, and add explicit steps only if the first try misses. Its sample answers come from a 2.5 model, so treat it as older advice. [GEM-42]

## Documentation index
- [Choosing a model](https://aistudio.google.com/docs/choosing-a-model) [GEM-14]
- [Deprecations](https://aistudio.google.com/docs/deprecations?hl=en) [GEM-15]
- [Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies) [GEM-22]
- [Thinking](https://aistudio.google.com/docs/thinking) [GEM-23]
- [Caching](https://aistudio.google.com/docs/caching.md) [GEM-44]
- [Structured outputs](https://aistudio.google.com/docs/structured-output) [GEM-40]
- [Function calling](https://ai.google.dev/gemini-api/docs/function-calling) [GEM-10]
- [Long context](https://ai.google.dev/gemini-api/docs/long-context) [GEM-11]
- [Workspace prompting guide (PDF)](https://services.google.com/fh/files/misc/workspace_with_gemini_prompting_guide.pdf) [GEM-45]
- [Full index](https://aistudio.google.com/llms.txt) [GEM-13]
