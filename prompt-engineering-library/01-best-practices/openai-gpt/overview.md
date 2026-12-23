# OpenAI GPT: overview

Last verified: 2026-12-23

Practices here apply across current GPT models. Differences are in the model files. Source IDs resolve in the library's source list (`OAI-` prefix).

## Current models

Status comes from OpenAI's model catalog [OAI-04] and deprecations page [OAI-05]. "Reasoning effort" is shown where a page stated it.

| Model ID | Status | Reasoning effort | Own file |
|---|---|---|---|
| `gpt-6.3-astra` | Active, flagship | low to max; persistent mode [OAI-29] | [Yes](gpt-6.3-astra.md) |
| `gpt-6.2-astra` | Active | no `none` [OAI-36] | [Yes](gpt-6.2-astra.md) |
| `gpt-6.2-sol` | Active, main list | low to max [OAI-03] | [Yes](gpt-6.2-sol.md) |
| `gpt-6.1-terra` | Active, main list | none to max [OAI-03] | No: only settings are model-specific, see below |
| `gpt-6.1-sol` | Active | no `none` or `minimal` [OAI-13] | No: same reason |
| `gpt-6-astra` | Active | low to max [OAI-37] | [Yes](gpt-6-astra.md) |
| `gpt-6-sol` | Active | supports `none` [OAI-07] | No: same reason |
| `gpt-6-luna` | Active, main list | none to max [OAI-03] | No: same reason |
| `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna` | Active | none to max [OAI-11] | [Yes, one family guide](gpt-5.6.md) |
| `gpt-5.5` | Active | none to xhigh [OAI-08] | [Yes](gpt-5.5.md) |
| `gpt-5.5-pro` | Active | not verified | No: the GPT-5.5 guide has no Pro section |
| `gpt-5.4`, `gpt-5.4-pro` | Active | none to xhigh [OAI-09] | [Yes](gpt-5.4.md) |
| `gpt-5.4-mini` | Active | see file | [Yes](gpt-5.4-mini.md) |
| `gpt-5.2`, `gpt-5.2-pro` | Active | none to xhigh [OAI-10] | [Yes](gpt-5.2.md) |
| `gpt-5.4-nano` | Deprecated, ends 2027-04-01 | see file | [Yes](gpt-5.4-nano.md) |
| `gpt-5.3-codex` | Deprecated, ends 2027-04-01 | low to xhigh [OAI-39] | [Yes](gpt-5.3-codex.md) |
| `gpt-5.1` | Deprecated, ends 2027-04-01 | includes `none` [OAI-24] | [Yes](gpt-5.1.md) |
| `gpt-4.1`, `gpt-4.1-mini` | Deprecated, ends 2027-01-14 | none (not a reasoning model) | [Yes](gpt-4.1.md) |
| `gpt-4o`, `gpt-4o-mini` | Deprecated, ends 2027-01-14 | not a reasoning model | No: retiring, no current guide found |
| `gpt-oss-120b`, `gpt-oss-20b` | Active, open weight | low, medium, high [OAI-28] [OAI-32] [OAI-51] | [Yes](gpt-oss.md) |
| `gpt-image-2.6-sunburst`, `gpt-image-2.6-flare` | Active | `complexity` setting [OAI-17] | [Yes](gpt-image-2.6.md) |
| `gpt-image-2.5-sunburst`, `gpt-image-2.5-flare` | Active | not verified | No: current image guide covers 2.6 |
| `gpt-live-1.2`, `gpt-live-1.1` | Active | none in guide | [Yes](gpt-live.md) |
| `gpt-realtime-2.1`, `gpt-realtime-2.1-mini`, `gpt-realtime-1.5` | Active | minimal to xhigh (not 1.5) [OAI-15] | [Yes](gpt-realtime-2.1.md) |
| `gpt-transcribe` | Active | none | [Yes](gpt-transcribe.md) |
| `gpt-live-transcribe`, `gpt-realtime-whisper`, `gpt-realtime-translate`, `gpt-audio-1.5` | Active | not verified | No: no specific prompting guidance opened |
| `gpt-6.2-cyber`, `gpt-6-cyber`, `gpt-5.6-cyber`, `gpt-rosalind-research` | Active, specialized; Rosalind is for approved organizations | not verified | No: specialized use, not researched |
| `text-embedding-3-large`, `text-embedding-3-small`, `text-embedding-ada-002`, `omni-moderation-latest` | Active | none | No: not prompted |
| `chat-latest` | ChatGPT's Instant model, not recommended for API | not verified | No: no guide found |

