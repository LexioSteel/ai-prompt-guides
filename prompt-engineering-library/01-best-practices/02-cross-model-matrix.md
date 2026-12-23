# Cross-model matrix

Last verified: 2026-12-23

What each provider's official pages say about 24 techniques. Ratings come from provider documentation only; academic findings are in [01-research-evidence.md](01-research-evidence.md).

- **recommended**: the provider advises it
- **neutral**: supported or conditional, without general advice for or against
- **avoid**: the provider advises against it, or current models reject or ignore it
- **undocumented**: no guidance found in the pages opened, as of 2026-12-22. It does not mean the technique fails. For Midjourney and NotebookLM it often means "does not apply".

Ratings describe the newest models. Exceptions for older ones are in the notes below.

## Biggest differences when you move a prompt

| If you are moving... | Change this |
|---|---|
| from any older prompt to Claude, GPT, Gemini or Grok | Remove `temperature: 0`. Claude and GPT-6 models reject or restrict it, Gemini ignores it, and Grok wants 0.7. Mistral still advises low values, except for Mistral 5 |
| from Claude to GPT reasoning models | Try without examples first; Claude's pages advise 3 to 5 from the start |
| from any model to Claude | Remove "write out your reasoning": Claude 5 models can refuse it |
| from DeepSeek or Mistral to Claude | Remove the prefilled reply: Claude 4.6 and later return an error |
| from Claude or Gemini to Copilot | Name files and sources last, where Microsoft says emphasis falls |
| from Claude to Meta's Muse Spark Open | Move must-hold rules to the start of the system prompt |
| from any language model to Midjourney | Describe the picture, not the task; put exclusions in `--no` |

## Primary providers

| Technique | Claude | GPT | Gemini | Perplexity | NotebookLM | Midjourney |
|---|---|---|---|---|---|---|
| Explicit direct instructions | **recommended** [ANT-04] | **recommended** [OAI-14] | **recommended** [GEM-22] | **recommended** [PPLX-24] | **recommended** [NLM-13] | **recommended** [MJ-05] |
| Give context or purpose | **recommended** [ANT-04] | **recommended** [OAI-01] | **recommended** [GEM-22] | **recommended** [PPLX-31] | **recommended** [NLM-09] | undocumented |
| Role or persona | **recommended** [ANT-04] | **recommended** [OAI-02] | **recommended** [GEM-22] | **recommended** [PPLX-01] | **recommended** [NLM-03] | undocumented |
| XML tags or delimiters | **recommended** [ANT-04] | **recommended** [OAI-02] | **recommended** [GEM-22] | undocumented | undocumented | undocumented |
| Markdown structure in prompt | neutral [ANT-04] | **recommended** [OAI-02] | **recommended** [GEM-22] | undocumented | undocumented | undocumented |
| Few-shot examples | **recommended** [ANT-04] | neutral [OAI-14] | **recommended** [GEM-22] | undocumented | undocumented | undocumented |
| Manual "think step by step" | neutral [ANT-04] | **avoid** [OAI-14] | neutral [GEM-42] | undocumented | undocumented | undocumented |
| Asking for visible reasoning | **avoid** [ANT-04] | neutral [OAI-13] | neutral [GEM-22] | undocumented | undocumented | undocumented |
| Reasoning or effort setting | **recommended** [ANT-41] | **recommended** [OAI-13] | **recommended** [GEM-23] | **recommended** [PPLX-07] | undocumented | neutral [MJ-01] |
| Low temperature for determinism | **avoid** [ANT-45] | **avoid** [OAI-06] | **avoid** [GEM-22] | neutral [PPLX-05] | undocumented | undocumented |
| Sampling parameter tuning | **avoid** [ANT-02] | **avoid** [OAI-06] | **avoid** [GEM-22] | neutral [PPLX-05] | undocumented | neutral [MJ-25] |
| Critical instructions first | undocumented | **recommended** [OAI-02] | **recommended** [GEM-22] | undocumented | undocumented | undocumented |
| Query after long context | **recommended** [ANT-04] | neutral [OAI-26] | **recommended** [GEM-22] | **recommended** [PPLX-09] | undocumented | undocumented |
| Quote-grounding before answering | **recommended** [ANT-54] | **recommended** [OAI-10] | neutral [GEM-22] | undocumented | undocumented | undocumented |
| Permission to say "I don't know" | **recommended** [ANT-54] | **recommended** [OAI-08] | **recommended** [GEM-22] | **recommended** [PPLX-01] | undocumented | undocumented |
| Positive rather than negative instructions | **recommended** [ANT-04] | **recommended** [OAI-33] | neutral [GEM-22] | undocumented | undocumented | **recommended** [MJ-05] |
| Emphatic wording (MUST, CRITICAL) | **avoid** [ANT-04] | **avoid** [OAI-08] | neutral [GEM-31] | undocumented | undocumented | undocumented |
| Structured output or schema feature | **recommended** [ANT-48] | **recommended** [OAI-20] | **recommended** [GEM-40] | **recommended** [PPLX-12] | neutral [NLM-03] | undocumented |
| Response prefilling | **avoid** [ANT-04] | undocumented | neutral [GEM-22] | undocumented | undocumented | undocumented |
| Tool-use guidance in prompt | **recommended** [ANT-04] | **recommended** [OAI-19] | **recommended** [GEM-22] | neutral [PPLX-01] | **recommended** [NLM-18] | undocumented |
| Self-verification step | **recommended** [ANT-04] | **recommended** [OAI-08] | **recommended** [GEM-20] | undocumented | undocumented | neutral [MJ-21] |
| Prompt chaining | neutral [ANT-04] | neutral [OAI-14] | **recommended** [GEM-22] | **recommended** [PPLX-24] | neutral [NLM-06] | neutral [MJ-21] |
| Prompt caching layout | **recommended** [ANT-49] | **recommended** [OAI-12] | **recommended** [GEM-44] | **recommended** [PPLX-09] | undocumented | undocumented |
| Stop or length criteria | **recommended** [ANT-56] | **recommended** [OAI-08] | neutral [GEM-22] | **recommended** [PPLX-01] | **recommended** [NLM-03] | neutral [MJ-05] |

