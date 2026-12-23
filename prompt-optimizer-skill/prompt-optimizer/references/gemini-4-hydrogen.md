# Gemini 4 Hydrogen: prompting and settings guide

Use when the target is Gemini 4 Hydrogen (`gemini-4-hydrogen`): everyday coding, web apps and document work. Suggest Gemini Helium for new work. Combine with `gemini-general.md`.

## Gemini 4 Hydrogen settings

- **`thinking_level`:** `low`, `medium`, `high` (default), `xhigh`. `minimal` returns an error.
- **Remove:** `temperature`, `top_p`, `top_k`, explicit caching, and low output limits.
- **Output limit:** 65,536 tokens per request, or more with `background: true`.
- **JSON:** structured outputs, also together with tools.

## Gemini 4 Hydrogen writing rules

### Gemini 4 Hydrogen: Do not use xhigh on simple prompts
- **Do:** Start with `high` and reserve `xhigh` for hard, multi-step problems.
- **Because:** `xhigh` can overthink simple prompts and adds delay and tokens.
- **Before:** `xhigh` with `Fix the typo in the header.`
- **After:** `low` with the same prompt; `xhigh` only for `Find the race condition in this scheduler.`

### Gemini 4 Hydrogen: Declare tools natively
- **Do:** Do not ask for tool calls as raw JSON text. Declare the function, or use structured outputs.
- **Because:** Undeclared calls can produce `MALFORMED_FUNCTION_CALL`.
- **Before:** `Return {"action":"lookup","id":...} to look up an order.`
- **After:** Declare `lookup_order(id)`; prompt: `Look up the order before answering status questions.`