Also deprecated but still callable: `gpt-image-2`, `gpt-live-1`, `gpt-realtime-2`, `gpt-realtime`, `gpt-realtime-mini`, `gpt-audio`, `gpt-audio-mini`, the `gpt-4o` transcription and speech models, `tts-1`, `tts-1-hd`, `whisper-1`, and the two `gpt-daybreak` aliases [OAI-04].

Shut down, so prompts for them must move: `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o1`, `o3`, `o4-mini` and their variants, and Sora video [OAI-04] [OAI-05].

### Settings for the GPT-6 and 6.1 models without their own file
OpenAI offers the five GPT-6 prompt samples as a starting point for the whole family but describes behavior only for Astra [OAI-07]. Start from [gpt-6-astra.md](gpt-6-astra.md) and test. Model-specific facts:

| Model | Role | Tool calling |
|---|---|---|
| `gpt-6.1-sol` | Complex work at lower cost; from `none`, use `low` | Responses API only |
| `gpt-6.1-terra` | Visual reasoning and writing; compare with GPT-5.6 Terra at equal effort | Responses API only |
| `gpt-6-sol` | Complex coding and agentic workflows [OAI-04] | Chat Completions only at effort `none` |
| `gpt-6-luna` | Focused, high-volume tasks | Chat Completions only at effort `none` |

All from [OAI-07] unless marked. `gpt-6.1-terra` and `gpt-6-luna` have a 1.05M context window and 128K maximum output [OAI-03]. For all of them, remove `temperature`, `top_p` and `top_logprobs` unless effort is `none` [OAI-07].

## Provider-wide practices: API

### 1. Describe the result and how to verify it
- **Practice:** State the desired result, constraints, output format, how it will be checked, and which decisions the model may make alone. Do not script every step.
- **Applies to:** Current reasoning models (GPT-5.5 to GPT-6.3), API; the principle also suits ChatGPT (inference)
- **Why it works:** Reasoning models do well with goals. OpenAI compares them to a senior colleague and GPT models such as GPT-4.1 to a junior who needs explicit steps.
- **Example:**
  - Before: "Read the report. Then summarize each section. Then compare. Then conclude."
  - After: "Decide whether we should renew this supplier. Use the report only. Done means: a yes or no, three supporting figures with page numbers, and the main risk."
- **Evidence:** [OAI-02] [OAI-08] [OAI-13], T1, High

### 2. Do not ask reasoning models to "think step by step"
- **Practice:** Remove chain-of-thought phrases. Raise reasoning effort if depth is lacking.
- **Applies to:** All models with reasoning effort above `none`, API. Exceptions: GPT-4.1, and effort `none` on GPT-5.4 and GPT-5.1, where OpenAI recommends prompting for planning.
- **Why it works:** These models already reason internally.
- **Example:**
  - Before: "Think step by step and show all your reasoning. Is this contract void?"
  - After: "Is this contract void? Give the answer, the deciding clause and the strongest counter-argument."
- **Evidence:** [OAI-14] [OAI-09] [OAI-24] [OAI-26], T1, High

### 3. Treat effort as a tuning knob, not the main fix
- **Practice:** Fix the task definition, completion criteria and verification first. Then test effort on your own examples, including one level lower. Reserve the top levels for measured gains.
- **Applies to:** GPT-5.4 and later, API
- **Why it works:** Higher effort can cause overthinking and extra searching, and costs more.
- **Example:**
  - Before: vague prompt, `effort: "xhigh"`
  - After: "Done when all 14 fields are filled or marked missing." with `effort: "medium"`, compared with `low`
- **Evidence:** [OAI-13] [OAI-08] [OAI-09] [OAI-11], T1, High

### 4. Start with a lean prompt and prune with evals
- **Practice:** State each rule once. When changing model, remove inherited rules one group at a time and rerun the same tasks.
- **Applies to:** GPT-5.5 to GPT-6.3, API
- **Why it works:** Newer models follow instructions more literally, so redundant or conflicting rules cost quality and tokens.
- **Example:**
  - Before: "Be concise" in four places and two conflicting format rules
  - After: "Answer in up to 120 words. Markdown table only when comparing three or more items."
- **Evidence:** [OAI-01] [OAI-08] [OAI-11], T1, High

