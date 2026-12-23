# OpenAI GPT: general prompting and settings guide

Use for every GPT text model, together with the model's own file. Where they differ, the model's file wins. The ChatGPT app has its own section below.

## Contents

- Choosing and identifying the model
- Settings for all GPT models
- GPT writing rules: API
- ChatGPT app and custom GPTs

## Choosing and identifying the model

API default: GPT-6.3 Astra. Suggest GPT-6.2 Sol for everyday work at lower cost, and GPT-6 Luna for focused, high-volume tasks.

| Model ID | Reasoning effort | Notes |
|---|---|---|
| `gpt-6.3-astra` | `low` to `max`; persistent mode | Flagship |
| `gpt-6.2-astra`, `gpt-6.2-sol` | `low` to `max` | `none` returns an error |
| `gpt-6.1-sol` | `low` and up | Complex work at lower cost. Replace `none` with `low`. Tools need the Responses API |
| `gpt-6.1-terra` | `none` to `max` | Visual reasoning and writing. Tools need the Responses API |
| `gpt-6-astra` | `low` to `max` | Demanding coding and professional work |
| `gpt-6-sol` | includes `none` | Coding and agents. In Chat Completions, tools work only at `none` |
| `gpt-6-luna` | `none` to `max` | High volume. In Chat Completions, tools work only at `none` |
| `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna` | `none` to `max` | `gpt-5.6` means Sol |
| `gpt-5.5` | `none` to `xhigh` | For `gpt-5.5-pro`, leave effort at its default |
| `gpt-5.4`, `gpt-5.4-pro`, `gpt-5.4-mini`, `gpt-5.4-nano` | `none` to `xhigh` | Nano ends April 1, 2027; move to `gpt-6-luna` |
| `gpt-5.2`, `gpt-5.2-pro` | `none` to `xhigh` | |
| `gpt-5.1` | `none` to `high` | Ends April 1, 2027; move to `gpt-6.2-sol` |
| `gpt-5.3-codex` | `low` to `xhigh` | Ends April 1, 2027; move to `gpt-6.2-sol` |
| `gpt-4.1`, `gpt-4.1-mini`, `gpt-4o`, `gpt-4o-mini` | None: not reasoning models | End January 14, 2027; move to `gpt-6-luna` |
| `gpt-oss-120b`, `gpt-oss-20b` | `low`, `medium`, `high` | Open models |

Shut down: `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o1`, `o3`, `o4-mini` and Sora. Move `gpt-5`, `o3` prompts to `gpt-6.2-sol`; `gpt-5-pro` and `o3-pro` prompts to `gpt-6.2-sol` with `reasoning.mode: "pro"`.

## Settings for all GPT models

- **Effort:** always set it. The default differs by model and can be `none`.
- **Sampling:** remove `temperature`, `top_p`, `top_logprobs` and `logprobs` whenever effort is above `none`.
- **Length:** `text.verbosity` works on GPT-5.1 to GPT-5.6. On GPT-6 and later, control length in the prompt.
- **Output limit:** `max_output_tokens` includes reasoning. Leave at least 25,000 tokens.
- **JSON:** Structured Outputs, not JSON mode.

## GPT writing rules: API

### GPT: Describe the result and how to verify it
- **Do:** State the desired result, constraints, output format, how it will be checked, and which decisions the model may make alone. Do not script every step.
- **When:** Current reasoning models (GPT-5.5 to GPT-6.3); also useful in ChatGPT
- **Because:** Reasoning models do well with goals. Treat them as a senior colleague; treat GPT-4.1 as a junior who needs explicit steps.
- **Before:** "Read the report. Then summarize each section. Then compare. Then conclude."
- **After:** "Decide whether we should renew this supplier. Use the report only. Done means: a yes or no, three supporting figures with page numbers, and the main risk."

### GPT: Do not ask reasoning models to "think step by step"
- **Do:** Remove chain-of-thought phrases. Raise reasoning effort if depth is lacking.
- **When:** All models with reasoning effort above `none`. Exceptions: GPT-4.1, and effort `none` on GPT-5.4 and GPT-5.1, where a request to plan first helps
- **Because:** These models already reason internally.
- **Before:** "Think step by step and show all your reasoning. Is this contract void?"
- **After:** "Is this contract void? Give the answer, the deciding clause and the strongest counter-argument."

