# Universal principles

Last verified: 2026-12-22

Practices supported by the official pages of at least three providers. Start here, then open the provider's overview and the model file. Ratings for every provider are in the [matrix](02-cross-model-matrix.md); studies are in [research evidence](01-research-evidence.md).

"Language models" below means the text models of the providers cited in each entry. Midjourney follows different rules: see its [overview](midjourney/overview.md).

## Quick template

Adapt this to any current language model. For Claude and Gemini, move long documents to the top and keep the question last.

```text
Role: [one line, for tone and audience]
Goal: [the result you want and what it is for]
Context: [facts, audience, constraints]
Material: [clearly marked document or data]
Rules: [what to do, with if-then for exceptions]
Output: [format, length, fields]
If something is missing: [exact words to use]
Done when: [checks the answer must pass]
```

## Writing the request

### 1. State the task and the finished result
- **Practice:** Name the action, the deliverable, the limits and what counts as finished.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Gemini Notebook (NotebookLM), Grok, Mistral, Meta Muse Spark Open, Qwen, Copilot; app and API
- **Why it works:** Models fill gaps by guessing. Clear targets leave less to guess (inference).
- **Example:** Before: `Help with this contract.` After: `List every date and payment term in this contract as a table with the clause number.`
- **Evidence:** [ANT-04], [OAI-14], [GEM-22], [PPLX-24], [NLM-13], [XAI-03], [MIS-01], [MET-05], [QWN-03], [COP-01], T1, High

### 2. Say who it is for and why
- **Practice:** Add audience, purpose and the background a newcomer would need.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Gemini Notebook, Mistral, Qwen, Copilot; app and API
- **Why it works:** Purpose lets the model handle cases your rules did not cover.
- **Example:** Before: `Explain inflation.` After: `Explain inflation to shop owners setting next year's prices.`
- **Evidence:** [ANT-04], [OAI-01], [GEM-22], [PPLX-31], [NLM-09], [MIS-01], [QWN-03], [COP-01], T1, High

### 3. Use a role for tone and priorities, not for accuracy
- **Practice:** One line is enough. Supply facts separately.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Gemini Notebook, Mistral, Meta Muse Spark Open; app and API
- **Why it works:** Providers recommend roles for focus and style, but 162 tested roles did not improve factual answers.
- **Example:** Before: `You are the world's best doctor.` After: `You are a clinic nurse writing for patients. Use only the leaflet below.`
- **Evidence:** [ANT-04], [OAI-02], [GEM-22], [PPLX-01], [NLM-03], [MIS-01], [MET-05], T1, High; limit from [RES-09], T2

### 4. Mark off each part of the prompt
- **Practice:** Separate instructions, examples and data with tags, headings or rare symbols. Use one style per prompt.
- **Applies to:** Claude, GPT, Gemini, Mistral, Meta Muse Spark Open, Qwen; mainly API, also useful in apps
- **Why it works:** The model can tell your instructions from the material they apply to.
- **Example:** Before: `Summarize this email: Hi, please translate...` After: `Summarize the email. <email>Hi, please translate...</email>`
- **Evidence:** [ANT-04], [OAI-02], [GEM-22], [MIS-01], [MET-05], [QWN-03], T1, High

### 5. Show examples when format or judgment matters
- **Practice:** Give 3 to 5 varied examples in identical format. On OpenAI reasoning models, try without examples first.
- **Applies to:** Claude, Gemini, Mistral, Qwen, and OpenAI non-reasoning models; app and API
- **Why it works:** Examples show format, tone and allowed labels faster than description.
- **Example:** Before: `Tag the sentiment.` After: `"Arrived late" = negative. "It's a phone" = neutral. "Love it" = positive. Tag: "Works fine"`
- **Evidence:** [ANT-04], [OAI-14], [GEM-22], [MIS-01], [QWN-03], T1, High; supported by [RES-07], [RES-08], T2

### 6. Say what to do
- **Practice:** Turn prohibitions into instructions. Keep a "do not" only for real boundaries.
- **Applies to:** Claude, custom GPTs, Copilot, Midjourney; app and API
- **Why it works:** An action gives the model a target. In image prompts, naming an unwanted object can add it.
- **Example:** Before: `Don't be technical.` After: `Use words a 14-year-old knows.`
- **Evidence:** [ANT-04], [OAI-33], [COP-02], [MJ-05], T1, High

### 7. Write rules in a normal voice
- **Practice:** Replace capitals and "ALWAYS" with a condition and a reason.
- **Applies to:** Claude, GPT; app and API. Gemini gives no general advice.
- **Why it works:** Current models follow plain rules, and shouted ones get over-applied.
- **Example:** Before: `CRITICAL: ALWAYS search!` After: `Search when the answer depends on facts from this year.`
- **Evidence:** [ANT-04], [ANT-60], [OAI-08], T1, High. Two providers only; kept because both warn of harm

