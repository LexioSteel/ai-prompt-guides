# Midjourney: overview and shared practices
Last verified: 2026-12-23

Midjourney makes image and video models. V9 is the default. [MJ-01] LLM ideas such as roles, tool use and schemas do not apply; the working controls are the description, reference images and parameters.

## Current models
The current Version page covers V9 (default), V8.1 and V8.2, V7, Niji 8 and Niji 7 [MJ-01]. No official page lists the version menu itself, rechecked 2026-12-23: the Version, Legacy Features and Discord settings pages do not. [MJ-01] [MJ-06] [MJ-37] V8.0 Alpha is the only version stated to be unusable. [MJ-06] "Listed" below means it appears in the current compatibility table, [MJ-01] so check the Version menu before relying on an older one.

| Model | Select with | Status | File |
|---|---|---|---|
| V9 | `--v 9` | Default since December 9, 2026 [MJ-01] | [v9.md](v9.md) |
| V8.2 | `--v 8.2` | Listed; previous default [MJ-01] | [v8.2.md](v8.2.md) |
| V8.1 | `--v 8.1` | Listed, same column as V8.2; [MJ-01] called legacy [MJ-06] | In [v8.2.md](v8.2.md): documented together |
| V7 | `--v 7` | Listed; [MJ-01] called legacy [MJ-06] | [v7.md](v7.md) |
| Niji 8 | `--niji 8` | Current anime model [MJ-01] | [niji-8.md](niji-8.md) |
| Niji 7 | `--niji 7` | Listed; [MJ-01] called legacy [MJ-06] | [niji-7.md](niji-7.md) |
| Edit Model | `--edit` | Current, used with V8.X and V9 [MJ-08] | [edit-model.md](edit-model.md) |
| Video | `--video` | Current; no version named [MJ-10] | [video.md](video.md) |
| V6.1, V6, Niji 6 and older | `--v #`, `--niji #` | Legacy; current availability not stated, [MJ-06] though other help pages still use V6 or V6.1 in advice and examples [MJ-17] [MJ-33] | None: see Legacy notes |
| V8.0 Alpha | none | Retired July 24, 2026 [MJ-06] | None |

Version strings follow the documented `--v #` pattern. [MJ-01] An optional `--preview` flag was announced for testing unfinished models; its results may change over time. [MJ-12]

## Parameter compatibility by version
Source: [MJ-01] unless marked.

| Feature | V7 | V8.1 / V8.2 | V9 |
|---|---|---|---|
| `--ar` maximum (default 1:1 [MJ-35]) | 14:1 | 14:1 (HD 4:1) | 14:1 (HD 4:1) |
| `--hd` | No | Yes | Yes |
| `--draft` | Yes, 4 images [MJ-06] | Yes, 24 images, web only [MJ-11] [MJ-38] (the Version table says no; settled under Conflicts) | Yes, 24 images, web only [MJ-11] |
| `--thinking` | No | Rerun only | Yes |
| `--q` (default 1 [MJ-06]) | 1, 2, 4 | No | No |
| `--stylize` (0-1000, default 100 [MJ-25]) | Yes | Yes | Yes |
| `--chaos` or `--c` (0-100, default 0 [MJ-26]) | Yes | Yes | Yes |
| `--weird` or `--w` (0-3000, default 0 [MJ-27]) | Yes | Yes | Yes |
| `--exp` | Yes | Yes | Yes |
| `--raw`, `--no` | Yes | Yes | Yes |
| `--seed` (0-4294967295, default random [MJ-29]) | Yes | 99% identical | 99% identical |
| `--tile` | Yes | Yes | Yes, plus `x` and `y` |
| `--sref`, `--sw` (0-1000, default 100 [MJ-17]) | Yes | Yes | Yes |
| `--iw` (0-3, default 1 [MJ-19] [MJ-06]) | Yes | Yes | Yes |
| `--p`, moodboards | Yes | Yes | Yes |
| `--oref`, `--ow` | Yes | No | No |
| Edit Model | No | Yes | Yes (V8.2 Edit Model) |
| Multi-prompts (`::`) | No | No | No |
| Upscaling | V6.1 upscalers | 4K | 4K |
| Pan, Zoom Out | V6.1 | Edit Model | V8.2 Edit Model |
| Relax, Fast | Yes | Yes | Yes |
| `--turbo` | Yes | No | No |
| Matching Niji | `--niji 7` | `--niji 8` | None |

