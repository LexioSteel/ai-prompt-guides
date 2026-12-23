# Open-source tools

Last verified: 2026-12-23

Programs that run beside Claude. **Before installing a "token saver", read this:** cutting tokens is not the same as cutting cost. In 2,908 paired, billed runs, one compressor cut tool-output tokens 38.4% while cost rose 6.8% [TK-87] (preprint). JetBrains found rtk raised median cost 7.6% at low effort and changed nothing at high effort, against an advertised 60-90% saving [TK-90]. Such tools are in [rejected-candidates.md](rejected-candidates.md).

| Rank | Name | Goal | Score /15 |
|---|---|---|---|
| 1 | [DSPy](#1-dspy) | Prompt optimization | 13 |
| 2 | [ccusage](#2-ccusage) | Token usage | 12 |
| 3 | [Inspect](#3-inspect) | Auditing and evaluation | 11 |
| 4 | [GEPA](#4-gepa) | Prompt optimization | 11 |
| 5 | [Sandbox Runtime (srt)](#5-sandbox-runtime-srt) | Workflow efficiency (fewer approvals); safety | 11 |
| 6 | [Langfuse](#6-langfuse) | Auditing and evaluation; token usage | 10 |
| 7 | [promptfoo](#7-promptfoo) | Auditing and evaluation; prompt optimization | 10 |
| 8 | [Opik](#8-opik) | Auditing and evaluation | 10 |

## How entries were scored

Every entry passed five gates: clear open-source license (or official provider status for connectors), not archived, activity since 2026-06-22, usable documentation, and confirmed Claude compatibility. A gate that an opened page could not confirm counts as failed.

| Score | Evidence | Maintenance | Trust | Fit | Overhead |
|---|---|---|---|---|---|
| 3 | Peer-reviewed | Dated release since 2026-11-22 | Official, public or academic publisher with narrow access | Direct effect on a goal | Nothing to install or sign in to |
| 2 | One official or independent measurement | Older dated release, or recent commits only | Identified publisher with wide access, hooks, or fixed flaws | Narrow or indirect | One install or sign-in |
| 1 | Documentation or maintainer claim | Only a documentation date | Notable unresolved concern | Marginal | Keys, dataset or service |
| 0 | None, or contrary evidence | None | Serious concern | None | Heavy infrastructure |

Maintenance also counts issue response, measured on 2026-12-23 over issues opened from 2026-09-23 to 2026-12-09 [TK-179]: **one point off when fewer than 10% were closed and fewer than 30% got any reply**, with at least 20 issues. Replies can come from bots, and closing can be automatic, so a high rate earns nothing extra. Hosted services without a public repository were not measurable. Figures are in [rejected-candidates.md](rejected-candidates.md#issue-response). Stars only decided which tied entries made the cut; order among equal scores is not a ranking.

## 1. DSPy

- **Link:** https://github.com/stanfordnlp/dspy
- **Publisher:** Stanford NLP and contributors [TK-92]
- **License:** MIT [TK-92]
- **Last activity:** 2026-12-18 (v3.5.1) [TK-92]
- **Goal served:** Prompt optimization
- **Works with:** API (Anthropic provider documented) [TK-93]
- **What it does:** Python framework: you declare inputs, outputs and a metric, and its optimizers write and tune the prompts. Includes the GEPA optimizer [TK-92] [TK-94].
- **Setup and access:** `pip install dspy`, set an Anthropic key [TK-93]. Needs examples and a scoring function. Your data goes to the model provider you choose.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 3 | Peer-reviewed: its GEPA optimizer beat MIPROv2 by over 10% across six tasks [TK-89] |
| Maintenance | 3 | Dated release within 30 days; 7 since 2026-06-22 [TK-92] |
| Trust | 3 | Academic origin, runs locally, MIT |
| Fit | 3 | Replaces manual prompt tweaking with measured search |
| Overhead | 1 | Python, dataset and metric required; optimization runs cost tokens |
| **Total** | **13/15** | |

- **Main limitation:** Overkill for one-off chat prompts. The setup page's only Claude example is Sonnet 4.5 [TK-93]; the paper abstract does not report Claude results.
- **Evidence label:** Peer-reviewed (T2)
- **What users say:** 13 of 26 Hacker News comments that discuss it are positive, 2 negative and 2 mixed. Critics cite heavy dependencies and results that are hard to generalize [COM-18] (Community exception, Low).
- **Sources:** [TK-92] [TK-93] [TK-94] [TK-89] [COM-18]

## 2. ccusage

- **Link:** https://github.com/ccusage/ccusage
- **Publisher:** ccusage [TK-95]
- **License:** MIT [TK-95]
- **Last activity:** 2026-12-20 (v20.1.4) [TK-95]
- **Goal served:** Token usage
- **Works with:** Claude Code
- **What it does:** Turns local Claude Code logs into daily, weekly, monthly, session and five-hour-window reports of tokens and estimated cost [TK-95].
- **Setup and access:** `npx ccusage@latest`; no account [TK-95]. Reads local session logs. Sends at most one usage ping a day (no log content); disable with `ccusage telemetry disable` [TK-95].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | A meter: it reports usage and does not reduce it; accuracy not independently checked |
| Maintenance | 3 | 39 releases since 2026-06-22 [TK-95] |
| Trust | 2 | Local processing and opt-out telemetry; community maintainer |
| Fit | 3 | You cannot cut what you do not measure; adds history that `/usage` lacks (inference) |
| Overhead | 3 | One command, no context cost |
| **Total** | **12/15** | |

- **Main limitation:** Try the built-in `/usage` first: it also attributes usage to skills, subagents, plugins and MCP servers and recommends fixes [TK-02]. Dollar figures are estimates, not your bill (inference).
- **Evidence label:** Maintainer claim
- **Sources:** [TK-95] [TK-02]

## 3. Inspect

- **Link:** https://github.com/UKGovernmentBEIS/inspect_ai
- **Publisher:** UK AI Security Institute [TK-96]
- **License:** MIT [TK-96]
- **Last activity:** 2026-12-16 (v0.3.298) [TK-96]
- **Goal served:** Auditing and evaluation
- **Works with:** API (Anthropic provider with caching and computer use) [TK-97]
- **What it does:** Evaluation framework with tool use, multi-turn tests, model grading and over 200 ready-made evaluations [TK-96].
- **Setup and access:** `pip install inspect-ai` and the `anthropic` package, set a key [TK-97]. Runs locally; prompts go to the model provider.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Created by a government evaluation body; no benefit study opened |
| Maintenance | 3 | 57 releases since 2026-06-22 [TK-96] |
| Trust | 3 | Government publisher, MIT, local |
| Fit | 3 | Rigorous, repeatable evaluation of prompts and agents |
| Overhead | 1 | Python and evaluation design required |
| **Total** | **11/15** | |

- **Main limitation:** Still versioned 0.3, and more than most people need for comparing two prompts.
- **Evidence label:** Maintainer documentation
- **Sources:** [TK-96] [TK-97]

## 4. GEPA

- **Link:** https://github.com/gepa-ai/gepa
- **Publisher:** gepa-ai [TK-94]
- **License:** MIT [TK-94]
- **Last activity:** 2026-07-15 (v0.1.4) [TK-94]; repository push 2026-12-14 [TK-01]
- **Goal served:** Prompt optimization
- **Works with:** API (works with Claude through its API) [TK-94]
- **What it does:** Optimizes any text, such as prompts, skills or configurations, by having a model read failure traces and propose edits, keeping the best variants [TK-94].
- **Setup and access:** `pip install gepa`; supply examples, a metric and two models [TK-94]. The maintainer recommends using it through DSPy for pipelines [TK-94].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 3 | ICLR 2026 oral: beats GRPO by 6% on average with up to 35 times fewer rollouts [TK-89] |
| Maintenance | 2 | Last dated release 2026-07-15 [TK-94] |
| Trust | 2 | Research team; early version number |
| Fit | 3 | Direct prompt optimization |
| Overhead | 1 | Needs a metric and dataset; each run costs tokens |
| **Total** | **11/15** | |

- **Main limitation:** Use it standalone only if you are not using DSPy. Business savings in its README are maintainer claims.
- **Evidence label:** Peer-reviewed (T2)
- **Sources:** [TK-94] [TK-89] [TK-01]

## 5. Sandbox Runtime (srt)

- **Link:** https://github.com/anthropics/sandbox-runtime
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-98]
- **Last activity:** 2026-12-18 (v0.0.84) [TK-98]
- **Goal served:** Workflow efficiency (fewer approvals); safety
- **Works with:** Claude Code and local MCP servers [TK-98]
- **What it does:** Restricts which files and network hosts a command or local MCP server can reach, using operating-system controls instead of a container [TK-98].
- **Setup and access:** Built into Claude Code: turn sandboxing on in settings [TK-06]. Standalone: `npm install -g @anthropic-ai/sandbox-runtime`, then prefix the MCP server command with `srt` [TK-98].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 2 | Anthropic measured 84% fewer permission prompts in internal use [TK-17]; not independent |
| Maintenance | 3 | 28 releases since 2026-06-22 [TK-98] |
| Trust | 2 | Official, but a beta preview; a network-restriction flaw was fixed in 0.0.16 [TK-35] |
| Fit | 2 | Fewer interruptions; indirect effect on output |
| Overhead | 2 | Allowlists need tuning; no context cost |
| **Total** | **11/15** | |

- **Main limitation:** Anthropic says Bash sandboxing is not a security boundary: use a container or virtual machine for hostile code. Hooks and local MCP servers run outside it unless wrapped [TK-06].
- **Evidence label:** Official measured result; fixed advisory
- **Sources:** [TK-98] [TK-35] [TK-06] [TK-17]

## 6. Langfuse

- **Link:** https://github.com/langfuse/langfuse
- **Publisher:** Langfuse [TK-101]
- **License:** MIT except the `ee` folders [TK-101]
- **Last activity:** 2026-12-02 (Python SDK v5.3.0) [TK-102]; repository push 2026-12-22 [TK-01]
- **Goal served:** Auditing and evaluation; token usage
- **Works with:** Claude Code (plugin) [TK-65] and API
- **What it does:** Records traces, versions prompts, and runs evaluations with model judges, code or human labels [TK-101]. The Claude Code plugin logs each turn, tool call and token count [TK-65] [TK-103].
- **Setup and access:** Create a project, install the `langfuse-observability` plugin and enter keys [TK-103]. Cloud or self-hosted. It captures your prompts, Claude's replies, and tool inputs and outputs [TK-103].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit; features documented |
| Maintenance | 3 | 30 SDK releases since 2026-06-22 [TK-102] |
| Trust | 2 | Open core, but full transcripts leave your machine on cloud; four advisories, none above moderate [TK-104] |
| Fit | 3 | Shows what prompts did and what they cost over time |
| Overhead | 1 | Account or self-hosted service, keys and a hook |
| **Total** | **10/15** | |

- **Main limitation:** The manual hook depends on SDK 4.x internals, so do not install SDK 5 for it [TK-103]. Self-hosted instances report usage statistics unless disabled [TK-101].
- **Evidence label:** Maintainer documentation; fixed advisories
- **Sources:** [TK-101] [TK-102] [TK-103] [TK-104] [TK-65] [TK-01]

## 7. promptfoo

- **Link:** https://github.com/promptfoo/promptfoo
- **Publisher:** promptfoo, now part of OpenAI [TK-99]
- **License:** MIT [TK-99]
- **Last activity:** 2026-12-13 (v0.128.0) [TK-99]
- **Goal served:** Auditing and evaluation; prompt optimization
- **Works with:** API; separate Claude Agent SDK provider for agent tests [TK-100]
- **What it does:** Compares prompts and models side by side against test cases, in the terminal or a web view, and red-teams applications for vulnerabilities [TK-99].
- **Setup and access:** `npx promptfoo@latest`, an Anthropic key and a config file [TK-99]. The maintainer says evaluations run locally [TK-99]; prompts still go to the model provider.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit opened |
| Maintenance | 3 | 15 releases since 2026-06-22 [TK-99] |
| Trust | 2 | MIT and local, but owned by a direct Anthropic competitor |
| Fit | 3 | Fastest route found to a side-by-side prompt test |
| Overhead | 1 | Config file, test cases and API spend |
| **Total** | **10/15** | |

- **Main limitation:** Ownership is worth weighing when you compare Claude with OpenAI models. The Anthropic provider page lists Claude 5.5 models and effort settings but not Opus 5.6 [TK-100].
- **Evidence label:** Maintainer documentation
- **Sources:** [TK-99] [TK-100]

## 8. Opik

- **Link:** https://github.com/comet-ml/opik
- **Publisher:** Comet [TK-105]
- **License:** Apache-2.0 [TK-105]
- **Last activity:** 2026-12-22 (v2.5.13) [TK-105]
- **Goal served:** Auditing and evaluation
- **Works with:** Claude Code (plugin and MCP server) and API [TK-105]
- **What it does:** Traces, scores and evaluates model applications; Claude Code can read traces and run evaluations from chat [TK-105].
- **Setup and access:** One setup command with `uv`, plus a cloud account or self-hosted server [TK-105]. Captures application prompts and outputs.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit opened |
| Maintenance | 3 | Release on 2026-12-22 [TK-105] |
| Trust | 2 | Identified vendor; trace content is stored in the service |
| Fit | 3 | Direct evaluation and tracing |
| Overhead | 1 | Account or server and instrumentation |
| **Total** | **10/15** | |

- **Main limitation:** Same job as Langfuse: choose one. Prefer Langfuse if tracing Claude Code sessions is the aim, because that integration was confirmed in detail.
- **Evidence label:** Maintainer documentation
- **Sources:** [TK-105]