## Secondary providers

| Technique | Grok | Mistral | DeepSeek | Meta | Qwen | Copilot |
|---|---|---|---|---|---|---|
| Explicit direct instructions | **recommended** [XAI-03] | **recommended** [MIS-01] | undocumented | **recommended** [MET-05] | **recommended** [QWN-03] | **recommended** [COP-01] |
| Give context or purpose | undocumented | **recommended** [MIS-01] | undocumented | undocumented | **recommended** [QWN-03] | **recommended** [COP-01] |
| Role or persona | undocumented | **recommended** [MIS-01] | undocumented | **recommended** [MET-05] | neutral [QWN-03] | undocumented |
| XML tags or delimiters | undocumented | **recommended** [MIS-01] | undocumented | undocumented | **recommended** [QWN-03] | undocumented |
| Markdown structure in prompt | undocumented | **recommended** [MIS-01] | undocumented | **recommended** [MET-05] | **recommended** [QWN-03] | undocumented |
| Few-shot examples | undocumented | **recommended** [MIS-01] | neutral [DSK-04] | undocumented | **recommended** [QWN-03] | neutral [COP-02] |
| Manual "think step by step" | undocumented | neutral [MIS-01] | undocumented | undocumented | neutral [QWN-03] | undocumented |
| Asking for visible reasoning | neutral [XAI-02] | undocumented | neutral [DSK-02] | neutral [MET-04] | neutral [QWN-02] | undocumented |
| Reasoning or effort setting | **recommended** [XAI-03] | **recommended** [MIS-03] | **recommended** [DSK-02] | **recommended** [MET-04] | **recommended** [QWN-02] | neutral [COP-05] |
| Low temperature for determinism | **avoid** [XAI-03] | **recommended** [MIS-06] | neutral [DSK-03] | neutral [MET-07] | undocumented | undocumented |
| Sampling parameter tuning | **avoid** [XAI-03] | **recommended** [MIS-06] | neutral [DSK-02] | neutral [MET-07] | undocumented | undocumented |
| Critical instructions first | undocumented | undocumented | undocumented | **recommended** [MET-05] | undocumented | neutral [COP-02] |
| Query after long context | undocumented | undocumented | neutral [DSK-06] | undocumented | undocumented | neutral [COP-02] |
| Quote-grounding before answering | undocumented | undocumented | undocumented | undocumented | undocumented | undocumented |
| Permission to say "I don't know" | undocumented | undocumented | undocumented | **recommended** [MET-05] | undocumented | undocumented |
| Positive rather than negative instructions | undocumented | undocumented | undocumented | undocumented | undocumented | **recommended** [COP-02] |
| Emphatic wording (MUST, CRITICAL) | undocumented | undocumented | undocumented | undocumented | undocumented | undocumented |
| Structured output or schema feature | undocumented | **recommended** [MIS-01] | **recommended** [DSK-04] | **recommended** [MET-09] | **recommended** [QWN-04] | undocumented |
| Response prefilling | undocumented | neutral [MIS-04] | **recommended** [DSK-05] | undocumented | undocumented | undocumented |
| Tool-use guidance in prompt | undocumented | undocumented | undocumented | **recommended** [MET-05] | undocumented | undocumented |
| Self-verification step | neutral [XAI-03] | neutral [MIS-01] | undocumented | undocumented | undocumented | neutral [COP-04] |
| Prompt chaining | undocumented | neutral [MIS-01] | undocumented | undocumented | neutral [QWN-03] | **recommended** [COP-01] |
| Prompt caching layout | **recommended** [XAI-03] | **recommended** [MIS-07] | **recommended** [DSK-06] | **recommended** [MET-08] | **recommended** [QWN-06] | undocumented |
| Stop or length criteria | neutral [XAI-03] | **recommended** [MIS-01] | undocumented | **recommended** [MET-05] | undocumented | undocumented |