Niji models have no column of their own. For Niji 8, `--iw` is 0-2. [MJ-19] Video accepts only its own short list; see [video.md](video.md).

Older-version reach, from the parameter pages: `--weird` V5 and later, [MJ-27] `--raw` V5.1 and later, [MJ-28] moodboards V6 and later, [MJ-36] `--q` V7 and earlier, [MJ-30] multi-prompts V1 to V6.1 and Niji 4 to 6. [MJ-31] The Stylize, Chaos and Seeds pages do not list versions. The `--exp` range was not verified in this run.

## Shared practices
### 1. Choose exact words and numbers
- **Practice:** Replace vague adjectives with specific ones, and plurals with counts or collective nouns.
- **Applies to:** All image models; web and Discord
- **Why it works:** Loose words leave the choice to the model. [MJ-05]
- **Example:** Before: `big trees and some birds` / After: `towering redwoods, five crows on one branch`
- **Evidence:** [MJ-05], T1, High

### 2. Cover the details that matter
- **Practice:** Check for subject, medium, environment, lighting, colour, mood and composition. Leave out what you are happy to have chosen for you.
- **Applies to:** All image models
- **Why it works:** Short prompts give creative freedom; detailed ones give control. [MJ-05]
- **Example:** Before: `old sailor` / After: `Charcoal portrait of an old sailor, harbour behind, overcast light, muted greys, weary mood, tight crop`
- **Evidence:** [MJ-05], T1, High

### 3. Say what you want; exclude with `--no`
- **Practice:** Describe the wanted scene. Put exclusions after `--no`, separated by commas, never in prose.
- **Applies to:** V7, V8.X, V9
- **Why it works:** Naming an unwanted item in the description can make it appear. [MJ-05] Phrases such as "without any" do not work. [MJ-24] A September 2026 fix made the Alpha site read the whole comma list. [MJ-39]
- **Example:** Before: `a quiet street without cars or people` / After: `a quiet empty street at dawn --no cars, people`
- **Evidence:** [MJ-05], [MJ-24], T1, High

### 4. Read each `--no` word on its own
- **Practice:** Avoid multi-word exclusions that become a different request when split. State the positive alternative instead.
- **Applies to:** All versions with `--no`
- **Why it works:** Moderation reads each word separately, so excluding "modern clothing" also reads as "no clothing" and can trigger a warning. [MJ-24]
- **Example:** Before: `village market --no modern clothing` / After: `village market, everyone in medieval wool tunics and cloaks`
- **Evidence:** [MJ-24], T1, High

### 5. Put parameters last, cleanly spaced
- **Practice:** End with parameters. Leave a space before each `--`, none after it, and add no punctuation inside a parameter. Commas between `--no` items are the documented exception. [MJ-24]
- **Applies to:** All models
- **Why it works:** This is the documented syntax. [MJ-02]
- **Example:** Before: `--ar 16:9, a canyon -- raw.` / After: `a canyon at noon --ar 16:9 --raw`
- **Evidence:** [MJ-02], [MJ-24], T1, High

### 6. Put wanted text in double quotation marks
- **Practice:** Quote short text in `" "` and add "with the words" or "written". Single quotes do not work. If the text is wrong, try `--raw` or lower `--stylize`.
- **Applies to:** V6 and later
- **Why it works:** Double quotes mark text to render. Short phrases in the Latin alphabet work best. [MJ-09] V9 handles longer passages better. [MJ-01]
- **Example:** Before: `bakery sign saying 'Fresh Bread'` / After: `painted wooden bakery sign with the words "Fresh Bread" --raw --s 50`
- **Evidence:** [MJ-09], [MJ-01], T1, High. The page gives no stylize value; 50 is the Discord "Low" preset. [MJ-37]

### 7. Pick the reference type by what should carry over
- **Practice:** Use the table, then write the prompt style that type expects.
- **Applies to:** V7, V8.X, V9 as marked

