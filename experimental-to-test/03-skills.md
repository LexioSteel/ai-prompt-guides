# Skills to test

> **Experimental: not verified, not tested here.** Read [what to check first](01-read-before-installing.md) before you install anything. The makers can change these projects at any time.

A skill is a set of instructions, sometimes with programs, that Claude loads for a certain kind of task. Entries run from lower to higher risk within each group.

"Last change" is the latest commit seen on 2026-12-23. Star counts carry the date they were seen and show interest, not quality. "Maker claim" means the only evidence comes from whoever built it.

## For the Claude app and Claude Code

### 1. i-have-adhd

> **Before you use it.** Risk: Low. Text rules. The Claude Code plugin also runs a small script at startup, which does nothing unless you turn on always-on mode.

- **What it does:** makes answers start with the next action, number the steps, cap lists at five and drop filler. Useful to anyone who skims.
- **Link and maker:** [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd), Ayoub Ghriss. MIT. Last change 2026-12-10.
- **Works with:** Claude chat, Claude Code.
- **Attention:** 67,200 stars (2026-12-20).
- **Who says it works:** a journalist used it in Claude chat, liked the shorter answers and reached usage limits more slowly [CX-25]. The project's own blind test on Opus 4.8 scored 4.47 against 4.05 out of 5, but it did worse on partly finished work, and failed the project's own release rule [CX-26] (maker claim).
- **Cheaper version:** copy the two or three rules you like into your own instructions.

### 2. Obsidian skills

> **Before you use it.** Risk: Low for the note formats. Medium for the command-line skill: it can change notes and run code inside Obsidian, so back up first.

- **What it does:** teaches Claude to write Obsidian notes, tables and canvases correctly, and to use Obsidian's command-line tool.
- **Link and maker:** [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills), Obsidian itself. MIT. Last change 2026-12-14. Its page links to a listing in Claude's plugin directory.
- **Works with:** Claude app, Claude Code.
- **Attention:** 59,400 stars (2026-12-20). Obsidian also comes up often when people describe how they keep context [CX-13].
- **Who says it works:** no test found.

### 3. Archify

> **Before you use it.** Risk: Medium. Runs code locally and checks for updates about once a day; this can be turned off. Its page advertises discount resellers of Claude access: ignore those.

- **What it does:** turns a description, document or codebase into an interactive diagram you open in a browser. Exports to PowerPoint and Excalidraw.
- **Link and maker:** [tt-a1i/archify](https://github.com/tt-a1i/archify). Apache-2.0, with some MIT parts. Last change 2026-12-22.
- **Works with:** Claude Code; upload to the Claude app is documented but depends on what its sandbox allows.
- **Attention:** 112,700 stars (2026-12-21), 4,631 of them in one week [CX-15].
- **Who says it works:** one positive review, from a site run by an AI agent, so weak [CX-27]. In the maker's own test, ordinary open models passed first time in 8 of 15 runs [CX-27].

### 4. planning-with-files

> **Before you use it.** Risk: Medium. Runs scripts during each turn.

- **What it does:** keeps the plan, findings and progress in files, so work survives a new chat.
- **Link:** [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files). MIT. Last change 2026-12-23.
- **Why it is back:** the verified library passed over it by one point because the only evidence was its own. An outside side-by-side test has since rated it the most helpful of five skills: a new chat resumed the work, while plain Claude started over. It ran only when called by name [CX-23].

### 5. last30days

> **Before you use it.** Risk: Medium, High if you allow browser cookies. That is off by default: keep it off. Your topic goes to every source searched, and to an AI provider if you have added its key [CX-28].

- **What it does:** researches what people said about a topic in the past month on Reddit, Hacker News, GitHub and more, ranked by engagement.
- **Link and maker:** [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill), Matt Van Horn. MIT. Last change 2026-12-21.
- **Works with:** Claude Code; an upload file for the Claude app is provided.
- **Attention:** 86,100 stars (2026-12-20).
- **Who says it works:** mixed. In a side-by-side test it found more real user reactions, but used twice the usage, and one link was wrong. Plain Claude found a sharper warning [CX-23].
- **Why you might care:** it is built to search Reddit, which was not possible for this report. That part may stop working as Reddit closes its data access [CX-65].

## For Claude Code

### 6. learning-opportunities

> **Before you use it.** Risk: Low. Text instructions; an optional add-on runs after each commit.

- **What it does:** after a piece of work, offers a 10 to 15 minute exercise so that you understand what Claude built.
- **Link and maker:** [DrCatHicks/learning-opportunities](https://github.com/DrCatHicks/learning-opportunities), Cat Hicks. CC BY 4.0. Last change 2026-12-20.
- **Works with:** Claude Code, Codex.
- **Attention:** 2,600 stars (2026-11-15); recommended on Bluesky [CX-60]. One Reddit thread about losing skills to AI drew 375 votes [CX-61].
- **Who says it works:** built on published learning research, according to its page. No test of the skill itself found.

### 7. unslop

> **Before you use it.** Risk: Medium. Mostly text, with optional scripts. It may offer to connect a paid image service.

- **What it does:** audits an AI-looking page and redesigns it step by step.
- **Link and maker:** [heydamir/unslop](https://github.com/heydamir/unslop), Damir Sokolovsky. CC BY 4.0. Last change 2026-12-18.
- **Attention:** 32,000 stars (2026-12-20).
- **Who says it works:** best of 20 setups on Opus 5.5 in daily.dev's test, at about three times the cost of the [two-sentence rule](02-techniques.md#3-two-sentence-rule-for-web-pages) [CX-06].

### 8. pstack

> **Before you use it.** Risk: Medium to High. It can start many agents and, if you ask, merge code on its own. It defaults to costly settings, so choose a low budget during setup.

- **What it does:** a developer's full working method as skills: restate the goal, plan, build, try to break it, prove it works. Useful even if you only copy its ideas.
- **Link and maker:** [cursor/plugins, pstack folder](https://github.com/cursor/plugins/tree/main/pstack), Lauren Tan, who works at Cursor. MIT. Last change to the collection 2026-12-23.
- **Works with:** Cursor first; Claude Code through a documented adapter that skips Cursor-only features.
- **Attention:** an X post about it had about 1,000 likes and 228,600 views [CX-59].
- **Who says it works:** maker claim only. The post's "3,000 pull requests in a month" was not checked.
- **Cheaper version:** its shortest skill is one line, and works in any chat: ask Claude to restate your goal and the problem in its own words before it starts.

## Narrower finds

Claims are the makers' own unless noted.

| Name | For | Note | Risk |
|---|---|---|---|
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Auditing code for security flaws | Cloudflare, MIT. 84,600 stars (2026-12-11). Its page quotes $17 to $51 for a medium project and says to run it in a container | Medium: reads your code and runs checks. Use a container |
| [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Current web code instead of old habits | Google Chrome team, Apache-2.0. 449 Hacker News points. Users complained that it suggests features some browsers lack; one estimated $5 per use. Has telemetry you can turn off [CX-32] | Medium: runs code, sends telemetry unless turned off |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Making videos from a description | HeyGen, Apache-2.0. The fastest-growing in one weekly chart [CX-15]. Its page describes a Claude connector. Has telemetry | Medium: runs code, sends telemetry; using the connector probably sends your content to HeyGen |
| [AgenticAlgorithmEngineering](https://github.com/CHSZLab/AgenticAlgorithmEngineering) | Speeding up existing code | Heidelberg University, MIT. Keeps a change only if it is measured as faster and still correct. The hypothesis-then-test method is reusable in prompts | Medium: changes and runs your code |