### 5. Replace emphasis with conditions
- **Practice:** Keep "must", "always" and "never" for true invariants. Write other rules as "when X, do Y".
- **Applies to:** GPT-4.1, GPT-5.5, Realtime 2.1, API; likely all literal instruction followers (inference)
- **Why it works:** Emphasis can make a model apply a rule too strictly or too broadly.
- **Example:**
  - Before: "You MUST ALWAYS ask for confirmation!!"
  - After: "Ask for confirmation before sending, deleting or paying. Otherwise continue."
- **Evidence:** [OAI-08] [OAI-15] [OAI-27], T1, High

### 6. Use the developer message, in a fixed order
- **Practice:** Put your rules in a `developer` message: identity, instructions, examples, then context near the end. Put end-user text in `user`.
- **Applies to:** GPT models, API
- **Why it works:** Developer messages rank above user messages, and the variable part stays at the end.
- **Example:**
  - Before: user: "You are a triage bot. Rules... Ticket: ..."
  - After: developer: "# Identity ... # Instructions ... # Examples ..."; user: "Ticket: ..."
- **Evidence:** [OAI-02], T1, High

### 7. Separate content with Markdown headings and XML tags
- **Practice:** Use headings and lists for hierarchy, and XML tags with attributes for documents and examples.
- **Applies to:** GPT models, API
- **Why it works:** Boundaries show which text is instruction and which is material.
- **Example:**
  - Before: "Summarize this and follow the policy: [text][policy]"
  - After: "Summarize the memo under the policy. `<policy>...</policy> <memo date="2026-05-02">...</memo>`"
- **Evidence:** [OAI-02] [OAI-14] [OAI-27], T1, High

### 8. Try zero-shot first, then add examples that match the rules
- **Practice:** With reasoning models, add examples only when results fall short, and make sure they agree with the instructions. With GPT-4.1-type models, use a varied handful.
- **Applies to:** All GPT models, API
- **Why it works:** Reasoning models often do not need examples, and mismatched ones hurt.
- **Example:**
  - Before: five long examples that use a different date format from the rules
  - After: "Dates as YYYY-MM-DD. Example: 'due 3 May 2026' becomes 2026-05-03."
- **Evidence:** [OAI-14] [OAI-02] [OAI-11], T1, High

### 9. Use Structured Outputs instead of describing JSON
- **Practice:** Supply a strict schema through the API, take the schema out of the prompt, name keys clearly, and describe the important ones. Handle refusals and incomplete responses in code.
- **Applies to:** GPT-4o and later, API
- **Why it works:** The API enforces the schema; JSON mode guarantees only valid JSON.
- **Example:**
  - Before: "Return JSON with name, date and amount. ONLY JSON!!!"
  - After: "Extract the invoice. Use null for anything not on the page." plus a strict schema
- **Evidence:** [OAI-20] [OAI-08], T1, High

### 10. Write tool descriptions a new colleague could follow
- **Practice:** State purpose, parameter formats, what is returned, and when to use or avoid the tool. Use enums. Do not ask the model for values your code knows. Combine calls that always run together. Keep fewer than about 20 functions available at the start of a turn, and use tool search beyond that.
- **Applies to:** GPT models with function calling, API
- **Why it works:** The description is what the model has to choose and fill the tool.
- **Example:**
  - Before: `search(q)`: "Searches."
  - After: `find_invoice(number, status: open|paid|void)`: "Look up one invoice by exact number. Not for customer names. Returns amount, due date, status, or not_found."
- **Evidence:** [OAI-19], T1, High

### 11. Order the prompt for caching
- **Practice:** Put static instructions, examples and reference material first and changing data last. Keep tool definitions and order stable. Append to history, never rewrite it. For GPT-6.2 and later, put reusable instructions in the first `developer` message, not in `instructions`.
- **Applies to:** GPT models, API. GPT-5.6 and later need at least 1,024 visible input tokens.
- **Why it works:** Only an identical prefix is reused. Cached reads cost 0.1 times the input rate, or 0.05 times on GPT-6.3 Astra, 6.2 Astra, 6.2 Sol, 6.1 Sol and 6.1 Terra.
- **Example:**
  - Before: "Time: 14:02. User: Ana. <5,000-token handbook> Question..."
  - After: "<5,000-token handbook> ... User: Ana. Time: 14:02. Question..."
- **Evidence:** [OAI-12] [OAI-06], T1, High. Changing model, tools, effort, verbosity or output format breaks the cache; use a `configuration_update` item to change effort on GPT-6 and later.

