# Connectors and links to other services

> **Experimental: not verified, not tested here.** Read [what to check first](01-read-before-installing.md) before you install anything. The makers can change these projects at any time.

These let Claude reach other services, files or AI models, so they can see or send more than a skill does. **None of them is an official Claude connector.** For everyday services such as email or calendar, use the official ones in Claude's own directory first. Entries run from lower to higher risk.

"Last change" is the latest commit seen on 2026-12-23. Star counts carry the date they were seen and show interest, not quality. "Maker claim" means the only evidence comes from whoever built it.

## On your own computer

### 1. qmd

> **Before you use it.** Risk: Medium. Reads the folders you choose and downloads three AI models on first use. By default the search runs on your computer.

- **What it does:** searches your own notes and documents on your computer, so Claude reads only the parts that match.
- **Link and maker:** [tobi/qmd](https://github.com/tobi/qmd), Tobi Lütke. MIT. Last change 2026-12-18.
- **Works with:** Claude Desktop, Claude Code.
- **Attention:** 30,600 stars (2026-10-22). One user reports searching a Markdown wiki with it [CX-13].
- **Who says it works:** that user only; no test found.

### 2. Hybrid Assist

> **Before you use it.** Risk: Medium. Local by default; High if you turn on hosted models.

- **What it does:** sends long reading and drafting to a model on your own computer, then has Claude check the result.
- **Link and maker:** [jeethk/hybrid-assist](https://github.com/jeethk/hybrid-assist), Jeethendra Kumar. MIT. Last change 2026-12-08. Needs Python and Ollama, and ideally a graphics card with 12 GB.
- **Attention:** none: 0 stars (2026-12-09).
- **Who says it works:** the maker's 70 sessions: 47% to 73% less Claude usage on very large inputs [CX-21] (maker claim, two or three runs per setup).

## To an outside service

### 3. Codex plugin for Claude Code

> **Before you use it.** Risk: High. Your code goes to OpenAI. Leave the automatic "review gate" off: its own page warns that it can drain usage.

- **What it does:** has OpenAI's Codex review or challenge Claude's work.
- **Link and maker:** [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc), OpenAI. Apache-2.0. **Last change 2026-07-07**, just inside six months. Needs a ChatGPT account, free included.
- **Attention:** 35,800 stars (2026-12-07).
- **Who says it works:** a user running Codex as a reviewer from Claude Code found valid problems in the first rounds [CX-19]. That used Codex directly, not this plugin.

### 4. notebooklm-py

> **Before you use it.** Risk: High. Unofficial, and it stores live Google sign-in cookies on your computer [CX-29]. Anyone who gets that file could act as you. Google can also break it at any time. Use only a separate Google account with public material.

- **What it does:** lets Claude add sources, ask questions and create audio, slides and quizzes in NotebookLM, now named Gemini Notebook.
- **Link and maker:** [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py), Teng Lin. MIT. Last change 2026-12-20.
- **Works with:** Claude Desktop, Claude Code; the Claude app only if you host it yourself.
- **Attention:** 19,900 stars (2026-10-24).
- **Who says it works:** no independent test found.
