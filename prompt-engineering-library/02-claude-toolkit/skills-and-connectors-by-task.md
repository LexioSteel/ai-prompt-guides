# Skills and connectors by task

Last verified: 2026-12-23

Which skill or connector helps with an everyday task, and how to name it in a prompt. This is a finder, not a ranking: the tools below were checked for being listed and for what they do, but not scored. Scored picks are in [connectors.md](connectors.md) and [skills.md](skills.md).

## Practices

### 1. Suggest a tool only when the task needs it
- **Practice:** Add a connector when the answer depends on data in your own accounts or must change something there. Add a skill for a file format or a repeated procedure. Otherwise use none.
- **Applies to:** Claude apps, Claude Code; the same idea fits other products
- **Why it works:** Connectors reach outside data, and skills hold task procedures [ANT-71]. Anything else adds setup without a gain (inference).
- **Example:**
  - Before: ten connectors switched on for every chat
  - After: Gmail switched on for "Search Gmail for messages from [client] about the delivery date."
- **Evidence:** [ANT-71], [ANT-72], T1, High for what each does; the threshold is editorial

### 2. Name the service, the place and the period
- **Practice:** Say which service to search, for what, and how far back. Say what to do when nothing is found.
- **Applies to:** Every product with connectors
- **Why it works:** Anthropic advises naming locations, date ranges and exact phrases when results are incomplete [TK-14].
- **Example:**
  - Before: `Find what the client said.`
  - After: `Search Gmail for messages from [client] in the last 30 days about the delivery date. If there are none, say so.`
- **Evidence:** [TK-14], T1, High

### 3. Ask for a draft before an action
- **Practice:** Separate reading from sending, sharing, changing or deleting, and keep approval on.
- **Applies to:** Connectors that can write
- **Why it works:** Gmail and Microsoft 365 can send, and calendars can be changed [ANT-73] [TK-14]. A draft leaves the last step to you.
- **Example:**
  - Before: `Answer my unread emails.`
  - After: `Draft replies to unread emails that ask me a question. Do not send anything.`
- **Evidence:** [ANT-73], [TK-14], T1, Medium (inference from what the tools can do)

### 4. Name the file type
- **Practice:** Write "Excel file", "Word document" or "Google Doc".
- **Applies to:** Claude apps
- **Why it works:** A general request for a "doc" does not create a Google Doc [ANT-73].
- **Example:**
  - Before: `Make a budget doc.`
  - After: `Create an Excel file with one sheet per month and a summary sheet.`
- **Evidence:** [ANT-73], [ANT-74], T1, High

### 5. Name a skill when it does not start by itself
- **Practice:** Describe the task normally. If the skill does not load, name it or pick it with `/`.
- **Applies to:** Claude apps and Claude Code
- **Why it works:** Claude chooses skills from their descriptions, and you can also choose one [ANT-70] [ANT-71].
- **Example:**
  - Before: `Write the announcement.`
  - After: `Use my brand-guidelines skill to write the announcement.`
- **Evidence:** [ANT-70], [ANT-71], T1, High

## Claude: tool by task

"Listed" means the connector appeared in Claude's directory on 2026-12-23 [ANT-80].

| Task | Tool | Notes |
|---|---|---|
| Word, Excel, PowerPoint, PDF | Built-in skills | Needs code execution on; all plans [ANT-70] [ANT-74] |
| Gmail, Google Calendar, Google Drive | Connectors of the same names | All users. Drive changes only files Claude created [ANT-73] |
| Google Docs, Sheets, Slides | Three separate connectors | No charts in Slides [ANT-73] |
| Outlook, Teams, OneDrive, SharePoint | Microsoft 365 | Work or school account and administrator consent [TK-14]. The pricing page lists it from Pro [ANT-83], the older documentation page on every plan |
| Team chat, notes, tasks | Slack, Notion, Atlassian, Asana, ClickUp, Linear, monday.com, Todoist | Listed [ANT-80] |
| Meeting transcripts | Granola, Fireflies, Read AI, tl;dv | Listed [ANT-80] |
| Design and diagrams | Canva, Adobe, Figma, Miro, Lucid | Listed [ANT-80] |
| Sales, payments, bookkeeping | HubSpot, Salesforce, Stripe, Intuit QuickBooks | Listed. An older QuickBooks entry is marked as retiring in January 2027 [ANT-80] |
| Medical and other studies | PubMed, Clinical Trials, Consensus, OpenAlex | [TK-36] [TK-52] [ANT-80] |
| Public facts | Web search; Research for broad reports | [ANT-76] |
| A website without a connector | Claude in Chrome | Paid plans; avoid banking, health records and passwords [ANT-77] |
| A service without its own connector | Zapier | Listed [ANT-80] |
| Code and repositories | Context7, GitHub | See [connectors.md](connectors.md) |
| Repeated format or tone | A skill of your own | Made with [skill-creator](skills.md#5-skill-creator) |

**Where to turn them on.** The sidebar entry is "Plugins" in the new layout and "Customize" in the older one [ANT-75]. Role bundles are available as plugins on all plans [ANT-81]. On Team and Enterprise, an owner may have to enable a connector first [ANT-72].

**API.** Skills go in `container.skills` with the code execution tool [ANT-78]. Outside services use `mcp_servers` with a matching `mcp_toolset`, in beta [ANT-79].

## Other products

| Product | What it offers | In a prompt | Source |
|---|---|---|---|
| ChatGPT | Plugins that can hold apps and skills; availability depends on plan and region | `@`; Codex uses `$` for skills | [OAI-55] [OAI-56] [OAI-57] |
| Gemini | Connected Apps; skills, which replaced Gems in personal accounts | `@` for apps, `/` or `@` for skills | [GEM-59] [GEM-60] [GEM-61] [GEM-62] |
| Perplexity | Connectors; skills in Computer | `@Google Drive`; skills start by themselves | [PPLX-40] [PPLX-41] |
| Microsoft Copilot | Work content with a license; skills with Copilot Premium | `/` and the item's name | [COP-07] [COP-08] |
| Mistral Vibe | Connectors and 12 built-in skills | `+` or `/` | [MIS-10] [MIS-11] |
| Grok | Built-in, catalog and custom connectors | Used automatically | [XAI-08] |
| NotebookLM (Gemini Notebook) | Connected apps, web only | Mention the app | [NLM-29] |

No connector or skill advice was looked up for DeepSeek, Meta, Qwen and Midjourney.

## Conflicts and limits

- Anthropic's documentation page, in a stored copy from October, limits skills to paid plans [ANT-71]. The newer help page includes Free [ANT-70]; that is used here.
- OpenAI's pages on connected apps and on skills in ChatGPT would not load, so plan details for ChatGPT are not confirmed.
- Directory entries were checked by search inside Claude. No connector was tested.
