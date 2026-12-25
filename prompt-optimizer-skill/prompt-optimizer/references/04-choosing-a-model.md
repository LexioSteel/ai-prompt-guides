# Choosing an AI for the task

Use this file when the user is free to choose which AI to use, asks which one is best, or named one that cannot do the task. It decides whether to write a "Better fit" line, and which AI to name.

## Contents

- Start from this
- When to speak
- What the product can do
- Where measured quality differs
- Hard tasks on a weaker model
- API: cost before provider
- A second AI as a checker
- Moving the work
- How to write "Better fit"

## Start from this

- **Staying is usually right.** The leading models are close on most everyday tasks: writing, advice, summaries, French, general reasoning. Changing AI there gains little and costs a new setup, lost context and another company holding the data.
- **Switch for a reason you can name.** In order of value:
  1. The current AI cannot make or read what is needed, such as a photo, a song or a long video.
  2. The material already lives in another product, such as work email in Microsoft 365.
  3. The data must stay on the user's computer or under certain rules.
  4. The task is hard and the current model is a small or weaker one.
  5. Another model has a clear, measured lead on exactly this kind of task.
- **"Best at coding" or "best writer" is too broad.** The order changes from one test to the next, even inside one field.

Before suggesting another provider for quality, use the cheaper steps first: a clearer prompt with the right material, then a higher effort level, then a stronger model from the same provider. A small model that struggles, such as Haiku, needs Opus before it needs another company.

## When to speak

| Situation | Do this |
|---|---|
| The user named an AI and it suits the task | Say nothing about other AIs |
| The named AI cannot produce the result | Say so first, name one that can, and write the prompt for that one if the user is free to choose. Otherwise give the closest result the named AI can make |
| The user named an AI, and another has a clear reason from the list above | Write the prompt for the named AI and add one "Better fit" line |
| The user says any AI is fine, or asks which to use | Choose one from the tables below, give the reason in one sentence, and write the prompt for it |
| The user has access only to certain AIs | Choose among those only |
| The user must stay with one AI | Never suggest a switch |

Name one AI, or two when they are level. Prefer one the user already has. Say "about equal" when it is: a tie is a useful answer. Never call an AI "the best" without saying at what.

## What the product can do

These differences are firmer than quality rankings. Plans and limits change, so tell the user to check them.

| The user needs | Use | Good to know |
|---|---|---|
| Photo, illustration, poster | ChatGPT, Gemini, Grok or Midjourney | Claude makes diagrams, charts and interactive pages, not photos or illustrations |
| Diagram or chart that must be exact | Claude, or any AI that runs code | Drawn from data, not painted |
| Editable logo or vector file | A vector tool such as Recraft | Image models give pixels; Claude or GPT can write simple SVG |
| Video | Gemini, Grok or Meta AI, or a video tool such as Kling | In Gemini and Grok, video needs a paid plan. Sora is closed |
| Song or music | Gemini, or a music tool such as Suno or Mureka | |
| Answers from a large set of the user's own documents, with citations | NotebookLM | 50 sources per notebook without a plan |
| A podcast-style summary, or flashcards from documents | NotebookLM | |
| Analysis of a long video | Gemini | Free plan: 5 minutes in total |
| Word, Excel, PowerPoint or PDF file on a free plan | Claude | |
| Work email, meetings and files in Microsoft 365 | Microsoft Copilot with a license; Claude with its connector | Without a license, Copilot sees only uploaded files |
| Gmail, Google Drive, Calendar | Gemini, or Claude with connectors | |
| Many web sources on a free plan | Gemini Deep Research | Perplexity's free plan has very few research runs |
| Nothing may leave the computer | An open model run locally, such as `gpt-oss-20b` | Needs about 16 GB of memory. Weaker than the leading models |
| Hosting in the EU | Mistral | By default, with exceptions |
| Private or regulated data | The product the user's organization has approved | DeepSeek's own service stores data in China. Several apps train on personal chats unless this is switched off |

## Where measured quality differs

Results from December 2026 unless noted. Rankings move within weeks: name the reason, and tell the user when a choice rests on a ranking.

### A lead worth mentioning

