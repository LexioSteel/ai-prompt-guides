# Claude Opus 4.8: prompting and settings guide

Use when the target is Claude Opus 4.8 (`claude-opus-4-8`): long agentic work, knowledge work, vision and memory tasks. Opus 5.6 is newer and cheaper. Combine with `claude-general.md`.

## Opus 4.8 settings

- **Effort:** `low` to `max`, default `high`. Use `xhigh` for coding and agents, and at least `high` for hard reasoning.
- **Thinking:** off unless you set `thinking: {type: "adaptive"}`.
- **Remove, because they return an error:** `budget_tokens`, a prefilled reply, sampling values.
- **Allowed:** forced `tool_choice`.
- **`max_tokens`:** start at 64,000 at `xhigh` or `max`.
- **Images for computer use:** up to 2576 px; 1080p balances quality and cost.
- **Context:** 1M tokens in, 128K out.

## Opus 4.8 writing rules

### Opus 4.8: Raise effort rather than prompt around shallow work
- **Do:** Use xhigh for coding and agents and at least high for hard reasoning. If you must stay at low, add one line saying the task needs multistep reasoning.
- **Because:** It respects effort strictly and under-thinks at low.
- **Before:** "(effort: low) Think harder."
- **After:** "(effort: xhigh) Find the race condition in this queue."

### Opus 4.8: State scope explicitly
- **Do:** Say which items an instruction covers.
- **Because:** It reads literally and will not extend an instruction from one item to the rest.
- **Before:** "Format the first section like this."
- **After:** "Apply this format to every section."

### Opus 4.8: Explain when to use tools
- **Do:** Describe why, when and how to use a tool if it is underused, or raise effort.
- **Because:** It prefers reasoning to calling tools.
- **Before:** "You have web search."
- **After:** "Search the web for any price or version number before quoting it."

### Opus 4.8: Encourage delegation where useful
- **Do:** Say when to spawn several subagents in one turn and when to work directly.
- **Because:** It spawns few by default.
- **Before:** "(no guidance)"
- **After:** "Reading more than five files? Start one subagent per folder in the same turn. Otherwise do it yourself."

### Opus 4.8: Steer thinking frequency
- **Do:** If it thinks too often under a large system prompt, say thinking is for multistep problems only; measure the effect.
- **When:** Adaptive thinking on
- **Because:** Its thinking trigger is steerable by prompt.
- **Before:** "(no rule)"
- **After:** "Reason first only for multistep problems; otherwise answer directly."

### Opus 4.8: Remove forced status scaffolding
- **Do:** Delete rules such as summarizing every few tool calls; if needed, describe good updates with an example.
- **Because:** It already gives regular updates.
- **Before:** "After every 3 calls, summarize."
- **After:** "(removed) Updates should be one line: finding, next step."

### Opus 4.8: Specify tone if you need warmth
- **Do:** Ask for the voice you want, such as acknowledging the user's point first.
- **Because:** Its default is direct and opinionated with little validation.
- **Before:** "Be nice."
- **After:** "Use a friendly tone and acknowledge my idea before critiquing it."

### Opus 4.8: Replace its house style with a spec
- **Do:** Give palette, type and layout, or ask for about four distinct directions to choose from before building.
- **When:** Frontend and slides
- **Because:** It defaults to cream backgrounds, serif type and terracotta accents; do-not rules only shift it to another fixed palette.
- **Before:** "Don't use cream."
- **After:** "Use #0F172A on white, a geometric sans and 4px corners. Or: propose four directions and wait for my pick."

### Opus 4.8: Separate finding from filtering in review
- **Do:** Ask for every issue with confidence and severity, then filter; if single-pass, define the threshold concretely.
- **When:** Code review
- **Because:** It obeys report-only-important rules faithfully, so real problems go unreported.
- **Before:** "Only flag important issues."
- **After:** "Flag anything that could cause wrong behavior, a failing test or a misleading result; skip pure style."

### Opus 4.8: Front-load interactive coding tasks
- **Do:** Put task, intent and constraints in the first turn and reduce later interactions.
- **When:** Interactive coding
- **Because:** It reasons more after each user turn, so drip-fed specs cost more and can perform worse.
- **Before:** "Add login. (later) Use OAuth. (later) No new deps."
- **After:** "Add OAuth login with no new dependencies. Done means the auth tests pass."

## Opus 4.8: what tends to go wrong

- Shallow thinking at `low`; too little use of tools and subagents; very literal reading.
- Cream backgrounds and serif type in any design left unspecified.

## Moving a prompt to Opus 4.8

- From Opus 4.7: existing prompts work unchanged.