## Notes by technique

Only entries with a rating are listed.

### Explicit direct instructions

- **Claude** (recommended): Be specific about format and constraints; apply the colleague test. Opus 4.8 and Sonnet 5 read especially literally, so state scope (ANT-12, ANT-15). [ANT-04]
- **GPT** (recommended): Keep prompts clear and direct. OAI-08: outcome-first, not step scripts, for GPT-5.5; GPT-4.1 needs explicit steps (OAI-02). [OAI-14]
- **Gemini** (recommended): Be precise and direct; define ambiguous terms (written for Gemini 3). [GEM-22]
- **Perplexity** (recommended): App: state intent and the action wanted; vague requests give vague results. API: specific input also improves retrieval (PPLX-01). [PPLX-24]
- **NotebookLM** (recommended): Ask focused questions rather than a bare 'summarize this' and name sources; the FAQ (NLM-16) also says to make failing questions more specific. [NLM-13]
- **Midjourney** (recommended): Use precise words, exact counts and stated details. Edit Model: describe the change directly (MJ-08). Inspiration and style-reference prompts should describe the result, not give editing instructions (MJ-17, MJ-19). [MJ-05]
- **Grok** (recommended): State task, constraints and output format directly. [XAI-03]
- **Mistral** (recommended): Avoid vague words; state measurable targets. [MIS-01]
- **Meta** (recommended): Muse Spark Open: give the exact objective and output. [MET-05]
- **Qwen** (recommended): Called the most important step. [QWN-03]
- **Copilot** (recommended): The goal is the only required part. [COP-01]

### Give context or purpose

- **Claude** (recommended): Explain why a rule matters; Claude generalizes from it. Fable 5 page has a dedicated section (ANT-08). [ANT-04]
- **GPT** (recommended): GPT-6.3: state audience and purpose when turning notes into a message. OAI-02: add relevant context, placed near the end. [OAI-01]
- **Gemini** (recommended): Supply needed information in the prompt. Carbon: align on goals and success criteria first (GEM-20). [GEM-22]
- **Perplexity** (recommended): Computer: give files, connected tools and audience. Help center and API guide also ask for disambiguating context (PPLX-24, PPLX-01). [PPLX-31]
- **NotebookLM** (recommended): Flashcard/quiz prompts may guide audience, style and focus; audio instructions may set expertise level (NLM-26). [NLM-09]
- **Mistral** (recommended): Write for a reader with no context. [MIS-01]
- **Qwen** (recommended): Context and objective are parts of the suggested frame. [QWN-03]
- **Copilot** (recommended): One of the four elements. [COP-01]

### Role or persona

