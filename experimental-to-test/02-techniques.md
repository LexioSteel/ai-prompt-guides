# Techniques to test

> **Experimental: popular ideas, mostly without independent measurement.** Nothing here needs installing. Never paste passwords or private data into a chat to try one.

Status of every entry: **to test**. Example prompts are written for this file, not copied.

## 1. Let Claude interview you first

- **Do:** before a big task, have Claude ask its questions in one numbered batch, each with a recommended answer you can accept.
- **Try:** "Before you start, ask me every decision only I can make, numbered, each with your recommended answer. Look up facts yourself. Wait for my reply. Repeat until nothing important is assumed."
- **Works in:** any AI chat.
- **Attention:** it comes from the `grill-me` skill in a collection with 329,300 stars (seen 2026-11-21) [CX-17].
- **Who says it works:** a user review names it among five favorites out of 23 [CX-14]. No measurement found. The verified library records that the collection as a whole showed no detectable gain in one test, so test this part by itself.
- **Watch for:** too many questions on small jobs.

## 2. End long chats with a handoff note

- **Do:** when a chat gets long, ask for a note that a fresh chat can start from.
- **Try:** "Write a handoff note for a new chat: goal, decisions and why, what was tried and rejected, current state, next step. Date it. Link to files instead of repeating them. Leave out passwords and personal data."
- **Works in:** any AI chat.
- **Attention:** same collection as above [CX-17]; two skill reviewers list a version of it [CX-14] [CX-16].
- **Include the reasons.** In one maker's 20-session test, 7 of 10 agents proposed an already rejected change when no reason was written down, and none did when one was [CX-11] (maker claim).

## 3. Two-sentence rule for web pages

- **Do:** put this in your instructions when Claude builds pages: "Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining." Add: "Never invent testimonials, logos, user counts or stats."
- **Works in:** tested in Claude Code. It should carry over to the Claude app, but that is untested.
- **Who says it works:** daily.dev generated 1,100 pages with 20 setups. Lower scores mean fewer signs of AI-made design [CX-05] [CX-06].

| Setup | Opus 5.5 score | Cost per page |
|---|---|---|
| unslop skill (best) | 5.4 | $1.38 |
| The first rule above | 8.5 | $0.47 |
| Nothing installed | 12.5 | $0.60 |
| UI UX Pro Max | 17.6 | $1.21 |
| Taste Skill (worst) | 19.0 | $7.04 |

- The rule is credited to the X user @luinlee. The second line, about invented claims, was added by daily.dev and not scored separately in the results read.
- On Fable 5.2 the rule took the score from 7.8 to 5.3. Nothing was reported for Opus 5.6 or Sonnet 5.6.
- **Watch for:** the test measures signs of AI style, not beauty. daily.dev publishes both the test and the advice, though its code and data are open.

## 4. Keep conversations short before buying into token savers

