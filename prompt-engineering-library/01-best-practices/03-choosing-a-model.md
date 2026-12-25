# Choosing an AI model by task

Last verified: 2026-12-23

Is it worth changing AI for a specific task, and if so, to which? Based on independent rankings, papers and official product pages.

## Short answer

**Usually not for quality, often for features.** The leading models are close on most text tasks. Changing pays when the current AI cannot do the job, when your material lives elsewhere, when it is a small model on a hard task, or when another model has a clear measured lead.

- **One general ability explains much of the difference.** Across 39 benchmarks, a single factor covers about half the variation between models [RES-32] (T4). Real specialties exist, but they are narrow: GPT-5.5 beat Opus 4.8 by 17 points on one software test and trailed it by 6 on another [RES-33] (T4).
- **Picking the best model for each kind of task adds little.** In a test of routing between 13 models, one strong model scored 65.96, the best model per dataset 69.16, and the best automatic router 68.58, at similar cost. A commercial router scored well below the best single model [RES-36] (T3 preprint, Low).
- **Noise and tools can be as large as the gap.** Repeating the same test moved scores by 2.2 to 6.0 points [RES-34] (T3). Changing the surrounding tool moved one coding test by up to 11 points for GPT-5 [RES-35] (T4).
- **Rankings are a shortlist.** Two identical copies of one model scored 17 points apart on a public arena, and one company tested 27 private versions before a launch [RES-41] (T3; several authors work for a competitor).

## Practices

### 1. Improve the prompt and effort before changing provider
- **Practice:** Clarify the prompt, then raise effort, then use a stronger model of the same provider, then consider another provider.
- **Applies to:** All language models, app and API
- **Why it works:** Starting low and raising effort only after a failed check matched or beat a fixed top setting on every model tested [RES-44]. Opus 5.6 at low effort equals Gemini 4 Neon at `xhigh` on one index, for about a fifth of the cost [RES-59] [RES-58].
- **Example:**
  - Before: a vague prompt fails, so you try three other AIs
  - After: name the deliverable and the source, raise effort one level, then compare one other model
- **Evidence:** [RES-44] T3, Low; [RES-58] T4, Medium. The order of steps is editorial

### 2. Change product for what it can do
- **Practice:** Choose by output type first, then by where your material is, then by data rules. Consider quality last.
- **Applies to:** All apps
- **Why it works:** Product limits are fixed, while quality leads are small and move monthly.
- **Example:**
  - Before: `Claude, make a photo of a bakery window.`
  - After: the same description in ChatGPT, Gemini or Midjourney
- **Evidence:** [ANT-82], [GEM-63], [COP-09], T1, High for the features

### 3. Use a second AI as a reviewer
- **Practice:** On important work, ask a different provider's model for an independent review, without showing it the first opinion or who wrote the text.
- **Applies to:** All language models
- **Why it works:** One review by the same model plus one by another found 56.7% of planted errors, against 42.7% for two by the same model [RES-39]. The independence disappears once models see each other's opinion [RES-38], and a label naming the author shifts scores [RES-40].
- **Example:**
  - Before: `Are you sure?` in the same chat
  - After: in another AI, `List the errors in this contract summary. Quote the clause for each.`
- **Evidence:** [RES-39] T3, small single-author study; [RES-38] T3; [RES-40] T2. Low to Medium
- **Limit:** models share errors. When two were both wrong, they gave the same wrong answer 60% of the time on one test set, against 33% by chance [RES-37] (T3)

### 4. Switch between tasks, with a handover
- **Practice:** Change at the start of a task, give a short written handover, and adapt the prompt to the new model.
- **Applies to:** All language models
- **Why it works:** Changing model for the last turn of a chat altered results in about a quarter of pairings, in both directions [RES-42]. Prompts tuned for one model lost about 2 to 11 points on another [RES-43].
- **Example:**
  - Before: paste the whole old chat
  - After: `Goal, limits, decisions made, files, open questions`, then the task
- **Evidence:** [RES-42], [RES-43], T3, Low

## Quality by task

Scores on different boards cannot be compared. "Preferred" is calculated from the score gap with the usual Elo formula (inference). Gemini 4 Argon is retired: Google sends its requests to Gemini 4 Carbon, so read those rows as earlier results for the same line. Arena pages show few margins, so "close" means a small gap, not a proven tie.

