# Alibaba Qwen: overview

Last verified: 2026-12-22

Secondary provider: overview file only. Source pages are from Alibaba Cloud Model Studio.

## Current models

| Model | Exact ID | Notes |
|---|---|---|
| Qwen4 Max | `qwen4-max` | Flagship: complex reasoning and coding, multimodal [QWN-01] [QWN-05] |
| Qwen3.7 Plus | `qwen3.7-plus` | Balance of quality, speed and cost [QWN-01] |
| Qwen3.8 Flash | `qwen3.8-flash` | Fast and low cost; million-token context [QWN-01] [QWN-05] |
| Qwen3.8 Omni Flash | `qwen3.8-omni-flash` | Audio and video understanding [QWN-01] |
| Qwen4 35B (open) | `qwen4-35b-a3b` | Released December 2026; 1M context [QWN-05] |
| Qwen3.8 open models | `qwen3.8-27b`, `qwen3.8-2.4t-a95b` | The second always thinks [QWN-02] |
| Qwen Image | `qwen-image-3.0-pro` | Image generation [QWN-01] |

`qwen4-max-preview` was retired on 2026-11-25 and routes to `qwen4-max` [QWN-05].

## Controls

- **Thinking:** `enable_thinking`, on by default for Qwen3.5 and later mixed models, off for `qwen-plus` and `qwen-flash`. `qwen3.8-2.4t-a95b` cannot turn it off [QWN-02].
- **Thinking length:** `thinking_budget` caps reasoning tokens. `reasoning_effort` applies to `qwen3.8-omni-flash` [QWN-02].
- **Multi-turn:** `preserve_thinking` lets supported models read earlier reasoning; those tokens are billed as input [QWN-02].

## Practices

### 1. Be specific about goal, direction and content
- **Practice:** Name the product, audience, points to cover and limits.
- **Applies to:** Qwen text models, API and console
- **Why it works:** Alibaba calls a clear, specific prompt the most important step.
- **Example:** Before: `Write a post about our app.` After: `Write a 60-word launch post for BusBuddy, a bus-tracking app for commuters. Mention live arrival times and the free tier.`
- **Evidence:** [QWN-03], T1, High

### 2. Use a six-part frame
- **Practice:** Fill in context, objective, style, tone, audience and response format, dropping the parts you do not need.
- **Applies to:** Qwen text models
- **Why it works:** It surfaces style, tone and audience, which general prompts usually omit.
- **Example:** Before: `Summarize this for the board.` After: `#Context# ... #Objective# ... #Audience# board members #Response# five bullets`.
- **Evidence:** [QWN-03], T1, High

### 3. Give output examples
- **Practice:** Include samples of the format, tone and concepts you expect.
- **Applies to:** Qwen text models
- **Why it works:** The model imitates them, and repeated runs become more consistent.
- **Example:** Before: `Write release notes in our style.` After: the same line plus two past notes.
- **Evidence:** [QWN-03], T1, High

### 4. List the steps of a complex task
- **Practice:** Write the order of operations when you know it.
- **Applies to:** Qwen text models
- **Why it works:** Alibaba's worked math example reaches the right answer by following the stated steps.
- **Example:** Before: `Work out the delivery date.` After: `1. Add production days. 2. Skip weekends. 3. Add shipping days.`
- **Evidence:** [QWN-03], T1, High

### 5. Separate content with rare symbols
- **Practice:** Use markers such as `###`, `===` or `>>>` between blocks.
- **Applies to:** Qwen text models
- **Why it works:** Unusual sequences are not mistaken for punctuation.
- **Example:** Before: three paragraphs in a row. After: `===` between each paragraph.
- **Evidence:** [QWN-03], T1, High

### 6. Prefer thinking mode to "think step by step"
- **Practice:** On models with thinking, turn it on instead of asking for steps. Keep written reasoning prompts for non-thinking mode.
- **Applies to:** Qwen3 and later mixed-thinking models, API
- **Why it works:** Thinking models already reason before answering. The guide's chain-of-thought tip does not mention this mode (inference).
- **Example:** Before: `Think step by step`, thinking on. After: `enable_thinking: true`, and only the task.
- **Evidence:** [QWN-02], [QWN-03], T1, High

### 7. Choose the JSON mode deliberately
- **Practice:** Use JSON Schema mode for a fixed structure. In JSON Object mode, include the word "JSON".
- **Applies to:** Supported Qwen models, API. Several older series support this only with thinking off.
- **Why it works:** Object mode guarantees valid JSON, not your structure, and errors without the word.
- **Example:** Before: `Return the fields.` in object mode. After: `Return JSON with name and date.`, or a strict schema.
- **Evidence:** [QWN-04], T1, High

### 8. Repeat the opening to use the cache
- **Practice:** Keep shared content first. For predictable savings, mark it with `cache_control`.
- **Applies to:** Qwen models, API; minimum 1,024 tokens
- **Why it works:** Explicit cache hits usually cost 10% of the input price, and automatic hits 20%.
- **Example:** Before: a changing timestamp on line one. After: the timestamp in the last message.
- **Evidence:** [QWN-06], T1, High

### 9. Build image prompts in order
- **Practice:** Write subject, setting and style. For control, add camera, atmosphere and detail. Put exclusions in `negative_prompt`.
- **Applies to:** Wan text-to-image V2. Using it for Qwen Image is an inference.
- **Why it works:** More complete, precise prompts give better images.
- **Example:** Before: `a lighthouse`. After: `An old stone lighthouse, storm at dusk, oil painting, low angle, tense mood.`
- **Evidence:** [QWN-07], T1, High
