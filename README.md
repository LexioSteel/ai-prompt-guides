# Prompt guides for AI models

Practical guides for writing better prompts for Claude, GPT, Gemini, Perplexity, NotebookLM, Midjourney, Grok, Mistral, DeepSeek, Meta, Qwen and Copilot. Checked against the providers' own documentation and updated about once a month.

Last updated: 2026-12-25. See [what changed](CHANGELOG.md).

## Pick what you need

| You want to | Use | How |
|---|---|---|
| Have Claude improve your prompts in any chat | **Optimizer skill** | Download [prompt-optimizer.zip](downloads/prompt-optimizer.zip), don't unzip it, and follow [INSTALL.txt](prompt-optimizer-skill/INSTALL.txt) |
| Set up a Claude project that improves prompts | **Optimizer pack**, 70 short guides | Download [prompt-optimizer-pack.zip](downloads/prompt-optimizer-pack.zip), unzip it, and follow its [README](<prompt-optimizer-pack/for user/README.txt>) or the [illustrated guide](<prompt-optimizer-pack/for user/Illustrated guide.pdf>) |
| Read the full advice with its sources | **Library**, 657 sources | Open [prompt-engineering-library](prompt-engineering-library/README.md) |
| Explore community skills, connectors and tools for Claude | **Experimental report**, unverified | Read [its warnings](experimental-to-test/README.md) first |

The skill and the pack contain the same guides. If you are new to this, start with the skill.

To download from GitHub, open the .zip link and click the download button.

**Example.** You send: "Improve this prompt for the ChatGPT app: write something about our new opening hours." You get back a finished prompt to copy, the settings to use, and a short list of what changed. When a skill or connector would clearly help with the task, the answer also says which one and how to use it. If you can use any AI, write "you choose" and it picks one that suits the task. The optimizer improves your prompt; it does not carry it out.

**Experimental means at your own risk.** The [experimental report](experimental-to-test/README.md) collects popular community finds that were not installed or tested. Some can read your files or use your accounts. Read [the safety page](experimental-to-test/01-read-before-installing.md) before installing any of them. Nothing from it is used in the skill, the pack or the library.

## Getting updates

Copies you uploaded to Claude do not update by themselves. When [CHANGELOG.md](CHANGELOG.md) shows something you use, download the new .zip. For the skill, delete the old one in Claude and upload the new file. For the pack, set up a new project with the new files, as its README explains, or replace every guide listed in the changelog.

## Good to know

- AI models change often. For a setting that matters, check the provider's page as well.
- The guides are independent. They are not made or endorsed by any of the companies named.
- The guides paraphrase official documentation, and the library lists each source. The backchannel and interruption settings in the Gemini Live Duplex 1 guide are quoted from Google's documentation, because they must be used exactly as written.
- Tools in the Claude toolkit were assessed from their documentation and published tests. They were not installed or tested for this library.

## License

You may copy, change and share these guides, including commercially, under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). Credit "AI prompt guides" with a link to this repository, link the license, and say if you made changes. Text quoted from other publishers, and product names, belong to their owners.
