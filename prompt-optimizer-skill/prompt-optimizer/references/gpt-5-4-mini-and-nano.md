# GPT-5.4 mini and GPT-5.4 nano: prompting and settings guide

Use when the target is GPT-5.4 mini (`gpt-5.4-mini`), for high-volume coding, computer use and subagents, or GPT-5.4 nano (`gpt-5.4-nano`), for the fastest and cheapest narrow tasks. Nano ends April 1, 2027; suggest `gpt-6-luna` for new work. Combine with `gpt-general.md`.

## GPT-5.4 mini and nano settings

- **Effort:** `none` (default), `low`, `medium`, `high`, `xhigh`.
- **Sampling:** leave out `temperature`, `top_p` and `logprobs`.
- **Tools:** nano has no computer use or tool search; avoid multi-step tool work on it. On mini, write out the order of tool steps, because a schema alone does not convey it.
- **Output:** on mini, say what to stop after instead of "output nothing else". On nano, use closed outputs only: labels, fixed choices or short JSON.
- **Context:** 400,000 tokens, 128,000 out.

## GPT-5.4 mini writing rules

### GPT-5.4 mini: Put critical rules first and spell out order
- **Do:** Use this order: task, critical rule, exact step sequence, edge cases, output format, one correct example.
- **When:** `gpt-5.4-mini` and `gpt-5.4-nano`
- **Because:** The model is more literal, makes fewer assumptions, and is weaker on implicit workflows.
- **Before:** "Process the refund using the tools and be careful."
- **After:** "Task: process one refund. Rule: never refund above the paid amount. Steps: 1. get_order 2. compare amounts 3. refund 4. report. If the order is missing, stop after step 1 and say so. Output: {order_id, amount, status}. Example: {\"order_id\":\"A1\",\"amount\":12,\"status\":\"refunded\"}"

### GPT-5.4 mini: Define behavior under ambiguity
- **Do:** Say what to do when inputs are missing or conflicting, and whether follow-up questions are wanted.
- **Because:** It will not reliably infer an unstated edge-case policy.
- **Before:** "Tag each email."
- **After:** "Tag each email. If two tags fit, use the first in the list. Do not ask questions."

### GPT-5.4 mini: Separate acting from reporting
- **Do:** Instruct it first to perform the action, then to report the result.
- **When:** With tools
- **Before:** "Update the record and summarize."
- **After:** "First call update_record. After it returns, report the new value in one line."

## GPT-5.4 nano writing rules

### GPT-5.4 nano: Keep the task narrow and route the rest
- **Do:** Give one bounded decision with a closed answer set, and send ambiguous or planning-heavy inputs to a stronger model.
- **Because:** It is built for narrow, bounded work only.
- **Before:** "Read this message and handle it."
- **After:** "Return exactly one label: billing, bug, other, unclear." (Send every `unclear` to a larger model.)

## GPT-5.4 mini and nano: what tends to go wrong

- Mini skips steps that were only implied, treats unspecified cases inconsistently and asks unwanted questions. State each of these.
- Nano fails on planning, ambiguity and multi-step work.

## Moving a prompt to GPT-5.4 mini or nano

- From o4-mini or GPT-4.1 mini to mini, and from GPT-4.1 nano to nano: rewrite in the order given in the first rule.
