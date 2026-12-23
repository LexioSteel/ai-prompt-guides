# Gemini Notebook: Fast Research and Deep Research

Last verified: 2026-12-22

## Model purpose
Find new sources for a notebook. **Fast Research** returns a list of links with relevance notes, from the web or Drive. **Deep Research** takes a few minutes and returns a report plus cited and uncited sources from the web [NLM-13].

## Context window
Not officially documented as of 2026-12-22. Imported sources follow the normal limits of 500,000 words or 200 MB each [NLM-13].

## Reasoning or effort controls
The only choice is Fast or Deep [NLM-13].

## Parameters (supported / unsupported)
- **Supported:** research query, Web or Drive, Fast or Deep, and which results to import [NLM-13].
- **API:** Not officially documented; the sources API page covers only adding, uploading, retrieving and deleting sources [NLM-31].

## Output-format control
None described [NLM-13]. Shape the output afterward in chat or Studio.

## Tool use
Not applicable: search is built in. Chat can also find and add web sources with Google Search [NLM-19].

## Practices

### 1. Match the mode to the question
- **Practice:** Use Fast Research to collect known kinds of documents. Use Deep Research for an open question that needs synthesis.
- **Applies to:** Source search box; app
- **Why it works:** Deep Research writes a report; Fast Research only lists candidates.
- **Example:**
  - Before (Deep): `WHO air quality guideline PDF`
  - After (Fast): the same query. (Deep): `How have cities measured the health effect of low-emission zones since 2020, and where do results disagree?`
- **Evidence:** [NLM-13] for how each mode works; T1; Medium, because the pairing is an inference

### 2. Phrase Deep Research as a question
- **Practice:** Enter a research question, not keywords. Add scope such as period, region or type of evidence.
- **Applies to:** Deep Research; app; 18+
- **Why it works:** Google's instructions call for a question. Scope reduces off-topic results (inference).
- **Example:**
  - Before: `heat pumps`
  - After: `What do 2022-2026 field studies in cold climates report about heat pump efficiency, and what explains the differences?`
- **Evidence:** [NLM-13] for the question format; T1; Medium for the scope advice

### 3. Review, then import selectively
- **Practice:** Check cited and uncited results, import only what you trust, and do it before leaving.
- **Applies to:** Both modes; app
- **Why it works:** Unimported results are discarded on exit, and imported sources ground later answers.
- **Example:**
  - Before: Import everything and ask: `What is the consensus?`
  - After: Import the six primary studies and ask: `Where do these six studies agree, and which one is the outlier?`
- **Evidence:** [NLM-13]; T1; High

## Known failure modes
- Partial import when usage limits are reached [NLM-13].
- Paywalled pages are not supported, and web pages import text only [NLM-13].
- YouTube videos need captions, and those under 72 hours old may be unavailable [NLM-13].

## Changes from the previous version
In June 2026 Google reported a 78.2% win rate for web research and source discovery against its earlier system [NLM-19].
