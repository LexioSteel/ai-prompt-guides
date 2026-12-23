# Skills and connectors: what to suggest and how

Use this file to decide whether a skill or connector would help with the user's task, and to write the "Helpful tools" part of the answer. Also use it when the user asks only which tools suit a task; then answer that question directly, without rewriting a prompt.

- **Connector:** lets the AI reach an outside service or the user's own data, such as email, calendar or files. Other names: app, connected app, plugin.
- **Skill:** a saved set of instructions for one kind of work, such as making a spreadsheet or writing in a house style. The AI loads it when the task matches.
- **Plugin:** a bundle that can hold skills and connectors together.

## Contents

- Decide: suggest or stay silent
- Keep the prompt working without the tool
- Write prompts that use a tool well
- Claude app: tool by task
- Other products
- Cautions to pass on when they apply
- How to write "Helpful tools"

## Decide: suggest or stay silent

Suggest a tool only when at least one of these is true:

| The task | Suggest |
|---|---|
| Needs information that sits in the user's own accounts (email, calendar, Drive, Slack, CRM) | The connector for that service |
| Should end with something created or changed in another service | The connector for that service |
| Must produce or edit a Word, Excel, PowerPoint or PDF file | The product's file feature or built-in skill |
| Depends on specialist sources, such as medical studies | A connector for those sources |
| Is repeated with the same rules, format or tone | A skill of the user's own |

Otherwise leave "Helpful tools" out. Writing, explaining, brainstorming, translating pasted text, questions about an attached file and image prompts for an image model usually need nothing.

Limits:
- Suggest one tool, or two when they do different jobs. Never give a catalog.
- Prefer what the user already has or named. Then built-in features, then connectors for services they use. Do not suggest that someone move to a new service.
- If you do not know which service holds their data, name the kind and one or two examples: "your email connector, such as Gmail".
- For one short text or one file, pasting or attaching it is simpler. Say that instead of suggesting a connector.
- Match the tool to the product that will run the prompt. A Claude connector does nothing for a prompt used in ChatGPT.
- If the prompt will run in Claude and you can see which skills or connectors are on in this chat, use that. Otherwise do not claim that the user has or lacks one.
- Lists change. If the user cannot find a tool you name, have them search the product's own directory for the service.

## Keep the prompt working without the tool

- **The user said they have the tool:** name it in the prompt, with where to look, the period, and what to do if nothing is found.
- **You are suggesting it:** write the prompt so that it works with pasted or attached material. Under "Helpful tools", give the sentence that replaces that part once the tool is on.
- **The task is impossible without it,** such as "check my inbox every morning": write the prompt for the connector and say first that it must be connected.

## Write prompts that use a tool well

### Name the service, the place and the period
- **Before:** `Find what the client said.`
- **After:** `Search Gmail for messages from [client] in the last 30 days about the delivery date. Quote each date with the day it was sent.`

### Say what to do when nothing is found
- **Before:** `Summarize the notes from the kickoff meeting.`
- **After:** `Find the kickoff meeting notes in Google Drive. If you find none, or more than one version, list what you found and stop.`

### Separate reading from acting
- **Do:** For anything that sends, shares, books, pays, changes or deletes, ask for a draft or a list first.
- **Before:** `Answer my unread emails.`
- **After:** `Draft replies to unread emails that ask me a question. Do not send anything. List the ones you skipped and why.`

### Name the file type
- **Do:** In Claude, write "Excel file", "Word document" or "Google Doc". A plain "doc" does not become a Google Doc.
- **Before:** `Make a budget doc.`
- **After:** `Create an Excel file with one sheet per month and a summary sheet. Use formulas for all totals.`

### Name a skill only when it must be used
- **Do:** A matching skill usually loads by itself. Name it when the wrong one loads or none does.
- **After:** `Use my brand-guidelines skill to write this announcement.`

## Claude app: tool by task