### 12. Set approval boundaries by reversibility
- **Practice:** Let the model do reversible, in-scope work without asking. Require approval for external, destructive, costly or scope-expanding actions.
- **Applies to:** GPT-5.4, 5.6, 6 and 6.2 families, agents, API
- **Why it works:** Repeated ask-first rules cause needless pauses, and GPT-6 Astra already leans toward asking.
- **Example:**
  - Before: "Check with me at each step."
  - After: "Edit and test freely. Ask before deploying, emailing or deleting."
- **Evidence:** [OAI-07] [OAI-06] [OAI-09] [OAI-11], T1, High

### 13. Control length with a setting plus a specific target
- **Practice:** Set `text.verbosity` where supported, then give a concrete length or a list of what to keep. Leave room for reasoning: reserve at least 25,000 tokens for reasoning and output when starting out.
- **Applies to:** GPT-5.1 to GPT-5.6 for `verbosity` (the API specification lists no model limits [OAI-52], but the GPT-6.2 and 6.3 guides do not mention it, so test on GPT-6 and later), API; token reserve for all reasoning models
- **Why it works:** `max_output_tokens` also counts reasoning, so a low limit can end a response with no visible text.
- **Example:**
  - Before: "Short answer." with `max_output_tokens: 500`
  - After: `verbosity: "low"` and "Verdict, one figure, one caveat, up to 60 words."
- **Evidence:** [OAI-08] [OAI-11] [OAI-13] [OAI-34], T1, High

### 14. Constrain answers to supplied evidence and define "not found"
- **Practice:** Say which sources may be used, how to cite them, and what to write when evidence is missing.
- **Applies to:** GPT-4.1 to GPT-5.5, API
- **Why it works:** Missing evidence should not be reported as a factual "no". OpenAI's research says standard training rewards guessing over admitting uncertainty; it does not test prompts.
- **Example:**
  - Before: "Does the policy cover flood damage?"
  - After: "Answer from the policy only and cite the clause. If it does not say, answer 'The policy does not state this' and name what to check."
- **Evidence:** [OAI-08] [OAI-10] [OAI-26] [OAI-40], T1, High

### 15. Pin snapshots, version prompts in code, and test
- **Practice:** Pin a dated snapshot in production where one exists. Keep prompts in the code base with tests, and roll changes out in stages.
- **Applies to:** GPT models, API
- **Why it works:** Behavior differs between versions, and output is not deterministic.
- **Example:**
  - Before: prompt edited live in a dashboard
  - After: prompt in `prompts/refund.py`, 30 test cases, released behind a flag
- **Evidence:** [OAI-02], T1, High. The hosted prompt objects, Evals platform and prompt optimizer shut down on 2026-11-30; OpenAI points to prompts in code and to Promptfoo [OAI-05].

### 16. Do not depend on seeing the reasoning
- **Practice:** Ask for conclusions, evidence and assumptions. If you need insight into the process, request a summary with the `summary` parameter.
- **Applies to:** Hosted reasoning models, API. gpt-oss exposes its reasoning, which should not be shown to end users.
- **Why it works:** The API does not return raw reasoning tokens.
- **Example:**
  - Before: "Print your full internal reasoning."
  - After: "List the assumptions and evidence behind your answer."
- **Evidence:** [OAI-13] [OAI-28], T1, High

## Provider-wide practices: ChatGPT app

The ChatGPT guide [OAI-22] is generic, addressed to Enterprise users, and undated ("updated over 4 months ago"). Prefer the API guides for current model behavior.

Models and levels [OAI-21]: Instant, Medium, High and Extra High use GPT-6 Sol for eligible paid plans. GPT-6 Pro uses GPT-6 Astra. Free and Go default to GPT-5.6 Luna. Plus has no Extra High or Pro in chat.

### 17. Change the thinking level in the picker, not in words
- **Practice:** Select Medium, High or higher for hard questions. Do not rely on typing "think harder".
- **Applies to:** GPT-6 and GPT-5.6 in ChatGPT, Plus and Pro
- **Why it works:** Instant does not escalate by itself on these plans, and wording does not change the level.
- **Example:**
  - Before: Instant with "Think really hard about this tax question."
  - After: High with "Compare these two filing options for my case. Show the figures you used."
- **Evidence:** [OAI-21], T1, High

