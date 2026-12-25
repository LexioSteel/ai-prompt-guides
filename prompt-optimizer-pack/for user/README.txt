PROMPT OPTIMIZER: START HERE
============================

This guide is for you, the person. You do not need to know anything about AI.
Prefer pictures? Open "Illustrated guide.pdf" in this same folder. It shows the
same steps, with the same numbers.


WHAT THIS IS
------------
A "prompt" is the message you type to an AI such as ChatGPT, Claude or Gemini.
A clearer prompt gets a better answer, and each AI likes to be asked in its own
way.

This pack turns Claude (an AI assistant) into a prompt editor. You give it your
rough prompt and say which AI it is for. It gives you back a better prompt,
ready to copy and paste into that AI. When an add-on would clearly help with your
task, such as a link to your email, it also tells you which one and how to use it.
If another AI would suit the task clearly better, it says so.

It can also write a prompt from an idea, shorten one, repair one that gave a bad
answer, move one to another AI, and more. Part 4 lists all 12 features, each with a
message to copy.

There are two ways to use it. Choose one:

  A. A Claude project   Setup: about 10 minutes. You open the project each time.
                        See Part 1 and Part 2.
  B. A Claude skill     Often easier once it is properly installed: it works in
                        any Claude chat, with no project to open. See Part 3.

Not sure? Try the skill first. If your account does not offer skills, use the
project. Both contain the same advice.

Either way, it only edits the prompt. If you send "write a poem", you get a
better request for a poem, not the poem.


WHAT IS IN THE PACK
-------------------
  for user           This README and the illustrated guide. Read these.
                     Do NOT upload them to Claude.

  upload to Claude   70 instruction files written for the AI, for way A.
                     You do not need to read or change them.

  Claude skill       One file, prompt-optimizer.zip, for way B.
                     Do NOT unzip it.


WHAT YOU NEED
-------------
  - A computer. These steps are written for Windows; a Mac works too.
  - A Claude account. Create one at https://claude.ai
    A free account can create projects. A paid plan gives more room and more use.
  - About 10 minutes, once.


PART 1: INSTALL THE PROJECT (way A, once)
=========================================

STEP 1. Unzip the pack
  Find "prompt-optimizer-pack.zip" on your computer. Right-click it, choose
  "Extract All", then "Extract". On a Mac, double-click it.
  You now have a normal folder with the three folders described above.

STEP 2. Create a project in Claude
  A project is a space in Claude that remembers files and instructions.
  a. Go to https://claude.ai/projects and sign in.
  b. Click "New project" at the top right.
  c. Name it "Prompt Optimizer".
  d. If you see a switch called "Project coordinator", turn it OFF. This gives
     you the simple kind of project used in this guide.
  e. Confirm to create the project.

STEP 3. Upload the files
  a. On the project page, find the files area on the right side.
  b. Click the "+" button and choose to upload from your computer.
  c. Open the folder "upload to Claude".
  d. Click one file, then press Ctrl + A to select all 70 (Mac: Command + A).
  e. Click "Open" and wait until every file has finished loading.

STEP 4. Add the instructions
  This tells Claude how to use the files. Do not skip it.
  a. On your computer, open "00-optimizer-instructions.md" from the folder
     "upload to Claude". If Windows asks which app to use, choose Notepad.
  b. Press Ctrl + A to select everything, then Ctrl + C to copy.
  c. In Claude, on the project page, click "Set project instructions".
  d. Click in the empty box, press Ctrl + V to paste, then click
     "Save instructions".

STEP 5. Test it
  Start a chat from inside the project and send this:

      I use the ChatGPT app.
      My prompt: "write something about our new opening hours"

  It works if you get a rewritten prompt and a short list of what changed.
  If you get a text about opening hours instead, repeat step 4.


PART 2: USE THE PROJECT (every time)
====================================

  1. Open the "Prompt Optimizer" project and start a new chat there.
     A chat outside the project does not know these instructions.

  2. Copy this, fill in the parts in brackets, and send it:

      AI I will use: [for example ChatGPT, Gemini, Midjourney]
      Where I use it: [app or website / API]
      Settings: [only if you know them, otherwise "I don't know"]
      Tools or files: [for example web search, a PDF I attach, or "none"]
      What I want to get: [the result, in one sentence]
      My prompt: [paste your prompt here]

  3. Claude answers with:
      - Optimized prompt   the new text
      - Settings           what to select in the other AI, if anything
      - What changed       the reasons, in short
      - Helpful tools      an add-on that would help with this task, if there is one
      - Better fit         another AI, only if it is clearly better for this task
      - Fill in            blanks such as [deadline] that only you can complete
     It leaves out the parts that are not needed. Most prompts need no add-on.
     A suggested add-on is optional unless the answer says otherwise.

  4. Copy the optimized prompt, complete any blanks, and paste it into the AI
     you named.

  5. Not quite right? Say so in the same chat, in plain words:
      "Make it shorter."
      "The reader is a customer, not a colleague."
      "I tried it and the answer was too formal. Fix the prompt."
      "Is there a skill or connector that would help with this?"
     Part 4 lists everything you can ask for.


