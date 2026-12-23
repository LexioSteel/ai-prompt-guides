# Midjourney: general prompting and settings guide

Use for every Midjourney prompt, together with the version's own file. A Midjourney prompt describes a picture and ends with parameters. Roles, tasks, reasoning and schemas do nothing here.

## Contents

- Midjourney: identifying the version
- Midjourney: parameters by version
- Midjourney writing rules

## Midjourney: identifying the version

| Version | Select with | File |
|---|---|---|
| V9 (default) | `--v 9` | `midjourney-v9.md` |
| V8.2, V8.1 | `--v 8.2`, `--v 8.1` | `midjourney-v8-2.md` |
| V7 | `--v 7` | `midjourney-v7.md` |
| Niji 8, Niji 7 (anime) | `--niji 8`, `--niji 7` | `midjourney-niji.md` |
| Edits and reference-based images | `--edit` | `midjourney-edit-model.md` |
| Video | `--video` | `midjourney-video.md` |

V8.0 no longer works; use V9.

## Midjourney: parameters by version

| Parameter | V7 | V8.1 and V8.2 | V9 |
|---|---|---|---|
| `--ar` (default 1:1) | up to 14:1 | up to 14:1, 4:1 with HD | up to 14:1, 4:1 with HD |
| `--hd` | No | Yes | Yes |
| `--draft` | Yes, 4 images | Yes, 24 images, web only | Yes, 24 images, web only |
| `--thinking` | No | Only as a rerun, in the web menu | Yes |
| `--q` (default 1) | 1, 2, 4 | No | No |
| `--stylize` or `--s` (0-1000, default 100) | Yes | Yes | Yes |
| `--chaos` or `--c` (0-100, default 0) | Yes | Yes | Yes |
| `--weird` or `--w` (0-3000, default 0) | Yes | Yes | Yes |
| `--raw`, `--no`, `--exp`, `--tile` | Yes | Yes | Yes; also `--tile x` and `--tile y` |
| `--seed` (0-4294967295) | Yes | Yes | Yes |
| `--sref`, `--sw` (0-1000, default 100) | Yes | Yes | Yes |
| `--iw` (0-3, default 1) | Yes | Yes | Yes |
| `--p`, moodboards | Yes | Yes | Yes |
| `--oref`, `--ow` | Yes | No, use the Edit Model | No, use the Edit Model |
| `::` weights in the text | No | No | No |
| `--turbo` | Yes | No | No |

`--cref` and `--cw` belong to V6 and Niji 6; `--stop` works only in V6 and earlier. Remove them for newer versions.

## Midjourney writing rules

### Midjourney: Choose exact words and numbers
- **Do:** Replace vague adjectives with specific ones, and plurals with counts or collective nouns.
- **Because:** Loose words leave the choice to the model.
- **Before:** `big trees and some birds`
- **After:** `towering redwoods, five crows on one branch`

### Midjourney: Cover the details that matter
- **Do:** Check for subject, medium, environment, lighting, colour, mood and composition. Leave out what you are happy to have chosen for you.
- **Because:** Short prompts give creative freedom; detailed ones give control.
- **Before:** `old sailor`
- **After:** `Charcoal portrait of an old sailor, harbour behind, overcast light, muted greys, weary mood, tight crop`

### Midjourney: Say what you want; exclude with `--no`
- **Do:** Describe the wanted scene. Put exclusions after `--no`, separated by commas, never in prose.
- **When:** V7, V8.X, V9
- **Because:** Naming an unwanted item in the description can make it appear. Phrases such as "without any" do not work.
- **Before:** `a quiet street without cars or people`
- **After:** `a quiet empty street at dawn --no cars, people`

### Midjourney: Read each `--no` word on its own
- **Do:** Avoid multi-word exclusions that become a different request when split. State the positive alternative instead.
- **When:** All versions with `--no`
- **Because:** Moderation reads each word separately, so excluding "modern clothing" also reads as "no clothing" and can trigger a warning.
- **Before:** `village market --no modern clothing`
- **After:** `village market, everyone in medieval wool tunics and cloaks`

