# Gemini Notebook: Audio Overviews

Last verified: 2026-12-22

## Model purpose
Turns sources into spoken audio [NLM-04].

| Format | What it is |
|---|---|
| Deep Dive | Two hosts connect topics across sources |
| Brief | One speaker, key takeaways, under two minutes |
| Immersive (beta) | Several speakers with music and sound effects; 18+; rolling out |

[NLM-04] [NLM-20]

## Context window
Not officially documented as of 2026-12-22.

## Reasoning or effort controls
Not applicable.

## Parameters (supported / unsupported)
- **App:** format, language and custom instructions [NLM-04] [NLM-26].
- **API (Preview):** `sourceIds` (optional; all sources if omitted), `episodeFocus` (topics to highlight) and `languageCode`. The page gives no allowed values or limits, and no field for format or length [NLM-30].

## Output-format control
Choose the format to set the shape. For Immersive, you can request accents, tone and mood, or pick a suggested show format [NLM-04].

## Tool use
Not applicable. You can request an overview from chat [NLM-04].

## Practices

### 1. Tell the hosts what to focus on and who is listening
- **Practice:** Name the topics to cover and the listener's level of expertise.
- **Applies to:** Deep Dive and Brief; app. Topic focus also applies to API `episodeFocus`.
- **Why it works:** Google documents both as things these instructions control.
- **Example:**
  - Before: `Make it interesting.`
  - After: `Cover only the methods and limitations sections. The listeners are statisticians, so skip basic definitions.`
- **Evidence:** [NLM-26], [NLM-30]; T1; High

### 2. Direct Immersive audio like a show
- **Practice:** Give the show type, speakers, accents, tone, music and sound effects.
- **Applies to:** Immersive; app
- **Why it works:** These are the elements this format lets you customize.
- **Example:**
  - Before: `Audio about the 1906 earthquake.`
  - After: `A calm radio documentary with a narrator and two eyewitness voices. Low strings under the narration, street sounds between scenes. Follow the timeline in my notes.`
- **Evidence:** [NLM-20], [NLM-04]; T1; High

### 3. Say "immersive" when asking from chat
- **Practice:** Include the word "immersive" in a chat request for this format.
- **Applies to:** Immersive, requested in chat; app
- **Why it works:** Google says the prompt must specify it.
- **Example:**
  - Before: `Make a podcast with sound effects.`
  - After: `Create an immersive audio overview: a market-day Spanish lesson using my vocabulary list.`
- **Evidence:** [NLM-04]; T1; High

### 4. Ask for a critique of your own work
- **Practice:** Upload your draft and ask for constructive criticism instead of a summary.
- **Applies to:** Audio Overviews; app
- **Why it works:** A review task produces feedback you can act on (inference).
- **Example:**
  - Before: `Discuss my essay.`
  - After: `Critique this essay's argument. Spend most of the time on its two weakest points and how to repair them.`
- **Evidence:** [NLM-25]; T1 (2024); Medium

## Known failure modes
- Inaccuracies, voice artifacts and unexpected speaker switches [NLM-04].
- Interactive mode works only with newly generated English Deep Dives [NLM-04].
- Deleting an overview breaks its share link [NLM-04].

## Changes from the previous version
The Immersive format was announced on 2026-12-16; Deep Dive and Brief remain [NLM-20].
