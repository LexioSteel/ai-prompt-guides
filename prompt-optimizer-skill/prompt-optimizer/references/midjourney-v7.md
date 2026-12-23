# Midjourney V7: prompting and settings guide

Use when the target is Midjourney V7 (`--v 7`). It is the only current version with Omni Reference (`--oref`), `--q` and Turbo. Combine with `midjourney-general.md`.

## Midjourney V7 settings

- **Quality:** `--q 1`, `2` or `4`; affects detail in the first four images.
- **Omni Reference:** `--oref <url>` with `--ow` (1-1000, default 100). One image only. It does not work with Draft, `--q 4`, Vary Region, Pan or Zoom Out.
- **Style version:** `--sv` has six values, default 6. Style codes and `--sref random` need `--sv 4` or `--sv 6`.
- **Remove:** `--hd`, `--thinking`, `--stop`, `--cref`, `::` weights.

## Midjourney V7 writing rules

### Midjourney V7: Pair Omni Reference with a full scene description
- **Do:** With `--oref`, describe the whole scene and any trait the reference image does not show.
- **When:** Web ("Use subject") and Discord (`--oref <url>`), one reference image only
- **Because:** The feature requires a text prompt, and the text supplies what the image cannot.
- **Before:** `her at the beach --oref <url>`
- **After:** `Woman with a silver bob and a long green coat walking on a pebble beach at dawn, full body, wide shot --oref <url>`

### Midjourney V7: Keep `--ow` under 400 and balance it with style
- **Do:** Start at the default 100. Raise it when `--stylize` or `--exp` is high; do not pass 400 unless stylize is very high.
- **When:** With `--ow` (1-1000)
- **Because:** High stylize and exp compete with the reference; very high weights can be unpredictable.
- **Before:** `robot in a garden --oref <url> --ow 900`
- **After:** `robot in a garden --oref <url> --ow 250 --s 400`

### Midjourney V7: To restyle a subject, state the style at both ends
- **Do:** Name the target style at the start and end, lower `--ow`, and restate physical traits to keep. Add a style reference if needed.
- **When:** With Omni Reference
- **Because:** A lower weight frees the style but also loosens likeness, so the text must carry the traits.
- **Before:** `make this photo a woodcut --oref <url>`
- **After:** `Woodcut print of a bearded man with round glasses reading, bold woodcut lines --oref <url> --ow 40`

### Midjourney V7: Use one group image for several characters
- **Do:** Supply one image containing all the people and describe each in the prompt.
- **When:** With Omni Reference
- **Because:** Only one reference image is accepted.
- **Before:** two `--oref` links
- **After:** `Tall man in a red scarf and a short woman in a yellow raincoat share an umbrella --oref <group image url>`

### Midjourney V7: Set `--sv 4` to reproduce early V7 style codes
- **Do:** Add `--sv 4` when an older code no longer looks right.
- **Because:** `--sv 4` is the V7 style model used before June 16, 2025.
- **Before:** `harbour at night --sref <old code> --v 7`
- **After:** `harbour at night --sref <old code> --sv 4 --v 7`

## Midjourney V7: what tends to go wrong

- Small details such as freckles or logos may not match the reference. Name them in the text.
- Seeds are unreliable with Turbo.
