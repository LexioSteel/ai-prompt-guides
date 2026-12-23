# GPT-6.2 Sol (`gpt-6.2-sol`)

Last verified: 2026-12-23

Status: active, on the main models list [OAI-03].

## Model purpose
Everyday work, coding and agents [OAI-04]; complex work at lower cost than Astra [OAI-06].

## Context window
1,050,000 tokens total; 922,000 maximum input; 128,000 maximum output; knowledge cutoff 2026-06-01 [OAI-48].

## Reasoning or effort controls
OpenAI names `low` and `medium` for this model [OAI-06]. Its general list also has `high`, `xhigh` and `max`, but says support varies by model [OAI-13]. **All five work on Sol:** Artificial Analysis ran each one through OpenAI's API [COM-03] (Community exception, Low). Start at `medium`; replace `none` or `minimal` with `low` [OAI-06]. `none` returns HTTP 400 [OAI-13].

| Effort | Quality index | Output tokens | Time to first answer token |
|---|---|---|---|
| `low` | 36 | 8,100 | 1.7 s |
| `medium` | 48 | 16,800 | 3 s |
| `high` | 51 | 23,900 | 12 s |
| `xhigh` | 52 | 27,900 | 41 s |
| `max` | 54 | 45,400 | 95 s |

Read the token column as relative cost. `medium` is the best value: `max` adds 6 points for 2.7 times the tokens. [COM-03] (Community exception, Low)

## Parameters (supported / unsupported)
Same as [gpt-6.2-astra.md](gpt-6.2-astra.md): omit `temperature`, `top_p`, `top_logprobs` and `logprobs`; no Flex processing [OAI-06].

## Output-format control
See practice 3 in [gpt-6.2-astra.md](gpt-6.2-astra.md) [OAI-06].

## Tool use
Tool calling requires the Responses API [OAI-06].

## Practices
OpenAI publishes one prompting section for the GPT-6.2 family. It says the examples reflect behavior seen in both models, although its headings name Astra [OAI-06]. All six practices in [gpt-6.2-astra.md](gpt-6.2-astra.md) therefore apply; none is documented as Sol-only.

## Known failure modes
As for GPT-6.2 Astra; no Sol-specific ones are documented [OAI-06].

## Changes from the previous version
It is the recommended replacement for `gpt-5`, `o3`, `gpt-5.1` and `gpt-5.3-codex`, and, with `reasoning.mode: pro`, for `gpt-5-pro` and `o3-pro` [OAI-05]. Prompts from models that accepted effort `none` need `low` instead [OAI-06].
