# GPT-6.3 Astra (`gpt-6.3-astra`)

Last verified: 2026-12-23

Status: active flagship [OAI-03] [OAI-04]. API ID only; the ChatGPT article opened for this library does not list GPT-6.3 [OAI-21]. Practices shared across GPT models are in [overview.md](overview.md).

## Model purpose
Flagship for coding, visual design and professional work [OAI-01].

## Context window
1,050,000 tokens total; 922,000 maximum input; 128,000 maximum output. Knowledge cutoff 2026-05-18. Above 272K input tokens, higher long-context rates apply [OAI-29].

## Reasoning or effort controls
- Fixed `reasoning.effort`: `low`, `medium`, `high`, `xhigh`, `max`. `none` is not listed [OAI-29]. The default is `medium` for text requests without tools [OAI-13].
- In Chat Completions, `max` can return HTTP 400; use `xhigh` there [OAI-13].
- Persistent reasoning (beta): one task for up to 24 hours. Set `reasoning.experimental.persistent.deadline` to `"24h"`, include the hosted `clock` tool, and leave effort unset [OAI-18].
- Persistent reasoning cannot be combined with a fixed effort, the Conversations API, `truncation`, or multi-agent [OAI-18].

## Parameters (supported / unsupported)
- Unsupported: `reasoning.mode: "pro"` (remove it) and `service_tier: "ultrafast"` (use `"fast"` or omit it) [OAI-01].
- In the Agents API, change the tier in the same request as the model, or the update fails [OAI-01].
- `temperature` and `top_p`: the GPT-6.3 guide does not mention them [OAI-01]. The GPT-6.2 guide says to omit both, and the GPT-6.3 guide says 6.2 settings carry over [OAI-06] [OAI-01]. Treat them as unsupported (inference). OpenAI's API specification adds that when reasoning is active the API can **reject** a custom `temperature` or `top_p` [OAI-52], so expect an error, not silence. OpenAI's GPT-6 guide says to remove both whenever effort is not `none` [OAI-07], and 6.3 always reasons. **Confirmed in use:** a developer tool sending `temperature=0.2` to `gpt-6.3-astra` was refused by its client library; it ran with 1 [COM-04] (Community exception, Low). Leave both out.
- `text.verbosity`: the API specification accepts `low`, `medium` (default) and `high` with no model limits listed [OAI-52]; the 6.3 guide does not mention it [OAI-01]. Test before relying on it.
- Input: text, image, audio. Output: text [OAI-29].

## Output-format control
Structured Outputs is supported [OAI-29]. State only the formats your application depends on; remove other broad formatting rules (practice 1) [OAI-01].

## Tool use
Responses API tools: web search, file search, image generation, code interpreter, hosted shell, apply patch, skills, computer use, MCP, video understanding, tool search [OAI-29].

## Practices

### 1. Prune inherited instructions one at a time
- **Practice:** Start from the existing prompt and remove broad rules on formatting, coding style and front-end design one by one. Keep conventions, design requirements and formats the application depends on. Retest on the same tasks at production reasoning settings after each removal.
- **Applies to:** `gpt-6.3-astra`, API
- **Why it works:** One-at-a-time removal shows which instruction still earns its place (inference).
- **Example:**
  - Before: 40 lines of style rules carried over from an older model
  - After: "Follow the lint config in the repo. Return a unified diff." (each deleted rule tested on the same 20 tasks)
- **Evidence:** [OAI-01], T1, High

### 2. Ask it to weigh challenges on their merits
- **Practice:** Say that when a user disagrees, it should keep its position if the reasoning holds, investigate if unsure, and name and fix the specific error if it was wrong.
- **Applies to:** `gpt-6.3-astra`, API
- **Why it works:** A user's suggestion can add information or miss something, so neither automatic agreement nor refusal is right.
- **Example:**
  - Before: "Be helpful and accept corrections."
  - After: "If I push back, re-check the evidence. Tell me plainly whether you were wrong, and where, or why your answer stands."
- **Evidence:** [OAI-01], T1, High

