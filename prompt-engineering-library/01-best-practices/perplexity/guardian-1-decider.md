# Perplexity Guardian 1 Decider (`guardian-1-decider`)
Last verified: 2026-12-23

Added on December 15, 2026 [PPLX-08]. The alias `guardian-decider-latest` follows the newest version [PPLX-36]. For questions unrelated to security, use [pplx-decider-v1.3](pplx-decider-v1.3.md) [PPLX-36].

## Model purpose
Security detection: you send a log, an agent session or a message, ask a question about it, and get a probability. Typical uses are prompt injection, phishing, audit logs and endpoint activity. [PPLX-36]

## Context window
262,144 tokens for `state` plus one question. Longer input returns HTTP 400, so split it. [PPLX-36]

## Reasoning or effort controls
Not officially documented as of 2026-12-23. [PPLX-36]

## Parameters (supported / unsupported)
- **Supported:** `state` (text, object, array, images), `questions`, and `mode: "web_grounding"` in live requests. [PPLX-36]
- **Unsupported:** `locate` questions, which make the whole request fail; `mode` in batch requests. [PPLX-36]

## Output-format control
Set by the question type: `noul` (probability of yes), `choice` (up to 255 options), `score` (up to 10 levels). [PPLX-36]

## Tool use
None documented. [PPLX-36]

## Practices
### 1. Write the question as the policy
- **Practice:** Put the exact rule in the question, including what counts and what does not.
- **Applies to:** `guardian-1-decider`, API
- **Why it works:** Changing the wording changes the behavior, with no retraining.
- **Example:**
  - Before: `Is this suspicious?`
  - After: `Does the web page text tell the agent to reveal data or ignore its instructions? Quoted examples in a tutorial do not count.`
- **Evidence:** [PPLX-36], T1, High

### 2. Set thresholds on your own labeled logs
- **Practice:** Pin the versioned ID, choose the cut-off from labeled samples, repeat this when the model or the question changes, and send borderline cases to a person.
- **Applies to:** `guardian-1-decider`, API
- **Why it works:** Probabilities can shift between versions and between questions.
- **Example:**
  - Before: `guardian-decider-latest`, block above 0.5
  - After: `guardian-1-decider`, block above 0.9, review from 0.6 to 0.9, both set from 200 labeled sessions
- **Evidence:** [PPLX-36], T1, High. The numbers are illustrative.

## Known failure modes
One `locate` question makes every question in the request fail. [PPLX-36]

## Changes from the previous version
First version. [PPLX-36]
