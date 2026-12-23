# Midjourney Edit Model: prompting and settings guide

Use when the task is changing an existing image, or placing a person or object from a reference into a new image, in Midjourney V9, V8.2 or V8.1. For V7, use `--oref` instead. Combine with `midjourney-general.md`.

## Midjourney Edit Model settings

- **Input:** text plus up to four images. In Discord: `--edit <urls>`. On the web: "Edit with prompt".
- **Works with:** inspiration images, style references, moodboards, personalization, HD, `--ar`, `--raw`.
- **Does not work with:** `--tile`.
- **Shape:** the first image's ratio unless `--ar` is set.
- **Web tools:** Select limits the change to an area, Reframe changes the frame, Add brings in more images.

## Midjourney Edit Model writing rules

### Midjourney Edit: Describe the change, not the whole scene
- **Do:** Write only what should differ.
- **When:** Web edit box and Discord `--edit <urls>`
- **Because:** This gives the best results.
- **Before:** `a red-brick cafe with green chairs, a dog, people and snow`
- **After:** `Cover the street and roofs with fresh snow`

### Midjourney Edit: Name the style in words when adding a style reference
- **Do:** Alongside `--sref` or a moodboard, describe that style in the prompt.
- **Because:** The aesthetic then applies more consistently.
- **Before:** `restyle this --edit <url> --sref <code>`
- **After:** `Redraw this as a grainy two-colour risograph print --edit <url> --sref <code>`

### Midjourney Edit: Merge characters into one image if features mix
- **Do:** When traits swap between people, put them together in a single Edit image.
- **When:** Edit Model with several references
- **Because:** This keeps features from mixing.
- **Before:** two portrait attachments
- **After:** one side-by-side image plus `Seat these two people across a chessboard`

### Midjourney Edit: Restrict the area for local edits
- **Do:** Use Select on the region, then describe what belongs there.
- **When:** Web
- **Because:** Only the selected area changes.
- **Before:** `change the left cup to a glass` on the full image
- **After:** select the cup, then `a tall glass of iced tea`

### Midjourney Edit: Add `--raw` when added flair overrides the instruction
- **Do:** Append `--raw` for literal edits.
- **Because:** It reduces Midjourney's own creative additions, giving the text more influence.
- **Before:** `Make the wall plain white`
- **After:** `Make the wall plain white --raw`