- **Do:** start a new chat for each new task. In Claude Code, use `/clear` between tasks, and `/compact` before a long break rather than after it.
- **Who says it works:** one developer logged about 64,000 calls. Calls carrying more than 200,000 tokens were 40% of calls and 62% of cost, and about 98% of input was already cached, so compression tools had little left to save. They removed all five they had tried [CX-03] (one person's data, answer quality not measured).
- **Why pauses matter:** Claude Code keeps your conversation cached for one hour on a subscription, but five minutes with an API key or once you pass your plan's limit [CX-24] (official). After that, the next message reprocesses everything.
- **How much:** a gateway company found that rebuilding expired caches made up 23% of its customers' Claude bill [CX-01] (it sells caching). An Anthropic employee replied that much of that comes from breaks over 30 minutes, which cost about the same on GPT [CX-02].
- **API users:** a one-hour cache is available (`promptCacheTtl`) [CX-24]. One company switched and saw almost no difference [CX-02], so check your own usage.

## 5. Skip maximum effort

- **Do:** use High for hard work. Reserve Max for cases where High failed.
- **Who says it works:** Vals AI ran Opus 5.6 and Sonnet 5.6 at three levels. Max cost 2.5 to 2.9 times as much as High with no meaningful gain. Sonnet 5.6 at High came within about two points of Opus at just over half the cost, but dropped sharply at Low [CX-04] (independent test, 2026-12-22).
- **Watch for:** medium was not tested. For official starting points, use the model guides in the verified library.

## 6. Keep few skills switched on

- **Do:** turn off skills and connectors you haven't used in a month, especially ones with similar descriptions.
- **Who says it works:** a workshop paper found performance down by up to 21% as the library grew to 202 skills, mainly because the agent picked the wrong one [CX-10]. One developer found that 220 of their 283 skills had lost their description because the list was full, so Claude saw only names [CX-09].
- **Watch for:** the effect at 10 or 20 skills is probably small (inference).

## 7. One outside review, with a stop rule

- **Do:** paste an important plan or draft into a different company's model, in a fresh chat, and ask for numbered problems and a pass or fail. Fix only what you agree with. Stop after two or three rounds.
- **Works in:** any two AI chats. In Claude Code, see the [Codex plugin](04-connectors.md#3-codex-plugin-for-claude-code).
- **Who says it works:** one user got eight problems on a plan and judged all eight valid [CX-19] (one case).
- **Watch for:** agreement between models is not proof. They can share the same wrong assumption.

## 8. Say who will read it, and separate facts from guesses

- **Do:** add one line about the reader and one about certainty.
- **Try:** "Write for someone who has been away for an hour and hasn't opened any file. Mark what you checked and what you are guessing."
- **Attention:** both tips were picked from Reddit by a daily Claude newsletter [CX-18]. No measurement found.

## 9. Let Claude keep a wiki of your sources

- **Do:** keep originals in one folder and have Claude maintain linked summary pages, an index and a change log in another. Ask questions against the summaries first.
- **Attention:** Andrej Karpathy's April 2026 idea note shows over 5,000 stars, and is still widely discussed [CX-12].
- **Who says it works:** mixed. With 20 posts, one user needed 29% of the tokens and recovered the setup cost after about 12 questions; with 6 posts there was no saving. Another scored 0.64 from the wiki alone, 0.79 with the main original pages added, and 0.89 from a good search system [CX-12].
- **Best guess:** use the wiki as a map, and have Claude open the original before answering.

## 10. Hand bulk reading to a cheaper model

- **Do:** let a cheaper model read long logs or documents and return a summary with quotes; keep judgment with Claude.
- **Who says it works:** contested. Spotify reported about 90% fewer tokens on bulk reading [CX-07] (maker claim, no accuracy figures). A reader measured their own sessions and estimated 5% to 7% overall [CX-08]. Hybrid Assist's author measured 47% to 73% on very large inputs, after a first version that raised cost by 19% to 43% [CX-21] (maker claim).
- **Best guess:** worthwhile only when most of your work is reading very large files.

---

*Techniques 11 to 18 come from X, and from newsletters that summarize Reddit. Like and vote counts were seen on 2026-12-23 unless noted.*

## 11. Give the goal and a finish line, not the steps

- **Do:** say what you want and how you will know it is done. Leave the method to Claude.
- **Try:** "Goal: [one sentence]. Done means: [something I can check, such as every number matches my file]. Stop and ask only if [the one case that matters]."
- **Works in:** any AI chat.
- **Attention:** very high. It is one of 12 habits in a thread by Boris Cherny, who created Claude Code (25,000 likes in its first hours) [CX-43]. A popular newsletter writer gives the same advice for the Claude app [CX-46].
- **Who says it works:** a writer who tried Cherny's habits got all four causes of failing tests fixed with a goal, and none with a step-by-step prompt [CX-45] (one trial). Cherny works at Anthropic, so count this as a maker's view.
- **Watch for:** keep exact steps where the method itself matters, such as a legal or safety procedure.

## 12. Give Claude a way to check its own work

- **Do:** name the check, and ask to see its result. For repeated work, save the check as a skill called `verify`.
- **Try:** "Before you say it is done, open the result, try to break it, and show me what you checked and what failed."
- **Works in:** any AI chat for the prompt; Claude Code for the skill.
- **Attention:** Cherny calls it possibly the one tip as relevant now as a year ago [CX-44].
- **Who says it works:** in one trial it took about twice as long and covered more unusual cases [CX-45].
- **Watch for:** a real check (open the file, run the page, recount) is what helps. Official guidance lists "verify twice" style wording among habits to remove [CX-49].

## 13. Keep memory short, and clean it once a month

- **Do:** have Claude list what it remembers and mark each item keep, fix or delete.
- **Try:** "List everything you remember about me. Mark each item KEEP, FIX or DELETE with a one-line reason. Flag any two that contradict each other. Change nothing until I agree."
- **Works in:** the Claude app with memory on.
- **Who says it works:** one writer went from 105 remembered facts to 26 [CX-46]; another found three pairs of rules that contradicted each other [CX-48]. Neither measured the effect on answers.
- **Watch for:** the first writer advised turning memory **off** in October [CX-47] and **on** in November [CX-46]. Their "28% better" headline refers to an Anthropic test of long tasks, as they report it, not to everyday chats. That research page was not opened for this file.

## 14. Clear out instructions written for older models

- **Do:** remove "think step by step", "be extremely thorough", capital-letter warnings, and rules that contradict each other.
- **Try:** "Review my instructions. List lines that repeat, contradict each other, or only tell you to try harder. Suggest a shorter version and explain each cut."
- **Works in:** any AI. Claude Code has `/claude-api prompt-audit` for prompts used through the API.
- **Who says it works:** Anthropic's own cost guide reports about 9% lower cost and about 2 points higher accuracy on one support test [CX-49] (official). A newsletter that repeated a beginner version in four free chats saw no difference in the answers [CX-50].
- **Watch for:** a popular X article gives larger figures, 14.6% and 5.3% [CX-51]. They did not match the copy of Anthropic's guide read here, dated 2026-09-29.

## 15. Edit the message instead of arguing

- **Do:** when an answer goes wrong, edit your earlier message and resend it. A correction leaves the bad answer in the chat, where Claude rereads it every turn.
- **Works in:** the Claude app. In Claude Code, press Esc twice to go back [CX-52].
- **Who says it works:** several users; no measurement found [CX-46] [CX-52].
- **Also for refusals:** Reddit users report that a mistaken refusal makes later ones more likely in the same chat, and suggest starting a fresh one [CX-53].

## 16. Ask for the unlikely ideas, and don't lead the answer

- **Do:** ask for many options with a guess at how predictable each is. Ask for arguments against your view instead of "right?".
- **Try:** "Give me 20 very different options. For each, estimate how likely another AI would suggest it. Include at least two under 10%."
- **Works in:** any AI chat.
- **Who says it works:** one writer [CX-46]. The percentages are guesses; their use is to push Claude past the obvious.

## 17. Write skills for what gets missed, not for ordinary tasks

- **Do:** save a skill only where Claude keeps overlooking something, such as a changed tax basis in a sales report.
- **Who says it works:** a skill maker ran 840 blind-graded trials. On easy-to-miss problems, a skill added 12 points for Opus 5.6 and 15 for Sonnet 5.6. On ordinary tasks it added 1 to 3, and one skill made a small job worse. Runs with a skill cost about 1.3 to 1.4 times as much [CX-54].
- **Watch for:** the author publishes skills, Claude did much of the grading, and each case ran only five times. It is still the only test found here that covers the 5.6 models with and without skills.

## 18. Small habits from Reddit

| Habit | Source and attention |
|---|---|
| End long answers with a short fixed block: result, next action, decision needed, watch-outs. Show only lines that have content | Top tip in a thread with 1,291 votes [CX-55] |
| For a repeated job, have Claude write a script once, then run the script | Top reply, 912 votes [CX-56] |
| "If my request is ambiguous, ask one question before doing anything" | Top reply, 335 votes [CX-57] |
| Put lasting rules in the instructions, not the chat: they can be lost when a long chat is compressed | 296 votes [CX-58] |
| Before a big task in Claude Code, limit helper agents. One job used 19 of them and about 30 times the input of a comparable run | 603 votes [CX-57] |

None of these has been measured by an outside party.