### 8. Remove contradictions, or rank the rules
- **Practice:** Read the whole prompt for conflicts. Where two rules can clash, say which wins.
- **Applies to:** GPT, Mistral, Meta Muse Spark Open; mainly API
- **Why it works:** Conflicts are resolved unpredictably, or by position.
- **Example:** Before: `Be complete. Keep it to one line.` After: `Keep it to one line. If a deadline exists, add a second line for it.`
- **Evidence:** [OAI-27], [MIS-01], [MET-05], T1, High

## Facts and long material

### 9. Allow "I don't know"
- **Practice:** Say what to write when the answer is missing, and that missing is an acceptable answer.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Meta Muse Spark Open; app and API
- **Why it works:** It gives the model an alternative to inventing an answer.
- **Example:** Before: `What was Q3 revenue?` After: `Give Q3 revenue from the report. If it is not stated, write "not in the report".`
- **Evidence:** [ANT-54], [OAI-08], [GEM-22], [PPLX-01], [MET-05], T1, High

### 10. Tie answers to the source
- **Practice:** Limit the answer to supplied material and ask for the supporting passage, found before the answer is written.
- **Applies to:** Claude, GPT-5.2 and later GPT-5 models; Gemini in agent prompts; app and API
- **Why it works:** Finding evidence first keeps the answer close to the text and easy to check.
- **Example:** Before: `Is the tenant liable?` After: `Copy the clauses about liability, then answer from those clauses only.`
- **Evidence:** [ANT-54], [OAI-10], [GEM-22], T1, High

### 11. Place long documents with care
- **Practice:** For Claude and Gemini, put documents first and the question last. Trim what is not needed. For Copilot, name the file last.
- **Applies to:** Claude, Gemini, Perplexity Agent API (for caching), Copilot; app and API
- **Why it works:** Anthropic measured up to 30% better answers. Older studies found the middle of long inputs is used least.
- **Example:** Before: `What changed? [80 pages]` After: `[80 pages] Based on the document above, what changed since version 1?`
- **Evidence:** [ANT-04], [GEM-22], [PPLX-09], [COP-02], T1, High; [RES-01], T2

### 12. Switch on search or tools for current facts and arithmetic
- **Practice:** Use web search for recent facts and code for calculations, and say when each should be used.
- **Applies to:** Claude, GPT, Gemini, Gemini Notebook, Grok, Meta Muse Spark Open; app and API
- **Why it works:** Training data stops at a date, and models are weak at counting.
- **Example:** Before: `What is the current rate?` After: `Search for the current rate, give the source and its date.`
- **Evidence:** [ANT-04], [OAI-19], [GEM-22], [NLM-18], [XAI-03], [MET-05], T1, High

## Reasoning and settings

### 13. Use the effort setting instead of "think step by step"
- **Practice:** Choose the lowest level that passes your test. Remove scripted reasoning from prompts for reasoning models.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Grok, Mistral, DeepSeek, Meta Muse, Qwen; API, and in apps that offer a selector
- **Why it works:** These models already reason before answering; the setting controls depth and cost.
- **Example:** Before: `Think step by step very carefully.` After: effort `high`, and only the task.
- **Evidence:** [ANT-41], [OAI-13], [OAI-14], [GEM-23], [PPLX-07], [XAI-02], [MIS-03], [DSK-02], [MET-04], [QWN-02], T1, High

### 14. Do not ask for the hidden reasoning
- **Practice:** Ask for a short justification, the evidence or the assumptions. Read the provider's thinking summary if you need more.
- **Applies to:** Claude 5 family (can refuse), GPT, Gemini, Grok; app and API
- **Why it works:** Raw reasoning is hidden or summarized, and the request can trigger a refusal on Claude.
- **Example:** Before: `Show all your thinking in <thinking> tags.` After: `Give the answer, then the two facts it depends on.`
- **Evidence:** [ANT-04], [OAI-13], [GEM-22], [GEM-23], [XAI-02], T1, High

### 15. Leave sampling settings alone
- **Practice:** Remove temperature, top_p and top_k from older prompts and code. Get consistency from a schema, examples and exact instructions. Exceptions: Mistral advises low values for exact tasks, Grok wants `temperature` 0.7 and `top_p` 0.95 sent explicitly, and Muse Spark Open uses 1.0 for both.
- **Applies to:** Claude, GPT-6 family, Gemini 3.6 and later, DeepSeek in thinking mode; API
- **Why it works:** These settings are rejected, ignored or discouraged. Even 0 never guaranteed identical answers.
- **Example:** Before: `temperature: 0`. After: no temperature, plus `Return exactly: {"label": "...", "reason": "..."}`.
- **Evidence:** [ANT-02], [ANT-45], [OAI-06], [GEM-22], [DSK-02], [PPLX-05], T1, High; exceptions [MIS-06], [XAI-03], [MET-07]

## Output

### 16. Use the schema feature for structured data
- **Practice:** Define fields in the provider's structured output feature, describe each field, and still validate.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Mistral, DeepSeek, Meta Muse, Qwen; API
- **Why it works:** The format is enforced instead of requested. Correct structure does not mean correct content.
- **Example:** Before: `Reply in JSON only!!` After: a schema with `invoice_number` and `total`, each with a description.
- **Evidence:** [ANT-48], [OAI-20], [GEM-40], [PPLX-12], [MIS-01], [DSK-04], [MET-09], [QWN-04], T1, High

