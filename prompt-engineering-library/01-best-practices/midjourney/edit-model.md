# Midjourney Edit Model (`--edit`)
Last verified: 2026-12-22

A separate model used for edits and reference-based images with V8.X and V9. V9 edits run on the V8.2 Edit Model. [MJ-01]

## Model purpose
Changes an image from written instructions, or makes a new image from up to four references. It replaces Omni Reference and Character Reference. [MJ-08] It also covers inpainting and outpainting. [MJ-15]

## Context window
Not applicable as a token window. Input is text plus up to four images. [MJ-08]

## Reasoning or effort controls
Not applicable. Thinking rerun works on edited V8.2 images. [MJ-21] [MJ-38]

## Parameters (supported / unsupported)
- **Works with:** Inspiration images, style references, moodboards, personalization, HD, `--ar`, `--raw`. [MJ-08]
- **Does not work with:** `--tile` [MJ-08] [MJ-38]; results cannot be remixed. [MJ-08]

## Output-format control
Structured output: Not applicable. Output takes the first image's aspect ratio unless you set `--ar`; your default ratio is ignored. [MJ-08] SD and draft inputs are edited in SD; HD inputs stay HD. [MJ-11]

## Tool use
Not applicable. In the web interface, Select limits a change to an area, Reframe changes the frame, and Add brings in up to three more images. [MJ-21]

## Practices
### 1. Describe the change, not the whole scene
- **Practice:** Write only what should differ.
- **Applies to:** Edit Model; web edit box and Discord `--edit <urls>`
- **Why it works:** Midjourney says this gives the best results. [MJ-08]
- **Example:** Before: `a red-brick cafe with green chairs, a dog, people and snow` / After: `Cover the street and roofs with fresh snow`
- **Evidence:** [MJ-08], [MJ-21], T1, High

### 2. Name the style in words when adding a style reference
- **Practice:** Alongside `--sref` or a moodboard, describe that style in the prompt.
- **Applies to:** Edit Model
- **Why it works:** The aesthetic then applies more consistently. [MJ-08]
- **Example:** Before: `restyle this --edit <url> --sref <code>` / After: `Redraw this as a grainy two-colour risograph print --edit <url> --sref <code>`
- **Evidence:** [MJ-08], [MJ-15], T1, High. This is the opposite of ordinary `--sref` advice; see overview.md.

### 3. Merge characters into one image if features mix
- **Practice:** When traits swap between people, put them together in a single Edit image.
- **Applies to:** Edit Model with several references
- **Why it works:** This is Midjourney's stated remedy for mixed features. [MJ-08]
- **Example:** Before: two portrait attachments / After: one side-by-side image plus `Seat these two people across a chessboard`
- **Evidence:** [MJ-08], T1, High

### 4. Restrict the area for local edits
- **Practice:** Use Select on the region, then describe what belongs there.
- **Applies to:** Edit Model; web
- **Why it works:** Only the selected area changes. [MJ-21]
- **Example:** Before: `change the left cup to a glass` on the full image / After: select the cup, then `a tall glass of iced tea`
- **Evidence:** [MJ-21], T1, High

### 5. Add `--raw` when added flair overrides the instruction
- **Practice:** Append `--raw` for literal edits.
- **Applies to:** Edit Model
- **Why it works:** It reduces Midjourney's own creative additions, giving the text more influence. [MJ-08]
- **Example:** Before: `Make the wall plain white` / After: `Make the wall plain white --raw`
- **Evidence:** [MJ-08], T1, High

## Known failure modes
Features can blend between characters. [MJ-08] Moodboards and style references may need extra written direction. [MJ-15]

## Changes from the previous version
First model of its kind for V8; [MJ-15] the V8.2 version used with V9 was updated to keep faces and characters more consistent. [MJ-01]
