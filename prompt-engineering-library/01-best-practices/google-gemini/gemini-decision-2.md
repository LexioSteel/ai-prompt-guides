# Gemini Decision 2
Last verified: 2026-12-22

Exact ID: `gemini-decision-2`. Released 15 December 2026, no shutdown date announced [GEM-15]. It works only through the Decisions API of the Gemini Developer API [GEM-36]. `gemini-decision-1` is still available; Google recommends moving to 2 [GEM-14].

## Model purpose
Closed questions answered with probabilities: classification, routing, policy checks, scoring and ranking. It does not write text. [GEM-36]

## Context window
262,144 tokens shared by input and questions; 1 to 1,000 questions per request. [GEM-36]

## Reasoning or effort controls
None documented. [GEM-36]

## Parameters
| Question type | You supply | You get |
|---|---|---|
| `noul` (yes/no) | question; optional descriptions of yes and no | probability of yes |
| `choice` | question; 2-255 options with descriptions | best option and a probability for each |
| `score` | question; ordered level descriptions (2-10 recommended) | average level weighted by probability |

Source: [GEM-36]. No context caching or batch mode. [GEM-36]

## Output-format control
Fixed by the question type. For your own JSON shape, use structured outputs on another model. [GEM-36]

## Tool use
None. [GEM-36]

## Practices
### 1. Ask one decision per question
- **Practice:** Split independent checks into separate questions and combine the answers in code.
- **Applies to:** `gemini-decision-2`, API
- **Why it works:** Each probability then has a single meaning (inference).
- **Example:**
  - Before: `Is this message angry and about billing?`
  - After: Q1 `Is the customer angry?` Q2 `Is the message about billing?`; combine in code
- **Evidence:** [GEM-36], T1, High

### 2. Put the full question in the instructions
- **Practice:** Write a complete question. Do not rely on the key name.
- **Applies to:** `gemini-decision-2`, API
- **Why it works:** The model never sees question keys.
- **Example:**
  - Before: key `refund_eligible`, instructions `Check this.`
  - After: instructions `Did the customer request a refund within 30 days of delivery?`
- **Evidence:** [GEM-36], T1, High

### 3. Ask positively
- **Practice:** Phrase the question so that yes means the thing is present. Invert it in code if needed.
- **Applies to:** `gemini-decision-2`, API
- **Why it works:** Google prefers positive phrasing; double negatives are easy to misread (inference).
- **Example:**
  - Before: `Is this comment not unsafe?`
  - After: `Does this comment contain a threat?`
- **Evidence:** [GEM-36], T1, High

### 4. Always give it a way out
- **Practice:** Add an `other` option, a separate scope question, or a confidence threshold.
- **Applies to:** `choice` questions, API
- **Why it works:** Probability is always shared among the options, even when none fits.
- **Example:**
  - Before: Options `billing`, `bug`
  - After: Options `billing`, `bug`, `other: anything else, including spam`
- **Evidence:** [GEM-36], T1, High

### 5. Make options short, distinct and evenly spaced
- **Practice:** Describe the boundary of each option. On scores, keep steps even.
- **Applies to:** `choice` and `score` questions, API
- **Why it works:** A score is an average, so uneven steps distort it.
- **Example:**
  - Before: Levels `ok`, `bad`, `catastrophic`
  - After: `No defect`, `Cosmetic defect`, `One feature unusable`, `Product unusable`
- **Evidence:** [GEM-36], T1, High

### 6. Calculate outside the model and send only what is needed
- **Practice:** Compare dates and numbers in code and pass the result. Remove irrelevant fields.
- **Applies to:** `gemini-decision-2`, API
- **Why it works:** Code is exact, and every input token is billed.
- **Example:**
  - Before: `Ordered 3 Nov, returned 9 Dec. Is it late?`
  - After: `Days since delivery: 36 (limit 30).`
- **Evidence:** [GEM-36], T1, High

### 7. Set thresholds on your own labeled data
- **Practice:** Use the value to choose the action and the confidence to decide between acting and escalating. Calibrate with the same set of questions you will use in production.
- **Applies to:** `gemini-decision-2`, API
- **Why it works:** Adding or removing neighboring questions can shift values slightly.
- **Example:**
  - Before: Auto-close when `noul > 0.5`
  - After: Auto-close above the threshold that met your error limit on test data; send the rest to a person
- **Evidence:** [GEM-36], T1, High

## Known failure modes
- Option keys are sorted alphabetically, so keys that refer to position, such as `none_of_the_above`, are misplaced. Use `other`. [GEM-36]
- Input may contain hostile instructions. Test adversarial cases and keep a person on high-stakes actions. [GEM-36]
- Questions cannot depend on each other. Use a second request. [GEM-36]

## Changes from the previous version
Decision 2 uses the full 0 to 1 range (version 1: 0.01 to 0.99) and measures score confidence differently. Recalibrate thresholds when you migrate. [GEM-36]