- **Claude** (recommended): One sentence in the system prompt makes a difference. Sonnet 5.6 may drop a persona under user pressure unless told rules are durable (ANT-13). [ANT-04]
- **GPT** (recommended): Identity section comes first in the developer message. ChatGPT help also recommends a persona (OAI-22). GPT-5.5: keep personality short (OAI-08). [OAI-02]
- **Gemini** (recommended): Put it in the system instruction or at the start. Workspace: optional, one of four elements (GEM-45). TTS: set identity with the voice, not the style field (GEM-33). [GEM-22]
- **Perplexity** (recommended): Role belongs in `instructions`. Comet page suggests a role when answers are too generic (PPLX-29). [PPLX-01]
- **NotebookLM** (recommended): Chat only: the Custom conversational style is described as suited to a specific style or role. NLM-34 gives example personas. [NLM-03]
- **Mistral** (recommended): Open with a role and task line. [MIS-01]
- **Meta** (recommended): Role on the first line. Llama 4 suggests an expert conversationalist prompt (MET-06). [MET-05]
- **Qwen** (neutral): Style can name a person or type of expert. [QWN-03]

### XML tags or delimiters

- **Claude** (recommended): Consistent descriptive tags; nest for hierarchy. Context-engineering post accepts XML or Markdown headers (ANT-58). [ANT-04]
- **GPT** (recommended): XML tags delimit content, attributes add metadata. Also OAI-14; GPT-4.1: XML good, JSON poor for large document sets (OAI-27). [OAI-02]
- **Gemini** (recommended): One consistent scheme per prompt; mark data as data. [GEM-22]
- **Mistral** (recommended): Markdown and XML-style tags are both advised. [MIS-01]
- **Qwen** (recommended): Rare separators such as ### or ===; XML tags not addressed. [QWN-03]

### Markdown structure in prompt

- **Claude** (neutral): Prompt style can carry into output: less Markdown in, less out. Headers accepted for organizing prompts (ANT-58) and advised for CLAUDE.md (ANT-61). [ANT-04]
- **GPT** (recommended): Headers and lists mark hierarchy. GPT-4.1: Markdown is the recommended starting point (OAI-27). [OAI-02]
- **Gemini** (recommended): Markdown headings are the stated alternative to XML; do not mix. [GEM-22]
- **Mistral** (recommended): Markdown and XML-style tags are both advised. [MIS-01]
- **Meta** (recommended): The suggested structure uses Markdown headings. [MET-05]
- **Qwen** (recommended): Headed parts such as #Context#. [QWN-03]

### Few-shot examples

- **Claude** (recommended): 3-5 relevant, diverse examples in example tags. [ANT-04]
- **GPT** (neutral): Reasoning models: zero-shot first, examples only if needed and matching instructions. Non-reasoning GPT models: a diverse handful is recommended (OAI-02). [OAI-14]
- **Gemini** (recommended): Always include some; too many can overfit; keep formatting identical. [GEM-22]
- **Mistral** (recommended): In the prompt or as earlier turns. [MIS-01]
- **DeepSeek** (neutral): An example object is advised for JSON mode only. [DSK-04]
- **Qwen** (recommended): Output examples improve format and consistency. [QWN-03]
- **Copilot** (neutral): Mentioned when testing order: context, example, instruction. [COP-02]

### Manual "think step by step"

- **Claude** (neutral): General reasoning requests beat scripted steps; effort is the main control. Opus 5.5 chat: remove think-carefully lines (ANT-10). Sonnet 5.5 JSON tasks: a think-first line helps (ANT-14). [ANT-04]
- **GPT** (avoid): Avoid for reasoning models. Exceptions: GPT-4.1 (OAI-26), and planning prompts at effort none on GPT-5.4 (OAI-09) and GPT-5.1 (OAI-24). ChatGPT help still recommends step-by-step (OAI-22). [OAI-14]
- **Gemini** (neutral): Start with general instructions and add explicit steps only if the first answer falls short (older thinking guide, opening only). "Think very hard" can help on heavy problems (GEM-22). [GEM-42]
- **Mistral** (neutral): Shown as a technique; on reasoning models use reasoning_effort (MIS-03). [MIS-01]
- **Qwen** (neutral): Advised in the guide, which does not mention thinking mode (QWN-02). [QWN-03]

### Asking for visible reasoning

