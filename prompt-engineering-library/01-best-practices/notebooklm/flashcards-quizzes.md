# Gemini Notebook: Flashcards and Quizzes

Last verified: 2026-12-22

## Model purpose
Creates study cards and test questions from your sources [NLM-09].

## Context window
Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable.

## Parameters (supported / unsupported)
- **Supported:** quantity (fewer, standard, more), difficulty (easy, medium, hard) and a prompt [NLM-09].
- **Exact number of items:** Not officially documented as of 2026-12-22.
- **API:** Not officially documented in the API pages opened.

## Output-format control
Flashcards export as CSV. The page mentions no quiz export [NLM-09].

## Tool use
Not applicable.

## Practices

### 1. Give an outline plus audience, style and focus
- **Practice:** List the topics to cover, then say who is studying and what kind of question you want.
- **Applies to:** Flashcards and Quizzes; app
- **Why it works:** Google names a high-level outline, audience, style and focus as useful prompt content.
- **Example:**
  - Before: `Quiz me on biology.`
  - After: `For first-year students. Cover: 1) membrane transport, 2) enzyme regulation, 3) the cell cycle. Ask applied scenarios, not definitions.`
- **Evidence:** [NLM-09]; T1; High

### 2. Follow up on missed cards
- **Practice:** Mark cards "Got it" or "Missed it", rerun the missed ones, then generate a new set on those topics.
- **Applies to:** Flashcards; web and mobile
- **Why it works:** Progress is saved and missed cards can be rerun. The new targeted set is an inference.
- **Example:**
  - Before: Regenerate the same full deck.
  - After: `Only osmosis and active transport. Contrast the two in every card.`
- **Evidence:** [NLM-24]; T1; High for the feature

## Known failure modes
None specific documented on the page. General accuracy warnings apply [NLM-17].

## Changes from the previous version
March 2026 added saved progress, shuffle, rerunning missed cards and deleting single items [NLM-24].
