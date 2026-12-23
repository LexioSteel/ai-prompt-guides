# GPT Image 2.6: prompting and settings guide

Use when the target is GPT Image 2.6: Flare (`gpt-image-2.6-flare`, faster; try it first) or Sunburst (`gpt-image-2.6-sunburst`, more detail and precise edits). Use it for GPT Image 2.5 and ChatGPT image requests too; in the app, state size and style in words.

## GPT Image settings

- **`complexity`:** `low`, `medium`, `high` (default). High for open-ended designs, low for targeted edits.
- **`quality`:** `auto`, `low`, `medium`, `high`, `xhigh`, `max`. At least `medium` for small text.
- **`size`:** `auto`, 1024x1024, 1536x1024, 1024x1536, or custom in multiples of 16, between 1:3 and 3:1.
- **`background`:** `auto`, `opaque`, `transparent`.
- **`output_format`:** `png`, `jpeg`, `webp`; also `svg` and `gif` for new images. SVG needs `n=1` and no streaming. Compression only with JPEG and WebP.
- **Remove:** `input_fidelity` on edits and `reasoning.summary`.
- **Marked-up edits:** send a transparent PNG overlay the size of the first image and leave out `mask`.

## GPT Image writing rules

### GPT Image: Order the brief: subject, composition, style, constraints
- **Do:** Use labeled lines for complex requests. Choose whatever layout is easy to read and update; no special syntax is needed.
- **Before:** "cool poster for a jazz night, blue, retro, trumpet"
- **After:** "Subject: trumpet player in profile. Composition: left third, empty right side. Style: two-color screen print. Constraints: no text, no logos."

### GPT Image: Name visible facts, not moods
- **Do:** Specify materials, light, color, medium, scale and atmosphere. Say "photorealistic" if you want it. Treat camera specs as look cues, not physics.
- **Before:** "A lonely, epic lighthouse."
- **After:** "Photorealistic lighthouse, tiny against a wide grey sea, low fog, one warm window, desaturated blue."

### GPT Image: Quote exact text
- **Do:** Put wording in quotes, give position and typography, spell unusual words by letter, say it appears once, and forbid other text. Use medium or high quality for small text, then proofread.
- **Because:** Small or dense text can still be misspelled.
- **Before:** "Add the cafe name."
- **After:** "At top center, bold serif, once only: \"QUAYLE\" (Q-U-A-Y-L-E). No other text."

### GPT Image: In edits, say what changes and what stays
- **Do:** Write "change only X", then list what to preserve: identity, pose, camera angle, light, contrast, saturation, nearby objects. Exclude logos and watermarks.
- **When:** Edits
- **Because:** Unlisted attributes can drift.
- **Before:** "Make the sofa green."
- **After:** "Change only the sofa fabric to dark green. Keep the room, camera angle, shadows, cushions and color balance identical."

### GPT Image: Number reference images and assign roles
- **Do:** Identify each input by number and purpose.
- **When:** With several inputs
- **Before:** "Combine these."
- **After:** "Image 1: the person, keep the face. Image 2: jacket only. Image 3: color palette only."

### GPT Image: Iterate one change at a time and restate the invariants
- **Do:** Feed the last output back, request one change, and repeat the constraints. Reuse a fixed character description across scenes.
- **Because:** Results drift across rounds, and "same style as before" loses detail.
- **Before:** "Same as before but at night, with rain and a dog."
- **After:** "Change day to night. Keep the girl (red coat, short black hair, round glasses), framing and brush texture." (add rain in the next round)

### GPT Image: Request real transparency in both prompt and parameter
- **Do:** Ask for an isolated subject and set `background="transparent"` with PNG or WebP. Repeat this in later edits and inspect the alpha channel.
- **Because:** A checkerboard drawn into the picture is not transparency.
- **Before:** "Mug on a transparent checkerboard."
- **After:** "Isolated mug, no background, no shadow." with `background="transparent"`

## GPT Image: what tends to go wrong

- Misspelled small text, wrong labels and invented figures in diagrams. Supply every label and number in the prompt.
- Drift over several edits. Areas that must stay identical to the pixel have to be pasted back from the original.
