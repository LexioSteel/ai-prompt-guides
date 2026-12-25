# Prompt engineering library

Reference files for writing prompts across AI systems, and for getting more out of Claude. Claims point to a source in [sources.csv](sources.csv), 657 in total.

## Where to start

| You want to | Open |
|---|---|
| Write a good prompt for any model | [Universal principles](01-best-practices/00-universal-principles.md), which has a template to copy |
| Move a prompt from one AI to another | [Cross-model matrix](01-best-practices/02-cross-model-matrix.md) |
| Decide which AI suits a task | [Choosing a model](01-best-practices/03-choosing-a-model.md) |
| Prompt a specific model | The provider's overview below, then the model file |
| Know what research supports | [Research evidence](01-best-practices/01-research-evidence.md) |
| Find a skill or connector for a task | [Skills and connectors by task](02-claude-toolkit/skills-and-connectors-by-task.md) |
| Improve how you use Claude | [Top picks by goal](02-claude-toolkit/00-top-picks-by-goal.md) |

## Providers

- **[Alibaba Qwen: overview](01-best-practices/alibaba-qwen/overview.md)**
- **[Anthropic Claude: overview and provider-wide practices](01-best-practices/anthropic-claude/overview.md)**: [Claude Fable 5.1](01-best-practices/anthropic-claude/fable-5-1.md), [Claude Fable 5.2](01-best-practices/anthropic-claude/fable-5-2.md), [Claude Fable 5](01-best-practices/anthropic-claude/fable-5.md), [Claude Haiku 5.5](01-best-practices/anthropic-claude/haiku-5-5.md), [Claude Opus 4.8](01-best-practices/anthropic-claude/opus-4-8.md), [Claude Opus 5.5](01-best-practices/anthropic-claude/opus-5-5.md), [Claude Opus 5.6](01-best-practices/anthropic-claude/opus-5-6.md), [Claude Opus 5](01-best-practices/anthropic-claude/opus-5.md), [Claude Sonnet 5.5](01-best-practices/anthropic-claude/sonnet-5-5.md), [Claude Sonnet 5.6](01-best-practices/anthropic-claude/sonnet-5-6.md), [Claude Sonnet 5](01-best-practices/anthropic-claude/sonnet-5.md)
- **[DeepSeek: overview](01-best-practices/deepseek/overview.md)**
- **[Google Gemini: overview](01-best-practices/google-gemini/overview.md)**: [Gemini Deep Research agents](01-best-practices/google-gemini/deep-research.md), [Gemini 3 Flash](01-best-practices/google-gemini/gemini-3-flash.md), [Gemini 3.5 Flash-Lite](01-best-practices/google-gemini/gemini-3.5-flash-lite.md), [Gemini 3.6 Flash](01-best-practices/google-gemini/gemini-3.6-flash.md), [Gemini 3.8 Flash](01-best-practices/google-gemini/gemini-3.8-flash.md), [Gemini 3.8 text-to-speech models](01-best-practices/google-gemini/gemini-3.8-tts.md), [Gemini 4 Carbon](01-best-practices/google-gemini/gemini-4-carbon.md), [Gemini 4 Hydrogen](01-best-practices/google-gemini/gemini-4-hydrogen.md), [Gemini 4 Live Translate](01-best-practices/google-gemini/gemini-4-live-translate.md), [Gemini 4 Neon](01-best-practices/google-gemini/gemini-4-neon.md), [Gemini Decision 2](01-best-practices/google-gemini/gemini-decision-2.md), [Gemini Helium](01-best-practices/google-gemini/gemini-helium.md), [Gemini Live 1](01-best-practices/google-gemini/gemini-live-1.md), [Gemini Live Duplex 1](01-best-practices/google-gemini/gemini-live-duplex-1.md), [Gemini Omni Flash (video)](01-best-practices/google-gemini/gemini-omni-flash.md), [Gemini Robotics ER 2](01-best-practices/google-gemini/gemini-robotics-er-2.md), [Gemini Transcribe 1](01-best-practices/google-gemini/gemini-transcribe-1.md), [Genie 4 (interactive worlds)](01-best-practices/google-gemini/genie-4.md), [Lyria music models](01-best-practices/google-gemini/lyria.md), [Nano Banana image models](01-best-practices/google-gemini/nano-banana.md)
- **[Meta: Llama and Muse overview](01-best-practices/meta-llama/overview.md)**
- **[Microsoft Copilot: overview](01-best-practices/microsoft-copilot/overview.md)**
- **[Midjourney: overview and shared practices](01-best-practices/midjourney/overview.md)**: [Midjourney Edit Model (`--edit`)](01-best-practices/midjourney/edit-model.md), [Niji 7 (`--niji 7`)](01-best-practices/midjourney/niji-7.md), [Niji 8 (`--niji 8`)](01-best-practices/midjourney/niji-8.md), [Midjourney V7 (`--v 7`)](01-best-practices/midjourney/v7.md), [Midjourney V8.2 (`--v 8.2`), also covering V8.1 (`--v 8.1`)](01-best-practices/midjourney/v8.2.md), [Midjourney V9 (`--v 9`)](01-best-practices/midjourney/v9.md), [Midjourney Video (`--video`)](01-best-practices/midjourney/video.md)
- **[Mistral: overview](01-best-practices/mistral/overview.md)**
- **[Gemini Notebook (formerly NotebookLM): overview](01-best-practices/notebooklm/overview.md)**: [Audio Overviews](01-best-practices/notebooklm/audio-overviews.md), [Chat](01-best-practices/notebooklm/chat.md), [Flashcards and Quizzes](01-best-practices/notebooklm/flashcards-quizzes.md), [Infographics](01-best-practices/notebooklm/infographics.md), [Fast Research and Deep Research](01-best-practices/notebooklm/research.md), [Sites](01-best-practices/notebooklm/sites.md), [Slide Decks](01-best-practices/notebooklm/slide-decks.md), [Video Overviews](01-best-practices/notebooklm/video-overviews.md)
- **[OpenAI GPT: overview](01-best-practices/openai-gpt/overview.md)**: [GPT-4.1 (`gpt-4.1`, `gpt-4.1-mini`)](01-best-practices/openai-gpt/gpt-4.1.md), [GPT-5.1 (`gpt-5.1`)](01-best-practices/openai-gpt/gpt-5.1.md), [GPT-5.2 (`gpt-5.2`, `gpt-5.2-pro`)](01-best-practices/openai-gpt/gpt-5.2.md), [GPT-5.3-Codex (`gpt-5.3-codex`)](01-best-practices/openai-gpt/gpt-5.3-codex.md), [GPT-5.4 mini (`gpt-5.4-mini`)](01-best-practices/openai-gpt/gpt-5.4-mini.md), [GPT-5.4 nano (`gpt-5.4-nano`)](01-best-practices/openai-gpt/gpt-5.4-nano.md), [GPT-5.4 (`gpt-5.4`, `gpt-5.4-pro`)](01-best-practices/openai-gpt/gpt-5.4.md), [GPT-5.5 (`gpt-5.5`)](01-best-practices/openai-gpt/gpt-5.5.md), [GPT-5.6 family (`gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`)](01-best-practices/openai-gpt/gpt-5.6.md), [GPT-6 Astra (`gpt-6-astra`)](01-best-practices/openai-gpt/gpt-6-astra.md), [GPT-6.2 Astra (`gpt-6.2-astra`)](01-best-practices/openai-gpt/gpt-6.2-astra.md), [GPT-6.2 Sol (`gpt-6.2-sol`)](01-best-practices/openai-gpt/gpt-6.2-sol.md), [GPT-6.3 Astra (`gpt-6.3-astra`)](01-best-practices/openai-gpt/gpt-6.3-astra.md), [GPT Image 2.6 (`gpt-image-2.6-sunburst`, `gpt-image-2.6-flare`)](01-best-practices/openai-gpt/gpt-image-2.6.md), [GPT-Live (`gpt-live-1.2`, `gpt-live-1.1`)](01-best-practices/openai-gpt/gpt-live.md), [gpt-oss (`gpt-oss-120b`, `gpt-oss-20b`)](01-best-practices/openai-gpt/gpt-oss.md), [GPT-Realtime 2.1 (`gpt-realtime-2.1`, `gpt-realtime-2.1-mini`) and 1.5 (`gpt-realtime-1.5`)](01-best-practices/openai-gpt/gpt-realtime-2.1.md), [GPT-Transcribe (`gpt-transcribe`)](01-best-practices/openai-gpt/gpt-transcribe.md)
- **[Perplexity: overview](01-best-practices/perplexity/overview.md)**: [Perplexity Guardian 1 Decider (`guardian-1-decider`)](01-best-practices/perplexity/guardian-1-decider.md), [Perplexity Decider v1.3 (`pplx-decider-v1.3`, `pplx-decider-flash-v1.3`)](01-best-practices/perplexity/pplx-decider-v1.3.md)
- **[xAI Grok: overview](01-best-practices/xai-grok/overview.md)**

