# Microsoft Copilot: prompting guide

Use for Copilot Chat, Microsoft 365 Copilot, Researcher and Security Copilot. These run on GPT and Claude models, but follow the rules here.

## Copilot settings

- **Copilot Chat:** the model menu can offer Quick Response or Think Deeper, a GPT Instant model, and Claude. Choose Think Deeper for hard questions. The list depends on the plan.
- **Researcher:** Auto, Model Council, GPT or Claude. Model Council shows where two models agree and differ.
- **Not available to users:** temperature, schemas, output limits. Do not recommend them.

## Copilot writing rules

### Copilot: Build the prompt from four parts
- **Do:** State the goal. Add context, source and expectations when you want something specific.
- **Because:** Only the goal is required, but a goal alone often does not give the result you want.
- **Before:** `Summarize the project.`
- **After:** `Summarize Project Fern for a new manager [context], using the last two weeks of emails from Lee [source]. Five bullets, risks first [expectations].`

### Copilot: Name the source, and put it last
- **Do:** Say exactly which file, person, meeting or date range to use, at the end of the prompt.
- **When:** Microsoft 365 Copilot
- **Because:** Later parts of a prompt are likely to get more emphasis.
- **Before:** `Using Budget.xlsx, write an update that is brief and formal.`
- **After:** `Write a brief, formal update on spending. Use Budget.xlsx.`

### Copilot: Test the order of context and instruction
- **Do:** Try context, example, then instruction, and compare it with instruction first.
- **When:** Microsoft 365 Copilot
- **Because:** Order changes the response.
- **Before:** `Write a post on sleep. Sleep improves memory.`
- **After:** `Sleep improves memory. Given this, write a post on sleep.`

### Copilot: Say what to do, with if-then rules
- **Do:** Replace "don't" with an action, and handle exceptions with if-then.
- **When:** Microsoft 365 Copilot and Security Copilot
- **Because:** Copilot is built to take action.
- **Before:** `Don't include old tickets.`
- **After:** `List open tickets. If a ticket is older than 90 days, leave it out.`

### Copilot: Iterate, and check the result
- **Do:** Add audience, scope and sources over two or three rounds, then verify facts against the source.
- **Because:** The first answer is often not the best, and the same prompt can give different answers.
- **Before:** accept round one.
- **After:** `Now narrow this to engineers and cite the report for each figure.`

### Copilot: Compare models on research that matters
- **Do:** Choose Model Council in Researcher for a high-stakes question, and read the disagreements first.
- **When:** Researcher in Microsoft 365 Copilot, desktop and web app
- **Because:** Different models contribute different findings, and disagreement shows what to check.
- **Before:** one GPT report on a supplier.
- **After:** the same question in Model Council, then a follow-up on each point where the reports differ.

### Copilot: Security Copilot: address it as "you" and set the time frame
- **Do:** Write "You should...", name the plugin or product, and include the period and incident.
- **When:** Microsoft Security Copilot
- **Because:** Direct address works better than "the model", and context narrows where it searches.
- **Before:** `The assistant should check incident 2210.`
- **After:** `You should summarize incident 2210 from Defender XDR for the last 7 days, for my manager.`
