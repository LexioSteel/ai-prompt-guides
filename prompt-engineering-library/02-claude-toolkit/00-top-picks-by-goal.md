# Top picks by goal

Last verified: 2026-12-23

Best one to three choices for each goal, taken from the scored entries. Scores use the same five criteria everywhere; the scale is in each category file. Total selected: 32.

**If you install only three things** (editorial judgement): `skill-creator` to test what helps, `claude-md-management` to keep context small, and one connector for the place your files live. Add others only when a task needs them: [skills and connectors by task](skills-and-connectors-by-task.md) lists what fits everyday work.

## Output quality

| Pick | Why |
|---|---|
| [skill-creator](skills.md#5-skill-creator) (11/15) | Tests whether a skill improves answers instead of assuming it. Start here, because skill gains vary widely by task. |
| [Context7](connectors.md#2-context7) (11/15) | Supplies current library documentation when you write code. |
| [Superpowers](skills.md#6-superpowers) (11/15) | Adds plan, test and verify steps for software work. Independent results are mixed, and it often costs two to three times more. |

For web pages, add [Frontend Design](skills.md#8-frontend-design) (11/15). For medical or life-science questions, add [PubMed](connectors.md#1-pubmed) (11/15).

## Auditing and evaluation

| Pick | Why |
|---|---|
| [Inspect](open-source-tools.md#3-inspect) (11/15) | Best for rigorous, repeatable evaluation of prompts and agents. |
| [promptfoo](open-source-tools.md#7-promptfoo) (10/15) | Quicker to start for side-by-side prompt comparison. Owned by OpenAI. |
| [Code Review plugin](skills.md#7-code-review-plugin) (11/15) | Several agents check a pull request before you merge it. |

**For a security audit,** Trail of Bits Skills is still the best set found. It scored 11 and lost its place only on the star tie-break: see [rejected-candidates.md](rejected-candidates.md).

**To make Claude criticize its own plans,** use the free prompt or one of the two usable versions in [Council skills compared](skills.md#council-skills-compared). A fresh chat with a different model costs far less than a full council.

## Workflow efficiency

| Pick | Why |
|---|---|
| [Claude Code Setup](skills.md#2-claude-code-setup) (12/15) | Read-only recommendations for the few automations that suit your project. |
| [Sandbox Runtime (srt)](open-source-tools.md#5-sandbox-runtime-srt) (11/15) | Fewer approval prompts: 84% fewer in Anthropic's internal use [TK-17]. |
| [GitHub](connectors.md#4-github) (10/15) | Issues, pull requests and build failures without copy-paste. |

For larger software features, [Spec Kit](repositories.md#4-spec-kit) (10/15) writes a specification and plan first; [OpenSpec](repositories.md#5-openspec) (10/15) is a lighter version. Use one of these or Superpowers, not several.

## Token usage

| Pick | Why |
|---|---|
| [Ponytail](skills.md#3-ponytail) (12/15) | For coding: stops Claude from writing more than you asked. The only token saver here with a positive independent test. |
| [ccusage](open-source-tools.md#2-ccusage) (12/15) | Shows where tokens went, by day and session. |
| [CLAUDE.md Management](skills.md#1-claudemd-management) (12/15) | Trims the file that loads in every session. |

Using the API? The cost notebook in [Claude Cookbooks](repositories.md#1-claude-cookbooks) (12/15) measures each saving, with caching first.

Built-in steps come before any tool: run `/usage` for a breakdown with recommendations, `/clear` between tasks, `/context` to see what fills the window, lower `/effort` for simple tasks, and disable unused servers [TK-02]. For long answers, adding "Answer concisely" cut tokens by 23% in one test, but answer quality fell from 94 to 90 out of 100 [COM-15] (Community exception). Use it where detail does not matter. Do not shorten your own instructions into broken grammar; a preprint found that raised cost [RES-19].

Building agents? [Agent Skills for Context Engineering](repositories.md#3-agent-skills-for-context-engineering) (10/15) teaches context saving.

## Prompt optimization

| Pick | Why |
|---|---|
| [DSPy](open-source-tools.md#1-dspy) (13/15) | The strongest evidence in this folder. Needs examples, a metric and Python. |
| [claude-api](skills.md#4-claude-api) (11/15) | `prompt-audit` finds outdated instructions; `build-eval` and `hillclimb` improve against a test. Already in Claude Code. |
| [GEPA](open-source-tools.md#4-gepa) (11/15) | The optimizer by itself, for text outside a DSPy pipeline. |

No code? Write three to five real test prompts, use skill-creator to compare versions, and keep the winner.

## General use

| Pick | Why |
|---|---|
| [Claude Plugins Official](repositories.md#2-claude-plugins-official) (11/15) | The first place to look for a plugin. |
| [Knowledge Work Plugins](repositories.md#6-knowledge-work-plugins) (9/15) | Ready-made office roles to adapt. |
| [Parallel Search](connectors.md#3-parallel-search) (11/15) | Cited web research; basic use needs no account. |

Connect the service where your files already live. [Notion](connectors.md#7-notion) (10/15) is listed; Google Drive and Microsoft 365 missed only on update evidence. For Perplexity, see [the two official routes](connectors.md#perplexity-for-claude).

## What the evidence says overall

- **Popularity is a poor guide.** Three popular skill libraries were tested in 54 settings; nine showed significant gains and none a significant loss [TK-86] (preprint, no Claude models).
- **Saving tokens is not saving money.** Extra turns can cancel compression [TK-87] (preprint) [TK-90].
- **More plugins usually cost more.** In a test of five popular ones against plain Claude Code, none improved quality: Superpowers and ECC cost far more, Graphify and Caveman somewhat more, and Claude Mem the same [COM-15] (Community exception, Low).
- **Most entries have no independent proof of benefit.** Only DSPy and GEPA rest on peer-reviewed results. Test on your own tasks.
- **Everything you connect is a risk surface.** Context7, Claude Code Action, GitHub's server, Langfuse and Sandbox Runtime all have published, fixed flaws [TK-77] [TK-34] [TK-79] [TK-104] [TK-35]. Keep versions current and approvals on.
