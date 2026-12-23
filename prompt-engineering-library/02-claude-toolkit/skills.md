# Skills

Last verified: 2026-12-23

Skills are instruction packages Claude loads when relevant. Keep few: a benchmark found focused skills with at most three modules beat larger bundles, and curated skills raised average pass rates from 33.9% to 50.5% [TK-84] (preprint). A reanalysis put the lift at 15.3 points after removing grader problems [TK-85] (preprint). Run `/skill-doctor` in Claude Code to see what each skill costs and drop unused ones [TK-03].

**License warning:** the `anthropics/skills` repository has no single license. `skill-creator` and `claude-api` are Apache-2.0 [TK-22] [TK-23]. The `docx` skill is proprietary: no copying outside Anthropic services, no derivatives [TK-21]. Check each skill's LICENSE.txt.

| Rank | Name | Goal | Score /15 |
|---|---|---|---|
| 1 | [CLAUDE.md Management](#1-claudemd-management) | Token usage; output quality | 12 |
| 2 | [Claude Code Setup](#2-claude-code-setup) | Workflow efficiency | 12 |
| 3 | [Ponytail](#3-ponytail) | Token usage; output quality (software work) | 12 |
| 4 | [claude-api](#4-claude-api) | Prompt optimization; token usage; evaluation | 11 |
| 5 | [skill-creator](#5-skill-creator) | Output quality; evaluation; prompt optimization | 11 |
| 6 | [Superpowers](#6-superpowers) | Output quality (software work) | 11 |
| 7 | [Code Review plugin](#7-code-review-plugin) | Auditing | 11 |
| 8 | [Frontend Design](#8-frontend-design) | Output quality (web design) | 11 |

Looking for a "Council" skill? See [Council skills compared](#council-skills-compared). None reached the cut, but two are usable today.

## How entries were scored

Every entry passed five gates: clear open-source license (or official provider status for connectors), not archived, activity since 2026-06-22, usable documentation, and confirmed Claude compatibility. A gate that an opened page could not confirm counts as failed.

| Score | Evidence | Maintenance | Trust | Fit | Overhead |
|---|---|---|---|---|---|
| 3 | Peer-reviewed | Dated release since 2026-11-22 | Official, public or academic publisher with narrow access | Direct effect on a goal | Nothing to install or sign in to |
| 2 | One official or independent measurement | Older dated release, or recent commits only | Identified publisher with wide access, hooks, or fixed flaws | Narrow or indirect | One install or sign-in |
| 1 | Documentation or maintainer claim | Only a documentation date | Notable unresolved concern | Marginal | Keys, dataset or service |
| 0 | None, or contrary evidence | None | Serious concern | None | Heavy infrastructure |

Maintenance also counts issue response, measured on 2026-12-23 over issues opened from 2026-09-23 to 2026-12-09 [TK-179]: **one point off when fewer than 10% were closed and fewer than 30% got any reply**, with at least 20 issues. Replies can come from bots, and closing can be automatic, so a high rate earns nothing extra. Hosted services without a public repository were not measurable. Figures are in [rejected-candidates.md](rejected-candidates.md#issue-response). Stars only decided which tied entries made the cut; order among equal scores is not a ranking.

## 1. CLAUDE.md Management

- **Link:** https://claude.com/marketplace/plugins/claude-md-management
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-24]
- **Last activity:** 2026-12-18 (v1.0.0) [TK-61]
- **Goal served:** Token usage; output quality
- **Works with:** Claude Code
- **What it does:** Audits every CLAUDE.md file for clarity and conciseness, grades it, and proposes edits; `/revise-claude-md` captures lessons from a session [TK-61].
- **Setup and access:** `/plugin install claude-md-management@claude-plugins-official`. Reads your repository; shows diffs and applies them only with approval [TK-61].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit; the principle is official: CLAUDE.md loads at every session start, so keep it under 200 lines [TK-02] |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 3 | Anthropic; changes need approval |
| Fit | 3 | Trims context that every session pays for |
| Overhead | 2 | One install; its description sits in context every turn [TK-03] |
| **Total** | **12/15** | |

- **Main limitation:** It also proposes additions, which can lengthen the file: ask it to cut first.
- **Evidence label:** Official documentation only
- **Sources:** [TK-24] [TK-61] [TK-02] [TK-03]

## 2. Claude Code Setup

- **Link:** https://claude.com/marketplace/plugins/claude-code-setup
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-25]
- **Last activity:** 2026-12-18 (v1.0.1) [TK-62]
- **Goal served:** Workflow efficiency
- **Works with:** Claude Code
- **What it does:** Inspects a codebase and recommends the top one or two hooks, skills, connectors, subagents and commands for it [TK-62].
- **Setup and access:** `/plugin install claude-code-setup@claude-plugins-official`, then ask for automation recommendations. Read-only [TK-62].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit published |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 3 | Anthropic; read-only |
| Fit | 3 | Shortens setup and limits over-installing |
| Overhead | 2 | One install; its description sits in context every turn [TK-03]; can be removed after use |
| **Total** | **12/15** | |

- **Main limitation:** Recommendations are suggestions, not tested on your tasks.
- **Evidence label:** Official documentation only
- **Sources:** [TK-25] [TK-62] [TK-03]

## 3. Ponytail

- **Link:** https://github.com/DietrichGebert/ponytail
- **Publisher:** Dietrich Gebert [TK-158]
- **License:** MIT [TK-158]
- **Last activity:** 2026-12-14 (last push) [TK-01]; version 5.4.0 dated 2026-12-12 [COM-24]; the release page copy that was read stops at 5.3.3, 2026-10-29 [TK-159]
- **Goal served:** Token usage; output quality (software work)
- **Works with:** Claude Code [TK-158]
- **What it does:** Rules that make Claude write only the code the task needs, instead of extra features and layers [TK-158].
- **Setup and access:** `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail` [TK-158]. A session-start hook loads the rules [TK-160]. Usage data stays on your computer by default [TK-158].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 2 | JetBrains, 80 paired tasks on Sonnet 5: typical task about 10% cheaper, no quality loss detected [TK-160]. One accepted source; two community tests agree on direction |
| Maintenance | 3 | Release since 2026-11-22 [COM-24]; 38% of recent issues closed [TK-179] |
| Trust | 2 | Identified individual; runs hooks |
| Fit | 3 | Direct effect on cost and on over-built code |
| Overhead | 2 | One install; its rules load in every session |
| **Total** | **12/15** | |

- **Main limitation:** Coding only. Savings are large on open requests and near zero on tasks that are already narrow [TK-160] [COM-13].
- **Community tests:** Upstash, 480 sessions on Opus 5.5: 31% lower cost per task and 56% less code, with nearly equal pass rates [COM-13]. LangWatch, four sessions on one large change: 14% cheaper on average [COM-14]. (Community exception, Low)
- **Evidence label:** Independent measurement
- **Sources:** [TK-158] [TK-159] [TK-160] [TK-01] [TK-179] [COM-13] [COM-14] [COM-24]

## 4. claude-api

- **Link:** https://github.com/anthropics/skills/blob/main/skills/claude-api/LICENSE.txt
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-23]
- **Last activity:** 2026-12-22 (repository push) [TK-01]
- **Goal served:** Prompt optimization; token usage; evaluation
- **Works with:** Claude Code (bundled) and API projects [TK-03]
- **What it does:** Reference and guided workflows for Claude API code. `prompt-audit` flags instructions written for older models in prompts, skills and tool descriptions; `cost-optimize` profiles API spend; `build-eval` and `hillclimb` build an eval and improve against it; `migrate` moves code to a newer model [TK-03].
- **Setup and access:** Already in Claude Code: type `/claude-api prompt-audit`. Some subcommands need a recent version (`build-eval` and `hillclimb` v2.1.259, `cost-optimize` v2.1.247) [TK-03]. Reads your project; proposes changes as a diff.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Official documentation; no measured benefit |
| Maintenance | 1 | Repository pushed 2026-12-22 [TK-01]; ships with Claude Code; one point off: 6% of issues in `anthropics/skills` closed, 28% answered [TK-179] |
| Trust | 3 | Anthropic, open source, proposes before applying |
| Fit | 3 | Covers prompt audit, evals and cost directly |
| Overhead | 3 | Bundled; nothing to install |
| **Total** | **11/15** | |

- **Main limitation:** For Claude projects and API code, not a general chat prompt improver.
- **Evidence label:** Official documentation only
- **Sources:** [TK-23] [TK-01] [TK-03] [TK-179]

## 5. skill-creator

- **Link:** https://claude.com/marketplace/plugins/skill-creator
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-22]
- **Last activity:** 2026-12-22 (repository push) [TK-01]
- **Goal served:** Output quality; evaluation; prompt optimization
- **Works with:** Chat, Cowork and Claude Code; baseline comparison only in the last two [TK-08]
- **What it does:** Drafts skills, then tests them: runs prompts with and without the skill, grades results, compares pass rate, time and tokens, runs blind A/B comparisons, and tunes the trigger description [TK-03].
- **Setup and access:** In Claude Code: `/plugin install skill-creator@claude-plugins-official` [TK-03]. Writes test files into the skill folder.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 2 | Anthropic reports better triggering on 5 of 6 of its own public skills [TK-16]; official, not independent |
| Maintenance | 1 | Repository pushed 2026-12-22 [TK-01]; no dated release on the listing; one point off: 6% of issues in `anthropics/skills` closed, 28% answered [TK-179] |
| Trust | 3 | Anthropic, open source, local results |
| Fit | 3 | The way to prove a skill helps before keeping it |
| Overhead | 2 | One install; each eval round spends tokens |
| **Total** | **11/15** | |

- **Main limitation:** Test quality depends on the prompts and assertions you write. To gate a whole plugin in CI, use the built-in `claude plugin eval` instead [TK-05].
- **Evidence label:** Official measured result (small)
- **Sources:** [TK-22] [TK-01] [TK-08] [TK-03] [TK-16] [TK-05] [TK-60] [TK-179]

## 6. Superpowers

- **Link:** https://github.com/obra/superpowers
- **Publisher:** obra [TK-82]; Verified listing [TK-59]
- **License:** MIT [TK-82]
- **Last activity:** 2026-12-12 (v7.1.0) [TK-59]
- **Goal served:** Output quality (software work)
- **Works with:** Claude Code
- **What it does:** Fifteen skills that impose a development process: brainstorm, plan, test-first, systematic debugging, review and verification [TK-59].
- **Setup and access:** `/plugin install superpowers@claude-plugins-official` [TK-82]. A session-start hook loads its bootstrap [TK-82]; the listing says it can run code without asking [TK-59]. One telemetry request can be disabled [TK-82].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 2 | Independent preprint: solved 89.2% vs 76.4% of 500 SWE-bench Verified tasks in one setting, but only 9 of 54 library settings gained significantly [TK-86]; none used Claude models. On Claude Code, one independent test found the same results at two to three times the cost on three of four jobs [COM-15] (Community exception) |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 2 | Known maintainer and Verified, but hooks run unprompted |
| Fit | 3 | Aims directly at correctness of code |
| Overhead | 1 | Skill libraries raised estimated input tokens 1.1 to 2.9 times on two benchmarks [TK-86] |
| **Total** | **11/15** | |

- **Main limitation:** Raises cost and slows small tasks. The authors advise testing on your own work, not choosing by popularity [TK-86].
- **What users say:** of 30 Hacker News comments, 13 were positive, 5 negative, 1 mixed and 11 neutral. The main complaint is token cost [COM-16] (Community exception, Low).
- **Evidence label:** Independent measurement (preprint, non-Claude models); community tests are less favorable
- **Sources:** [TK-82] [TK-59] [TK-86] [COM-15] [COM-16]

## 7. Code Review plugin

- **Link:** https://claude.com/marketplace/plugins/code-review
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-26]
- **Last activity:** 2026-12-18 (v1.0.1) [TK-63]
- **Goal served:** Auditing
- **Works with:** Claude Code
- **What it does:** Several agents review a pull request in parallel for bugs, CLAUDE.md compliance and history; only findings scored 80 or higher out of 100 are posted [TK-27].
- **Setup and access:** Install from claude-plugins-official; needs the GitHub `gh` command line, signed in [TK-27]. Reads the repository and posts a PR comment.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured precision or recall published |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 3 | Anthropic; findings only, no code edits |
| Fit | 3 | Direct quality audit before merge |
| Overhead | 1 | Multiple agents per run; slow on large PRs [TK-27] |
| **Total** | **11/15** | |

- **Main limitation:** GitHub pull requests only. The listing says five reviewers, the README four agents [TK-63] [TK-27].
- **Evidence label:** Official documentation only
- **Sources:** [TK-26] [TK-27] [TK-63]

## 8. Frontend Design

- **Link:** https://claude.com/marketplace/plugins/frontend-design
- **Publisher:** Anthropic (official)
- **License:** Apache-2.0 [TK-125]
- **Last activity:** 2026-12-18 (v1.1.1) [TK-124]
- **Goal served:** Output quality (web pages and interfaces)
- **Works with:** Claude Code
- **What it does:** Makes Claude choose a design direction (type, color, motion, layout) before it codes, to avoid generic-looking pages [TK-124].
- **Setup and access:** Open the listing and choose "Add to Claude", or use the plugin menu in Claude Code. It loads by itself when you ask for a frontend [TK-124]. No permissions are stated on the listing.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | No measured benefit published; the listing shows about 1.13 million installs, which is popularity, not proof |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 3 | Anthropic, open source |
| Fit | 2 | Direct, but only for visual web work |
| Overhead | 2 | One install; its description sits in context every turn [TK-03] |
| **Total** | **11/15** | |

- **Main limitation:** No use outside interface design.
- **Evidence label:** Official documentation only
- **Sources:** [TK-124] [TK-125] [TK-03]

## Council skills compared

A council asks several advisors the same question, has them review each other without names, then has a chairman write a verdict. The idea comes from Andrej Karpathy's `llm-council` app. Many projects share the name, so check the owner before installing.

**Does it work?** It is a good way to find objections. It is not proven to be more accurate. Agents that share one model often fail to beat simpler methods and can talk each other out of right answers; mixing different models helped consistently [RES-17] [RES-18] (preprints). A later controlled study agrees that strong, different models are what helps [RES-31] (preprint). No council below publishes a strong independent test. On Hacker News, users who like councils use them for checks before a release; critics cite cost, delay and the need for human review all the same [COM-19] (Community exception, Low). **Verdict:** worth it with different models on an important decision; weak with one model playing several roles.

| Project | Advisors | Cost and setup | License, last push [TK-01] | Result |
|---|---|---|---|---|
| [amiable-dev/llm-council](https://github.com/amiable-dev/llm-council) | Different companies' models | MCP server. Needs an OpenRouter or provider key; every run costs API money [TK-135] | MIT, 2026-12-22 | **10/15.** Best match to the evidence |
| [epicsagas/council](https://github.com/epicsagas/council) | Claude, Codex, Gemini, Grok | Plugin. Needs each company's command-line tool, signed in; missing ones drop out [TK-134] | Apache-2.0, 2026-09-08 | 9/15 |
| [Aldo10012/llm-council](https://github.com/Aldo10012/llm-council) | Five Claude roles | Skill, no keys. About 100,000 to 200,000 tokens per run; quick mode about half [TK-132] | MIT, 2026-08-31 | **8/15.** Simplest that passes the gates |
| [gouveaero/llm-council](https://github.com/gouveaero/llm-council) | Five Claude roles | Skill, no keys. Cost not stated [TK-133] | MIT, 2026-11-25 | 8/15 |
| [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) | Five Claude roles [TK-137] | Skill, no keys | None detected, 2026-04-26 | Fails license and activity. The most starred skill version (3,706) and probably the one you heard about |
| [karpathy/llm-council](https://github.com/karpathy/llm-council) | Different companies' models | Separate web app, not a skill | None detected, 2025-11-22 | Fails license and activity. The original |
| [ngmeyer/council-review](https://github.com/ngmeyer/council-review) | Claude reviewers | 5 to 27 agent calls [TK-138] | MIT, archived | Fails: archived |

**Which to use:** for a decision that matters, `Aldo10012/llm-council` in quick mode if you want no extra accounts, or `amiable-dev/llm-council` if you accept API costs and that your question goes to several companies. Skip both for everyday questions: a council works against saving tokens.

**Install the simple one** (read `SKILL.md` first): `git clone https://github.com/Aldo10012/llm-council ~/.claude/skills/llm-council`, start a new session, then type `quick council: [your question]` [TK-132].

**No install, few tokens.** Paste this in a new chat, ideally with a different model:

```text
Here is a plan and the decision it supports. You did not write it.
1. State the strongest case against it.
2. List the three claims it depends on most and what evidence would settle each.
3. Say what you would need to see to change your mind.
Do not soften the points. If a part is sound, say so in one line.
<plan>...</plan>
```