| Task | Leaders | Reading | Source |
|---|---|---|---|
| Web pages | GPT-6.3 Astra 1,949; Claude Opus 5.5 1,818 | Lead, preferred about 68% | [RES-48] |
| Math in chat | GPT-6.3 Astra 1,581; Gemini 4 Argon 1,532 | Lead, about 57% | [RES-49] |
| Questions on documents | Claude 1,516 ±7; OpenAI 1,486 ±6 | Lead beyond the margins, about 54%. Exact model names not shown | [RES-50] |
| Facts, most correct | Claude Opus 5.6, Fable 5.2 | First; gap to others not visible | [RES-61] [RES-59] |
| Facts, fewest invented | Gemini 4 Carbon and Argon, 4%; Opus 5.6, 31%; GPT-6.3 Astra, 64% | Lead. The rate counts wrong answers among those not correct, so declining lowers it | [RES-61] [RES-59] [RES-60] |
| Translation, 23 pairs | Gemini 3.1 Pro in the top group for 15 pairs, the best of the general models; GPT-5.5 close on many | Human judges, peer reviewed, older models; no French | [RES-45] T2 |
| Writing | Gemini 4 Carbon 1,540; GPT-6.3 Astra 1,533; Claude Fable 5.2 1,519 | Close | [RES-46] |
| Creative writing | Claude Fable 5.2 1,529; Gemini 4 Argon 1,520 | Close; data from November | [RES-47] |
| French | GPT-6.3 Astra 1,553; Claude Fable 5.2 1,549; Gemini 4 Argon 1,548 | Close | [RES-51] |
| Coding | Opus 5.6, Gemini 4 Neon, Fable 5.2 or GPT-6.3 Astra, depending on the test | Mixed | [RES-54] [RES-59] [RES-70] |
| Hard reasoning, science | Fable 5.2 leads two tests by 5 to 6 points, GPT-6.3 Astra one science test by 5 | Mixed | [RES-60] [RES-59] |
| Images as input | Claude Fable 5 1,309; Qwen3.8 Max 1,295; Gemini 3.7 Flash 1,294; Muse Spark 1,294 | Close; data from November, few current models | [RES-52] |
| Answers with search | Amazon 1,266; Qwen 1,261; GPT-5.6 Sol 1,256; Claude Opus 4.6 1,252 | Close; data from November, few current models | [RES-53] |
| Professional work | Opus 5.5 1,866 ±26; Muse Wonder and Kimi K3.1 Pro 1,857 ±25 | Tie. Opus 5.6 scores lower, 1,769 | [RES-62] |
| Realistic images | GPT-Image-2.5 1,435; Muse Image 2 1,378; Nano Banana 3 1,343 | Lead over other providers | [RES-55] |
| Text in images | GPT-Image-2.5 1,465; MAI-Image-2.7 1,420; Nano Banana 3 1,363 | Lead over other providers | [RES-56] |
| Editing an image | GPT Image first on one board, MAI-Image-2.7 on another | Mixed | [RES-57] [RES-63] |
| Video from text, with sound | Kling 4.5 1,269 ±15; Muse Video 2 1,262 ±13 | Tie | [RES-64] |
| Video from an image | Kling 4.5 1,245 ±15; next 1,186 ±13 | Lead | [RES-65] |
| Songs | Mureka V9.6, ACE Music v1, Suno v6 | Tie | [RES-66] |
| Speech from text | Qwen-Audio 3.1, Eleven v4, Voxtral 3.1, Fish Audio S3 | Tie | [RES-67] |
| Live voice | Gemini Live Duplex 1 1,106; Cartesia 1,104; GPT-Live-1.2 995 | Tie at the top | [RES-68] |
| Transcription, word errors | Fun-Realtime-ASR 1.67%; Scribe v3 1.87%; MAI 1.88%; GPT Transcribe 3.25% | Close at the top | [RES-69] |

**Overall strength** (Intelligence Index, best setting): Opus 5.6 65, Fable 5.2 62, GPT-6.3 Astra 61, Sonnet 5.6 and Gemini 4 Neon 59, Gemini 4 Carbon and Helium 55, GPT-6.2 Sol 54, Muse Wonder 46, Qwen4 Max 39, DeepSeek V4.1 Flash 38, Mistral 5 Flash 37, Haiku 5.5 and Grok 4.7 34 [RES-58]. A second index puts GPT-6.3 Astra first by 1.4 points [RES-70].

## Features that decide

| Need | Finding | Source |
|---|---|---|
| Photos and illustrations | Claude makes none; diagrams and charts yes. ChatGPT, Gemini, Grok and Meta AI do | [ANT-82] [OAI-58] [GEM-63] [XAI-09] [MET-12] |
| Video | Gemini and Grok on paid plans; Meta AI. The Sora app closed on 2026-04-26 | [GEM-63] [XAI-09] [MET-12] [OAI-59] |
| Music | Gemini, all plans | [GEM-63] |
| Editable vector files | Recraft exports SVG | [RES-71] |
| Many own documents | Gemini Notebook: 50 sources free, up to 600 | [NLM-14] |
| Long video | Gemini: 5 minutes free, 1 hour on Pro | [GEM-64] |
| Microsoft 365 data | Copilot with a license; without one, uploaded files only | [COP-09] |
| Free research | Gemini Deep Research on all plans; Perplexity one research run a month | [GEM-63] [PPLX-42] |
| Offline | gpt-oss-20b runs in 16 GB of memory, Apache 2.0 | [OAI-61] |
| Data location | Mistral in the EU by default, with exceptions. DeepSeek's service stores data in China | [MIS-13] [DSK-09] |
| Training on chats | Claude personal plans, ChatGPT and Mistral Vibe: on unless you opt out | [ANT-83] [OAI-60] [MIS-12] |

## Not known

- No current independent comparison was found for Midjourney V9, Lyria 4, logo tools, keeping one person consistent across images, very long documents, or screen control.
- Training defaults for Gemini, Perplexity and Grok were not checked. Whether ChatGPT makes video another way was not found.
- Rankings were read through a summarizing reader. Check the live board before a costly decision.
