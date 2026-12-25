# Experimental report: community skills, connectors and tools for Claude

Collected 2026-12-23. Project links and the malware warning rechecked 2026-12-25.

> **Warning. Nothing in this folder is verified, recommended or tested here.** These are leads from developers, forums, X, newsletters and trending projects, judged only from their pages and code. Some can read your files, use your accounts or send your content elsewhere.
>
> - **Read [the safety page](01-read-before-installing.md) before you install anything.** It includes a malware campaign from this month.
> - Start with ideas that need no installation.
> - Never test with private, work or client data.
> - You install at your own risk.

## What is in this folder

| File | What it holds |
|---|---|
| [01-read-before-installing.md](01-read-before-installing.md) | Malware warning, checklist, and what the risk levels mean |
| [02-techniques.md](02-techniques.md) | 18 ways of working. Nothing to install |
| [03-skills.md](03-skills.md) | Skills for Claude |
| [04-connectors.md](04-connectors.md) | Links to other services, files and AI models. Highest risk |
| [05-tools.md](05-tools.md) | Tools that check or trim Claude Code |
| [06-avoid-or-wait.md](06-avoid-or-wait.md) | Popular items not worth testing, and why |
| [sources.csv](sources.csv) | Every page used, with dates. IDs start with CX |

The verified guides are kept separate, and nothing here has been added to them.

## Start here: nothing to install

| Order | What | Why it is worth your time |
|---|---|---|
| 1 | [Interview first](02-techniques.md#1-let-claude-interview-you-first), then [hand off](02-techniques.md#2-end-long-chats-with-a-handoff-note) | Very popular, costs nothing, works in any AI chat |
| 2 | [Goal and finish line](02-techniques.md#11-give-the-goal-and-a-finish-line-not-the-steps), with [a real check](02-techniques.md#12-give-claude-a-way-to-check-its-own-work) | The most-liked advice found on X, from the creator of Claude Code |
| 3 | [Two-sentence design rule](02-techniques.md#3-two-sentence-rule-for-web-pages) | One of the best results in a 1,100-page test, at the lowest cost |
| 4 | [Shorter conversations](02-techniques.md#4-keep-conversations-short-before-buying-into-token-savers) | The one saving that independent logs keep supporting |

## Everything to install, from lower to higher risk

| Risk | Name | Type | For | Evidence that it works |
|---|---|---|---|---|
| Low | [i-have-adhd](03-skills.md#1-i-have-adhd) | Skill | Shorter answers that start with the next action | Mixed |
| Low | [learning-opportunities](03-skills.md#6-learning-opportunities) | Skill | Short exercises to understand what Claude built | None found |
| Low to Medium | [Obsidian skills](03-skills.md#2-obsidian-skills) | Skill | Correct Obsidian notes, tables and canvases | None found |
| Medium | [Archify](03-skills.md#3-archify) | Skill | Interactive diagrams from a description | Weak |
| Medium | [planning-with-files](03-skills.md#4-planning-with-files) | Skill | Work that survives a new chat | One good outside test |
| Medium | [unslop](03-skills.md#7-unslop) | Skill | Web pages that look less AI-made | Best in one large test |
| Medium | [deadweight](05-tools.md#1-deadweight) | Tool | Finding plugins and skills you pay for but don't use | Maker claim |
| Medium | [skill-validator](05-tools.md#2-skill-validator) | Tool | Checking a skill before you use it | Maker claim |
| Medium | [TokenEconomizer](05-tools.md#3-tokeneconomizer) | Tool | Lower usage on coding | Disputed |
| Medium | [qmd](04-connectors.md#1-qmd) | Connector | Searching your own notes | One user |
| Medium, or High with online models | [Hybrid Assist](04-connectors.md#2-hybrid-assist) | Connector | Long reading done by a model on your computer | Maker claim |
| Medium, or High with browser cookies | [last30days](03-skills.md#5-last30days) | Skill | What people said about a topic this month | Mixed |
| Medium to High | [pstack](03-skills.md#8-pstack) | Skill | A developer's full working method | Maker claim |
| **High** | [Codex plugin for Claude Code](04-connectors.md#3-codex-plugin-for-claude-code) | Connector | A second AI that reviews Claude's work | One user, indirectly |
| **High** | [notebooklm-py](04-connectors.md#4-notebooklm-py) | Connector | Using NotebookLM from Claude | None found |

Six narrower finds are at the end of the skills and tools pages.

## How to test one

1. Pick three real tasks you do often.
2. Run each in a fresh chat without the item, then with it. Same model, same effort, same wording.
3. Compare the answers without looking at which is which, then compare usage.
4. Keep it only if you would miss it. Test one item at a time.

## How to read the labels

- **Attention:** GitHub stars or Hacker News points, with the date seen. It shows interest, not quality. Stars can be bought, and install counts on one skills directory were faked this month [CX-20]. Counts come from each project's page, linked in its entry, or from GitHub's topic pages [CX-39] [CX-40] [CX-41] [CX-42].
- **Who says it works:** *user* (no stake found), *maker* (built or sells it), or *independent test*.
- **Risk:** see [what the levels mean](01-read-before-installing.md#what-the-risk-levels-mean).

Attention and evidence often disagree. Hybrid Assist had 0 stars and one of the most careful write-ups found; Taste Skill had 125,000 and came last in the design test.

## What the community is focused on now

- **Visual design that doesn't look AI-made.** Several of the fastest-growing skills are about this [CX-15]. The best independent test found that many of them make pages worse [CX-06].
- **Lower cost.** Interest has moved from compressing text to shorter sessions, prompt caching and handing bulk reading to cheaper models [CX-01] [CX-03] [CX-08].
- **Memory across chats.** Mostly plain Markdown notes that Claude maintains, often in Obsidian [CX-12] [CX-13].
- **A second company's model as reviewer** [CX-19].
- **Alternatives to Claude Code.** A thread asking where people had moved got 1,363 points on Hacker News. Routing easy work to cheaper models was the most common idea in the part read [CX-22].
- **Less setup.** On X, the advice has turned from long instruction files toward one clear goal, a short memory and a real check [CX-43] [CX-46]. The best test found agrees in part: skills helped only where Claude tends to miss something [CX-54].
- **On Reddit, frustration as much as tips.** Many of the top threads since November are about Opus 5.6 refusing harmless requests, usage limits and accidental deletions [CX-53] [CX-62] [CX-63].

## When a find moves to the verified guides

It needs an accepted source or a reproducible benchmark, and a tool must also be open source, active and documented. Popularity alone is never enough.

## Limits

- **X was read in part.** Public posts and profiles open without an account, but search needs one. Posts were found through web search and known accounts, so this is a sample, not a ranking of X.
- **Reddit itself was not read.** Claude is blocked from the site. Reddit posts appear here through newsletters that summarize them, so comments and exact prompts are often missing. Two commercial guides report that Reddit stopped accepting new requests for data access on 2026-10-31 and will close public access in March 2027 [CX-65] [CX-66]. No Reddit connector was found in the part of Claude's directory that was searched.
- **To add a Reddit thread:** open it yourself and paste the text into a chat with Claude.
- **To search X fully:** X runs its own paid connector, which needs a developer account [CX-67]. X's price list shows $0.005 for each post read [CX-68].
- Bluesky and Mastodon were sampled. Posts there drew little attention, and they added one tool.
- LinkedIn, TikTok, Discord and private groups were not covered. One YouTube page was read, without its video.
- Many pages were stored copies. The `seen` column in sources.csv gives the copy's date where known, so counts may be days or weeks old.
- Long discussion threads were read only in part.