### 3. Define verification and blocker behavior for unattended work
- **Practice:** State how the result will be verified, leave the approach open, require a check-in before substituting a different result, and ask it to finish unaffected parts when something is blocked, then report what was not done and why.
- **Applies to:** `gpt-6.3-astra`, agents, API
- **Why it works:** It separates freedom of method from freedom to change the goal (inference).
- **Example:**
  - Before: "Migrate the database scripts."
  - After: "Migrate all 12 scripts. Success: each runs on the test database. Change approach freely if one fails. Do not swap the target database without asking. If a script is blocked, finish the others and list what is missing."
- **Evidence:** [OAI-01], T1, High

### 4. Specify the cadence and content of progress updates
- **Practice:** Give a frequency, ask for an upfront plan, and ask it to flag key findings and direction changes. Allow silence when nothing has changed. OpenAI's sample uses roughly one brief update every 60 seconds.
- **Applies to:** `gpt-6.3-astra` in interfaces that show progress, API
- **Why it works:** Users can step in before work goes the wrong way.
- **Example:**
  - Before: "Keep me updated."
  - After: "Start with a 3-line plan. Then about once a minute, at a natural break, tell me what you found or changed. Skip it if nothing changed."
- **Evidence:** [OAI-01], T1, High

### 5. Name the audience when turning notes into a message
- **Practice:** State who will read it and why. Tell it to use background to write well but leave out internal deliberation and anything the reader would not expect.
- **Applies to:** `gpt-6.3-astra`, API
- **Why it works:** It separates context for the writer from content for the reader.
- **Example:**
  - Before: "Turn these incident notes into an email."
  - After: "Write to customers affected by the outage. They need to know which features are down and when we will update them. Leave out our debugging steps."
- **Evidence:** [OAI-01], T1, High

### 6. Describe motion for code-driven animation, and have frames checked
- **Practice:** Describe how things should move. Present tools such as WebGL or Blender as options, not requirements. If it can render, have it compare frames, for example that a planted foot stays planted.
- **Applies to:** `gpt-6.3-astra`, animation in code, API
- **Why it works:** Motion errors appear only between frames, so a single still does not reveal them (inference).
- **Example:**
  - Before: "Animate a walking fox in WebGL."
  - After: "Animate a walking fox with weight shift and correct leg joints; any rendering tool is fine. Render 24 frames and confirm each planted paw does not slide."
- **Evidence:** [OAI-01], T1, High

### 7. Give persistent runs constraints the model can check itself
- **Practice:** Use persistent reasoning where progress is self-checkable (refining a design, scheduling conflicts, testing each constraint). List the constraints and ask for a final check of each.
- **Applies to:** `gpt-6.3-astra` with persistent reasoning, Responses API
- **Why it works:** A long run needs an internal measure of progress. Compare its quality and token use against a fixed effort before scaling.
- **Example:**
  - Before: "Work on the rota for as long as you need."
  - After: "Build the rota. Constraints: 1. max 40 h each 2. two seniors per shift 3. no back-to-back nights. Before finishing, list each constraint with pass or fail."
- **Evidence:** [OAI-18], T1, High

### 8. Ask targeted, time-anchored questions about video
- **Practice:** Ask for timestamps and specific events. For long videos, give a spoken or visual cue that narrows the search.
- **Applies to:** `gpt-6.3-astra` with the `video_read` tool, Responses API
- **Why it works:** The model inspects segments on demand, and every segment it reads is billed, so a narrower search costs less (inference).
- **Example:**
  - Before: "What happens in this webinar?"
  - After: "Find where the speaker announces the new price (listen for 'pricing'). Give the timestamp and the slide text shown then."
- **Evidence:** [OAI-41], T1, High

## Known failure modes
The prompting guide names no behavioral failure modes [OAI-01]. Documented operational ones:
- `reasoning_deadline_exceeded` when a persistent run passes its deadline; tool wait and queue time count toward it. Renew with a `configuration_update` item, not by resending top-level settings [OAI-18].
- Agents API update failure when `ultrafast` is left in place [OAI-01].

## Changes from the previous version
Compared with GPT-6.2 Astra [OAI-01]:
- Added: persistent reasoning, native audio understanding, video understanding.
- Removed: Pro mode and Ultrafast.
- Most other settings, tools and effort levels can stay the same. Change the model ID and run evals before moving production traffic.