PART 3: INSTALL AND USE THE SKILL (way B)
=========================================

A skill is an add-on that Claude opens by itself when your request matches it.
It works on free and paid Claude plans.

INSTALL (once)
  1. Unzip the pack as in Part 1, step 1. Leave the file inside the folder
     "Claude skill" zipped.
  2. Go to https://claude.ai and sign in.
  3. Open Settings > Capabilities and turn on "Code execution and file creation"
     (in some accounts it is called "Create and edit files"). Skills need it.
  4. Upload the file. Claude has two menus. Use the one you see at the side:
       - "Plugins": click "Add", then "Upload plugin".
       - "Customize": click "Skills", "+", "Create skill", then "Upload a skill".
     Choose "prompt-optimizer.zip" from the folder "Claude skill".
  5. Check that "prompt-optimizer" is in the list and switched on.

TEST
  Start a new chat, outside any project, and send:

      Improve this prompt for the ChatGPT app: "write something about our new
      opening hours"

  It works if you get a rewritten prompt and a short list of what changed.
  If not, start your message with "Use the prompt-optimizer skill."

USE (every time)
  Ask in any chat. Say which AI the prompt is for:

      Improve this prompt for Gemini: ...
      Move this ChatGPT prompt to Perplexity: ...
      Write a Midjourney prompt for a village bakery poster, no people.

  The answer has the same parts as in Part 2, step 3. Part 4 lists everything you
  can ask for.


PART 4: ALL THE FEATURES
========================

Each feature is something you can ask for. Copy the message, replace the parts in
[brackets] and send it in the project (way A) or in any chat (way B). The
numbers are the same as in the illustrated guide, pages 10 to 12.

With the skill, if Claude answers in a different way than you expected, start the
message with "Use the prompt-optimizer skill."

WORK ON A PROMPT

  1. Improve a rough prompt
     You have a first version. It adds what the AI needs to know.
      Improve this prompt for [ChatGPT]: [your prompt]

  2. Write a prompt from an idea
     You know what you want, but not how to ask for it.
      Write a prompt for [Gemini]. I want [a weekly meal plan for four people,
      without fish].

  3. Shorten a prompt
     It removes repeated and useless text and keeps your rules.
      Make this prompt for [Claude] shorter. Keep every rule: [your prompt]

  4. Repair a prompt that gave a bad answer
     Say what was wrong. It changes the prompt so that it does not happen again.
      I used this prompt in [ChatGPT]: [your prompt]
      The answer was [too long and too technical]. Fix the prompt.

  5. Move a prompt to another AI
     Each AI likes to be asked in its own way.
      Move this [ChatGPT] prompt to [Perplexity]: [your prompt]

GET ADVICE

  6. Choose the best AI for a task
     It names one and says why. If several are about equal, it says so.
      Which AI should I use to [make a realistic photo of a bakery window]? You
      choose, and write the prompt for it.

  7. Find a helpful add-on
     A skill or connector can save you copying and pasting.
      Is there a skill or connector in [Claude] that would help me [summarize my
      emails every week]?

  8. Choose the settings
     For example, which model to select and how long the AI should think.
      Which settings should I use in [Claude] for this prompt? [your prompt]

SPECIAL PROMPTS

  9. Pictures, video, music and voice
     These need a different kind of prompt. It knows the rules for Midjourney,
     ChatGPT images, and Gemini images, video, music and voice.
      Write a [Midjourney] prompt for [a village bakery poster, no people].

  10. A prompt you can use again
     It puts blanks where the details change each time.
      Turn this into a prompt for [ChatGPT] that I can reuse every week, with
      blanks for what changes: [your prompt]

  11. Two versions to choose from
     Normally you get one. Ask if you want to compare.
      Give me two versions of this prompt for [Gemini]: one [formal], one
      [friendly]. [your prompt]

  12. A second AI as a checker
     Useful for important work. A different AI can notice other mistakes.
      I wrote [a contract summary] with [ChatGPT]. Write a prompt so that
      [Claude] can check it for mistakes.

WITH EVERY FEATURE
  - You can continue in the same chat: "Make it shorter", "The reader is a child".
  - The new prompt stays in the language of your own prompt. Want another one? Say
    so: "Write the prompt in French."
  - You can combine features: "Shorten this prompt and move it to Gemini."

WHAT IT DOES NOT DO
  - It does not carry out the prompt. You paste the result into the AI you chose.
  - It does not open other AIs, connect accounts or change settings for you.
  - It does not know about AI models newer than this version of the pack (see
    Part 5).


PART 5: KEEP IT UP TO DATE
==========================

AI products change often, so this advice becomes outdated with time. That is
true for the project AND for the skill. Neither one updates by itself.

New versions are published on GitHub, a website for sharing files:

      https://github.com/LexioSteel/ai-prompt-guides

This version dates from December 2026. Look for a newer one every month or
two, or when an AI you use gets a new model.