| Carry over | Use | Prompt should |
|---|---|---|
| Look only: colour, medium, texture, light | `--sref` [MJ-17] | Describe content |
| Composition, subject, colours | Inspiration image, `--iw` [MJ-19] | Describe the result |
| A specific person or object | Edit Model (V8.X, V9) [MJ-08]; `--oref` (V7) [MJ-18] | Give the change; for `--oref`, describe the full scene |

- **Why it works:** Style references copy the look rather than objects or people; [MJ-17] Inspiration images are not meant for copying a style. [MJ-19]
- **Example:** Before: `same style as this but a boat <image as inspiration>` / After: `a fishing boat at anchor --sref <url>`
- **Evidence:** [MJ-08], [MJ-17], [MJ-18], [MJ-19], T1, High

### 8. Keep `--sref` prompts simple and free of rival styles
- **Practice:** Describe content. Remove conflicting style words; add matching ones only if the style is not coming through.
- **Applies to:** V6 and later, ordinary generation
- **Why it works:** Conflicting style words work against the reference. [MJ-17]
- **Example:** Before: `the look of this image but a horse, photorealistic --sref <ink url>` / After: `a horse crossing a shallow river --sref <ink url>`
- **Evidence:** [MJ-17], T1, High

### 9. Weight styles on the reference, not in the text
- **Practice:** Give several style references individual weights with `::`, and set total strength with `--sw`.
- **Applies to:** `--sref` in V6 and later (reference weights shown for Discord)
- **Why it works:** Per-reference weights are documented, [MJ-17] while `::` weights inside prompt text are unsupported in V7, V8.X and V9. [MJ-01]
- **Example:** Before: `castle::2 watercolor::1 --v 9` / After: `castle on a cliff --sref <urlA>::2 <urlB>::1 --sw 200 --v 9`
- **Evidence:** [MJ-01], [MJ-17], T1, High

### 10. Crop inspiration images to the output shape
- **Practice:** Match the reference crop to `--ar` before attaching.
- **Applies to:** Inspiration images, V7, V8.X, V9, Niji 8
- **Why it works:** Midjourney says this gives the best results. [MJ-19] A single image needs a text prompt; several can blend without one. [MJ-19]
- **Example:** Before: a square photo with `--ar 16:9` / After: the photo cropped to 16:9, `desert road at dusk --ar 16:9 --iw 1.5`
- **Evidence:** [MJ-19], T1, High

### 11. Use `--raw` for literal results
- **Practice:** Add `--raw` when Midjourney's own styling gets in the way.
- **Applies to:** V5.1 and later, [MJ-28] Edit Model, Video
- **Why it works:** It switches off Midjourney's automatic creative touch. Simple prompts come out more photo-like; prompts with detailed style wording gain control over the look. [MJ-28] The same is stated for edits [MJ-08] and video. [MJ-10]
- **Example:** Before: `plain white mug on a white table` / After: `plain white mug on a white table --raw`
- **Evidence:** [MJ-08], [MJ-10], [MJ-28], T1, High

### 12. Control personalization with `--stylize`
- **Practice:** Name a profile with `--p <ID>`. Lower `--s` to soften it, raise it to strengthen it.
- **Applies to:** V6 and later
- **Why it works:** Stylize sets how strongly personalization applies. V8.X and V9 have no Global Profile, so plain `--p` uses the newest compatible profile. [MJ-20] With moodboards, `--sw` and `--sv` do not work. [MJ-17]
- **Example:** Before: `linen armchair --p` / After: `linen armchair --p <ID> --s 60`
- **Evidence:** [MJ-17], [MJ-20], T1, High

### 13. Explore by changing one category at a time
- **Practice:** Keep the subject fixed and swap the medium, period, emotion, colour or environment.
- **Applies to:** All image models
- **Why it works:** The official guide teaches with these five categories. [MJ-07] Holding the rest fixed makes each effect visible (inference).
- **Example:** Before: a new prompt every time / After: `block print owl`, `watercolor owl`, `pixel art owl`
- **Evidence:** [MJ-07], T1, High

### 14. Set `--stylize` by how literal the result must be
- **Practice:** Lower `--s` when details must match the prompt; raise it when you want interpretation. Discord's presets give reference points: Low 50, Med 100, High 250, Very High 750. [MJ-37]
- **Applies to:** V7, V8.X, V9; web and Discord
- **Why it works:** Low values follow the prompt closely. High values give more artistic freedom and may drift from exact details. [MJ-25]
- **Example:** Before: `exploded view of a wristwatch, 12 labelled parts --s 750` / After: `exploded view of a wristwatch, 12 labelled parts --s 50`
- **Evidence:** [MJ-25], [MJ-37], T1, High

