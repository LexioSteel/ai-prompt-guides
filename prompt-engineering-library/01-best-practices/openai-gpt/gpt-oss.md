# gpt-oss (`gpt-oss-120b`, `gpt-oss-20b`)

Last verified: 2026-12-23

Status: active open-weight models, Apache 2.0 [OAI-04]. The hosted API rate limits shown for `gpt-oss-120b` are zero, so plan to self-host or use another provider (inference) [OAI-32].

## Model purpose
120b: the most powerful open-weight model. 20b: medium-sized, low latency [OAI-04].

## Context window
120b: 131,072 tokens; 131,072 maximum output; knowledge cutoff 2024-06-01 [OAI-32]. 20b: the same limits and cutoff; effort `low`, `medium` or `high` [OAI-51].

## Reasoning or effort controls
Write `Reasoning: low`, `medium` or `high` in the system message; default `medium` [OAI-28].

## Parameters (supported / unsupported)
Text only [OAI-32]. Sampling settings are not covered in the harmony article [OAI-28].

## Output-format control
Add a "Response Formats" section with a JSON Schema at the end of the developer message. The prompt only influences the output; enforcement needs a grammar at sampling time [OAI-28].

## Tool use
Define functions in the developer message in a TypeScript-like `functions` namespace. Built-in browser and Python tools go in the system message [OAI-28].

## Practices

### 1. Put instructions in the developer message
- **Practice:** Reserve the system message for identity, dates, reasoning level, channels and built-in tools. Put your actual instructions in the developer message.
- **Applies to:** `gpt-oss-120b`, `gpt-oss-20b`, when you build the raw prompt. Hosted APIs and runtimes such as Ollama format it for you.
- **Why it works:** The harmony format resolves conflicts in the order system, developer, user, assistant, tool.
- **Example:**
  - Before: system: "You are a tax assistant. Answer in French."
  - After: system: "Reasoning: medium" plus the standard metadata; developer: "You are a tax assistant. Answer in French."
- **Evidence:** [OAI-28], T1, High

### 2. Keep the analysis channel private and prune it
- **Practice:** Show users only the `final` channel. Drop earlier analysis after a final answer, but keep it while tool calls are pending.
- **Applies to:** `gpt-oss-120b`, `gpt-oss-20b`, self-hosted
- **Why it works:** The analysis channel is not held to the same safety standards as the final answer.
- **Example:**
  - Before: resending the full transcript, including analysis
  - After: resending only user turns and final answers; analysis kept only between a tool call and its result
- **Evidence:** [OAI-28], T1, High

## Known failure modes
The models should not be used without the harmony format [OAI-28].

## Changes from the previous version
Not applicable; no predecessor is described in the pages opened.
