# Niji 8 (`--niji 8`)
Last verified: 2026-12-22

Shared practices are in [overview.md](overview.md).

## Model purpose
Anime and illustration model, launched November 24, 2026. Midjourney calls it the fastest and most coherent Niji model so far. [MJ-01] Its own post stresses spatial reasoning, simple multi-panel comic pages, and Niji 7's look with Niji 6's variety. [MJ-13]

## Context window
Not applicable as a token window. No Niji 8 prompt limit was found: Not officially documented as of 2026-12-22.

## Reasoning or effort controls
LLM reasoning controls: Not applicable. The nearest control is HD mode, which the launch post recommends trying. [MJ-13]

## Parameters (supported / unsupported)
- `--niji 8` in Discord, or "Niji 8" in the web Version menu. [MJ-13]
- `--iw` 0-2, default 1 (narrower than the 0-3 of V8.X and V9). [MJ-19]
- Style references, moodboards and HD work. [MJ-01] Personalization has a Niji 8 Global Profile. [MJ-20]
- `--cref` is replaced by Niji 8's own editing model. [MJ-01]
- The Version table lists Niji 8 as a row under V8.1/V8.2, not as a column. [MJ-01] Support for other parameters is not separately documented there, nor on the Stylize, Chaos, Weird, Raw, Seeds and Tile pages. [MJ-25] [MJ-26] [MJ-27] [MJ-28] [MJ-29] [MJ-32]
- Multi-prompts (`::`): the support list ends at Niji 6. [MJ-31]

## Output-format control
Structured output: Not applicable. For comics, ask for the panels in words. [MJ-13]

## Tool use
Not applicable. Editing accepts one or two images. [MJ-13]

## Practices
### 1. Choose prompt length by how much variety you want
- **Practice:** Write a few words to explore. Add details to fix a specific character or scene.
- **Applies to:** Niji 8; web and Discord
- **Why it works:** Short prompts vary widely; long prompts are read as stated intent and vary less. Unstated traits, such as eye colour, may change between images. [MJ-13]
- **Example:** Before: `girl`, when you need one fixed character / After: `anime illustration of a girl with a short copper braid, green eyes and a patched navy jacket, sitting on a rooftop`
- **Evidence:** [MJ-13], [MJ-01], T1, High

### 2. State spatial relationships directly
- **Practice:** Say who is where and what lies behind them.
- **Applies to:** Niji 8
- **Why it works:** Spatial relationships and prompt following were improved. [MJ-01]
- **Example:** Before: `boy, bicycle, cat, shop` / After: `anime screenshot, a boy repairs a bicycle in the foreground, a cat watches from the shop step behind him`
- **Evidence:** [MJ-01], [MJ-13], T1, High

### 3. Name the anime format
- **Practice:** Open with the format you want, such as illustration, screenshot, manga panel or character reference sheet.
- **Applies to:** Niji 8
- **Why it works:** The official examples use these as style cues; [MJ-13] naming the format narrows the look (inference).
- **Example:** Before: `samurai in rain` / After: `manga panel of a samurai in heavy rain, low angle, black ink`
- **Evidence:** [MJ-13], T1, Medium (shown by example, not stated as a rule)

### 4. Use two images to keep a character consistent
- **Practice:** In Edit, attach the character as image 1 and the scene as image 2. Say what to take from each.
- **Applies to:** Niji 8 editing
- **Why it works:** One image works, but two give more control. [MJ-01]
- **Example:** Before: one image plus `put her in a cafe` / After: `Seat the character from image 1 at the window table in image 2, facing left`
- **Evidence:** [MJ-01], [MJ-13], T1, High

### 5. Edit from clean source images
- **Practice:** Use sharp inputs; avoid blurry or pixelated ones.
- **Applies to:** Niji 8 editing
- **Why it works:** Output quality depends on input quality. [MJ-13]
- **Example:** Before: a compressed thumbnail / After: the original HD generation
- **Evidence:** [MJ-13], T1, High

## Known failure modes
Leaving a trait out can change it from image to image. [MJ-13] No list of unsupported parameters was found.

## Changes from the previous version
Compared with Niji 7: more variety from the same words, where Niji 7 tended to repeat one character; its own editing model; improved style references and moodboards; better prompt following and spatial handling. [MJ-13]
