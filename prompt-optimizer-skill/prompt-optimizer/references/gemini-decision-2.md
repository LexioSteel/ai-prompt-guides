# Gemini Decision 2: prompting and settings guide

Use when the target is Gemini Decision 2 (`gemini-decision-2`) or Decision 1. It answers closed questions with probabilities: classification, routing, policy checks, scoring and ranking. It writes no text; for free text or your own JSON shape, use another Gemini model.

## Gemini Decision 2 question types

| Type | You supply | You get |
|---|---|---|
| `noul` (yes/no) | A question; optional descriptions of yes and no | Probability of yes |
| `choice` | A question; 2 to 255 options with descriptions | Best option and a probability for each |
| `score` | A question; ordered level descriptions, 2 to 10 recommended | Average level, weighted by probability |

One request takes 1 to 1,000 questions and 262,144 tokens in total. There are no tools or thinking settings.

## Gemini Decision 2 writing rules

### Gemini Decision 2: Ask one decision per question
- **Do:** Split independent checks into separate questions and combine the answers in code.
- **Before:** `Is this message angry and about billing?`
- **After:** Q1 `Is the customer angry?` Q2 `Is the message about billing?`; combine in code

### Gemini Decision 2: Put the full question in the instructions
- **Do:** Write a complete question. Do not rely on the key name.
- **Because:** The model never sees question keys.
- **Before:** key `refund_eligible`, instructions `Check this.`
- **After:** instructions `Did the customer request a refund within 30 days of delivery?`

### Gemini Decision 2: Ask positively
- **Do:** Phrase the question so that yes means the thing is present. Invert it in code if needed.
- **Before:** `Is this comment not unsafe?`
- **After:** `Does this comment contain a threat?`

### Gemini Decision 2: Always give it a way out
- **Do:** Add an `other` option, a separate scope question, or a confidence threshold.
- **When:** `choice` questions
- **Because:** Probability is always shared among the options, even when none fits.
- **Before:** Options `billing`, `bug`
- **After:** Options `billing`, `bug`, `other: anything else, including spam`

### Gemini Decision 2: Make options short, distinct and evenly spaced
- **Do:** Describe the boundary of each option. On scores, keep steps even.
- **When:** `choice` and `score` questions
- **Because:** A score is an average, so uneven steps distort it.
- **Before:** Levels `ok`, `bad`, `catastrophic`
- **After:** `No defect`, `Cosmetic defect`, `One feature unusable`, `Product unusable`

### Gemini Decision 2: Calculate outside the model and send only what is needed
- **Do:** Compare dates and numbers in code and pass the result. Remove irrelevant fields.
- **Because:** Code is exact, and every input token is billed.
- **Before:** `Ordered 3 Nov, returned 9 Dec. Is it late?`
- **After:** `Days since delivery: 36 (limit 30).`

### Gemini Decision 2: Set thresholds on your own labeled data
- **Do:** Use the value to choose the action and the confidence to decide between acting and escalating. Calibrate with the same set of questions you will use in production.
- **Because:** Adding or removing neighboring questions can shift values slightly.
- **Before:** Auto-close when `noul > 0.5`
- **After:** Auto-close above the threshold that met your error limit on test data; send the rest to a person

## Gemini Decision 2: what tends to go wrong

- Option keys are sorted alphabetically, so a key that refers to its position, such as `none_of_the_above`, ends up in the wrong place. Use `other`.
- Questions cannot depend on each other. Use a second request.
- When moving from Decision 1, set thresholds again.