### 15. Use `--chaos` for a varied grid, `--weird` for strangeness
- **Practice:** Raise `--c` (0-100) to make the images in one grid differ more. Raise `--w` (0-3000) for unusual qualities. Leave both at 0 once the brief is fixed.
- **Applies to:** V7, V8.X, V9; web and Discord
- **Why it works:** Chaos adds variety but may loosen prompt adherence. [MJ-26] Weird takes creative risks; it is experimental and its effect may change over time. [MJ-27] Resetting to 0 for final work is an (inference).
- **Example:** Before: `perfume bottle, something different` / After: `perfume bottle carved from ice --c 40` to compare directions, then `--w 500` if they look too ordinary
- **Evidence:** [MJ-26], [MJ-27], T1, High. The pages recommend no starting values; 40 and 500 are illustrative.

### 16. Use seeds for A/B tests, not for consistency
- **Practice:** Fix `--seed` while changing one part of the prompt in the same session. For a repeatable style or character, use style references, moodboards, the Edit Model or personalization.
- **Applies to:** V7, V8.X, V9. Avoid with `--turbo` (V7), and expect weaker locking with `--weird`. [MJ-27]
- **Why it works:** A seed fixes only the starting noise and has the least influence on the image. It carries no style or character and may not hold across sessions. [MJ-29]
- **Example:** Before: `same girl as before, now in a forest --seed 1234` / After: `ink drawing of a heron --seed 1234`, then `linocut of a heron --seed 1234` to compare media
- **Evidence:** [MJ-27], [MJ-29], T1, High

