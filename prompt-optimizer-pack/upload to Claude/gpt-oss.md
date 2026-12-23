# gpt-oss 120b and 20b: prompting and settings guide

Use when the target is `gpt-oss-120b` or `gpt-oss-20b`, OpenAI's open models, usually self-hosted. Text only. Combine with `gpt-general.md`.

## gpt-oss settings

- **Effort:** write `Reasoning: low`, `medium` or `high` in the system message; default `medium`.
- **Format:** these models need the harmony format. Runtimes such as Ollama and hosted APIs apply it for you.
- **JSON:** put a "Response Formats" section with a JSON Schema at the end of the developer message. Strict enforcement needs a grammar in the runtime.
- **Tools:** define functions in the developer message, in a TypeScript-like `functions` namespace. Built-in browser and Python tools go in the system message.
- **Context:** 131,072 tokens.

## gpt-oss writing rules

### gpt-oss: Put instructions in the developer message
- **Do:** Reserve the system message for identity, dates, reasoning level, channels and built-in tools. Put your actual instructions in the developer message.
- **When:** `gpt-oss-20b`, when you build the raw prompt. Hosted APIs and runtimes such as Ollama format it for you
- **Because:** The harmony format resolves conflicts in the order system, developer, user, assistant, tool.
- **Before:** system: "You are a tax assistant. Answer in French."
- **After:** system: "Reasoning: medium" plus the standard metadata; developer: "You are a tax assistant. Answer in French."

### gpt-oss: Keep the analysis channel private and prune it
- **Do:** Show users only the `final` channel. Drop earlier analysis after a final answer, but keep it while tool calls are pending.
- **When:** `gpt-oss-20b`, self-hosted
- **Because:** The analysis channel is not held to the same safety standards as the final answer.
- **Before:** resending the full transcript, including analysis
- **After:** resending only user turns and final answers; analysis kept only between a tool call and its result
