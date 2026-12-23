# Connectors

Last verified: 2026-12-23

Connectors give Claude access to outside services. The same directory serves claude.ai, Desktop, mobile, Cowork and Claude Code [TK-09]. "Verified" means Anthropic tested the tools; it is not a security audit, and the developer can change tools later [TK-10]. Google Drive and Microsoft 365 narrowly missed the list on update evidence, not on usefulness: if your files live there, use them (see [rejected-candidates.md](rejected-candidates.md)).

| Rank | Name | Goal | Score /15 |
|---|---|---|---|
| 1 | [PubMed](#1-pubmed) | Output quality (biomedical grounding) | 11 |
| 2 | [Context7](#2-context7) | Output quality (code) | 11 |
| 3 | [Parallel Search](#3-parallel-search) | Output quality (research and fact-checking) | 11 |
| 4 | [GitHub](#4-github) | Workflow efficiency | 10 |
| 5 | [Hugging Face](#5-hugging-face) | Output quality (AI research); general use | 10 |
| 6 | [Exa](#6-exa) | Output quality (web and code search) | 10 |
| 7 | [Notion](#7-notion) | General use; workflow efficiency | 10 |
| 8 | [Sentry](#8-sentry) | Auditing (production errors); workflow efficiency | 10 |

**You asked for Perplexity:** it scored 9 and missed the top eight, but it works. Setup is in [Perplexity for Claude](#perplexity-for-claude).

## How entries were scored

Every entry passed five gates: clear open-source license (or official provider status for connectors), not archived, activity since 2026-06-22, usable documentation, and confirmed Claude compatibility. A gate that an opened page could not confirm counts as failed.

| Score | Evidence | Maintenance | Trust | Fit | Overhead |
|---|---|---|---|---|---|
| 3 | Peer-reviewed | Dated release since 2026-11-22 | Official, public or academic publisher with narrow access | Direct effect on a goal | Nothing to install or sign in to |
| 2 | One official or independent measurement | Older dated release, or recent commits only | Identified publisher with wide access, hooks, or fixed flaws | Narrow or indirect | One install or sign-in |
| 1 | Documentation or maintainer claim | Only a documentation date | Notable unresolved concern | Marginal | Keys, dataset or service |
| 0 | None, or contrary evidence | None | Serious concern | None | Heavy infrastructure |

Maintenance also counts issue response, measured on 2026-12-23 over issues opened from 2026-09-23 to 2026-12-09 [TK-179]: **one point off when fewer than 10% were closed and fewer than 30% got any reply**, with at least 20 issues. Replies can come from bots, and closing can be automatic, so a high rate earns nothing extra. Hosted services without a public repository were not measurable. Figures are in [rejected-candidates.md](rejected-candidates.md#issue-response). Stars only decided which tied entries made the cut; order among equal scores is not a ranking.

## 1. PubMed

- **Link:** https://claude.com/marketplace/plugins/pubmed-connector
- **Publisher:** Anthropic [TK-36]
- **License:** Official provider status (Anthropic)
- **Last activity:** 2026-09-22 (plugin v1.0.0) [TK-37]
- **Goal served:** Output quality (biomedical grounding)
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Searches PubMed citations and PubMed Central full text, and resolves citations [TK-36].
- **Setup and access:** Turn on; no sign-in [TK-36]. Read-only tools over public literature.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10] |
| Maintenance | 2 | Dated release within six months |
| Trust | 3 | Run by Anthropic, no account, read-only public data |
| Fit | 2 | Strong grounding, biomedical topics only |
| Overhead | 3 | No sign-in or key; Only tool names and server instructions load at start; full definitions are deferred [TK-04] |
| **Total** | **11/15** | |

- **Main limitation:** Full text only where PubMed Central has it [TK-36].
- **Evidence label:** Official listing only
- **Sources:** [TK-36] [TK-37] [TK-10] [TK-09] [TK-04]

## 2. Context7

- **Link:** https://claude.com/marketplace/plugins/context7-connector
- **Publisher:** Upstash / Context7 [TK-38]
- **License:** Official provider status; server package MIT [TK-76]
- **Last activity:** 2026-12-22 (package 4.9.19) [TK-76]
- **Goal served:** Output quality (code)
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Fetches current, version-specific library documentation and code examples, so Claude does not rely on outdated API knowledge [TK-38].
- **Setup and access:** Connect and sign in [TK-38]. Two read tools. Your library queries go to Context7.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10]; accuracy claims are the maintainer's |
| Maintenance | 3 | Release on 2026-12-22; 53 since 2026-06-22 [TK-76] |
| Trust | 2 | ContextCrush injection flaw was fixed 2026-02-23, but anyone can still register a library [TK-77] |
| Fit | 3 | Targets a common coding error directly |
| Overhead | 2 | One sign-in; two tools, deferred definitions [TK-04] |
| **Total** | **11/15** | |

- **Main limitation:** Returned text is third-party content: keep approval on for shell commands and deletions, as Context7 itself advises [TK-77]. It disputes the affected-version wording of CVE-2026-75130 [TK-77].
- **Evidence label:** Maintainer claim; disclosed and fixed vulnerability
- **What users say:** most Hacker News comments are favorable, mainly for current or less common libraries. One saw only a small drop in invented code [COM-17] (Community exception, Low).
- **Sources:** [TK-38] [TK-76] [TK-77] [TK-10] [TK-09] [TK-04] [COM-17]

## 3. Parallel Search

- **Link:** https://claude.com/marketplace/plugins/parallel-search
- **Publisher:** Parallel Web Systems [TK-39]
- **License:** Official provider status
- **Last activity:** 2026-12-09 (plugin v0.13.2) [TK-40]
- **Goal served:** Output quality (research and fact-checking)
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Web search, page fetch and cited research reports, plus web monitoring [TK-39].
- **Setup and access:** Search and fetch work without an account, within limits; research and monitoring need sign-in and are billed after included usage [TK-39]. Queries go to Parallel.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10] |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 2 | Identified vendor; search text leaves Claude; web content is untrusted |
| Fit | 2 | Helps sourcing; overlaps with Claude's own web search |
| Overhead | 3 | No sign-in for basic use; Only tool names and server instructions load at start; full definitions are deferred [TK-04] |
| **Total** | **11/15** | |

- **Main limitation:** Paid features and scheduled monitors can run up charges [TK-39].
- **Evidence label:** Maintainer claim
- **Sources:** [TK-39] [TK-40] [TK-10] [TK-09] [TK-04]

## 4. GitHub

- **Link:** https://github.com/github/github-mcp-server
- **Publisher:** GitHub [TK-78]
- **License:** MIT; official provider status [TK-78]
- **Last activity:** 2026-12-22 (last push) [TK-01]
- **Goal served:** Workflow efficiency
- **Works with:** Claude Code plugin [TK-41]; Claude Desktop per the repository guide [TK-78]
- **What it does:** Works with repositories, issues, pull requests, Actions runs and security alerts [TK-41].
- **Setup and access:** `/plugin install github@claude-plugins-official`, then authorize. Token scopes suggested: `repo`, `read:packages`, `read:org`. Use `--read-only` and a short `--toolsets` list; GitHub says fewer tools improve tool choice and cut context [TK-78].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Official documentation; no measured benefit |
| Maintenance | 2 | Pushed 2026-12-22 [TK-01]; no dated release seen |
| Trust | 2 | First-party, but the `repo` scope is broad and it had advisories in June and July 2026 [TK-79] |
| Fit | 3 | Removes copy-paste between GitHub and Claude |
| Overhead | 2 | One authorization; many tools, deferred by default [TK-04] |
| **Total** | **10/15** | |

- **Main limitation:** Anthropic notes the `gh` command line uses less context than an MCP server [TK-02]. The separate chat integration only reads file names and contents, not issues or PRs [TK-15].
- **Evidence label:** Maintainer claim; published advisories
- **Sources:** [TK-78] [TK-79] [TK-41] [TK-01] [TK-02] [TK-15] [TK-04]

## 5. Hugging Face

- **Link:** https://claude.com/marketplace/plugins/hugging-face
- **Publisher:** Hugging Face [TK-42]
- **License:** Official provider status; related skills repository Apache-2.0 [TK-01]
- **Last activity:** 2026-12-17 (skills plugin v1.0.46) [TK-43]
- **Goal served:** Output quality (AI research); general use
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Searches models, datasets, papers, Spaces and Hub documentation [TK-42].
- **Setup and access:** Connect and sign in [TK-42]. The listing also includes image-generation Space tools; turn off those you do not need.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10] |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 2 | Identified vendor; Spaces run third-party apps |
| Fit | 2 | Useful for AI research, narrow otherwise |
| Overhead | 2 | One sign-in; Only tool names and server instructions load at start; full definitions are deferred [TK-04] |
| **Total** | **10/15** | |

- **Main limitation:** Model and dataset cards are user-written and unverified (inference).
- **Evidence label:** Official listing only
- **Sources:** [TK-42] [TK-43] [TK-10] [TK-09] [TK-01] [TK-04]

## 6. Exa

- **Link:** https://claude.com/marketplace/plugins/exa-connector
- **Publisher:** Exa [TK-44]
- **License:** Official provider status; server MIT [TK-81]
- **Last activity:** 2026-12-19 (plugin v3.7.0) [TK-45]
- **Goal served:** Output quality (web and code search)
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Web search and page reading, with code-example search [TK-44].
- **Setup and access:** Connect; the listing requires sign-in [TK-44], while the hosted server also allows anonymous use with rate limits [TK-81]. Queries go to Exa.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10]; "less text in context" is an unmeasured maintainer claim [TK-81] |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 2 | Identified vendor; the page does not describe data handling [TK-81] |
| Fit | 2 | Helps sourcing; overlaps with built-in search and Parallel |
| Overhead | 2 | One sign-in; Only tool names and server instructions load at start; full definitions are deferred [TK-04] |
| **Total** | **10/15** | |

- **Main limitation:** Pick Exa or Parallel, not both. Avoid putting the API key in the URL, which the server allows [TK-81] (inference).
- **Evidence label:** Maintainer claim
- **Sources:** [TK-44] [TK-45] [TK-81] [TK-10] [TK-09] [TK-04]

## 7. Notion

- **Link:** https://claude.com/marketplace/plugins/notion-connector
- **Publisher:** Notion [TK-46]
- **License:** Official provider status; Claude Code plugin MIT [TK-01]
- **Last activity:** 2026-12-17 (plugin v0.1.1) [TK-47]
- **Goal served:** General use; workflow efficiency
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Searches your workspace and creates or updates pages, databases and comments [TK-46].
- **Setup and access:** Connect and sign in [TK-46]. Can read and write your workspace: keep approval on for write tools.

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10] |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 2 | Identified vendor; read and write access to workspace content |
| Fit | 2 | High value only if you already use Notion |
| Overhead | 2 | One sign-in; Only tool names and server instructions load at start; full definitions are deferred [TK-04] |
| **Total** | **10/15** | |

- **Main limitation:** Shared pages can carry injected instructions (inference); Anthropic warns of this risk for third-party connectors generally [TK-10].
- **Evidence label:** Official listing only
- **Sources:** [TK-46] [TK-47] [TK-10] [TK-09] [TK-01] [TK-04]

## 8. Sentry

- **Link:** https://claude.com/marketplace/plugins/sentry-connector
- **Publisher:** Sentry [TK-48]
- **License:** Official provider status
- **Last activity:** 2026-12-15 (plugin v1.4.8) [TK-49]
- **Goal served:** Auditing (production errors); workflow efficiency
- **Works with:** All Claude apps and Claude Code [TK-09]
- **What it does:** Finds and explains application errors and traces, and can trigger root-cause analysis [TK-48].
- **Setup and access:** Connect and sign in [TK-48]. Listed scopes include write access to projects, teams and events; limit exposed tools with `--disable-skills` [TK-80].

| Criterion | Score | Why |
|---|---|---|
| Evidence | 1 | Anthropic functionally tests Verified connectors, but publishes no measured benefit [TK-10] |
| Maintenance | 3 | Dated release within 30 days |
| Trust | 2 | Identified vendor; no read-only mode described [TK-80] |
| Fit | 2 | Direct debugging value, for software teams on Sentry only |
| Overhead | 2 | One sign-in; Only tool names and server instructions load at start; full definitions are deferred [TK-04] |
| **Total** | **10/15** | |

- **Main limitation:** Per-second rate limits: run calls one at a time [TK-80].
- **Evidence label:** Official listing only
- **Sources:** [TK-48] [TK-49] [TK-80] [TK-10] [TK-09] [TK-04]

## Perplexity for Claude

There are two official routes and several unofficial ones. Only you can add a connector, because it needs your sign-in.

| Route | What Claude gets | What it costs | Score |
|---|---|---|---|
| **Perplexity API server** (official) | `perplexity_search`, `_ask`, `_reason`, `_research` [TK-126] | Standard API prices per call. Signing in needs an admin of a Perplexity API organization. The page does not say a Pro plan covers it [TK-126] | 1/3/2/2/1 = 9 |
| **Perplexity Computer server** (official) | Hands a whole task to Perplexity's agent, which can browse and use your connected services [TK-127] | Your Perplexity account's credits. No API key; the page names no required plan [TK-127] | 1/1/2/2/2 = 8 |
| Unofficial servers using browser cookies | Your logged-in session | No API fee, but see below | Fail |

**Add the API server** (best for search and cited answers)
- Claude app: Customize > Connectors > Add custom connector. Name it Perplexity, enter `https://api.perplexity.ai/mcp`, and sign in.
- Claude Code: `claude mcp add --transport http perplexity https://api.perplexity.ai/mcp`, then `/mcp` to sign in [TK-126].
- Prefer `perplexity_search` for simple lookups and keep `perplexity_research` for large questions (inference from cost).

**Add the Computer server** (no API account)
- The same steps with `https://www.perplexity.ai/rest/computer/mcp` [TK-127].
- It can act in your connected services. Read each approval. It is not a cheap search tool.

**Avoid the "no plan needed" repositories.** They copy login cookies from your browser and act as you.
- `mishamyrt/perplexity-web-api-mcp` works with free accounts but is archived [TK-129] [TK-01].
- `perplexity-subscription-mcp` is an alpha last released on 2026-03-12 [TK-130].
- Perplexity's current terms, updated 2026-01-23, already bar bots and other automated tools from accessing or collecting data from the service [TK-155]. The version effective 2027-01-01 bars automation that gets around usage limits and allows suspension [TK-131]. Both were read on Spanish-language pages, because the English page would not load. Anyone holding those cookies can also use your account (inference).

**Free alternative:** Claude's own web search, or [Parallel Search](#3-parallel-search), which needs no account for basic use.

