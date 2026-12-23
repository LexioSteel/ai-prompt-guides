# Gemini 4 Neon: prompting and settings guide

Use when the target is Gemini 4 Neon (`gemini-4-neon`): complex software work, dense analysis and science while someone waits for the answer. Combine with `gemini-general.md`.

## Gemini 4 Neon settings

- **`thinking_level`:** `low` for quick chat, `medium` for interactive coding, `high` (default) for most work, `xhigh` only where `high` falls short. `minimal` returns an error.
- **Remove:** `temperature`, `top_p`, `top_k`, explicit caching.
- **Output limit:** 65,536 tokens per request, or more with `background: true`.
- **JSON:** structured outputs, also together with tools. Declare tools; never describe them as raw JSON.
- **Timeout:** allow at least 15 minutes for hard prompts.

## Gemini 4 Neon writing rules

### Gemini 4 Neon: Keep high as the default and reserve xhigh
- **Do:** Start with `high`. Try `xhigh` only on cases that `high` fails, and `medium` where the user is waiting.
- **Because:** `high` is the balanced setting; `xhigh` adds delay and cost.
- **Before:** `xhigh` for `Rename this function across the repo.`
- **After:** `medium` for the rename; `xhigh` for `Find why these two services deadlock under load. High-effort attempts did not reproduce it.`

### Gemini 4 Neon: Save tokens with the level, not the cap
- **Do:** Delete old caps such as 8,192, or raise them to 65,536. For long multi-step outputs, use background mode with 131,072 or 262,144.
- **Because:** The cap covers thinking and answer together, so a low one cuts the answer.
- **Before:** `max_output_tokens: 8192`, `thinking_level: high`
- **After:** cap omitted, `thinking_level: medium`, prompt adds `Show only the changed lines.`

### Gemini 4 Neon: Escalate to Carbon when Neon stalls
- **Do:** If Neon fails at `high` or `xhigh`, hand the same problem to Carbon with what was already tried.
- **Because:** Carbon spends more thinking per turn and is meant for the hardest cases.
- **Before:** Third retry on Neon with `Try harder.`
- **After:** To Carbon: `Find the root cause. Already ruled out: connection pool size, clock drift. Logs and failing test below.`

## Moving a prompt to Gemini 4 Neon

- From Carbon: the default is `high` instead of `medium`.
- From 3.8 Flash and earlier: the default rises from `medium` to `high`; remove explicit caching and sampling values.