### 17. Batch prompt variants with permutations
- **Practice:** Put comma-separated options in `{ }`, in the text or in a parameter. Put `\` before a comma that belongs inside an option.
- **Applies to:** Web and Discord, Fast or Turbo mode only, not Relax. Maximum prompts per submission: Basic 4, Standard 10, Pro and Mega 40.
- **Why it works:** Each option becomes its own prompt, and sets multiply or nest. Each is billed as a separate job. [MJ-33]
- **Example:** Before: four separate submissions / After: `{gouache, pencil} sketch of a tram in {rain, fog}` (four prompts)
- **Evidence:** [MJ-33], T1, High

### 18. Write ratios as whole numbers and keep them moderate
- **Practice:** Convert decimals, so 1.39:1 becomes `--ar 139:100`. Avoid extreme shapes unless you can accept odd results.
- **Applies to:** All image models with `--ar`
- **Why it works:** Decimals are not accepted, and very wide or tall ratios are experimental and unpredictable. Ratios may also shift slightly on upscaling. [MJ-35]
- **Example:** Before: `letter-size flyer --ar 8.5:11` / After: `letter-size flyer --ar 85:110`
- **Evidence:** [MJ-35], T1, High

### 19. Choose a moodboard for a broad look, `--sref` for a specific one
- **Practice:** Build a moodboard from several images and call it with `--p m<ID>`. Tune it with `--s`. To reproduce earlier work, reuse the code from that prompt instead of the ID.
- **Applies to:** V6 and later
- **Why it works:** Moodboards cover a wider aesthetic range than style references. The ID always means the latest contents, while each code is a fixed snapshot. `--sw` and `--sv` cannot be used with them. [MJ-36]
- **Example:** Before: `reading nook --p m<ID> --sw 300` / After: `reading nook --p m<ID> --s 300`
- **Evidence:** [MJ-36], T1, High

### 20. Do not upscale tiles
- **Practice:** Use `--tile` for a seamless repeat and keep the generated size. Do not attach an image to a `--tile` prompt.
- **Applies to:** Versions with `--tile`; for `--tile x` (side to side) and `--tile y` (top to bottom), see conflict 8
- **Why it works:** Upscaling often breaks the seam. [MJ-32] The site flags `--tile` and an attached image as incompatible. [MJ-38]
- **Example:** Before: `fern wallpaper --tile`, then 4K upscale / After: `fern wallpaper --tile --hd`, used as generated
- **Evidence:** [MJ-32], [MJ-38], T1, High. Using `--hd` instead of upscaling is an (inference); the Tile page does not mention HD.

### 21. Build a style with simple prompts
- **Practice:** In Style Creator, use a plain prompt, judge the style and not the subject, and add `--draft` for cheaper previews. Expect a stable style after about 5 to 10 rounds. If the starting prompt already had a style code, keep both codes.
- **Applies to:** Style Creator, V7 and later, web
- **Why it works:** Details in a complex prompt mix with the style, so the code looks different elsewhere.
- **Example:** Before: `a crowded night market in the rain, neon, 35mm` / After: `a bowl of fruit on a table --draft`
- **Evidence:** [MJ-41], T1, High

## Legacy notes
- Multi-prompts work only in V1 to V6.1 and Niji 4 to 6. Write `::` with no space before it and one after; the default weight is 1, decimals are allowed from V4, and the weights must add up to more than zero. [MJ-31]
- V6 and Niji 6 used Character Reference: `--cref`, with `--cw` defaulting to 100. V7 replaced it with Omni Reference, V8.X with the Edit Model. [MJ-06]
- In V6, `--sv` runs 1-4, default 4. Midjourney suggests switching to V6 or using `--sv 4` to reproduce older codes. [MJ-17]
- `--stop` works only in V6 and earlier. Existing Style Tuner codes work, but new ones cannot be made. [MJ-06]
- Conversational mode is no longer available in the new interface. [MJ-11] The V7 launch post described it. [MJ-16]

## Conflicts found
1. **Draft in V8.1/V8.2: treated as supported.** The October 7, 2026 changelog says Draft on both versions always makes a 24-image grid. [MJ-38] The current Resolution page agrees (V7 and later; web only for V8.X), [MJ-11] as does the V8.1 announcement. [MJ-12] Only the Version table marks it unsupported. [MJ-01] **Settled on 2026-12-23:** two independent guides updated after V9 came out also list Draft for V8.1 and V8.2, web only. [COM-01] [COM-02] (Community exception) The table is the outlier.
   **What the web version menu offers** (no official page says): V9 as default since December 9, 2026, then V8.2, V8.1, V7, Niji 8 and Niji 7. V8.0 was retired on July 24, 2026. [COM-02] (Community exception, Low)
2. **HD cost in V8.X.** 1.3 GPU min in the Version table; [MJ-01] about 2 on the Resolution page, which does not separate versions. [MJ-11] The version-specific figure is used here.
3. **Upscalers.** The Version page says 4K replaced Subtle and Creative; [MJ-01] the modification guide still describes both. [MJ-21] The Upscalers page names only 4K for V8.X and V9, [MJ-34] which supports the Version page.
4. **Edit Model reach.** The Edit Model page includes V9; [MJ-08] the modification guide names only V8.1 and V8.2 images. [MJ-21] The Version page confirms V9. [MJ-01]
5. **Style words with `--sref`.** Keep them minimal in ordinary generation, [MJ-17] but describe the style when using the Edit Model. [MJ-08] These are different contexts, not a contradiction.
6. **`--no` as a weight.** The No page equates it to a -0.5 multi-prompt weight, [MJ-24] though multi-prompts are unsupported in V7 and later. [MJ-01] The Multi-Prompts page repeats the equivalence but stops at V6.1. [MJ-31] Use `--no`.
7. **Seed reliability.** The Version table gives 99% identical for V8.X and V9; [MJ-01] the Seeds page says not to rely on seeds across sessions. [MJ-29] Treat 99% as a same-session figure (inference).
8. **Directional tiling.** The Tile page gives `--tile x` and `--tile y` to V8.X and later; [MJ-32] the Version table lists them only for V9. [MJ-01] Test before using them on V8.X.
9. **V7 aspect ratio.** Legacy Features says any ratio; [MJ-06] the Version table says 14:1. [MJ-01] The stricter limit is used here.

## Documentation index
- Documentation home by section [MJ-22]: https://docs.midjourney.com/hc/en-us/categories/32013335627533-Documentation
- All 20 parameter and control articles [MJ-23]: https://docs.midjourney.com/hc/en-us/sections/33329522730509-Midjourney-Controls
- Version table [MJ-01]: https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version
- Parameter list [MJ-02]: https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List
