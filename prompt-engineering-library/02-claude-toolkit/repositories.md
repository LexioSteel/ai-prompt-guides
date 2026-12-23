# Repositories

Last verified: 2026-12-23

Source collections to read, copy from or install from. Individual skills are in [skills.md](skills.md).

| Rank | Name | Goal | Score /15 |
|---|---|---|---|
| 1 | [Claude Cookbooks](#1-claude-cookbooks) | Prompt optimization; token usage; evaluation | 12 |
| 2 | [Claude Plugins Official](#2-claude-plugins-official) | Workflow efficiency; general use | 11 |
| 3 | [Agent Skills for Context Engineering](#3-agent-skills-for-context-engineering) | Token usage; evaluation | 10 |
| 4 | [Spec Kit](#4-spec-kit) | Workflow efficiency; output quality | 10 |
| 5 | [OpenSpec](#5-openspec) | Workflow efficiency; output quality | 10 |
| 6 | [Knowledge Work Plugins](#6-knowledge-work-plugins) | General use; workflow efficiency | 9 |
| 7 | [wshobson/agents](#7-wshobsonagents) | Workflow efficiency (software) | 9 |
| 8 | [claude-skills (alirezarezvani)](#8-claude-skills-alirezarezvani) | General use; workflow efficiency | 9 |

## How entries were scored

Every entry passed five gates: clear open-source license (or official provider status for connectors), not archived, activity since 2026-06-22, usable documentation, and confirmed Claude compatibility. A gate that an opened page could not confirm counts as failed.

| Score | Evidence | Maintenance | Trust | Fit | Overhead |
|---|---|---|---|---|---|
| 3 | Peer-reviewed | Dated release since 2026-11-22 | Official, public or academic publisher with narrow access | Direct effect on a goal | Nothing to install or sign in to |
| 2 | One official or independent measurement | Older dated release, or recent commits only | Identified publisher with wide access, hooks, or fixed flaws | Narrow or indirect | One install or sign-in |
| 1 | Documentation or maintainer claim | Only a documentation date | Notable unresolved concern | Marginal | Keys, dataset or service |
| 0 | None, or contrary evidence | None | Serious concern | None | Heavy infrastructure |

Maintenance also counts issue response, measured on 2026-12-23 over issues opened from 2026-09-23 to 2026-12-09 [TK-179]: **one point off when fewer than 10% were closed and fewer than 30% got any reply**, with at least 20 issues. Replies can come from bots, and closing can be automatic, so a high rate earns nothing extra. Hosted services without a public repository were not measurable. Figures are in [rejected-candidates.md](rejected-candidates.md#issue-response). Stars only decided which tied entries made the cut; order among equal scores is not a ranking.

## 1. Claude Cookbooks

- **Link:** https://github.com/anthropics/claude-cookbooks
- **Publisher:** Anthropic (official)
- **License:** MIT [TK-29]
- **Last activity:** 2026-12-22 (last push) [TK-01]
- **Goal served:** Prompt optimization; token usage; evaluation
- **Works with:** API
- **What it does:** Runnable notebooks covering evals, prompt caching, tool use, agent patterns, context management and cost [TK-29]. The cost-optimization notebook applies cost levers one at a time against an eval and reports the effect of each [TK-18]. The metaprompt notebook drafts a first prompt from a task description [TK-19].
- **Setup and access:** Read on GitHub or the cookbook site; to run, set a Claude API key. Running the whole cost notebook costs about $40 in API credits [TK-18]. No access to your data beyond what you pass in.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 2 | Official, reproducible measurements, e.g. 32% cheaper than no caching on its insurance-claims task [TK-18]; small sample (10 tasks) |
| Maintenance | 1 | Pushed 2026-12-22 [TK-01]; no dated releases seen; one point off: 9% of 22 recent issues closed, 14% answered [TK-179] |
| Trust | 3 | Anthropic, MIT, you run it yourself |
| Fit | 3 | Directly teaches evals, prompting and cost control |
| Overhead | 3 | Reading needs no install and adds no context |
| **Total** | **12/15** | |

- **Main limitation:** Uneven age: the metaprompt dates from March 2024, covers single-turn prompts only, and says its output is not guaranteed optimal [TK-19].
- **Evidence label:** Official measured results (one task, small sample)
- **Sources:** [TK-29] [TK-01] [TK-18] [TK-19] [TK-179]

## 2. Claude Plugins Official

- **Link:** https://github.com/anthropics/claude-plugins-official
- **Publisher:** Anthropic (official directory)
- **License:** Apache-2.0 for the repository; each linked plugin carries its own license [TK-28]
- **Last activity:** 2026-12-21 (last push) [TK-01]
- **Goal served:** Workflow efficiency; general use
- **Works with:** Claude Code; many plugins also load in Cowork and, in part, chat [TK-11]
- **What it does:** Anthropic-managed marketplace. `/plugins` holds plugins Anthropic maintains; `/external_plugins` holds third-party ones [TK-28].
- **Setup and access:** `/plugin install <name>@claude-plugins-official`, or browse in `/plugin > Discover` [TK-28]. Access depends on the plugin; listing pages flag those that can run code without asking [TK-12].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Catalogue; no measured benefit published |
| Maintenance | 2 | Pushed 2026-12-21 [TK-01]; no dated releases seen |
| Trust | 2 | Anthropic runs it but says it cannot verify what third-party plugins contain or whether they change [TK-28] |
| Fit | 3 | Main install source for the skills in this folder |
| Overhead | 3 | Nothing loads until you install a plugin |
| **Total** | **11/15** | |

- **Main limitation:** Inclusion is not a security audit; check each plugin's license and hooks.
- **Evidence label:** Official documentation only
- **Sources:** [TK-28] [TK-01] [TK-11] [TK-12]

## 3. Agent Skills for Context Engineering

- **Link:** https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering
- **Publisher:** Muratcan Koylan [TK-139]
- **License:** MIT [TK-139]
- **Last activity:** 2026-11-27 (last push) [TK-01]
- **Goal served:** Token usage; evaluation; output quality
- **Works with:** Claude Code
- **What it does:** Eighteen skills on keeping context small and useful, including compression, degradation, memory, tool design, multi-agent patterns and evaluation [TK-139].
- **Setup and access:** `/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering`, then `/plugin install context-engineering@context-engineering-marketplace`. Or copy one skill folder into `.claude/skills/`, keeping its `references/` folder [TK-139]. The page does not mention hooks or permissions.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | The published test measures whether the right skill is chosen (84% on Claude Opus 4.7), not whether answers improve [TK-139] |
| Maintenance | 2 | Pushed 2026-11-27 [TK-01]; no dated release seen |
| Trust | 2 | Identified individual; the page does not describe permissions |
| Fit | 3 | Teaches context saving and evaluation directly |
| Overhead | 2 | One install; each description sits in context, so copy only what you need |
| **Total** | **10/15** | |

- **Main limitation:** Aimed at people building agents; of less use for chat prompts.
- **Evidence label:** Maintainer claim
- **Sources:** [TK-139] [TK-01]

## 4. Spec Kit

- **Link:** https://github.com/github/spec-kit
- **Publisher:** GitHub (official) [TK-120]
- **License:** MIT [TK-120]
- **Last activity:** 2026-12-22 (last push) [TK-01]
- **Goal served:** Workflow efficiency; output quality
- **Works with:** Claude Code; the integration writes skills to `.claude/skills` [TK-154]
- **What it does:** Turns an idea into a specification, a plan and a task list before any code is written, with one command for each step [TK-120].
- **Setup and access:** Needs Python 3.11 and `uv`. Install `specify-cli`, then run `specify init my-project --integration claude` (flag assembled from the general pattern and the `claude` key) [TK-120] [TK-154]. Writes files in your project.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No accepted benchmark. In a small test by the maker of a rival tool, it scored about the same as OpenSpec (10 against 11 of 26) [COM-21] (Community exception) |
| Maintenance | 2 | Pushed 2026-12-22 [TK-01]; no dated release seen |
| Trust | 3 | GitHub, MIT; works on local project files |
| Fit | 3 | Direct effect on multi-step software work |
| Overhead | 1 | Python tool, project files and several steps per feature |
| **Total** | **10/15** | |

- **Main limitation:** Too heavy for small changes (inference). Superpowers covers similar planning steps: choose one.
- **Evidence label:** Maintainer documentation
- **Sources:** [COM-21] [TK-120] [TK-154] [TK-01]

## 5. OpenSpec

- **Link:** https://github.com/Fission-AI/OpenSpec
- **Publisher:** Fission-AI [TK-161]
- **License:** MIT [TK-161]
- **Last activity:** 2026-12-23 (last push) [TK-01]; newest release seen v2.2.0, 2026-11-24 [TK-162]
- **Goal served:** Workflow efficiency; output quality
- **Works with:** Claude Code; writes skills to `.claude/skills/` [TK-164]
- **What it does:** Agrees a short change proposal, specification and task list with you before Claude writes code, then archives the result as a living specification [TK-161].
- **Setup and access:** Install the program (standalone, or through npm with Node.js 22.12 or later), then run `openspec init` in your project [TK-163]. Writes files in the project. Sends anonymous usage counts unless you set `OPENSPEC_TELEMETRY=0` [TK-161].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No accepted benchmark; community tests are small [COM-20] [COM-21] |
| Maintenance | 3 | Dated release since 2026-11-22 [TK-162]; 44% of recent issues closed [TK-179] |
| Trust | 2 | Identified publisher; telemetry on by default |
| Fit | 3 | Direct effect on multi-step software work |
| Overhead | 1 | Extra program, project files and several steps per feature |
| **Total** | **10/15** | |

- **Main limitation:** Same job as Spec Kit: choose one. A hands-on comparison found it lighter, with about 250 lines of plan against 800, and suited to small or experienced teams [COM-20] (Community exception, Low; October 2025 versions).
- **Evidence label:** Community comparison only
- **Sources:** [TK-161] [TK-162] [TK-163] [TK-164] [TK-01] [TK-179] [COM-20] [COM-21]

## 6. Knowledge Work Plugins

- **Link:** https://github.com/anthropics/knowledge-work-plugins
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-30]
- **Last activity:** 2026-12-18 (last push) [TK-01]
- **Goal served:** General use; workflow efficiency
- **Works with:** Cowork (primary) and Claude Code [TK-30]
- **What it does:** Eleven role plugins, including productivity, product management, marketing, legal, finance, data and enterprise search, each bundling skills with suggested connectors [TK-30].
- **Setup and access:** Install from the marketplace, or in Claude Code add `anthropics/knowledge-work-plugins` as a marketplace. Edit the skill text and `.mcp.json` to fit your tools [TK-30]. Data access is whatever the connectors you link allow.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit published |
| Maintenance | 1 | Pushed 2026-12-18 [TK-01]; no dated releases seen; one point off: 3% of 36 recent issues closed, 28% answered [TK-179] |
| Trust | 3 | Anthropic, Apache-2.0, readable text files |
| Fit | 2 | Broad office use; helps only if your role matches |
| Overhead | 2 | One install, but useful plugins need several connectors linked |
| **Total** | **9/15** | |

- **Main limitation:** Pull requests are not actively maintained [TK-30]; generic until you add your own terminology.
- **Evidence label:** Official documentation only
- **Sources:** [TK-30] [TK-01] [TK-179]

## 7. wshobson/agents

- **Link:** https://github.com/wshobson/agents
- **Publisher:** wshobson [TK-140]
- **License:** MIT; external plugins have their own licenses [TK-140]
- **Last activity:** 2026-12-22 (last push) [TK-01]
- **Goal served:** Workflow efficiency (software)
- **Works with:** Claude Code, plus Codex, Cursor, Copilot and others [TK-140]
- **What it does:** A large catalog: 94 plugins with 202 agents, 185 skills and 105 commands, installed one plugin at a time [TK-140].
- **Setup and access:** `/plugin marketplace add wshobson/agents`, then one plugin, such as `/plugin install python-development@claude-code-workflows` [TK-140].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Structural checks only; the page says its quality scores do not prove a task succeeds [TK-140] |
| Maintenance | 2 | Pushed 2026-12-22 [TK-01]; no dated release seen |
| Trust | 2 | Identified publisher; large bundle, some external code |
| Fit | 2 | Useful for software work, narrow otherwise |
| Overhead | 2 | One plugin at a time |
| **Total** | **9/15** | |

- **Main limitation:** Size invites over-installing. If `ANTHROPIC_API_KEY` is set, model calls bill your API account [TK-140].
- **Evidence label:** Maintainer claim
- **Sources:** [TK-140] [TK-01]

## 8. claude-skills (alirezarezvani)

- **Link:** https://github.com/alirezarezvani/claude-skills
- **Publisher:** alirezarezvani [TK-141]
- **License:** MIT [TK-141]
- **Last activity:** 2026-12-05 (last push) [TK-01]
- **Goal served:** General use; workflow efficiency
- **Works with:** Claude Code and 12 other coding tools [TK-141]
- **What it does:** A large catalog of skills for engineering, product, marketing, research and other work, installed one bundle at a time. It includes a persona-based adversarial review skill [TK-141].
- **Setup and access:** `/plugin marketplace add alirezarezvani/claude-skills`, then one bundle, such as `/plugin install engineering-skills@claude-code-skills` [TK-141]. Includes command-line scripts and a hook, so read what you install.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit published |
| Maintenance | 2 | Pushed 2026-12-05 [TK-01]; 67% of 21 recent issues closed [TK-179] |
| Trust | 2 | Identified individual; large bundle with scripts and a hook |
| Fit | 2 | Broad, but rarely specific to your work |
| Overhead | 2 | One bundle at a time |
| **Total** | **9/15** | |

- **Main limitation:** Last place, won on the star tie-break. The page gives three different skill counts and no results [TK-141].
- **Evidence label:** Maintainer claim
- **Sources:** [TK-141] [TK-01] [TK-179]