## Claude toolkit

[Repositories](02-claude-toolkit/repositories.md), [connectors](02-claude-toolkit/connectors.md), [skills](02-claude-toolkit/skills.md) and [open-source tools](02-claude-toolkit/open-source-tools.md) that passed the same checks: open license or official provider, not archived, active in the last six months, documented, and compatible with Claude. Each was then scored out of 15. Tools that did not make the list are in [rejected candidates](02-claude-toolkit/rejected-candidates.md) with the reason, which is often only a lower score.

## Reading the evidence labels

- **T1** official provider page. **T2** peer-reviewed paper. **T3** preprint. **T4** established institution or firm. **Folder 2 exception**: a tool's own page, used only for what it does, its license and its activity.
- **Community exception** (sources starting with COM): user forums and independent testers, used only where no stronger source answers. Always marked, and always **Low** confidence.
- **High**: official or repeated peer-reviewed. **Medium**: one peer-reviewed paper or T4. **Low**: preprint or community only.
- "(inference)" marks reasoning that the source does not state.
- "High" on an official page means the provider advises it, not that the benefit was measured independently.

## Limits

- NotebookLM is now called Gemini Notebook; the folder keeps the old name. The Meta folder covers Muse models as well as Llama.
- Pages from NotebookLM, Midjourney, Grok and GitHub were read through a summarizing tool. Check a number or setting on the live page if a mistake would be costly.