### 17. Set length by structure
- **Practice:** Ask for a number of bullets, sentences or sections and say what must stay. Avoid "brief" and exact word counts.
- **Applies to:** Claude, GPT, Mistral, Perplexity; app and API
- **Why it works:** Models count units such as bullets better than words, and "brief" has no fixed meaning.
- **Example:** Before: `Keep it brief, 137 words.` After: `Three bullets, one sentence each. Keep every date.`
- **Evidence:** [ANT-56], [OAI-11], [MIS-01], [PPLX-01], T1, High

### 18. Ask only for the output you will use
- **Practice:** Request changes, not whole copies. Skip restating the question.
- **Applies to:** Mistral, GPT, any paid API (inference)
- **Why it works:** Output is the slow, expensive part. Do not shorten your *instructions* into broken grammar: a preprint found that raised cost and lowered accuracy.
- **Example:** Before: `Return the corrected chapter.` After: `Return only the corrected sentences, with paragraph numbers.`
- **Evidence:** [MIS-01], [OAI-11], T1, High; [RES-19], T3 preprint, Low

## Process

### 19. Give a check that can fail
- **Practice:** Supply tests, a rubric or a source to compare against. Avoid a vague "double-check your work". Leave self-checks out for Claude Opus 5.
- **Applies to:** Claude, GPT, Gemini; app and API
- **Why it works:** Models correct themselves poorly with no outside evidence.
- **Example:** Before: `Make sure it's right.` After: `Before you finish, confirm the column adds up to the stated total and list any mismatch.`
- **Evidence:** [ANT-04], [ANT-11], [OAI-01], [OAI-08], [GEM-20], T1, High; [RES-06], T2

### 20. For important decisions, get independent views first
- **Practice:** Ask two different models, or two fresh chats, without showing either the other's answer. Then compare where they disagree.
- **Applies to:** Any language model; app or API. Built into Copilot Researcher and Perplexity as Model Council.
- **Why it works:** Agents that see each other's answers drift toward agreement. Mixing different models helps more than repeating one.
- **Example:** Before: `Are you sure?` After: in a new chat, `Find the three weakest claims in this plan and say what evidence would settle each.`
- **Evidence:** [COP-06], [PPLX-32], T1, for the feature; [RES-17], [RES-18], T3 preprints, Low, for the benefit

### 21. Put stable text first, changing text last
- **Practice:** Order: tools, system prompt, documents, then the new question. Do not edit earlier turns or put a date at the top.
- **Applies to:** Claude, GPT, Gemini, Perplexity, Grok, Mistral, DeepSeek, Meta Muse, Qwen; API
- **Why it works:** Caching reuses an identical beginning at a much lower price. It saves money, not context space.
- **Example:** Before: `Today is 3 May. [rules]` After: `[rules]`, with the date in the user message.
- **Evidence:** [ANT-49], [OAI-12], [GEM-44], [PPLX-09], [XAI-03], [MIS-07], [DSK-06], [MET-08], [QWN-06], T1, High

### 22. Split work only where you need to look
- **Practice:** Break a task up when you want to check a middle step or when steps need different models. Otherwise give the whole task.
- **Applies to:** Claude, GPT, Gemini, Perplexity app, Mistral, Copilot
- **Why it works:** Current models handle many steps alone, but separate steps are easier to inspect. Gemini, Perplexity and Copilot recommend splitting more strongly than Claude or GPT.
- **Example:** Before: `Research, write and design the report.` After: `First, give me the outline and sources. Stop there for my approval.`
- **Evidence:** [ANT-04], [OAI-14], [GEM-22], [PPLX-24], [MIS-01], [COP-01], T1, High

### 23. Test on real cases, and again after each model change
- **Practice:** Keep 10 to 20 real inputs (editorial estimate) with the result you want. Change one thing at a time and rerun when the model changes.
- **Applies to:** Claude, GPT, Mistral; any repeated prompt
- **Why it works:** Advice changes between versions, and the best format for one model often fails to transfer.
- **Example:** Before: judging a prompt on one good answer. After: a table of 15 inputs, expected results and pass or fail.
- **Evidence:** [ANT-04], [OAI-08], [MIS-01], T1, High; [RES-02], T2

## Advice that no longer holds

| Old advice | Now |
|---|---|
| Temperature 0 to 0.4 for reliable answers | Rejected, ignored or discouraged by most current models (15) |
| "Think step by step" everywhere | Effort setting; the phrase helps mainly older or non-reasoning models (13) |
| Ask for `<thinking>` then `<answer>` | Can be refused by Claude 5 models (14) |
| Start the reply for the model | Error on Claude 4.6 and later; still supported by DeepSeek (beta) and offered by Mistral |
| "You are a world-class expert" for accuracy | No gain on facts (3) |
| Repeat key rules at the top and bottom | Documented for GPT-4.1 only among the pages opened [OAI-26] |
