# Microsoft Copilot: overview

Last verified: 2026-12-22

Copilot is a set of products built on other companies' models. Secondary provider: overview file only.

## Models and modes

- **Copilot Chat** has a model selector. Release notes list GPT-5.2 (Quick Response or Think Deeper), GPT-5.5 Instant and Claude as options added over time [COP-05]. The exact list you see depends on your plan and administrator.
- **Researcher** offers Auto, Model Council, GPT and Claude. In Auto, GPT drafts and Claude reviews ("Critique"). Model Council runs both and shows where they agree and differ. It needs a Copilot license, administrator approval for Claude, and the Frontier preview program for Auto and Council features [COP-04] [COP-06].
- Context windows and sampling controls: not stated on the pages opened. There is no user-facing temperature setting in the guidance read.

## Practices

### 1. Build the prompt from four parts
- **Practice:** State the goal. Add context, source and expectations when you want something specific.
- **Applies to:** All Microsoft Copilot experiences, app
- **Why it works:** Only the goal is required, but a goal alone often does not give the result you want.
- **Example:** Before: `Summarize the project.` After: `Summarize Project Fern for a new manager [context], using the last two weeks of emails from Lee [source]. Five bullets, risks first [expectations].`
- **Evidence:** [COP-01], T1, High

### 2. Name the source, and put it last
- **Practice:** Say exactly which file, person, meeting or date range to use, at the end of the prompt.
- **Applies to:** Microsoft 365 Copilot, app
- **Why it works:** Microsoft says later parts of a prompt are likely to get more emphasis.
- **Example:** Before: `Using Budget.xlsx, write an update that is brief and formal.` After: `Write a brief, formal update on spending. Use Budget.xlsx.`
- **Evidence:** [COP-02], T1, High

### 3. Test the order of context and instruction
- **Practice:** Try context, example, then instruction, and compare it with instruction first.
- **Applies to:** Microsoft 365 Copilot, app
- **Why it works:** Order changes the response.
- **Example:** Before: `Write a post on sleep. Sleep improves memory.` After: `Sleep improves memory. Given this, write a post on sleep.`
- **Evidence:** [COP-02], T1, High

### 4. Say what to do, with if-then rules
- **Practice:** Replace "don't" with an action, and handle exceptions with if-then.
- **Applies to:** Microsoft 365 Copilot and Security Copilot, app
- **Why it works:** Microsoft describes Copilot as built to take action.
- **Example:** Before: `Don't include old tickets.` After: `List open tickets. If a ticket is older than 90 days, leave it out.`
- **Evidence:** [COP-02], [COP-03], T1, High

### 5. Iterate, and check the result
- **Practice:** Add audience, scope and sources over two or three rounds, then verify facts against the source.
- **Applies to:** All Copilot experiences, app
- **Why it works:** The first answer is often not the best, and the same prompt can give different answers.
- **Example:** Before: accept round one. After: `Now narrow this to engineers and cite the report for each figure.`
- **Evidence:** [COP-01], [COP-02], T1, High

### 6. Compare models on research that matters
- **Practice:** Choose Model Council in Researcher for a high-stakes question, and read the disagreements first.
- **Applies to:** Researcher in Microsoft 365 Copilot, desktop and web app
- **Why it works:** Different models contribute different findings, and disagreement shows what to check.
- **Example:** Before: one GPT report on a supplier. After: the same question in Model Council, then a follow-up on each point where the reports differ.
- **Evidence:** [COP-04], [COP-06], T1, High

### 7. Security Copilot: address it as "you" and set the time frame
- **Practice:** Write "You should...", name the plugin or product, and include the period and incident.
- **Applies to:** Microsoft Security Copilot
- **Why it works:** Microsoft says direct address works better than "the model", and context narrows where it searches.
- **Example:** Before: `The assistant should check incident 2210.` After: `You should summarize incident 2210 from Defender XDR for the last 7 days, for my manager.`
- **Evidence:** [COP-03], T1, High

## Conflict with other providers

Microsoft says later parts are emphasized, so put sources last [COP-02]. Claude and Gemini guidance puts long documents first and the question last. The difference matters less than it looks: Copilot prompts usually name a source instead of pasting it.
