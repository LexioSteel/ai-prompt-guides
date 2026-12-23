# Midjourney Niji 8 and Niji 7 (anime): prompting and settings guide

Use when the target is Niji 8 (`--niji 8`, default for anime and illustration) or Niji 7 (`--niji 7`). Combine with `midjourney-general.md`.

## Midjourney Niji settings

- **Niji 8:** `--iw` runs 0 to 2, default 1. Style references, moodboards, personalization and HD work. It has its own editing, with one or two images, instead of `--cref`.
- **Niji 7:** treat its parameters like those of V7, but leave out `--oref`.
- **Both:** no `::` weights. Keep other parameters to `--ar`, `--sref`, `--s` and `--raw` unless the user already uses more.
- **Comics:** ask for the panels in words.

## Niji 8 writing rules

### Niji 8: Choose prompt length by how much variety you want
- **Do:** Write a few words to explore. Add details to fix a specific character or scene.
- **Because:** Short prompts vary widely; long prompts are read as stated intent and vary less. Unstated traits, such as eye colour, may change between images.
- **Before:** `girl`, when you need one fixed character
- **After:** `anime illustration of a girl with a short copper braid, green eyes and a patched navy jacket, sitting on a rooftop`

### Niji 8: State spatial relationships directly
- **Do:** Say who is where and what lies behind them.
- **Because:** Spatial relationships and prompt following were improved.
- **Before:** `boy, bicycle, cat, shop`
- **After:** `anime screenshot, a boy repairs a bicycle in the foreground, a cat watches from the shop step behind him`

### Niji 8: Name the anime format
- **Do:** Open with the format you want, such as illustration, screenshot, manga panel or character reference sheet.
- **Before:** `samurai in rain`
- **After:** `manga panel of a samurai in heavy rain, low angle, black ink`

### Niji 8: Use two images to keep a character consistent
- **Do:** In Edit, attach the character as image 1 and the scene as image 2. Say what to take from each.
- **When:** Niji 8 editing
- **Because:** One image works, but two give more control.
- **Before:** one image plus `put her in a cafe`
- **After:** `Seat the character from image 1 at the window table in image 2, facing left`

### Niji 8: Edit from clean source images
- **Do:** Use sharp inputs; avoid blurry or pixelated ones.
- **When:** Niji 8 editing
- **Because:** Output quality depends on input quality.
- **Before:** a compressed thumbnail
- **After:** the original HD generation

## Niji 7 writing rules

### Niji 7: Replace mood-only prompts with concrete description
- **Do:** Name the character, clothing, pose and setting instead of relying on atmosphere words.
- **Because:** It reads prompts literally, so broad or "vibey" wording may not behave as in earlier Niji versions.
- **Before:** `melancholy summer memories`
- **After:** `a boy with a straw hat sits alone at a rural bus stop, long evening shadows, cicadas on the post`

### Niji 7: Prefer it for repeatable characters
- **Do:** Use Niji 7 with a fixed description when the same character should recur; use Niji 8 for variety.
- **Because:** Closer following helps specific or repeatable characters, and the same words tended to return the same character.
- **Before:** `witch --niji 8` for a recurring character
- **After:** `young witch, white bob, one gold earring, black cape --niji 7`