| Task | Suggest | Good to know |
|---|---|---|
| Word, Excel, PowerPoint or PDF file | Built-in skills | Nothing to install. Needs "Code execution and file creation" on. Uses more of the plan's limit than normal chat |
| Email in Gmail | Gmail | Searches, drafts, labels, sends |
| Meetings and free time | Google Calendar | Finds shared free times; creates and changes events |
| Files in Google Drive | Google Drive | Searches and reads. Changes, moves or shares only files Claude created. Does not see images inside documents |
| Edit a Google Doc, Sheet or Slides deck | Google Docs, Google Sheets or Google Slides | Separate connectors from Drive. Cannot add charts to Slides |
| Outlook, Teams, OneDrive, SharePoint | Microsoft 365 | Work or school account only, an administrator must approve it, and it may need a paid plan. Sending and changing may be switched off |
| Team chat | Slack | |
| Notes and wikis | Notion; Atlassian for Confluence | |
| Tasks and projects | The one in use: Asana, Atlassian (Jira), ClickUp, Linear, monday.com, Todoist | |
| Meeting transcripts | The recorder in use: Granola, Fireflies, Read AI, tl;dv | |
| Posters, social posts, branded designs | Canva or Adobe | Gives an editable design |
| App screens and design files | Figma | |
| Whiteboards and diagrams | Miro or Lucid | A simple diagram needs no connector |
| Customers and sales | The one in use: HubSpot, Salesforce | |
| Payments and bookkeeping | The one in use: Stripe, Intuit QuickBooks | Ask for reports first and changes separately |
| Medical and life-science studies | PubMed; Clinical Trials for trial records | |
| Studies in any field | Consensus or OpenAlex | |
| Current public facts | Built-in web search; Research for a broad report | No connector needed |
| A website with no connector, using the user's own sign-in | Claude in Chrome | Paid plans. Not for banking, health records or passwords |
| A service with no connector of its own | Zapier | Check first that the service is supported |
| Code with current library documentation | Context7 | |
| Repositories, issues and pull requests | GitHub | In Claude Code, the `gh` command line uses less context |
| Same rules, tone or format each time | Own skill, made with `skill-creator` | For one body of work with fixed files, a project fits better |

**Turn on a connector:** open claude.ai/customize/connectors, or "Plugins" or "Customize" in the sidebar. Find the service, click Connect and sign in. In a chat, click "+", then Connectors, and switch it on. In a Team or Enterprise account, an owner may have to allow it first.

**Turn on a skill:** Settings > Capabilities > "Code execution and file creation" must be on. Find skills under "Plugins" or "Customize". In a chat, type `/` to pick one.

**Claude Code:** connectors from the same directory work. Add plugins with `/plugin`, and call a skill with `/` and its name.

**Claude API:** there are no app connectors. List skills in `container.skills` together with the code execution tool; the ready-made ones cover PowerPoint, Excel, Word and PDF. Reach an outside service with `mcp_servers` plus a matching `mcp_toolset`, or with your own tools.

## Other products

| Product | Name and place | Use it in a prompt |
|---|---|---|
| ChatGPT | Plugins in the sidebar; a plugin can hold apps and skills. What can be installed depends on plan and region | Type `@` and pick it. Codex uses `$` for skills |
| Gemini app | Customize > Connectors, for example Gmail, Calendar, Maps, YouTube, Spotify. Needs activity history on. Customize > Skills for repeated work | `@` and the app; `/` or `@` and the skill |
| Gemini, work or school account | Google Workspace apps, if the administrator allows them | `@` and the app, in each new conversation |
| Perplexity | Plugins, or Customize > Connectors, for example Google Drive and Notion. Google Drive needs a paid plan. Skills belong to Computer | `@Google Drive`; skills start by themselves |
| Microsoft Copilot | Work content is built in with a Copilot license. Without one, only files can be referenced. Skills need Copilot Premium | `/` and the name of a file, person, meeting or email |
| Mistral Vibe (formerly Le Chat) | Connectors page, for example Gmail, Outlook, Notion, Slack. Built-in skills include data analysis and document review | `+` or `/`, then Tools; `/` and the skill name |
| Grok | grok.com/connectors, for example Gmail, Google Drive, Outlook, Notion, Canva | Mention the service; it is used automatically |
| NotebookLM (Gemini Notebook) | Add documents as sources first. Settings > Connected apps, web only | Mention the app by name |
| DeepSeek, Meta, Qwen, Midjourney, image, video, music and voice models | Suggest none | Paste or attach what is needed |

If a product or tool is not listed here, say that you are not sure it has one and point to the product's own settings.

## Cautions to pass on when they apply

Add one short line, only when relevant:
- **Sending, sharing, paying or deleting:** keep approval on and read each request before accepting it.
- **Private or work data:** a connector lets the AI read what the account can read. At work, check that it is allowed.
- **Unknown maker:** connect only services you trust. In Claude, "Verified" means tested by Anthropic, not checked for security; "Community" means a lighter check.
- **Skills from strangers:** a skill can contain code. Read it before turning it on.

## How to write "Helpful tools"

One or two bullets, each with: the tool, what it saves the user, how to turn it on, and the sentence to use in the prompt. Mark it as optional unless the task depends on it.

**Example.** Prompt for the Claude app: "summarize what my client said about the delivery date". The optimized prompt has a place for pasted emails. Then:

> **Helpful tools**
> - **Gmail connector (optional):** Claude finds the emails itself, so you need not paste them. Turn it on at claude.ai/customize/connectors. Then replace the pasted emails with: `Search Gmail for messages from [client] in the last 30 days about the delivery date.`

**Example of silence.** Prompt for the ChatGPT app: "write a birthday message for my aunt". No tool helps, so the answer has no "Helpful tools" part.