- **Claude** (avoid): Can be refused as reasoning_extraction on models with classifiers (Claude 5 family); use summarized thinking. Written reasoning plus answer tags only when thinking is off on models without them. [ANT-04]
- **GPT** (neutral): Raw reasoning is not returned by the API; opt-in summaries are the visible form. Asking for it in the prompt is not addressed in the pages opened. [OAI-13]
- **Gemini** (neutral): Usually unnecessary: Gemini 3 and 4 reason internally. Use thought summaries to inspect (GEM-23). [GEM-22]
- **Grok** (neutral): Summaries are available on Grok 4.7; pass encrypted reasoning back unchanged. Asking for it in the prompt is not addressed. [XAI-02]
- **DeepSeek** (neutral): Returned as reasoning_content; must be sent back when tools are used. [DSK-02]
- **Meta** (neutral): Reasoning is not in the response body on the hosted API. [MET-04]
- **Qwen** (neutral): Returned as reasoning_content. [QWN-02]

### Reasoning or effort setting

- **Claude** (recommended): Primary depth and cost control. Default medium on Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5; high on other models with effort. Not on Haiku 4.5. [ANT-41]
- **GPT** (recommended): A tuning knob, not the main quality lever. Values vary by model; none is rejected by GPT-6 Astra, 6.2 Astra, 6.2 Sol, 6.1 Sol. [OAI-13]
- **Gemini** (recommended): Pick the lowest level that passes. Defaults: Helium, Neon, Hydrogen high; Carbon, 3.8 Flash medium; 3.5 Flash-Lite minimal. xhigh only on Helium, Neon, Hydrogen. [GEM-23]
- **Perplexity** (recommended): API: start from an `effort` level (fast/low/medium/high/xhigh), distinct from `reasoning.effort`. App: effort selector (PPLX-25). [PPLX-07]
- **Midjourney** (neutral): --thinking is offered at generation in V9 and on rerun only in V8.2; not in V7. Extra GPU cost, amount not stated (MJ-02). Rerun checks for missed objects, layout, anatomy and text (MJ-38). V7 has --q 1/2/4 instead (MJ-30). [MJ-01]
- **Grok** (recommended): Set explicitly on every request. Default high on 4.5 to 4.7, low on 4.3. [XAI-03]
- **Mistral** (recommended): Large 4: start at high. Small 4 and Medium 3.5: high or none. Mistral 5 Flash and Nano: low, high (default) or max (MIS-08, MIS-09). [MIS-03]
- **DeepSeek** (recommended): low, high or max; default high. [DSK-02]
- **Meta** (recommended): Default high or max by model; none returns 400. [MET-04]
- **Qwen** (recommended): enable_thinking and thinking_budget; reasoning_effort on qwen3.8-omni-flash. [QWN-02]
- **Copilot** (neutral): Quick Response or Think Deeper in the model selector. [COP-05]

### Low temperature for determinism

- **Claude** (avoid): temperature is not accepted on API version 2026-10-21; on 2023-06-01, Claude 4.7+ accept only 1. Replacement is prompting (ANT-02). [ANT-45]
- **GPT** (avoid): GPT-6.2: omit temperature. GPT-6/6.1: remove unless effort is none (OAI-07). GPT-5.4 and 5.2: errors unless effort is none (OAI-09, OAI-10). The API specification says active reasoning can cause a rejection (OAI-52). [OAI-06]
- **Gemini** (avoid): Ignored on Gemini 4, Helium and 3.5 Flash-Lite, 3.6, 3.8 Flash; out-of-range values return 400. Keep defaults on earlier Gemini 3. [GEM-22]
- **Perplexity** (neutral): temperature 0 does not guarantee identical outputs even where supported; silently ignored for the GPT-5, o1 and o3 families. [PPLX-05]
- **Grok** (avoid): Keep temperature 0.7 and top_p 0.95. [XAI-03]
- **Mistral** (recommended): 0 or very low for classification and math; not fully deterministic. Exception: the Mistral 5 Flash and Nano model cards recommend 1.0 (MIS-08, MIS-09). [MIS-06]
- **DeepSeek** (neutral): 0.0 advised for code and math, but ignored in thinking mode, the default (DSK-02). [DSK-03]
- **Meta** (neutral): Muse Spark Open recommends temperature 1.0 and top_p 1.0. [MET-07]

### Sampling parameter tuning

