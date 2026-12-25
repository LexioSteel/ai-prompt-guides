# Rejected candidates

Last verified: 2026-12-23

124 candidates were checked: 32 selected, 48 passed the gates but scored too low or lost a tie, 44 failed a gate. "Could not confirm" means no opened page proved it, not that the project is bad. Scores are Evidence / Maintenance / Trust / Fit / Overhead, on the scale given in each category file.

## Passed the gates, not selected

| Name | Category | Scores | Reason | Source |
|---|---|---|---|---|
| [Slack](https://claude.com/marketplace/plugins/slack-connector) | Connector | 1/3/2/2/2 = 10 | Score 10, tied; no star count confirmed for the tie-break | [TK-50] [TK-51] |
| [Snyk Agent Scan](https://github.com/snyk/agent-scan) | Tool | 1/3/2/3/1 = 10 | Score 10, lost tie-break. **Reconsider if you install third-party skills or servers:** it scans them for injection and malware, but needs a Snyk token, uploads descriptions and skill text, and can start servers it scans | [TK-107] [TK-106] [TK-01] |
| [DeepEval](https://github.com/confident-ai/deepeval) | Tool | 1/3/2/3/1 = 10 | Score 10, lost tie-break; good if you want tests in Python | [TK-108] [TK-01] |
| [garak](https://github.com/NVIDIA/garak) | Tool | 1/3/3/2/1 = 10 | Score 10, lost tie-break; attacks models to find weaknesses, not everyday prompts | [TK-110] [TK-01] |
| [Claude Code Usage Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor) | Tool | 1/3/2/2/2 = 10 | Score 10, lost tie-break; same job as ccusage | [TK-109] [TK-01] |
| [Google Drive](https://claude.com/marketplace/plugins/google-drive) | Connector | 1/1/2/3/2 = 9 | Score 9: only a documentation date (2026-12-11) shows activity. Still the right choice if your files are there | [TK-13] |
| [Microsoft 365](https://claude.com/marketplace/plugins/microsoft-365) | Connector | 1/1/2/3/2 = 9 | Score 9: only a documentation date (2026-12-19) shows activity. Still the right choice if your files are there | [TK-14] |
| [Wiley Scholar Gateway](https://claude.com/marketplace/plugins/scholar-gateway) | Connector | 1/2/2/2/2 = 9 | Score 9: Wiley journals only, sign-in | [TK-54] [TK-55] |
| [Consensus](https://claude.com/marketplace/plugins/consensus-connector) | Connector | 1/2/2/2/2 = 9 | Score 9: below cut; useful for literature search | [TK-52] [TK-53] |
| [Atlassian](https://claude.com/marketplace/plugins/atlassian-connector) | Connector | 1/2/2/2/2 = 9 | Score 9: useful only with Jira or Confluence | [TK-58] [TK-01] |
| [Tavily](https://claude.com/marketplace/plugins/tavily) | Connector | 1/3/1/2/2 = 9 | Score 9: third web-search option; plugin can run code without asking | [TK-72] [TK-01] |
| [Firecrawl](https://claude.com/marketplace/plugins/firecrawl-connector) | Connector | 1/2/2/2/2 = 9 | Score 9: overlaps with Exa and Parallel; browser interaction and crawls widen access | [TK-74] [TK-01] |
| [Repomix](https://github.com/yamadashy/repomix) | Tool | 1/2/2/1/3 = 9 | Score 9: packing whole repositories can add context rather than save it (inference) | [TK-111] |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Tool | 1/3/2/1/2 = 9 | Score 9: browser testing; indirect to these goals | [TK-121] [TK-67] |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Tool (token saver) | 1/3/1/2/1 = 8 | Score 8: savings are maintainer claims; its proxy handles all model traffic and sends a beacon by default [TK-112]; token cuts do not predict cost [TK-87] | [TK-112] [TK-87] |
| [Serena](https://github.com/oraios/serena) | Tool | 1/2/2/2/1 = 8 | Score 8: evidence is model self-assessment; official code-intelligence plugins cover symbol search [TK-02] | [TK-113] [TK-66] [TK-02] |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Tool | 1/3/1/2/1 = 8 | Score 8: stores everything the agent does; benefit unmeasured | [TK-118] [TK-01] |
| [Matt Pocock's Skills](https://github.com/mattpocock/skills) | Skill | 0/2/2/2/1 = 7 | Score 7: no detectable gain (79.0% vs 76.4%) and median tool calls up from 10.5 to 27 [TK-86] | [TK-68] [TK-86] [TK-01] |
| [rtk](https://github.com/rtk-ai/rtk) | Tool (token saver) | 1/2/2/1/2 = 8 | Score 8, tests disagree. JetBrains found cost up 7.6% at low effort and no change at high effort [TK-90]; a later three-session test found it 21% cheaper on one large change [COM-14] (Community exception). Its hook misses Claude's Read and Grep tools [TK-90] | [COM-14] [TK-90] [TK-87] [TK-01] |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Tool (token saver) | 1/3/2/2/1 = 9 | Score 9, mixed evidence. JetBrains measured 8.5% fewer output tokens and no lower total cost in agent work, not the advertised 65% [TK-91]. A preprint found that shorter *answers* cut cost 1.4 to 2.4 times in question answering [RES-19]. The project's own test shows most of the gain comes from one line, "Answer concisely": 4,334 output tokens against 4,119 with the skill and 6,983 with neither [TK-146]. **The one line is enough** where detail does not matter: in another test it lowered answer quality from 94 to 90 out of 100 [COM-15] (Community exception). The rules add about 1,160 input tokens, and the command-line tool sends usage statistics unless turned off [TK-146] | [TK-91] [RES-19] [TK-146] [TK-147] [COM-15] |
| [LiteLLM](https://github.com/BerriAI/litellm) | Tool | 1/3/1/1/0 = 6 | Score 6: gateway holding your keys; Anthropic says it has not audited it [TK-02] | [TK-114] [TK-02] |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Skill | 1/3/2/3/1 = 10 | Score 10, one below the cut. **Worth a look for long tasks:** keeps the plan, findings and progress in files so they survive a cleared context. Evidence is the project's own; it runs hooks every turn and costs about 1,000 tokens per session [TK-142] | [TK-142] [TK-143] |
| [llm-council (amiable-dev)](https://github.com/amiable-dev/llm-council) | Tool | 1/3/2/3/1 = 10 | Score 10, lost tie-break. Different companies' models review each other. See [Council skills compared](skills.md#council-skills-compared) | [TK-135] [TK-136] |
| [humanizer](https://github.com/blader/humanizer) | Skill | 1/2/2/2/2 = 9 | Score 9: rewrites text using 26 patterns typical of AI writing. Style only, and the evidence is the author's own small blind test. The author says detectors still flag most output | [TK-144] [TK-01] |
| [council (epicsagas)](https://github.com/epicsagas/council) | Skill | 1/2/2/3/1 = 9 | Score 9: needs up to four companies' command-line tools, signed in | [TK-134] [TK-01] |
| [token-efficiency (denfry)](https://github.com/denfry/claude-skills) | Skill (token saver) | 1/2/2/2/2 = 9 | Score 9: 18% to 52% fewer words on four tasks, measured by the author in words, not cost; model not named | [TK-145] [TK-01] |
| [Perplexity API server](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) | Connector | 1/3/2/2/1 = 9 | Score 9: overlaps with three search options already listed and bills per call. **Setup is documented because you use Perplexity:** see [connectors.md](connectors.md#perplexity-for-claude) | [TK-126] [TK-128] |
| [Perplexity Computer server](https://docs.perplexity.ai/docs/getting-started/integrations/computer-mcp-server) | Connector | 1/1/2/2/2 = 8 | Score 8: hands tasks to another agent with wide access; uses account credits | [TK-127] |
| [llm-council (Aldo10012)](https://github.com/Aldo10012/llm-council) | Skill | 0/2/2/3/1 = 8 | Score 8: evidence on same-model councils is unfavorable [RES-17]; 100,000 to 200,000 tokens per run. Usable for big decisions | [TK-132] [RES-17] [TK-01] |
| [llm-council (gouveaero)](https://github.com/gouveaero/llm-council) | Skill | 0/2/2/3/1 = 8 | Score 8: same design and evidence; cost not stated | [TK-133] [RES-17] [TK-01] |
| [Agent Skills (addyosmani)](https://github.com/addyosmani/agent-skills) | Skill | 0/2/2/2/1 = 7 | Score 7: no detectable gain in independent testing [TK-86]. Its `doubt-driven-development` skill is a clear self-critique method worth reading | [TK-148] [TK-86] [TK-01] |
| [Claude Code Security Review](https://github.com/anthropics/claude-code-security-review) | Repository | 1/2/2/3/1 = 9 | Score 9, lost the tie-break after Spec Kit qualified. **Still useful for trusted pull requests:** it comments on security flaws, but its README says it is not hardened against prompt injection [TK-32] | [TK-32] [TK-01] |
| [Model Context Protocol servers](https://github.com/modelcontextprotocol/servers) | Repository | 1/2/2/1/2 = 8 | Score 8: license now confirmed (MIT, moving to Apache-2.0). They are teaching examples, not production tools, and Claude Code already has file, web and Git access (inference) | [TK-149] [TK-01] |
| [MLflow Skills](https://github.com/mlflow/skills) | Skill | 1/2/3/3/1 = 10 | Score 10, one below the cut: license (Apache-2.0) and Claude Code support now confirmed. **Good choice if you already use MLflow** for tracing and evaluation | [TK-152] [TK-70] [TK-01] |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Tool | 1/3/2/1/2 = 9 | Score 9: Claude Code plugin confirmed. Browser debugging is indirect to these goals, and usage statistics go to Google unless turned off | [TK-151] [TK-122] [TK-01] |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | Tool | 1/3/2/1/2 = 9 | Score 9: license now confirmed. Tests servers you build; works beside Claude, not inside it | [TK-150] [TK-117] [TK-01] |
| [PyRIT](https://github.com/microsoft/PyRIT) | Tool | 1/2/3/2/1 = 9 | Score 9: attacks AI systems to find weaknesses, and supports Claude models. Same purpose as garak. The Azure copy is archived | [TK-153] [TK-01] |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Skill | 1/2/3/3/2 = 11 | Score 11, lost the star tie-break when Ponytail entered. **Still the first choice for a security audit of code:** 45 plugins from an established security firm. Add one plugin at a time with `/plugin marketplace add trailofbits/skills`. License CC-BY-SA-4.0 | [TK-83] [TK-01] |
| [Claude Code Action](https://github.com/anthropics/claude-code-action) | Repository | 1/2/2/3/1 = 9 | Score 9, lost the star tie-break. **Still the way to run Claude on GitHub pull requests automatically.** Use version 1.0.74 or later: older ones let a malicious pull request run code [TK-34] | [TK-31] [TK-07] [TK-34] [TK-01] |
| [Claude Quickstarts](https://github.com/anthropics/claude-quickstarts) | Repository | 1/1/3/2/1 = 8 | Score 8 after one point off for issue response (4% closed, 29% answered). Good starter apps if you build with the API | [TK-33] [TK-179] [TK-01] |
| [Security Guidance plugin](https://code.claude.com/docs/en/security-guidance) | Skill | 2/2/2/3/1 = 10 | Score 10, one below the cut. License now confirmed (Apache-2.0). Checks Claude's own code for security flaws on each edit, turn and commit. Anthropic reported 30% to 40% fewer security comments on its own pull requests [COM-22] (Community exception for the report). Each review spends extra model usage | [TK-174] [TK-175] [TK-75] [COM-22] |
| [gstack](https://github.com/garrytan/gstack) | Skill | 1/3/2/3/1 = 10 | Score 10, one below the cut. Planning, review and browser-testing commands. Its author's tests found 79% of planted bugs against 42% for a plain review (maintainer claim); about 2,200 tokens load every session | [TK-166] [TK-01] |
| [Hookify](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/hookify/README.md) | Skill | 1/2/2/2/2 = 9 | Score 9. License now confirmed (Apache-2.0). Turns a plain-language rule into a warning or a block. Handy, no measured benefit | [TK-172] [TK-173] [TK-64] |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Skill | 1/2/2/2/2 = 9 | Score 9: design guidance, same job as Frontend Design; no benchmark | [TK-168] [TK-01] |
| [Graphify](https://github.com/safishamsi/graphify) | Tool (token saver) | 1/2/2/2/2 = 9 | Score 9, tests disagree: 13% cheaper in one [COM-14], 24% dearer with weaker answers in another [COM-15] (Community exception). Maps a project so Claude reads less | [TK-167] [COM-14] [COM-15] [TK-01] |
| [prompt-optimizer (linshenkx)](https://github.com/linshenkx/prompt-optimizer) | Tool | 1/2/2/3/1 = 9 | Score 9: rewrites and compares prompts without code, and connects to Claude Desktop. Needs your own model key; no measured benefit. License AGPL-3.0 | [TK-171] [TK-01] |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | Skill | 1/2/2/2/1 = 8 | Score 8: full development method; same job as Spec Kit, and scored lower than it in one small test [COM-21] (Community exception) | [TK-170] [COM-21] [TK-01] |
| [ECC](https://github.com/affaan-m/ECC) | Repository | 0/2/2/2/0 = 6 | Score 6 despite the most stars of all: an independent test found passing results in both cases at four to six times the cost, and startup context of 53,000 tokens against 23,800 [COM-15] (Community exception) | [TK-165] [COM-15] [TK-01] |

## Failed a gate

| Name | Category | Gate that excluded it | Source |
|---|---|---|---|
| [Linear](https://claude.com/marketplace/plugins/linear-connector) | Connector | Gate, activity: rechecked; the listing shows no version or update date | [TK-57] |
| [Scite](https://claude.com/marketplace/plugins/scite) | Connector | Gate, activity: rechecked; the listing shows no version or update date | [TK-56] |
| [anthropics/skills (whole repository)](https://github.com/anthropics/skills) | Repository | Gate, license: mixed. The docx skill is proprietary; Apache-2.0 skills are listed separately | [TK-20] [TK-21] [TK-01] |
| [docx skill (and pdf, pptx, xlsx)](https://github.com/anthropics/skills) | Skill | Gate, license: docx is proprietary [TK-21]; the other three were not opened. Already usable inside Claude | [TK-21] [TK-20] |
| [Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Repository | Gate, license: none detected | [TK-01] |
| [anthropics/courses](https://github.com/anthropics/courses) | Repository | Gate: archived | [TK-01] |
| [Claude Agent SDK demos](https://github.com/anthropics/claude-agent-sdk-demos) | Repository | Gate, license: none detected | [TK-01] |
| [anthropics/life-sciences](https://github.com/anthropics/life-sciences) | Repository | Gate, license: none detected | [TK-01] |
| [anthropics/healthcare](https://github.com/anthropics/healthcare) | Repository | Gate, license: none detected | [TK-01] |
| [anthropics/evals](https://github.com/anthropics/evals) | Repository | Gate, activity: last push 2024-07-02 | [TK-01] |
| [Claude Code Monitoring Guide](https://github.com/anthropics/claude-code-monitoring-guide) | Repository | Gates, license and activity: none detected; last push 2025-07-29 | [TK-01] |
| [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) | Repository | Gate, license: CC BY-NC-ND 4.0, which is not open source | [TK-156] [TK-01] |
| [Awesome Claude Skills (Composio)](https://github.com/ComposioHQ/awesome-claude-skills) | Repository | Gate, license: none detected | [TK-01] |
| [Awesome Claude Skills (travisvn)](https://github.com/travisvn/awesome-claude-skills) | Repository | Gates, license and activity: none detected; last push 2026-04-28 | [TK-01] |
| [Karpathy-derived CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills) | Skill | Gates, license and activity: none detected; last push 2026-04-20 | [TK-01] |
| [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) | Skill | Gate, license: none detected | [TK-01] |
| [Get Shit Done](https://github.com/gsd-build/get-shit-done) | Skill | Gates: archived; last push 2026-05-31 | [TK-01] |
| [Paritok](https://arxiv.org/pdf/2609.22114) | Tool (token saver) | Gates, license and activity: not confirmed. The only cost study is by its authors | [TK-88] |
| [LLMLingua](https://github.com/microsoft/LLMLingua) | Tool | Gate, compatibility: rechecked; its page names other tools but not Claude. Its compression results are peer-reviewed, though not on Claude [TK-157]. Last package release 2024-04-09 | [TK-115] [TK-01] |
| [mcp-scan](https://pypi.org/project/mcp-scan/) | Tool | Gate, activity: last release 2026-03-02; superseded by Snyk Agent Scan (inference) | [TK-116] |
| [MarkItDown](https://github.com/microsoft/markitdown) | Tool | Gate, compatibility: the page opened does not mention Claude | [TK-119] |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Tool | Gate, license: Elastic License 2.0 is not open source | [TK-01] [TK-123] |
| [PromptWizard](https://github.com/microsoft/PromptWizard) | Tool | Gate, activity: last push 2025-10-13 | [TK-01] |
| [TextGrad](https://github.com/zou-group/textgrad) | Tool | Gate, activity: last push 2025-07-25 | [TK-01] |
| [AutoPrompt](https://github.com/Eladlev/AutoPrompt) | Tool | Gate, activity: last push 2025-12-02 | [TK-01] |
| [Prompt Ops (Meta)](https://github.com/meta-llama/prompt-ops) | Tool | Gate, activity: last push 2026-04-21 | [TK-01] |
| [Automatic Prompt Engineer](https://github.com/keirp/automatic_prompt_engineer) | Tool | Gate, activity: last push 2024-04-29 | [TK-01] |
| [Bloom](https://github.com/safety-research/bloom) | Tool | Gate, activity: last push 2026-05-07 | [TK-01] |
| [perplexity-web-api-mcp](https://github.com/mishamyrt/perplexity-web-api-mcp) | Connector (unofficial) | Gates: archived; last push 2026-04-15. Also uses your login cookies against Perplexity's terms [TK-131] | [TK-129] [TK-131] [TK-01] |
| [perplexity-subscription-mcp](https://pypi.org/project/perplexity-subscription-mcp/) | Connector (unofficial) | Gate, activity: last release 2026-03-12. Also uses your login cookies against Perplexity's terms [TK-131] | [TK-130] [TK-131] |
| [llm-council (karpathy)](https://github.com/karpathy/llm-council) | Tool | Gates, license and activity: none detected; last push 2025-11-22 | [TK-01] |
| [claude-skills-llm-council (aiwithremy)](https://github.com/aiwithremy/claude-skills-llm-council) | Skill | Gates, license and activity: none detected; last push 2026-04-26 | [TK-137] [TK-01] |
| [llm-council-skill (tenfoldmarc)](https://github.com/tenfoldmarc/llm-council-skill) | Skill | Gates, license and activity: none detected; last push 2026-04-18 | [TK-01] |
| [council-review (ngmeyer)](https://github.com/ngmeyer/council-review) | Skill | Gates: archived; last push 2026-05-31 | [TK-138] [TK-01] |
| [llm-council (YonasValentin)](https://github.com/YonasValentin/llm-council) | Skill | Gate, activity: last push 2026-04-20 | [TK-01] |
| [council (evisoft)](https://github.com/evisoft/council) | Skill | Gates, license and activity: none detected; last push 2026-05-06 | [TK-01] |
| [agent-council (team-attention)](https://github.com/team-attention/agent-council) | Skill | Gate, activity: last push 2025-12-24 | [TK-01] |
| [agent-council (yogirk)](https://github.com/yogirk/agent-council) | Skill | Gate, activity: last push 2026-04-07 | [TK-01] |
| [agent-council (mylukin)](https://github.com/mylukin/agent-council) | Skill | Gates, license and activity: none detected; last push 2025-12-10 | [TK-01] |
| [Claude Code Hooks Mastery](https://github.com/disler/claude-code-hooks-mastery) | Repository | Gates, license and activity: none detected; last push 2026-03-04 | [TK-01] |
| [Claude Security plugin](https://code.claude.com/docs/en/claude-security) | Skill | Gate, license: settled. Anthropic's own terms, not open source: use only with Anthropic products, no redistribution. You may still use it. In one user's run, 189 agents took two hours and reported 20 findings, none a false alarm [COM-23] (Community exception) | [TK-176] [TK-73] [COM-23] |
| [Semgrep Guardian](https://github.com/semgrep/guardian) | Skill | Gate, license: settled. The public repository has no license file. Also sends edited files to Semgrep's servers | [TK-177] [TK-71] [TK-01] |
| [Remember](https://github.com/Digital-Process-Tools/claude-remember) | Skill | Gate, license: settled. Source can be read, but changing or redistributing it is prohibited | [TK-178] [TK-69] |
| [context-mode](https://github.com/mksglu/context-mode) | Tool (token saver) | Gate, license: Elastic License 2.0 is not open source. Its 98% saving is a maintainer claim | [TK-169] |

## Issue response

Issues opened from 2026-09-23 to 2026-12-09, up to 100 per repository, measured on 2026-12-23 [TK-179]. "Answered" means at least one comment, which may come from a bot or another user.

| Repository | Issues opened | Closed | Median days to close | Answered |
|---|---|---|---|---|
| ccusage | 299 | 96% | 0.1 | 100% |
| Context7 | 303 | 96% | 0.7 | 97% |
| gstack | 489 | 94% | 0.9 | 95% |
| wshobson/agents | 36 | 92% | 6.6 | 89% |
| planning-with-files | 53 | 92% | 2.0 | 96% |
| Opik | 163 | 86% | 5.0 | 100% |
| Spec Kit | 346 | 76% | 0.9 | 66% |
| Superpowers | 216 | 68% | 10.2 | 80% |
| claude-skills (alirezarezvani) | 21 | 67% | 1.7 | 86% |
| UI UX Pro Max | 39 | 56% | 0.1 | 90% |
| Inspect | 496 | 48% | 2.5 | 57% |
| promptfoo | 130 | 47% | 7.0 | 40% |
| Langfuse | 379 | 47% | 1.0 | 65% |
| GEPA | 15 | 47% | 0.6 | 20% |
| ECC | 226 | 45% | 10.1 | 23% |
| OpenSpec | 166 | 44% | 1.8 | 53% |
| Ponytail | 268 | 38% | 11.4 | 31% |
| GitHub MCP server | 194 | 35% | 2.3 | 44% |
| Graphify | 789 | 24% | 1.5 | 100% |
| Claude Code Security Review | 5 | 20% | 43.8 | 40% |
| DSPy | 99 | 19% | 11.1 | 34% |
| Claude Plugins Official | 202 | 15% | 2.1 | 30% |
| Claude Code Action | 42 | 14% | 4.3 | 43% |
| Trail of Bits Skills | 26 | 12% | 18.8 | 23% |
| Claude Cookbooks | 22 | 9% | 0.7 | 14% |
| anthropics/skills | 147 | 6% | 0.0 | 28% |
| Sandbox Runtime | 95 | 5% | 1.6 | 36% |
| Claude Quickstarts | 24 | 4% | 0.0 | 29% |
| Knowledge Work Plugins | 36 | 3% | 61.4 | 28% |
| MLflow Skills | 3 | 0% | none | 0% |
| Agent Skills for Context Engineering | 1 | 0% | none | not counted |
