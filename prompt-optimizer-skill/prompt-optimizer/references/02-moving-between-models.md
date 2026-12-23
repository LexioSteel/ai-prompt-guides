# Moving a prompt between models

Use this file when a prompt was written for one model and will run on another, or when it shows habits of another model. Then apply the target model's own file.

## What to change, by target

### Moving a prompt to Claude
- Remove `temperature`, `top_p`, `top_k` and `budget_tokens`; use effort.
- Remove "write out your reasoning" and `<thinking>` instructions. Claude 5 models can refuse them.
- Remove a prefilled reply. Claude 4.6 and later return an error; use structured outputs or "Begin directly with the result".
- Put long documents first and the question last. Wrap parts in XML tags.
- Add 3 to 5 examples when format or judgment matters.
- Replace a forced tool call with a plain instruction to use the tool, on models that reject forcing.

### Moving a prompt to GPT
- Describe the result, the constraints and how to verify it. Remove step-by-step scripts and "think step by step", except for GPT-4.1 and for effort `none`.
- Try without examples first. Keep only those that show a required format.
- Remove `temperature`, `top_p` and `top_logprobs` whenever reasoning is on.
- Put rules in the `developer` message and the task in the `user` message.
- Take JSON schemas out of the prose and use Structured Outputs.

### Moving a prompt to Gemini
- Use one marking style, either tags or Markdown headings, and never both.
- Put role, constraints and format first, then documents, then the question.
- Remove `temperature`, `top_p`, `top_k` and `thinking_budget`; set `thinking_level`.
- Remove low output caps. Thinking counts toward them.
- Give each instruction its own step or prompt when the task has several parts.
- Declare tools. Never describe a tool call as raw JSON text.

### Moving a prompt to Perplexity
- Put lasting rules in `instructions` and a search-friendly question in `input`.
- Move domains, dates and location from the prose into search filters.
- Ask for citation markers, never for full URLs.
- Choose depth with the `effort` level.

### Moving a prompt to Grok
- Set `temperature` 0.7 and `top_p` 0.95, and set the reasoning effort on every request.
- State task, constraints and format in plain terms.

### Moving a prompt to Mistral
- Open with role and task. Use worded scales instead of numeric ratings, and supply counts instead of asking for them.
- Set temperature low for classification and math, except on Mistral 5 Flash and Nano, which use 1.0.

### Moving a prompt to DeepSeek
- Remove temperature while thinking is on; choose `low`, `high` or `max`.
- Start without examples. State the result and how it will be judged.
- In JSON mode, include the word "json" and a sample object.

### Moving a prompt to Meta Muse
- Put rules that must hold right after the role, numbered by priority.
- Define the exact value to return when evidence is missing.

### Moving a prompt to Qwen
- State goal, audience, style and format explicitly, separated by markers such as `###`.
- Use `enable_thinking` instead of "think step by step".

### Moving a prompt to Microsoft Copilot
- State goal, context, source and expectations, and name the source file last.
- Replace "don't" with if-then rules. Leave out API settings.

### Moving a prompt to NotebookLM
- Assume answers come from the uploaded sources. Name them in the question.
- Set format, length and language with the controls, and keep the text for content.

### Moving a prompt to Midjourney or another image model
- Describe the picture, not the task. Drop roles, politeness and reasoning requests.
- In Midjourney, put exclusions in `--no`. Elsewhere, describe the scene as it should look.

## What each provider accepts

"Leave out" means the setting is rejected, ignored or harmful on current models of that provider.

| Provider | Examples in the prompt | "Think step by step" | Temperature | Started reply (prefill) | Structured output |
|---|---|---|---|---|---|
| Claude | 3 to 5 | Replace with effort | Leave out | Leave out, returns an error | `output_config.format` |
| GPT | None at first, few if needed | Remove, except GPT-4.1 or effort `none` | Leave out when reasoning is on | Leave out | Structured Outputs |
| Gemini | A few, identical format | Replace with `thinking_level`; add steps only if the first answer falls short | Leave out | Leave out; ending the prompt with the opening of the format works | Schema plus the task in words |
| Perplexity Agent API | Follow the underlying model | Replace with `effort` | Leave out | Leave out | `json_schema`, also described in the prompt |
| Grok | Only if format fails | Replace with reasoning effort | 0.7 | Leave out | Describe the format exactly |
| Mistral | Yes, as text or past turns | Replace with `reasoning_effort` on reasoning models | 0 to low for exact tasks; 1.0 on Mistral 5 | Available on Mistral 5 Flash and Nano | Schema, required fields only |
| DeepSeek | None at first; one object in JSON mode | Replace with thinking level | Only with thinking off | Works, beta | JSON mode or strict tools |
| Meta Muse | Only if format fails | Replace with effort | 1.0 on Muse Spark Open; otherwise leave out | Leave out | `json_schema`, not recursive |
| Qwen | Yes | Only with thinking off | Leave out | Leave out | JSON Schema mode |
| Copilot | One, if style matters | Leave out | No such control | No such control | Describe the format |

## What each provider wants first and last

| Provider | Order of the prompt |
|---|---|
| Claude | Role in the system prompt; long documents; instructions; question last |
| GPT | Developer message: identity, instructions, examples, context. User message: the task |
| GPT-4.1 | Instructions before long material and a one-line reminder after it |
| Gemini | Role, constraints and format; documents; question last |
| Perplexity | Rules in `instructions`; stable documents in an earlier message; question in the latest message |
| Meta Muse | Role; objective; ranked rules; scope; steps; output; stopping condition |
| Copilot | Goal and format first; named source last |
| Others | Stable content first, the changing question last |