- **Claude** (avoid): temperature, top_p and top_k removed in API version 2026-10-21; earlier versions reject non-default values on Claude 4.7+. [ANT-02]
- **GPT** (avoid): Omit temperature, top_p, top_logprobs on GPT-6.2. GPT-5.4 names effort, verbosity and max_output_tokens as alternatives (OAI-09). [OAI-06]
- **Gemini** (avoid): Remove temperature, top_p, top_k; top_k always returns 400 in the Interactions API. [GEM-22]
- **Perplexity** (neutral): temperature and top_p are silently ignored for the GPT-5, o1 and o3 families; no tuning advice given. [PPLX-05]
- **Midjourney** (neutral): LLM sampling not applicable. Image equivalents: --stylize 0-1000, default 100 (MJ-25); --chaos 0-100, default 0 (MJ-26); --weird 0-3000, default 0 (MJ-27). Supported in V7, V8.X and V9 (MJ-01). Low stylize follows the prompt closely; high chaos or stylize may drift from it. [MJ-25]
- **Grok** (avoid): Models respond poorly to other values. Penalties and stop are unsupported (XAI-02). [XAI-03]
- **Mistral** (recommended): Change temperature or top_p, not both. [MIS-06]
- **DeepSeek** (neutral): Temperature works only with thinking off. top_p differs by model. [DSK-02]
- **Meta** (neutral): Keep the recommended 1.0 and 1.0. [MET-07]

### Critical instructions first

- **GPT** (recommended): Instructions precede examples and context. GPT-5.4 mini: critical rules first (OAI-09). GPT-4.1: later instruction tends to win on conflict (OAI-27). [OAI-02]
- **Gemini** (recommended): Persona, constraints and format in the system instruction or at the start. Live API order: persona, rules, guardrails (GEM-31). [GEM-22]
- **Meta** (recommended): More attention goes to the start of the system prompt. [MET-05]
- **Copilot** (neutral): Order matters and later parts get more emphasis, so test it. [COP-02]

### Query after long context

- **Claude** (recommended): For 20k+ token inputs; up to 30% better in tests, especially complex multi-document inputs. [ANT-04]
- **GPT** (neutral): GPT-4.1: instructions at both ends is best; if once, above beats below. Caching: variable input last (OAI-12). No separate statement for GPT-6 models found. [OAI-26]
- **Gemini** (recommended): Documents first, question last, with a bridging phrase; also in GEM-11. [GEM-22]
- **Perplexity** (recommended): For cache reuse only: stable document in an earlier message, changing question in the latest message. No answer-quality claim is made. [PPLX-09]
- **DeepSeek** (neutral): Caching examples put the document before the question; no quality claim. [DSK-06]
- **Copilot** (neutral): Name source files last. [COP-02]

### Quote-grounding before answering

- **Claude** (recommended): Extract word-for-word quotes first for long documents (over 20k tokens). Also on the general page (ANT-04). [ANT-54]
- **GPT** (recommended): GPT-5.2, inputs over about 10k tokens: outline relevant sections, anchor claims, quote or paraphrase fine details. Not stated for GPT-6 models. [OAI-10]
- **Gemini** (neutral): Only in the agent template, which asks for exact applicable text; no general advice found. [GEM-22]

### Permission to say "I don't know"

- **Claude** (recommended): Explicit permission to admit uncertainty; described as able to drastically reduce false information. [ANT-54]
- **GPT** (recommended): GPT-5.5: define missing-evidence behavior; absence is not a factual no. GPT-5.2: label assumptions, do not fabricate (OAI-10). [OAI-08]
- **Gemini** (recommended): Gemini 3 Flash grounding clause: say when information is unavailable. Deep Research: say how to treat missing data (GEM-37). [GEM-22]
- **Perplexity** (recommended): Explicitly allow the model to report that nothing relevant was found, and require disclosure of near-misses. [PPLX-01]
- **Meta** (recommended): Define an explicit unknown value. [MET-05]

### Positive rather than negative instructions

- **Claude** (recommended): Say what to do. Repeated on Opus 5 (ANT-11), Opus 4.8 (ANT-12) and Sonnet 5 (ANT-15). Naming concrete patterns to avoid does work for Opus 5.5 frontend (ANT-10). [ANT-04]
- **GPT** (recommended): Stated for custom GPTs only: say what to do rather than what to avoid. Model guides themselves use both forms. [OAI-33]
- **Gemini** (neutral): Text models: say what to do and what not to do. Image models: prefer positive framing (GEM-27). Omni: write exclusions in the prompt (GEM-35). [GEM-22]
- **Midjourney** (recommended): Describe what you want; naming an unwanted item may add it. Exclude with --no, not in prose (MJ-24). [MJ-05]
- **Copilot** (recommended): Say what to do; use if-then rules. [COP-02]

