# Universal rules for language-model prompts

These rules suit any current language model: Claude, GPT, Gemini, Perplexity, Grok, Mistral, DeepSeek, Meta Muse, Qwen, Copilot and NotebookLM. A rule in the target model's own file or its provider's general file replaces the matching rule here. Image, video, music and voice models follow their own files instead.

## Contents

- Template
- Writing the request
- Facts and long material
- Reasoning and settings
- Output
- Process
- Old habits to remove from prompts

## Template

Use only the lines the task needs. For Claude and Gemini, move long material to the top and keep the request last.

```text
Role: [one line, for tone and audience]
Goal: [the result wanted and what it is for]
Context: [facts, audience, constraints]
Material: [clearly marked document or data]
Rules: [what to do, with if-then for exceptions]
Output: [format, length, fields]
If something is missing: [exact words to use]
Done when: [checks the answer must pass]
```

## Writing the request

### State the task and the finished result
- **Do:** Name the action, the deliverable, the limits and what counts as finished.
- **Before:** `Help with this contract.`
- **After:** `List every date and payment term in this contract as a table with the clause number.`

### Say who it is for and why
- **Do:** Add the audience, the purpose and the background a newcomer would need. Purpose lets the model handle cases the rules did not cover.
- **Before:** `Explain inflation.`
- **After:** `Explain inflation to shop owners setting next year's prices.`

### Use a role for tone and priorities, not for accuracy
- **Do:** One line is enough. Supply the facts separately. "World-class expert" does not make answers more correct.
- **Before:** `You are the world's best doctor.`
- **After:** `You are a clinic nurse writing for patients. Use only the leaflet below.`

### Mark off each part of the prompt
- **Do:** Separate instructions, examples and data with tags or headings. Use one style throughout.
- **Before:** `Summarize this email: Hi, please translate...`
- **After:** `Summarize the email. <email>Hi, please translate...</email>`

### Show examples when format or judgment matters
- **Do:** Give 3 to 5 varied examples in identical format, best one first, covering every label. For OpenAI reasoning models and DeepSeek, start without examples and add one or two only if the format comes out wrong.
- **Before:** `Tag the sentiment.`
- **After:** `"Arrived late" = negative. "It's a phone" = neutral. "Love it" = positive. Tag: "Works fine"`

### Say what to do
- **Do:** Turn prohibitions into instructions. Keep "do not" for real boundaries.
- **Before:** `Don't be technical.`
- **After:** `Use words a 14-year-old knows.`

### Write rules in a normal voice
- **Do:** Replace capitals, "CRITICAL" and "ALWAYS" with a condition and, where useful, a reason. Current models over-apply shouted rules.
- **Before:** `CRITICAL: ALWAYS search!`
- **After:** `Search when the answer depends on facts from this year.`

### Remove contradictions, or rank the rules
- **Do:** Read the whole prompt for conflicts. Where two rules can clash, say which wins.
- **Before:** `Be complete. Keep it to one line.`
- **After:** `Keep it to one line. If a deadline exists, add a second line for it.`

### Keep instructions in normal grammar
- **Do:** Shorten a prompt by removing repeated or useless content, not by dropping articles and verbs. Telegraphic instructions lower quality and can make answers longer.
- **Before:** `sum rpt, bullets, no fluff, 5 max`
- **After:** `Summarize the report in at most five bullets.`

## Facts and long material

### Say what to write when the answer is missing
- **Do:** Give the exact wording, and make clear that "missing" is an acceptable answer.
- **Before:** `What was Q3 revenue?`
- **After:** `Give Q3 revenue from the report. If it is not stated, write "not in the report".`

### Tie answers to the source
- **Do:** For answers based on a document, limit the model to that document and have it find the supporting passage before it answers.
- **Before:** `Is the tenant liable?`
- **After:** `Copy the clauses about liability, then answer from those clauses only.`

### Place long documents with care
- **Do:** Trim what is not needed. Put documents first and the question last, with a phrase that ties them together. Keep key content away from the middle of a long input. In Copilot, name the source file last.
- **Before:** `What changed? [80 pages]`
- **After:** `[80 pages] Based on the document above, what changed since version 1?`