### Midjourney: Put parameters last, cleanly spaced
- **Do:** End with parameters. Leave a space before each `--`, none after it, and add no punctuation inside a parameter. Commas between `--no` items are the one exception.
- **Because:** Other spacing or punctuation breaks the parameter.
- **Before:** `--ar 16:9, a canyon -- raw.`
- **After:** `a canyon at noon --ar 16:9 --raw`

### Midjourney: Put wanted text in double quotation marks
- **Do:** Quote short text in `" "` and add "with the words" or "written". Single quotes do not work. If the text is wrong, try `--raw` or lower `--stylize`.
- **When:** V6 and later
- **Because:** Double quotes mark text to render. Short phrases in the Latin alphabet work best. V9 handles longer passages better.
- **Before:** `bakery sign saying 'Fresh Bread'`
- **After:** `painted wooden bakery sign with the words "Fresh Bread" --raw --s 50`

### Midjourney: Pick the reference type by what should carry over
- **Do:** Use the table, then write the prompt style that type expects.
- **When:** V7, V8.X, V9 as marked
- **Because:** Style references copy the look rather than objects or people; Inspiration images are not meant for copying a style.
- **Before:** `same style as this but a boat <image as inspiration>`
- **After:** `a fishing boat at anchor --sref <url>`

| Carry over | Use | Prompt should |
|---|---|---|
| Look only: colour, medium, texture, light | `--sref` | Describe content |
| Composition, subject, colours | Inspiration image, `--iw` | Describe the result |
| A specific person or object | Edit Model (V8.X, V9); `--oref` (V7) | Give the change; for `--oref`, describe the full scene |

### Midjourney: Keep `--sref` prompts simple and free of rival styles
- **Do:** Describe content. Remove conflicting style words; add matching ones only if the style is not coming through.
- **When:** V6 and later, ordinary generation
- **Because:** Conflicting style words work against the reference.
- **Before:** `the look of this image but a horse, photorealistic --sref <ink url>`
- **After:** `a horse crossing a shallow river --sref <ink url>`

### Midjourney: Weight styles on the reference, not in the text
- **Do:** Give several style references individual weights with `::`, and set total strength with `--sw`.
- **When:** `--sref` in V6 and later (reference weights shown for Discord)
- **Because:** `::` works on references, but not inside the prompt text in V7, V8.X and V9.
- **Before:** `castle::2 watercolor::1 --v 9`
- **After:** `castle on a cliff --sref <urlA>::2 <urlB>::1 --sw 200 --v 9`

### Midjourney: Crop inspiration images to the output shape
- **Do:** Match the reference crop to `--ar` before attaching.
- **When:** Inspiration images, V7, V8.X, V9, Niji 8
- **Because:** This gives the best results. A single image needs a text prompt; several can blend without one.
- **Before:** a square photo with `--ar 16:9`
- **After:** the photo cropped to 16:9, `desert road at dusk --ar 16:9 --iw 1.5`

### Midjourney: Use `--raw` for literal results
- **Do:** Add `--raw` when Midjourney's own styling gets in the way.
- **When:** V5.1 and later, Edit Model, Video
- **Because:** It switches off Midjourney's automatic creative touch. Simple prompts come out more photo-like; prompts with detailed style wording gain control over the look. The same holds for edits and video.
- **Before:** `plain white mug on a white table`
- **After:** `plain white mug on a white table --raw`

### Midjourney: Control personalization with `--stylize`
- **Do:** Name a profile with `--p <ID>`. Lower `--s` to soften it, raise it to strengthen it.
- **When:** V6 and later
- **Because:** Stylize sets how strongly personalization applies. V8.X and V9 have no Global Profile, so plain `--p` uses the newest compatible profile. With moodboards, `--sw` and `--sv` do not work.
- **Before:** `linen armchair --p`
- **After:** `linen armchair --p <ID> --s 60`