### Emphatic wording (MUST, CRITICAL)

- **Claude** (avoid): Causes tool over-triggering, stated for Opus 4.5 and 4.6. Claude Code page says current models over-apply emphasized rules (ANT-60). Fable 5.2 treats never as absolute (ANT-06). [ANT-04]
- **GPT** (avoid): GPT-5.5: reserve absolutes for true invariants. GPT-4.1: all-caps not needed (OAI-27). Realtime: makes the model rigid (OAI-15). Custom GPT page suggests emphasizing critical parts (OAI-33). [OAI-08]
- **Gemini** (neutral): No general advice found. Live API only: use the word "unmistakably" when an instruction is not followed precisely. [GEM-31]

### Structured output or schema feature

- **Claude** (recommended): output_config.format and strict tools on every current model. Opus 5.6 and Sonnet 5.6 can stop with schema_enforcement_failed (ANT-34, ANT-35). Not with citations. [ANT-48]
- **GPT** (recommended): Use Structured Outputs instead of JSON mode whenever possible. GPT-5.5: remove schemas from the prompt (OAI-08). [OAI-20]
- **Gemini** (recommended): Use descriptions, strong types and enum; state the task in the prompt too; validate. Some keywords are not enforced. [GEM-40]
- **Perplexity** (recommended): `response_format` with JSON Schema only; also describe the structure in the prompt. Do not trust URLs generated inside JSON. [PPLX-12]
- **NotebookLM** (neutral): Chat can produce CSV, JSON and XLSX files; no schema-enforcement feature is described. [NLM-03]
- **Mistral** (recommended): Structured outputs; ask only for required fields. [MIS-01]
- **DeepSeek** (recommended): JSON mode needs the word json and an example; strict tools in beta (DSK-07). [DSK-04]
- **Meta** (recommended): json_schema; no recursive schemas. [MET-09]
- **Qwen** (recommended): JSON Schema mode is strict; object mode needs the word JSON. [QWN-04]

### Response prefilling

- **Claude** (avoid): 400 on Claude 4.6+ and Mythos Preview for the last assistant turn; earlier models still accept it. [ANT-04]
- **Gemini** (neutral): Ending the prompt with a prefix or the opening of the format steers the answer. API-level prefilling of the model turn was not found in the pages opened. [GEM-22]
- **Mistral** (neutral): Listed as the Prefix feature of Mistral 5 Flash and Nano; no advice opened. [MIS-04]
- **DeepSeek** (recommended): Supported in beta with prefix: true. [DSK-05]

### Tool-use guidance in prompt

- **Claude** (recommended): Say when and why to use a tool, in plain wording. Needed most on Opus 4.8 (ANT-12), Haiku 5.5 search (ANT-16) and Fable 5.1 at low effort (ANT-07). [ANT-04]
- **GPT** (recommended): Say in the system prompt when and when not to use each function. GPT-5.5: put most guidance in tool descriptions (OAI-08). [OAI-19]
- **Gemini** (recommended): Agent template covers planning, asking, reads versus writes and errors. Never request undeclared tool calls as raw JSON (GEM-16). [GEM-22]
- **Perplexity** (neutral): Built-in tools need no when/how description; use filters. Custom functions depend on their own description and schema. [PPLX-01]
- **NotebookLM** (recommended): Web search in chat runs only when explicitly directed; connected apps are used when the prompt mentions them (NLM-29); sites start from an explicit request (NLM-11). [NLM-18]
- **Meta** (recommended): Say when to use each tool; pass definitions in tools. [MET-05]

### Self-verification step

- **Claude** (recommended): Check against named criteria. Exception: remove on Opus 5 (ANT-11). At low effort Sonnet 5.5 and Haiku 5.5 need a real-check rule (ANT-14, ANT-16). [ANT-04]
- **GPT** (recommended): Give tools and concrete checks. GPT-6.3: define how to verify results (OAI-01). GPT-6 Astra: limit over-testing (OAI-07). [OAI-08]
- **Gemini** (recommended): Carbon: provide tests, logs or screenshots, record a baseline and iterate. The general agent template includes a validation step (GEM-22). [GEM-20]
- **Midjourney** (neutral): No prompt wording documented. Thinking rerun checks V8.2 images for missed elements. [MJ-21]
- **Grok** (neutral): Only for judges: rubric, reasoning before the score, random order. [XAI-03]
- **Mistral** (neutral): Shown as an option: confidence score, evaluation step or a second model. [MIS-01]
- **Copilot** (neutral): Researcher has a built-in review step. Users are told to check results (COP-01). [COP-04]