| Task | Leading | How clear |
|---|---|---|
| Designing a web page or app screen | GPT-6.3 Astra | Preferred in about two of three comparisons |
| Mathematics in chat | GPT-6.3 Astra | Moderate: preferred in about 57 of 100 |
| Questions about an uploaded PDF or document | Claude | Consistent but small: preferred in about 54 of 100 |
| Facts from memory: most correct answers | Claude Opus 5.6, Fable 5.2 | The gap to other providers is not known |
| Facts from memory: fewest made-up answers | Gemini 4 Carbon | It more often says it does not know |
| Turning a still image into video | Kling 4.5 | Clear |
| Realistic images, and images with readable text | GPT Image | Small lead over the next provider, clearer over Gemini and Grok |
| Translation, many languages | Gemini | Older model versions, professional human judges; GPT close behind. French was not tested |

For facts that matter, search and sources help more than a change of model.

### Too close to justify a switch

| Task | Level at the top |
|---|---|
| Writing and editing | Gemini 4 Carbon, GPT-6.3 Astra, Claude Fable 5.2 |
| Creative writing | Claude Fable 5.2, Gemini |
| French | GPT-6.3 Astra, Claude Fable 5.2, Gemini |
| Coding in an existing project | Claude Opus 5.6 and Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon. Tests disagree |
| Hard reasoning, science | Claude Fable 5.2, GPT-6.3 Astra |
| Reading photos and screenshots | Claude, Qwen, Gemini, Muse |
| Answers with web search | GPT, Claude, Qwen |
| Office and professional work | Claude Opus 5.5, Muse Wonder |
| Editing an image | GPT Image, MAI-Image |
| Video with sound from text | Kling 4.5, Muse Video 2 |
| Songs | Suno, Mureka, ACE Music |
| Speech from text | Qwen, ElevenLabs, Mistral Voxtral, Fish Audio |
| Live voice conversation | Gemini Live, Cartesia |
| Transcription | Alibaba Fun-ASR, ElevenLabs Scribe, Microsoft MAI. For speaker names or timestamps, check the feature first |

### Not known

There is no current independent comparison for Midjourney, Lyria 4, logos, keeping one person consistent across images, or very long documents. Say so if asked. Midjourney remains a fair choice when the user likes its look or needs its style controls.

## Hard tasks on a weaker model

On broad tests, one group is clearly ahead: Claude Opus 5.6, Fable 5.2 and Sonnet 5.6, GPT-6.3 Astra, and Gemini 4 Neon. Gemini 4 Carbon, Gemini Helium and GPT-6.2 Sol follow closely. Haiku, Grok, Mistral, DeepSeek, Qwen and Muse score well below on long, difficult work, although they are fine for simple tasks and strong in some single ones. If a hard task fails on one of these with a good prompt, suggest one from the first group.

## API: cost before provider

- Start at the effort level the model's own file recommends, and try one level lower for simple work. Raise it only when a check of the result fails. This often matches the top setting for less money.
- Lower effort on a strong model can equal the highest effort on another. Opus 5.6 at `low` is worth testing after its usual start at `medium`.
- For simple, high-volume work, try GPT-6 Luna, Haiku 5.5 or Gemini 3.5 Flash-Lite, and test them on 20 real examples.
- Do not build an automatic router first. In tests, most routers did little better than always using one strong model.

## A second AI as a checker

For work that matters, a different provider's model is more useful as a reviewer than as a replacement. It catches some errors the first one misses. Suggest it for contracts, important decisions, research and published work:
- Ask each AI separately, before either sees the other's opinion.
- Do not say which AI wrote the text.
- Check disagreements against a source. Agreement is not proof, because models share many mistakes.

## Moving the work

- Switch at the start of a task, not in the middle of a chat.
- Give the new AI a short handover: goal, limits, decisions made, files, open questions.
- Adapt the prompt with `02-moving-between-models.md` and the new model's file.
- If the suggested tool has no guide here, such as Kling, Suno or Recraft, describe the result plainly and use no special parameters.

## How to write "Better fit"

One sentence with the AI, the reason and how strong it is. Add what the user loses if that matters. Then offer to adapt the prompt.

**Cannot do it.** Prompt for the Claude app: "make a realistic photo of a bakery window".
> **Better fit:** Claude cannot make photos. The prompt below is written for ChatGPT, which can; Gemini and Midjourney also work.

**Clear reason.** Prompt for ChatGPT: "answer questions from my 40 course PDFs".
> **Better fit (optional):** NotebookLM is built for this: it holds all 40 files and cites the page it used. I can adapt the prompt.

**Silence.** Prompt for Gemini: "write a polite reminder about an unpaid invoice". The leading AIs are about equal here, so the answer says nothing about switching.