### GPT: Treat effort as a tuning knob, not the main fix
- **Do:** Fix the task definition, completion criteria and verification first. Then test effort on your own examples, including one level lower. Reserve the top levels for measured gains.
- **Because:** Higher effort can cause overthinking and extra searching, and costs more.
- **Before:** vague prompt, `effort: "xhigh"`
- **After:** "Done when all 14 fields are filled or marked missing." with `effort: "medium"`, compared with `low`

### GPT: Start with a lean prompt and prune with evals
- **Do:** State each rule once. When changing model, remove inherited rules one group at a time and rerun the same tasks.
- **When:** GPT-5.5 to GPT-6.3
- **Because:** Newer models follow instructions more literally, so redundant or conflicting rules cost quality and tokens.
- **Before:** "Be concise" in four places and two conflicting format rules
- **After:** "Answer in up to 120 words. Markdown table only when comparing three or more items."

### GPT: Replace emphasis with conditions
- **Do:** Keep "must", "always" and "never" for true invariants. Write other rules as "when X, do Y".
- **When:** All models, most of all GPT-4.1, GPT-5.5 and Realtime 2.1
- **Because:** Emphasis can make a model apply a rule too strictly or too broadly.
- **Before:** "You MUST ALWAYS ask for confirmation!!"
- **After:** "Ask for confirmation before sending, deleting or paying. Otherwise continue."

### GPT: Use the developer message, in a fixed order
- **Do:** Put your rules in a `developer` message: identity, instructions, examples, then context near the end. Put end-user text in `user`.
- **Because:** Developer messages rank above user messages, and the variable part stays at the end.
- **Before:** user: "You are a triage bot. Rules... Ticket: ..."
- **After:** developer: "# Identity ... # Instructions ... # Examples ..."; user: "Ticket: ..."

### GPT: Separate content with Markdown headings and XML tags
- **Do:** Use headings and lists for hierarchy, and XML tags with attributes for documents and examples.
- **Because:** Boundaries show which text is instruction and which is material.
- **Before:** "Summarize this and follow the policy: [text][policy]"
- **After:** "Summarize the memo under the policy. `<policy>...</policy> <memo date="2026-05-02">...</memo>`"

### GPT: Try zero-shot first, then add examples that match the rules
- **Do:** With reasoning models, add examples only when results fall short, and make sure they agree with the instructions. With GPT-4.1-type models, use a varied handful.
- **Because:** Reasoning models often do not need examples, and mismatched ones hurt.
- **Before:** five long examples that use a different date format from the rules
- **After:** "Dates as YYYY-MM-DD. Example: 'due 3 May 2026' becomes 2026-05-03."

### GPT: Use Structured Outputs instead of describing JSON
- **Do:** Supply a strict schema through the API, take the schema out of the prompt, name keys clearly, and describe the important ones. Handle refusals and incomplete responses in code.
- **When:** GPT-4o and later
- **Because:** The API enforces the schema; JSON mode guarantees only valid JSON.
- **Before:** "Return JSON with name, date and amount. ONLY JSON!!!"
- **After:** "Extract the invoice. Use null for anything not on the page." plus a strict schema

### GPT: Write tool descriptions a new colleague could follow
- **Do:** State purpose, parameter formats, what is returned, and when to use or avoid the tool. Use enums. Do not ask the model for values your code knows. Combine calls that always run together. Keep fewer than about 20 functions available at the start of a turn, and use tool search beyond that.
- **When:** GPT models with function calling
- **Because:** The description is what the model has to choose and fill the tool.
- **Before:** `search(q)`: "Searches."
- **After:** `find_invoice(number, status: open|paid|void)`: "Look up one invoice by exact number. Not for customer names. Returns amount, due date, status, or not_found."

### GPT: Order the prompt for caching
- **Do:** Put static instructions, examples and reference material first and changing data last. Keep tool definitions and order stable. Append to history, never rewrite it. For GPT-6.2 and later, put reusable instructions in the first `developer` message, not in `instructions`.
- **When:** GPT models. GPT-5.6 and later need at least 1,024 visible input tokens
- **Because:** Only an identical prefix is reused. Cached reads cost 0.1 times the input rate, or 0.05 times on GPT-6.3 Astra, 6.2 Astra, 6.2 Sol, 6.1 Sol and 6.1 Terra.
- **Before:** "Time: 14:02. User: Ana. <5,000-token handbook> Question..."
- **After:** "<5,000-token handbook> ... User: Ana. Time: 14:02. Question..."