### Prompt chaining

- **Claude** (neutral): Less needed now; useful to inspect intermediates or enforce a pipeline. Self-correction is the common chain. [ANT-04]
- **GPT** (neutral): Described as a workflow: a reasoning model plans, GPT models execute. GPT-4.1: split very long repetitive tasks (OAI-27). Not a general recommendation in the pages opened. [OAI-14]
- **Gemini** (recommended): One prompt per instruction; chain or aggregate. Plan with Carbon or Neon, execute with Helium (GEM-14). [GEM-22]
- **Perplexity** (recommended): App: one request at a time and iterate in the same session. API: the agent loop handles multi-step retrieval; no chaining advice. [PPLX-24]
- **NotebookLM** (neutral): Staged flow is supported, not prescribed: review outline, proceed, then revise slides. Video has producer notes (NLM-05, NLM-36). [NLM-06]
- **Midjourney** (neutral): Not discussed as chaining. Iterating through Vary, Rerun, Edit and draft-to-HD is documented (MJ-11). [MJ-21]
- **Mistral** (neutral): Shown as an option for complex tasks. [MIS-01]
- **Qwen** (neutral): Breaking a task into steps inside one prompt is advised. [QWN-03]
- **Copilot** (recommended): Iterate over several turns. [COP-01]

### Prompt caching layout

- **Claude** (recommended): Order tools, system, messages; static first, changing text last; exact prefix match. Reads cost 10% of input, 5% on Opus 5.5/5.6 and Sonnet 5.5/5.6, 2.5% on Fable 5.1/5.2. [ANT-49]
- **GPT** (recommended): Static first, dynamic last. From GPT-6.2, put reusable instructions in the first developer message, not top-level instructions. [OAI-12]
- **Gemini** (recommended): Stable content first, variable content last; changing thinking_level invalidates the cache; 4,096-token minimum on Gemini 4. Gemini 4 has implicit caching only. [GEM-44]
- **Perplexity** (recommended): Stable prefix first, changing content in the latest message, same `prompt_cache_key` per workload. [PPLX-09]
- **Grok** (recommended): Static content first, append only, one prompt_cache_key per conversation. [XAI-03]
- **Mistral** (recommended): Shared beginning plus a stable prompt_cache_key. [MIS-07]
- **DeepSeek** (recommended): Automatic; keep the beginning identical. [DSK-06]
- **Meta** (recommended): Automatic; stable content first. [MET-08]
- **Qwen** (recommended): Shared beginning; explicit or automatic cache. [QWN-06]

### Stop or length criteria

- **Claude** (recommended): Prefer sentence or paragraph limits to word counts. Opus 5.6: aim for about 70% of strict limits (ANT-09). Agents: define done and when to stop (ANT-06, ANT-14). [ANT-56]
- **GPT** (recommended): GPT-5.5: explicit stop rules and retrieval budgets. GPT-5.6: say what to keep and cut instead of be brief (OAI-11). [OAI-08]
- **Gemini** (neutral): Length limits and stop_sequences are documented. Length targets are not followed in long decode (GEM-08, written for Argon). [GEM-22]
- **Perplexity** (recommended): Cap list length explicitly, for example a top-N; `max_steps` and `max_output_tokens` bound the run (PPLX-13, PPLX-07, PPLX-12). [PPLX-01]
- **NotebookLM** (recommended): Set through controls rather than prose: response length in chat; length setting for slide decks (NLM-06). [NLM-03]
- **Midjourney** (neutral): Prompt limit 4,096 characters in V9; over 1,024 was shortened and reworded in V8.X. --stop works only in V6 and earlier (MJ-06). [MJ-05]
- **Grok** (neutral): max_output_tokens limits only the visible answer. [XAI-03]
- **Mistral** (recommended): Request only the output you need; supply counts instead of asking the model to count. [MIS-01]
- **Meta** (recommended): State the completion condition. [MET-05]
