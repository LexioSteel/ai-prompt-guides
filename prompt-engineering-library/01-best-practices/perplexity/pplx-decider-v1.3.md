# Perplexity Decider v1.3 (`pplx-decider-v1.3`, `pplx-decider-flash-v1.3`)

Last verified: 2026-12-23

Both sizes share one request format, so they share this file. Details from the quickstart [PPLX-20] were written for v1.2 and are marked "(v1.2 page)".

## Model purpose
Answers fixed questions about supplied material and returns probabilities your code can threshold. Use it to classify, route, filter or grade against a rubric. It does not write text, generate code or explain its reasoning [PPLX-20].
- `pplx-decider-v1.3`: 27B, default for nuanced or costly judgments [PPLX-19].
- `pplx-decider-flash-v1.3`: 4B, for high volume with clear criteria [PPLX-19].

## Context window
256K tokens, text and images. Input over the limit is split into groups, and each group is billed for the `state` again [PPLX-19].

## Reasoning or effort controls
Not officially documented as of 2026-12-22.

## Parameters (supported / unsupported)
- **Supported:** `model`, `state`, `questions`, `mode: "web_grounding"` [PPLX-19].
- **Accepted but ignored:** `max_staleness` [PPLX-19].
- **Unsupported:** any unknown top-level field returns HTTP 400 [PPLX-19].

## Output-format control
The question type sets the output [PPLX-19]:

| Type | Use | Returns |
|---|---|---|
| `noul` | Yes/no | Probability of yes, 0 to 1; near 0.5 means unsure |
| `choice` | One of up to 255 options | Choice, probabilities, confidence |
| `score` | Ordered rubric, up to 10 levels, indexed from 0 | Weighted score (can fall between levels), probabilities, confidence |
| `locate` | Find matching text spans | Verbatim text, character offsets, score |

## Tool use
No tool calling is documented. `mode: "web_grounding"` runs one search per question and adds the results to `state` as evidence. If no search returns within the shared 3-second budget, the model answers from `state` alone [PPLX-19].

## Practices

### 1. Ask one decidable question per entry
- **Practice:** Phrase each question as yes/no, a choice or a rubric rating.
- **Applies to:** `pplx-decider-v1.3`, `pplx-decider-flash-v1.3`, API
- **Why it works:** The model only returns answers in those forms [PPLX-20]. Compound questions make the probability hard to interpret (inference).
- **Example:**
  - Before: "Analyze this ticket and tell me what to do"
  - After: `noul`: "Does the customer report being charged twice?" and a separate `score`: "How urgent is the problem?"
- **Evidence:** [PPLX-19], [PPLX-20], T1, High

### 2. Define what counts as each answer
- **Practice:** Write `criteria`: descriptions of true and false for `noul`, of each option for `choice`, and of each level, lowest first, for `score`. Use `null` for a self-explanatory option.
- **Applies to:** both models, API. `locate` ignores `criteria`
- **Why it works:** Criteria tell the model when each answer applies [PPLX-20]. A shared definition should also keep borderline cases consistent (inference).
- **Example:**
  - Before: `choice` options: billing, technical, other
  - After: billing = "charges, refunds or invoices"; technical = "an error or broken feature"; other = "anything else, including praise"
- **Evidence:** [PPLX-19], [PPLX-20], T1, High

### 3. Send unrelated items in separate requests
- **Practice:** To rank documents, send one document per request with a `noul` relevance question, then sort by probability. Keep question grouping fixed while tuning thresholds.
- **Applies to:** both models, API
- **Why it works:** Questions in one request can slightly influence each other [PPLX-19].
- **Example:**
  - Before: one request with 20 documents and 20 questions
  - After: 20 requests, each with one document and "Does this passage answer the query?"
- **Evidence:** [PPLX-19], [PPLX-20], T1, High

### 4. Turn on web grounding only for outside facts
- **Practice:** Add `mode: "web_grounding"` only when the answer is not in `state`.
- **Applies to:** both models, API; not available in batch requests
- **Why it works:** It adds search charges and input tokens [PPLX-19].
- **Example:**
  - Before: grounding on for "Is this email polite?"
  - After: grounding off there; on for "Is the claimed launch date correct?"
- **Evidence:** [PPLX-19], T1, High

### 5. Calibrate thresholds on your own data and pin the version
- **Practice:** Test on a labeled sample, leave a margin around the cut-off, use the versioned ID, and recalibrate before switching version.
- **Applies to:** both models, API
- **Why it works:** Repeated requests can differ in the second decimal, and aliases can move to newer models [PPLX-19].
- **Example:**
  - Before: `pplx-decider-latest`, act if probability is above 0.50
  - After: `pplx-decider-v1.3`, act above 0.80, send 0.40 to 0.80 to a person (illustrative values)
- **Evidence:** [PPLX-19], [PPLX-20], T1, High

## Known failure modes
- Oversized images time out with HTTP 504 [PPLX-19].
- Remote image URLs return 400; send PNG, JPEG or WebP as data URLs [PPLX-19].
- v1.3 (27B) accepts at most 8 images per request; Flash accepts more [PPLX-19].
- `locate` was evaluated only up to 32K tokens and needs a plain-text `state` [PPLX-19].
- Flash answers each question separately and bills `state` once per question (v1.2 page) [PPLX-20].

## Changes from the previous version
Only `pplx-decider-flash-v1.2` has an end date: December 28, 2026. `pplx-decider-v1.2` stays supported with no end date [PPLX-19]. What changed in v1.3:
- **New `locate` decision:** returns the exact spans of text that match a type or an instruction [PPLX-38].
- **Questions no longer see each other.** Each one sees only the shared `state` and itself [PPLX-39]. Write every question so it makes sense alone; do not refer to "the question above".
- **New prompt format for the open weights.** Do not reuse v1.2 prompt builders. API requests keep the same shape [PPLX-39].
- **Accuracy is about the same:** agreement with the judge went from 93.68% to 93.98%, and 0.27% of answers flip when options are reordered (Perplexity's own figures) [PPLX-39]. An outside report describes the same changes [COM-12] (Community exception).

The same request can give different probabilities, so set thresholds again when you switch. `pplx-decider-v1.2` answers all questions together, so they can influence each other; the Flash version answers each one alone [PPLX-19].