UPDATE THE PROJECT
  1. Download the new "prompt-optimizer-pack.zip" from the GitHub page.
  2. Follow Part 1 again with the new files, in a NEW project.
  3. Test it, then delete the old project. Copy anything you want to keep from
     its chats first.
  A new project is safer than replacing files one by one, because old and new
  advice cannot get mixed.

UPDATE THE SKILL
  1. Download the new "prompt-optimizer.zip" from the same GitHub page. Do not
     unzip it.
  2. In Claude, open the menu where you installed the skill and open
     "prompt-optimizer". Switch it off, click "...", then "Delete".
  3. Upload the new file as in Part 3.


WHAT TO WRITE FOR "AI I WILL USE"
---------------------------------
  The product name is enough to start. The exact model gives a better result.
  Most apps show the model name near the message box or at the top of the chat.
  If you cannot find it, write only the product name. Claude will say which
  model it assumed.

  App or API? If you type in a website or a phone app, the answer is "app".
  "API" is for programmers who connect software to an AI.

  Free to use any AI? Write "you choose". Claude picks one that suits the task and
  says why. If you can use only some, name them: "ChatGPT or Gemini".
  For most everyday tasks the leading AIs are about equal, so there is no need to
  switch. The choice matters most for pictures, video, music, large sets of
  documents, and very hard tasks.

  Covered: Claude, ChatGPT and other GPT models, Gemini, Perplexity, NotebookLM,
  Midjourney, Grok, Mistral, DeepSeek, Meta (Muse and Llama), Qwen and
  Microsoft Copilot. For another AI, the optimizer uses general rules.


THREE EXAMPLES TO COPY
----------------------
  Email:
      AI I will use: ChatGPT
      Where I use it: app
      What I want to get: a polite email that gets a late invoice paid
      My prompt: write to client about invoice

  Document:
      AI I will use: Claude Opus 5.6
      Where I use it: app
      Tools or files: I will attach a 40-page PDF contract
      What I want to get: every date I must not miss
      My prompt: read this and tell me what is important

  Picture:
      AI I will use: Midjourney V9
      What I want to get: a poster for a village bakery
      My prompt: nice bakery poster, no people


IF SOMETHING GOES WRONG
-----------------------
  Claude did the task instead of improving the prompt
      Check that you are inside the project and that step 4 was saved. You can
      also write: "Improve this prompt, do not carry it out."

  I cannot find "New project"
      Go directly to https://claude.ai/projects. In a company account, an
      administrator may have switched projects off.

  My project looks different and has "Threads" and "Context"
      That is the newer kind of project, and it works too. Add the folder
      "upload to Claude" in the Context tab with "+". Paste the instructions
      under the gear icon: Project settings > General > Project instructions.

  The upload fails, or Claude says there is no room
      Upload in smaller groups. If space is the problem, upload only the five
      files that start with 00, 01, 02, 03 and 04, plus the files whose names begin with
      the AI you use, such as "gpt" for ChatGPT.

  Claude refuses files that end in .md
      Open the files you need in Notepad, choose File > Save As, and save each
      one with .txt at the end. Then upload those copies.

  I reached my usage limit
      Wait until the time Claude shows. Starting a new chat for each prompt uses
      less than one very long chat.

  The skill does not start by itself
      Begin with "Use the prompt-optimizer skill." If that fails, check that it
      is switched on and that code execution is on (Part 3, step 3).

  I cannot upload the skill
      Choose the .zip itself, not an unzipped folder. In a company account, an
      administrator may have switched skills off. The project (way A) also works.

  I cannot find a tool that was suggested
      Search for its name in the directory of the AI you use. In Claude, open
      https://claude.ai/customize/connectors. Tools change, and some depend on
      your plan or need an administrator. You can always skip it: the prompt
      also works if you paste or attach the information yourself, unless the
      answer says that the tool is required.

  The new prompt contains something wrong
      Tell Claude what is wrong. Always read the prompt before you use it.


GOOD TO KNOW
------------
  - Privacy: whatever you type is sent to Claude, and then to the AI where you
    paste the result. Replace passwords, client names and other private details
    with words like [client name].
  - A connector lets an AI read, and sometimes change, what is in that account.
    Connect only services you trust, and read each request before you approve it.
  - An improved prompt gives better answers, not perfect ones. Check important
    facts yourself.
  - The advice in this pack dates from December 2026 and becomes outdated. See
    Part 5. Buttons in Claude may also move or be renamed.


WORDS YOU MAY MEET
------------------
  AI model   The "engine" behind an AI product, such as GPT-6.3 Astra or
             Claude Opus 5.6. One product can offer several.
  Prompt     The message you give to an AI.
  Project    A space in Claude with its own files and instructions.
  Skill      An add-on that teaches Claude one job, such as improving prompts.
  Connector  A link between an AI and another service, such as your email or
             calendar. Some AIs call it an app or a plugin.
  GitHub     A website where people share files and new versions of them.
  Effort or  How long the AI thinks before it answers. Higher is slower and
  thinking   suits harder questions.
  API        A way for programmers to connect software to an AI.
