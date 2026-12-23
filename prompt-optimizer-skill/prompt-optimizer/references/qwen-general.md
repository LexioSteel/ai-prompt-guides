# Alibaba Qwen: prompting and settings guide

Use for every Qwen model.

## Qwen models and settings

| Model | ID | Notes |
|---|---|---|
| Qwen4 Max (default for hard work) | `qwen4-max` | Complex reasoning and coding, multimodal |
| Qwen3.7 Plus | `qwen3.7-plus` | Balance of quality, speed and cost |
| Qwen3.8 Flash | `qwen3.8-flash` | Fast and cheap |
| Qwen3.8 Omni Flash | `qwen3.8-omni-flash` | Audio and video |
| Open models | `qwen4-35b-a3b`, `qwen3.8-27b`, `qwen3.8-2.4t-a95b` | The last one always thinks |
| Qwen Image | `qwen-image-3.0-pro` | Images |

- **Thinking:** `enable_thinking`. On by default on Qwen3.5 and later; off on `qwen-plus` and `qwen-flash`.
- **Thinking length:** `thinking_budget`; on `qwen3.8-omni-flash`, use `reasoning_effort`.
- **Sampling:** leave it out.

## Qwen writing rules

### Qwen: Be specific about goal, direction and content
- **Do:** Name the product, audience, points to cover and limits.
- **Because:** A clear, specific prompt matters more than any other step.
- **Before:** `Write a post about our app.`
- **After:** `Write a 60-word launch post for BusBuddy, a bus-tracking app for commuters. Mention live arrival times and the free tier.`

### Qwen: Use a six-part frame
- **Do:** Fill in context, objective, style, tone, audience and response format, dropping the parts you do not need.
- **Because:** It surfaces style, tone and audience, which general prompts usually omit.
- **Before:** `Summarize this for the board.`
- **After:** `#Context# ... #Objective# ... #Audience# board members #Response# five bullets`.

### Qwen: Give output examples
- **Do:** Include samples of the format, tone and concepts you expect.
- **Because:** The model imitates them, and repeated runs become more consistent.
- **Before:** `Write release notes in our style.`
- **After:** the same line plus two past notes.

### Qwen: List the steps of a complex task
- **Do:** Write the order of operations when you know it.
- **Because:** The model reaches the right answer more often by following stated steps.
- **Before:** `Work out the delivery date.`
- **After:** `1. Add production days. 2. Skip weekends. 3. Add shipping days.`

### Qwen: Separate content with rare symbols
- **Do:** Use markers such as `###`, `===` or `>>>` between blocks.
- **Because:** Unusual sequences are not mistaken for punctuation.
- **Before:** three paragraphs in a row.
- **After:** `===` between each paragraph.

### Qwen: Prefer thinking mode to "think step by step"
- **Do:** On models with thinking, turn it on instead of asking for steps. Keep written reasoning prompts for non-thinking mode.
- **When:** Qwen3 and later mixed-thinking models
- **Before:** `Think step by step`, thinking on.
- **After:** `enable_thinking: true`, and only the task.

### Qwen: Choose the JSON mode deliberately
- **Do:** Use JSON Schema mode for a fixed structure. In JSON Object mode, include the word "JSON".
- **When:** Supported Qwen models. Several older series support this only with thinking off
- **Because:** Object mode guarantees valid JSON, not your structure, and errors without the word.
- **Before:** `Return the fields.` in object mode.
- **After:** `Return JSON with name and date.`, or a strict schema.

### Qwen: Repeat the opening to use the cache
- **Do:** Keep shared content first. For predictable savings, mark it with `cache_control`.
- **When:** Qwen models; minimum 1,024 tokens
- **Because:** Explicit cache hits usually cost 10% of the input price, and automatic hits 20%.
- **Before:** a changing timestamp on line one.
- **After:** the timestamp in the last message.

### Qwen: Build image prompts in order
- **Do:** Write subject, setting and style. For control, add camera, atmosphere and detail. Put exclusions in `negative_prompt`.
- **When:** Qwen Image and Wan
- **Because:** More complete, precise prompts give better images.
- **Before:** `a lighthouse`.
- **After:** `An old stone lighthouse, storm at dusk, oil painting, low angle, tense mood.`