### Use search and code where the model is weak
- **Do:** When the tools are available, ask for a search on recent facts and for code on arithmetic and counting, and say when each applies.
- **Before:** `What is the current rate?`
- **After:** `Search for the current rate. Give the source and its date.`

## Reasoning and settings

### Set the effort level instead of writing "think step by step"
- **Do:** Remove scripted reasoning for models that reason by themselves, and recommend an effort or thinking level. Keep step-by-step wording only for non-reasoning models or when thinking is switched off.
- **Before:** `Think step by step very carefully.`
- **After:** effort `high`, and only the task.

### Do not ask for hidden reasoning
- **Do:** Ask for a short justification, the evidence or the assumptions. Claude 5 models can refuse a request to write out their thinking.
- **Before:** `Show all your thinking in <thinking> tags.`
- **After:** `Give the answer, then the two facts it depends on.`

### Leave sampling settings out
- **Do:** Remove temperature, top_p and top_k. Get consistency from a schema, examples and exact instructions; get variety by asking for several distinct options. Exceptions are in the files for Grok, Mistral and DeepSeek.
- **Before:** `temperature: 0`
- **After:** no temperature, plus `Return exactly one label: billing, bug or other.`

## Output

### Use the schema feature for structured data
- **Do:** For JSON through an API, define the fields in the provider's structured output feature and describe each one. Do not rely on "JSON only". The receiving code should still check the values.
- **Before:** `Reply in JSON only!!`
- **After:** a schema with `invoice_number` and `total`, each with a description.

### Set length by structure
- **Do:** Ask for a number of bullets, sentences or sections, and say what must stay. Avoid "brief" and exact word counts.
- **Before:** `Keep it brief, 137 words.`
- **After:** `Three bullets, one sentence each. Keep every date.`

### Ask only for output that will be used
- **Do:** Request the changes, not a whole copy, and skip restating the question.
- **Before:** `Return the corrected chapter.`
- **After:** `Return only the corrected sentences, with paragraph numbers.`

## Process

### Give a check that can fail
- **Do:** Name a test, a rubric or a source to compare against. A vague "double-check your work" does little. Leave self-checks out for Claude Opus 5, which verifies by itself.
- **Before:** `Make sure it's right.`
- **After:** `Before you finish, confirm the column adds up to the stated total and list any mismatch.`

### Put stable text first in repeated API prompts
- **Do:** Order: tools, system prompt, documents, then the new question. Keep dates, names and IDs at the end, so the unchanged beginning can be cached at a lower price.
- **Before:** `Today is 3 May. [rules]`
- **After:** `[rules]`, with the date in the user message.

### Split work only where someone needs to look
- **Do:** Break a task up when a middle step must be checked or approved. Otherwise give the whole task at once. Gemini, Perplexity and Copilot benefit from splitting more than Claude or GPT.
- **Before:** `Research, write and design the report.`
- **After:** `First, give me the outline and sources. Stop there for my approval.`

### Make grading prompts strict and fair
- **Do:** When the prompt asks a model to judge or compare answers, use yes/no checks or a defined scale, ask for the evidence before the score, and tell the user to run each comparison twice with the order swapped.
- **Before:** `Rate these two answers from 1 to 10.`
- **After:** `For each answer: does it state the deadline? Does it cite a clause? Quote the evidence, then answer yes or no.`

### Ask for independent views on important decisions
- **Do:** Have separate chats or different models answer without seeing each other, then compare. Asking the same chat "are you sure?" mostly invites agreement.
- **Before:** `Are you sure?`
- **After:** in a new chat, `Find the three weakest claims in this plan and say what evidence would settle each.`

## Old habits to remove from prompts

| Found in the prompt | Replace with |
|---|---|
| Temperature 0 to 0.4 for reliable answers | No sampling values; a schema, examples or exact rules |
| "Think step by step" | The effort or thinking setting |
| `<thinking>` followed by `<answer>` | The answer plus a short justification |
| A reply already started for the model | A schema, or "Begin directly with the result" |
| "You are a world-class expert" | A plain role with an audience |
| The same rule repeated in several places | One clear statement |
| Offers of tips or threats | Nothing |
