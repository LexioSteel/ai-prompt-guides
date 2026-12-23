# Gemini 4 Carbon: prompting and settings guide

Use when the target is Gemini 4 Carbon (`gemini-4-carbon`): Google's strongest reasoning model, for runs of several hours, deep research, proofs and security audits. Also use it for prompts written for Gemini 4 Argon. Combine with `gemini-general.md`.

## Gemini 4 Carbon settings

- **`thinking_level`:** `low` for sorting and extraction, `medium` (default) for most tasks, `high` for root-cause debugging, security, formal math and architecture. No `xhigh`.
- **Remove:** `temperature`, `top_p`, `top_k`, `thinking_budget`, explicit caching.
- **Output limit:** at least 32,768. A single request gives 32,768 tokens without streaming and 65,536 with it; more needs `background: true`.
- **JSON:** structured outputs, also together with tools.
- **Timeout:** allow at least 15 minutes, or use background mode. Join all `model_output` steps of a long answer.

## Gemini 4 Carbon writing rules

### Gemini 4 Carbon: Agree on intent before a long run
- **Do:** State a measurable goal, ask Carbon to raise questions about edge cases and success criteria, and have it confirm its tool access. Then let it run the whole plan, pausing only before irreversible steps.
- **Before:** `Speed up our checkout service.`
- **After:** `Goal: p95 checkout latency under 300 ms with all tests passing. First ask me anything unclear about scope and confirm you can run the load test. Then carry out the full plan. Ask before deleting data or deploying.`

### Gemini 4 Carbon: Give it a way to check its own work
- **Do:** Point it at tests, logs or screenshots. Have it write a repeatable check, record a baseline and iterate until the check passes. If nothing is measurable, ask it to build a test first.
- **Before:** `Fix the accessibility issues.`
- **After:** `Write a script that scans every page and counts violations. Save the starting count. Fix one group of related issues at a time and rerun the script after each. Stop at zero.`

### Gemini 4 Carbon: Show references instead of describing taste
- **Do:** Attach one or two visual references, or have the model write a short design file with fonts, colors and layout rules before it builds.
- **Before:** `Make the dashboard look modern.`
- **After:** `Match the spacing and type scale in the attached screenshot. First write DESIGN.md with fonts, palette and grid rules, then build the page from it.`

### Gemini 4 Carbon: Use Carbon as lead and auditor, cheaper models as workers
- **Do:** Keep Carbon at `medium` or `high` for architecture, interfaces and review. Delegate independent slices to Gemini Helium.
- **When:** `gemini-4-carbon` as orchestrator
- **Before:** `Port all 40 modules.`
- **After:** `Define the shared interfaces, then assign each module to a worker with its tests. Review every result against the interfaces before merging.`

### Gemini 4 Carbon: Turn a finished session into better instructions
- **Do:** After a long run, ask where it stalled and have it propose changes to `AGENTS.md` or a reusable skill. Review them before adopting.
- **When:** Antigravity and coding agents
- **Before:** Start the next task with the same instructions
- **After:** `Review this session. List the three points where you lost time and propose one line for AGENTS.md that would prevent each.`

### Gemini 4 Carbon: Use background mode for long outputs, and define scope by content
- **Do:** For proofs or very long files, set `background: true` and 131,072 or 262,144 output tokens. List the required sections instead of a word count.
- **Because:** A single request stops at 65,536 tokens or less. Length targets are not followed in this mode, so list the content wanted.
- **Before:** `Write a 100,000-word manual.`
- **After:** `Write a manual covering these 24 topics. For each: purpose, setup, one worked example, three common errors.`

## Moving a prompt to Gemini 4 Carbon

- From Argon: change the ID, and raise output limits and timeouts.
- From Gemini 3 and earlier: also remove explicit caching and sampling values.