### GPT: Set approval boundaries by reversibility
- **Do:** Let the model do reversible, in-scope work without asking. Require approval for external, destructive, costly or scope-expanding actions.
- **When:** GPT-5.4, 5.6, 6 and 6.2 families, agents
- **Because:** Repeated ask-first rules cause needless pauses, and GPT-6 Astra already leans toward asking.
- **Before:** "Check with me at each step."
- **After:** "Edit and test freely. Ask before deploying, emailing or deleting."

### GPT: Control length with a setting plus a specific target
- **Do:** Set `text.verbosity` where supported, then give a concrete length or a list of what to keep. Leave room for reasoning: reserve at least 25,000 tokens for reasoning and output when starting out.
- **When:** `verbosity` on GPT-5.1 to GPT-5.6; on GPT-6 and later, state the length in the prompt
- **Because:** `max_output_tokens` also counts reasoning, so a low limit can end a response with no visible text.
- **Before:** "Short answer." with `max_output_tokens: 500`
- **After:** `verbosity: "low"` and "Verdict, one figure, one caveat, up to 60 words."

### GPT: Constrain answers to supplied evidence and define "not found"
- **Do:** Say which sources may be used, how to cite them, and what to write when evidence is missing.
- **When:** GPT-4.1 to GPT-5.5
- **Because:** Missing evidence should not be reported as a factual "no". Models tend to guess unless told they may say "not found".
- **Before:** "Does the policy cover flood damage?"
- **After:** "Answer from the policy only and cite the clause. If it does not say, answer 'The policy does not state this' and name what to check."

### GPT: Do not depend on seeing the reasoning
- **Do:** Ask for conclusions, evidence and assumptions. If you need insight into the process, request a summary with the `summary` parameter.
- **When:** Hosted reasoning models. gpt-oss exposes its reasoning, which should not be shown to end users
- **Because:** The API does not return raw reasoning tokens.
- **Before:** "Print your full internal reasoning."
- **After:** "List the assumptions and evidence behind your answer."

## ChatGPT app and custom GPTs

In the app there are no API settings. Instant, Medium, High and Extra High use GPT-6 Sol on eligible paid plans, GPT-6 Pro uses GPT-6 Astra, and Free and Go use GPT-5.6 Luna. Plus has no Extra High or Pro in chat. Follow the GPT writing rules above on outcome, evidence and length as well.

### GPT: Change the thinking level in the picker, not in words
- **Do:** Select Medium, High or higher for hard questions. Do not rely on typing "think harder".
- **When:** GPT-6 and GPT-5.6 in ChatGPT, Plus and Pro
- **Because:** Instant does not escalate by itself on these plans, and wording does not change the level.
- **Before:** Instant with "Think really hard about this tax question."
- **After:** High with "Compare these two filing options for my case. Show the figures you used."

### GPT: Give a role, context, tone and marked-off material
- **Do:** Name the role or audience, be specific, set tone with adjectives, separate the text to process, show an example of the format, and refine in follow-ups.
- **When:** ChatGPT app, all models
- **Before:** "Improve this text."
- **After:** "You edit grant applications. Make the text between the lines clearer for non-scientists, formal tone, same length. --- [text] ---"

### GPT: Do not expect personality to set the tone of drafts
- **Do:** Use "Base style and tone" for chat manner. State the tone in the prompt for emails, code, posts or resumes.
- **When:** ChatGPT app
- **Because:** Drafted artifacts follow the request and its context, not the personality. Custom instructions and memories can override it.
- **Before:** Professional personality selected, prompt "Write to my landlord."
- **After:** "Write to my landlord. Firm, polite, formal. Up to 120 words."

### GPT: In custom GPTs, write trigger and instruction pairs
- **Do:** Split multi-step behavior into "when X, do Y" pairs. Phrase rules positively, name knowledge files and actions exactly, and say when to use each tool.
- **When:** Custom GPTs in ChatGPT
- **Before:** "Help users with HR and don't make things up."
- **After:** "When asked about leave, read 'Leave-2026.pdf' and answer with the section number. When it is not covered, refer the user to HR."

### GPT: Custom instructions in ChatGPT
- **Do:** Put lasting preferences (tone, length, how to address you, whether to give opinions) in Custom Instructions, and keep task details in the chat. Start a new chat after editing them.
- **When:** ChatGPT app, all plans
- **Because:** They are added to new conversations only; earlier chats keep the old text. There are two fields of up to 1,500 characters each.
- **Before:** "Be brief and use metric units" typed at the start of every chat
- **After:** the same line saved in Custom Instructions; the chat holds only the task
