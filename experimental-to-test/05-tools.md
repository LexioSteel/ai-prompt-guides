# Tools for checking and saving

> **Experimental: not verified, not tested here.** Read [what to check first](01-read-before-installing.md) before you install anything. The makers can change these projects at any time.

Programs that measure, check or trim how Claude Code works. Entries are in the order worth trying.

"Last change" is the latest commit seen on 2026-12-23. Star counts carry the date they were seen and show interest, not quality. "Maker claim" means the only evidence comes from whoever built it.

## For Claude Code

### 1. deadweight

> **Before you use it.** Risk: Medium. Reads your session history and edits settings. Its page states that it makes no network requests.

- **What it does:** shows what your plugins, skills and connectors cost on every request, and turns off unused ones. Changes can be undone.
- **Link and maker:** [msertdev/deadweight](https://github.com/msertdev/deadweight), Murat Sert. MIT. Last change 2026-11-21.
- **Attention:** very low: 13 stars (2026-11-19).
- **Who says it works:** the maker's own setup only [CX-09].
- **Try first:** `/context` and `/usage`, already built in.

### 2. skill-validator

> **Before you use it.** Risk: Medium. Runs a downloaded package that reads your skill folders. A good score does not prove that a skill is safe.

- **What it does:** checks a skill you wrote or downloaded against published guidance, including security warnings.
- **Link and maker:** [skillland-io/skill-validator](https://github.com/skillland-io/skill-validator), Skillland. MIT. Last change 2026-12-19.
- **Attention:** 34 points on Hacker News (2026-12-14); 2 stars (2026-11-29).
- **Who says it works:** the maker ran it on 4,000 skills. Over 1,000 never said when to use them, and over 100 downloaded and ran code [CX-31] (maker claim).

### 3. TokenEconomizer

> **Before you use it.** Risk: Medium. Runs during sessions and makes extra model calls on your plan. What it learns stays on your computer.

- **What it does:** learns repeated facts about a project, hides unused tools and steps in when Claude is stuck.
- **Link and maker:** [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer), Microsoft Research and UC Berkeley. MIT. Last change 2026-12-18.
- **Attention:** 9,100 stars (2026-12-13).
- **Who says it works:** disputed. Its preprint reports 18% to 31% lower cost with similar success [CX-30] (maker claim). A daily user measured about 0.5% [CX-03].

## Narrower finds

Claims are the makers' own unless noted.

| Name | For | Note | Risk |
|---|---|---|---|
| [align-cli](https://github.com/aligndottech/align-cli) | Stopping Claude from undoing decisions | MIT. Sends anonymous usage counts unless turned off. [Technique 2](02-techniques.md#2-end-long-chats-with-a-handoff-note) gives part of this for free | Medium: runs code, sends usage counts unless turned off |
| [claude-token-efficient](https://github.com/drona23/claude-token-efficient) | Shorter coding answers | MIT. Advertised 63%; its own later test found 4% to 12% fewer output tokens. An April test on one task found 40% fewer total tokens [CX-33] | Low: text instructions |
