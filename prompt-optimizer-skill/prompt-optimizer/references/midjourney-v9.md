# Midjourney V9: prompting and settings guide

Use when the target is Midjourney V9 (`--v 9`), the default version. It follows prompts closely, accepts long prompts, and draws text and small objects reliably. Combine with `midjourney-general.md`.

## Midjourney V9 settings

- **Prompt length:** up to 4,096 characters.
- **`--thinking`:** plans before drawing; uses more GPU time.
- **Resolution:** `--draft` (24 small images, web only), `--sd` (default), `--hd` (double the size and cost, ratio up to 4:1).
- **Tiling:** `--tile` both ways, `--tile x` side to side, `--tile y` top to bottom.
- **Remove:** `--oref`, `--ow`, `--q`, `--turbo`, `::` weights, any `--niji` value.
- **Edits:** see `midjourney-edit-model.md`.

## Midjourney V9 writing rules

### Midjourney V9: Use the longer prompt budget for real requirements
- **Do:** State subject, setting, light, colour, composition and exact counts in full when control matters. Keep everything under 4,096 characters.
- **Because:** V9 follows prompts more closely and accepts prompts four times longer than V8.2. Detailed prompts give more control; short ones leave more to the model.
- **Before:** `a busy kitchen`
- **After:** `A narrow restaurant kitchen at night, seen from the pass. Three cooks in grey aprons, the nearest plating a fish. Steel counters, one warm heat lamp at left, steam behind. Documentary photograph --ar 3:2`

### Midjourney V9: Turn on Thinking when many elements must all be right
- **Do:** Add `--thinking` for prompts with several objects, a set layout or text. Leave it off for loose exploration.
- **When:** `--thinking` or the web Image menu
- **Before:** `shop window with a clock, four hats and a sign`
- **After:** `Shop window: brass clock at left, four hats on stands in a row, a sign above with the words "OPEN LATE" --thinking`

### Midjourney V9: Explore in Draft, then commit
- **Do:** Test ideas with `--draft`. Switch to SD or HD before submitting the version you want.
- **When:** Web only
- **Because:** Draft returns 24 images for about half the GPU time of four SD images. Upscale on a Draft image regenerates it in HD.
- **Before:** `lighthouse poster --hd`, run repeatedly
- **After:** `lighthouse poster, flat shapes, two colours --draft`, then the chosen wording with `--hd`

### Midjourney V9: Replace Omni Reference prompts with the Edit Model
- **Do:** Drop `--oref` and `--ow`. Attach the reference as "Edit with prompt", or use `--edit` in Discord.
- **Because:** Omni Reference works only with V7.
- **Before:** `the knight in a market --oref <url> --ow 200 --v 9`
- **After:** `Place this knight in a crowded spice market at noon --edit <url>`

## Moving a prompt to Midjourney V9

- From V8.2: restore details that were cut to fit 1,024 characters, and add `--thinking` instead of a Thinking rerun.
- From V7: replace `--oref` with the Edit Model, and remove `--q` and `--turbo`.
- From V6: rewrite `::` weights as plain emphasis, by describing the important element first and in more detail.