### Midjourney: Explore by changing one category at a time
- **Do:** Keep the subject fixed and swap the medium, period, emotion, colour or environment.
- **Before:** a new prompt every time
- **After:** `block print owl`, `watercolor owl`, `pixel art owl`

### Midjourney: Set `--stylize` by how literal the result must be
- **Do:** Lower `--s` when details must match the prompt; raise it when you want interpretation. Discord's presets give reference points: Low 50, Med 100, High 250, Very High 750.
- **When:** V7, V8.X, V9
- **Because:** Low values follow the prompt closely. High values give more artistic freedom and may drift from exact details.
- **Before:** `exploded view of a wristwatch, 12 labelled parts --s 750`
- **After:** `exploded view of a wristwatch, 12 labelled parts --s 50`

### Midjourney: Use `--chaos` for a varied grid, `--weird` for strangeness
- **Do:** Raise `--c` (0-100) to make the images in one grid differ more. Raise `--w` (0-3000) for unusual qualities. Leave both at 0 once the brief is fixed.
- **When:** V7, V8.X, V9
- **Before:** `perfume bottle, something different`
- **After:** `perfume bottle carved from ice --c 40` to compare directions, then `--w 500` if they look too ordinary

### Midjourney: Use seeds for A/B tests, not for consistency
- **Do:** Fix `--seed` while changing one part of the prompt in the same session. For a repeatable style or character, use style references, moodboards, the Edit Model or personalization.
- **When:** V7, V8.X, V9. Avoid with `--turbo` (V7), and expect weaker locking with `--weird`
- **Because:** A seed fixes only the starting noise and has the least influence on the image. It carries no style or character and may not hold across sessions.
- **Before:** `same girl as before, now in a forest --seed 1234`
- **After:** `ink drawing of a heron --seed 1234`, then `linocut of a heron --seed 1234` to compare media

### Midjourney: Batch prompt variants with permutations
- **Do:** Put comma-separated options in `{ }`, in the text or in a parameter. Put `\` before a comma that belongs inside an option.
- **When:** Web and Discord, Fast or Turbo mode only, not Relax. Maximum prompts per submission: Basic 4, Standard 10, Pro and Mega 40
- **Because:** Each option becomes its own prompt, and sets multiply or nest. Each is billed as a separate job.
- **Before:** four separate submissions
- **After:** `{gouache, pencil} sketch of a tram in {rain, fog}` (four prompts)

### Midjourney: Write ratios as whole numbers and keep them moderate
- **Do:** Convert decimals, so 1.39:1 becomes `--ar 139:100`. Avoid extreme shapes unless you can accept odd results.
- **When:** All image models with `--ar`
- **Because:** Decimals are not accepted, and very wide or tall ratios are experimental and unpredictable. Ratios may also shift slightly on upscaling.
- **Before:** `letter-size flyer --ar 8.5:11`
- **After:** `letter-size flyer --ar 85:110`

### Midjourney: Choose a moodboard for a broad look, `--sref` for a specific one
- **Do:** Build a moodboard from several images and call it with `--p m<ID>`. Tune it with `--s`. To reproduce earlier work, reuse the code from that prompt instead of the ID.
- **When:** V6 and later
- **Because:** Moodboards cover a wider aesthetic range than style references. The ID always means the latest contents, while each code is a fixed snapshot. `--sw` and `--sv` cannot be used with them.
- **Before:** `reading nook --p m<ID> --sw 300`
- **After:** `reading nook --p m<ID> --s 300`

### Midjourney: Do not upscale tiles
- **Do:** Use `--tile` for a seamless repeat and keep the generated size. Do not attach an image to a `--tile` prompt.
- **When:** Any prompt with `--tile`
- **Because:** Upscaling often breaks the seam. The site flags `--tile` and an attached image as incompatible.
- **Before:** `fern wallpaper --tile`, then 4K upscale
- **After:** `fern wallpaper --tile --hd`, used as generated