### 18. Give a role, context, tone and marked-off material
- **Practice:** Name the role or audience, be specific, set tone with adjectives, separate the text to process, show an example of the format, and refine in follow-ups.
- **Applies to:** ChatGPT app, all models
- **Why it works:** It narrows the range of acceptable answers (inference).
- **Example:**
  - Before: "Improve this text."
  - After: "You edit grant applications. Make the text between the lines clearer for non-scientists, formal tone, same length. --- [text] ---"
- **Evidence:** [OAI-22], T1, High

### 19. Do not expect personality to set the tone of drafts
- **Practice:** Use "Base style and tone" for chat manner. State the tone in the prompt for emails, code, posts or resumes.
- **Applies to:** ChatGPT app
- **Why it works:** Drafted artifacts follow the request and its context, not the personality. Custom instructions and memories can override it.
- **Example:**
  - Before: Professional personality selected, prompt "Write to my landlord."
  - After: "Write to my landlord. Firm, polite, formal. Up to 120 words."
- **Evidence:** [OAI-23], T1, High

### 20. In custom GPTs, write trigger and instruction pairs
- **Practice:** Split multi-step behavior into "when X, do Y" pairs. Phrase rules positively, name knowledge files and actions exactly, and say when to use each tool.
- **Applies to:** Custom GPTs in ChatGPT
- **Why it works:** Small conditional steps are less likely to be merged or skipped (inference).
- **Example:**
  - Before: "Help users with HR and don't make things up."
  - After: "When asked about leave, read 'Leave-2026.pdf' and answer with the section number. When it is not covered, refer the user to HR."
- **Evidence:** [OAI-33], T1, High

### Custom instructions in ChatGPT
- **Practice:** Put lasting preferences (tone, length, how to address you, whether to give opinions) in Custom Instructions, and keep task details in the chat. Start a new chat after editing them.
- **Applies to:** ChatGPT on web, iOS and Android, all plans. Not available through the API
- **Why it works:** They are added to new conversations only; earlier chats keep the old text. There are two fields of up to 1,500 characters each.
- **Example:**
  - Before: "Be brief and use metric units" typed at the start of every chat
  - After: the same line saved in Custom Instructions; the chat holds only the task
- **Evidence:** [OAI-42], T1, High. The copy read has no date and still mentions plugins, so menu names may have changed.

## Documentation index
- Latest model guide (tabs per model): https://developers.openai.com/api/docs/guides/latest-model
- Prompt engineering: https://developers.openai.com/api/docs/guides/prompt-engineering
- Models, full catalog, deprecations: https://developers.openai.com/api/docs/models , https://developers.openai.com/api/docs/models/all , https://developers.openai.com/api/docs/deprecations
- Reasoning and prompt caching: https://developers.openai.com/api/docs/guides/reasoning , https://developers.openai.com/api/docs/guides/prompt-caching
- Function calling and Structured Outputs: https://developers.openai.com/api/docs/guides/function-calling , https://developers.openai.com/api/docs/guides/structured-outputs
- Voice: https://developers.openai.com/api/docs/guides/voice-prompting , https://developers.openai.com/api/docs/guides/live-prompting
- Images: https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide
- ChatGPT help: https://help.openai.com

## Conflicts found
1. **Step-by-step prompting.** The ChatGPT help page recommends it [OAI-22]; the reasoning guide advises against it for reasoning models [OAI-14]. Resolution: follow the reasoning guide, except for GPT-4.1 and effort `none`.
2. **Emphasis.** The custom GPT page suggests emphasizing critical parts [OAI-33]; model guides advise restraint with absolutes [OAI-08] [OAI-27]. Resolution: follow the model guides.
3. **Default effort.** OpenAI's API specification confirms the default can be `none` even though the schema shows `medium` [OAI-52]. The reasoning guide says `medium` when omitted [OAI-13]; GPT-5.4 and GPT-5.2 default to `none` [OAI-09] [OAI-10]. Resolution: set effort explicitly.
4. **Old examples in the reasoning best-practices page.** It still discusses o1, o3 and GPT-4o [OAI-14], now shut down or retiring [OAI-05]. Its general advice is used here because newer guides agree with it.
5. **Realtime naming.** The guide's table lists 2.1 while its text says `gpt-realtime-2` [OAI-15].
6. **Context position.** GPT-4.1 guidance repeats instructions after long context [OAI-26]; caching guidance puts static content first [OAI-12]. These fit together: keep the instructions first and add a one-line reminder at the end.
