# GPT-6.3 Astra: prompting and settings guide

Use when the target is GPT-6.3 Astra (`gpt-6.3-astra`), OpenAI's flagship for coding, visual design and professional work. API only. Combine with `gpt-general.md`.

## GPT-6.3 Astra settings

- **Effort:** `low`, `medium`, `high`, `xhigh`, `max`. Start at `medium`. In Chat Completions use `xhigh` instead of `max`. `none` is not available.
- **Persistent reasoning (beta):** one task for up to 24 hours. Set `reasoning.experimental.persistent.deadline` to `"24h"`, include the hosted `clock` tool and leave effort unset. It cannot be combined with fixed effort, the Conversations API, `truncation` or multi-agent. Waiting for tools counts toward the deadline.
- **Remove:** `temperature`, `top_p`, `top_logprobs`, `reasoning.mode: "pro"`, `service_tier: "ultrafast"` (use `"fast"` or omit it).
- **Length:** control it in the prompt.
- **JSON:** Structured Outputs.
- **Tools:** Responses API: web and file search, image generation, code interpreter, shell, apply patch, skills, computer use, MCP, video understanding, tool search.
- **Context:** 922,000 tokens in, 128,000 out. Above 272,000 input tokens, higher rates apply.
- **Input:** text, image, audio. **Output:** text.

## GPT-6.3 Astra writing rules

### GPT-6.3 Astra: Prune inherited instructions one at a time
- **Do:** Start from the existing prompt and remove broad rules on formatting, coding style and front-end design one by one. Keep conventions, design requirements and formats the application depends on. Retest on the same tasks at production reasoning settings after each removal.
- **Before:** 40 lines of style rules carried over from an older model
- **After:** "Follow the lint config in the repo. Return a unified diff."

### GPT-6.3 Astra: Ask it to weigh challenges on their merits
- **Do:** Say that when a user disagrees, it should keep its position if the reasoning holds, investigate if unsure, and name and fix the specific error if it was wrong.
- **Because:** A user's suggestion can add information or miss something, so neither automatic agreement nor refusal is right.
- **Before:** "Be helpful and accept corrections."
- **After:** "If I push back, re-check the evidence. Tell me plainly whether you were wrong, and where, or why your answer stands."

### GPT-6.3 Astra: Define verification and blocker behavior for unattended work
- **Do:** State how the result will be verified, leave the approach open, require a check-in before substituting a different result, and ask it to finish unaffected parts when something is blocked, then report what was not done and why.
- **When:** Agents
- **Before:** "Migrate the database scripts."
- **After:** "Migrate all 12 scripts. Success: each runs on the test database. Change approach freely if one fails. Do not swap the target database without asking. If a script is blocked, finish the others and list what is missing."

### GPT-6.3 Astra: Specify the cadence and content of progress updates
- **Do:** Give a frequency, ask for an upfront plan, and ask it to flag key findings and direction changes. Allow silence when nothing has changed. One brief update about every 60 seconds is a good start.
- **When:** In interfaces that show progress
- **Because:** Users can step in before work goes the wrong way.
- **Before:** "Keep me updated."
- **After:** "Start with a 3-line plan. Then about once a minute, at a natural break, tell me what you found or changed. Skip it if nothing changed."

### GPT-6.3 Astra: Name the audience when turning notes into a message
- **Do:** State who will read it and why. Tell it to use background to write well but leave out internal deliberation and anything the reader would not expect.
- **Because:** It separates context for the writer from content for the reader.
- **Before:** "Turn these incident notes into an email."
- **After:** "Write to customers affected by the outage. They need to know which features are down and when we will update them. Leave out our debugging steps."

### GPT-6.3 Astra: Describe motion for code-driven animation, and have frames checked
- **Do:** Describe how things should move. Present tools such as WebGL or Blender as options, not requirements. If it can render, have it compare frames, for example that a planted foot stays planted.
- **When:** Animation in code
- **Before:** "Animate a walking fox in WebGL."
- **After:** "Animate a walking fox with weight shift and correct leg joints; any rendering tool is fine. Render 24 frames and confirm each planted paw does not slide."

### GPT-6.3 Astra: Give persistent runs constraints the model can check itself
- **Do:** Use persistent reasoning where progress is self-checkable (refining a design, scheduling conflicts, testing each constraint). List the constraints and ask for a final check of each.
- **When:** With persistent reasoning, Responses API
- **Because:** A long run needs an internal measure of progress. It can use many tokens.
- **Before:** "Work on the rota for as long as you need."
- **After:** "Build the rota. Constraints: 1. max 40 h each 2. two seniors per shift 3. no back-to-back nights. Before finishing, list each constraint with pass or fail."

### GPT-6.3 Astra: Ask targeted, time-anchored questions about video
- **Do:** Ask for timestamps and specific events. For long videos, give a spoken or visual cue that narrows the search.
- **When:** With the `video_read` tool, Responses API
- **Before:** "What happens in this webinar?"
- **After:** "Find where the speaker announces the new price (listen for 'pricing'). Give the timestamp and the slide text shown then."

### GPT-6.3 Astra: Carry over the GPT-6.2 rules
- **Do:** Put reusable instructions in the first `developer` message, not in top-level `instructions`. Add new rules at the end of the conversation instead of editing earlier turns. Replace "be concise" with a description of the reader.
- **Before:** `instructions="<3,000-token policy>"`
- **After:** `input=[developer: "<3,000-token policy>", user: "Customer question"]`

## Moving a prompt to GPT-6.3 Astra

- From GPT-6.2 Astra: keep the prompt and effort level; remove Pro mode and Ultrafast.
- From GPT-5.x: replace effort `none` or `minimal` with `low`, remove sampling values, and prune style rules one at a time.
