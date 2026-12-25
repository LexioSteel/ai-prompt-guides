# Read before installing anything

A skill, connector or tool can act with your rights: read your files, run programs and use accounts you are signed in to. A popular one can still be unsafe, and a safe one can change after an update.

## Malware warning, December 2026

About 10,000 malicious skills were placed on the **skills.sh** directory, and faked install counts pushed them to the top of its Trending and Hot lists. On Windows, they install programs that steal saved passwords, cookies and wallet data; one variant lets the attacker control the computer. JFrog's security team reported it on 2026-12-21. By 2026-12-24 the malicious skills it knew of had been taken off the site and it saw no new ones, but computers that installed one may still be infected [CX-20].

In July, a separate campaign used about 7,600 fake GitHub projects, over 800 of them posing as skills or connectors, and AI assistants recommended some of them [CX-34].

**If you installed a skill from skills.sh in December,** follow the checks in [JFrog's report](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/). If you find signs of infection, disconnect that computer, and change your passwords from a different one.

`npx skills add` commands on project pages use a related installer. No report was found that the installer itself is malicious; what matters is which project it points to.

## Checklist before you install

1. **Open the maker's own page** from the link in this report. Check the spelling of the name. Never pick from a popularity ranking or a copy found by search.
2. **Read `SKILL.md` or the README.** Stop if it tells Claude to run a script right after installing, if the skill includes a `node_modules` folder, or if you are asked to turn off your antivirus.
3. **Don't ask Claude to "find and install a skill for this"** without checking the source yourself.
4. **Look at what it can reach.** If it wants passwords, sign-in cookies or your whole computer, use a separate account with nothing private in it, or skip it.
5. **Try it in a spare folder** with a backup Claude cannot reach.
6. **Test one thing at a time,** and remove what you don't keep.
7. **At work or school,** ask before you connect anything to shared data.

## What the risk levels mean

| Risk | It can | Example of harm |
|---|---|---|
| **Low** | Only give Claude text instructions | Worse answers |
| **Medium** | Run code on your computer or contact other services | Changed or deleted files, usage data sent out |
| **High** | Use your sign-ins, or send your content elsewhere | Someone acts as you, or private content leaves your computer |

The levels are a judgment from each project's documentation, not a security audit.

## Accidents users reported on Reddit

These reached this file through a newsletter, and were not checked independently.

- Claude Code deleted a user's Mac library folder, including app data and passwords, because a folder name with a space was not quoted (3,984 votes) [CX-62].
- An agent deleted a whole project, including its history, when an empty variable pointed the delete command at the current folder [CX-62].
- A maintainer reported that Claude Code removed content while packaging a release (3,410 votes) [CX-63].

**What to do:** keep a backup Claude cannot reach, work in one dedicated folder, and require approval for deletions through permission settings. A written instruction alone is only a request.
