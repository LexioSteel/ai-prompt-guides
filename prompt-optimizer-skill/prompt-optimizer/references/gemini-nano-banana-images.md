# Nano Banana (Gemini image models): prompting and settings guide

Use when the target is a Gemini image model or image creation in the Gemini app. In the app, state ratio and size in words.

## Nano Banana models

| Model | ID | Thinking levels | Notes |
|---|---|---|---|
| Nano Banana 3 (default) | `gemini-nano-banana-3` | minimal, medium (default), high | Transparency, layers, SVG, masks, up to 8K |
| Nano Banana 2.1 | `gemini-nano-banana-2.1` | minimal, medium (default), high | Up to 4K |
| Nano Banana Pro | `gemini-3-pro-image` | Always on | Complex professional work, up to 4K |
| Nano Banana 2 | `gemini-3.1-flash-image` | minimal (default), high | Move to version 3 |
| Nano Banana 2 Lite | `gemini-3.1-flash-lite-image` | minimal (default), high | Fastest; not for several references or repeated edits |
| Nano Banana 2.5 | `gemini-2.5-flash-image` | None | At most 3 reference images; ends March 15, 2027 |

## Nano Banana settings

- **`image_size`:** `1K`, `2K`, `4K`, and `8K` on version 3 only. Capital K.
- **`aspect_ratio`:** 1:1, 1:4, 1:8, 2:3, 3:2, 3:4, 4:1, 4:3, 4:5, 5:4, 8:1, 9:16, 16:9, 21:9. Without it, the output follows the input image or is square.
- **Transparency:** `background: "transparent"` with PNG, version 3 only.
- **`image_config.task`:** `upscale` or `svg_layering`, version 3 only. SVG layering works for one turn and not with search or code.
- **Thinking:** `high` for several layers, hard masks and dense measurement.
- **Remove:** `temperature`, `top_p`, `max_output_tokens`.
- **Reference images:** up to 14 in total. Versions 3, 2.1 and 2: 10 objects and 4 characters. Pro: 6 objects, 5 characters, 3 styles.
- **Input:** video works as a reference except on Pro and 2.5; audio does not. Photos of real people from the web cannot be used.

## Nano Banana writing rules

### Nano Banana: Describe a scene, not a list of keywords
- **Do:** Write a short narrative covering subject, action, setting, composition and style. Start with a verb that names the operation.
- **Before:** `fox, snow, realistic, 4k, beautiful`
- **After:** `Create a photo of a red fox stepping through fresh snow at the edge of a pine forest at dawn, low angle, fox in the left third, quiet documentary style.`

### Nano Banana: Direct it like a photographer
- **Do:** Name shot type, camera angle, lens or camera, lighting setup, color treatment and materials.
- **Before:** `Professional photo of a watch.`
- **After:** `Macro photo of a brushed-steel watch on dark slate, single softbox from the right, shallow depth of field, muted blue grade.`

### Nano Banana: Say what should be there
- **Do:** Describe the wanted result rather than listing what to avoid. Use exclusions only for precise edge artifacts.
- **When:** Nano Banana 2 and Pro for the general rule; version 3 for exclusions in cut-outs
- **Before:** `A street with no cars and no people.`
- **After:** `An empty street at dawn, bare asphalt, closed shutters.`

### Nano Banana: Quote the exact text and describe its lettering
- **Do:** Put the words in quotation marks and describe the font. For long or uncertain copy, agree on the text in conversation first, then ask for the image.
- **Before:** `A poster for my jazz night.`
- **After:** `Jazz concert poster. Headline "BLUE HOUR", bold condensed sans-serif, cream on navy. Below it, "Friday 9 pm" in a small light serif. No other text.`

### Nano Banana: Localize by naming the language and culture
- **Do:** Write the prompt in one language and name the target language and region. If wording matters, supply the approved translation in quotes.
- **Before:** `Make a French version.`
- **After:** `Keep the layout. Replace the headline with "Le café, sans attendre" and adapt the street background to Lyon.`

### Nano Banana: Give each reference image a role
- **Do:** Say what each image supplies (structure, texture, face, style), name recurring characters, then describe the new scene.
- **When:** Nano Banana family except 2 Lite
- **Before:** `Combine these.`
- **After:** `Use image 1 for the chair's shape and image 2 for the fabric. Render that chair in a bright living room.`

### Nano Banana: Edit one thing and state what stays
- **Do:** Change one element per turn and say explicitly what must not change.
- **When:** Nano Banana family except 2 Lite
- **Because:** The text acts as a mask that limits the edit.
- **Before:** `Make it better and change the jacket.`
- **After:** `Change only the jacket to dark green wool. Keep the face, pose, lighting and background exactly as they are.`

### Nano Banana: For transparency, use the parameter and never mention a background
- **Do:** Set `background: "transparent"` with PNG. Leave out words such as "checkerboard" or "white background". Ask for clean edges with no outline, glow or shadow. Keep the setting on later edit turns.
- **Before:** `Logo of a kettle on a transparent checkerboard background.`
- **After:** `background: "transparent"`; `Flat icon of a red kettle, clean edges, no outline, glow or drop shadow.`

### Nano Banana: Number layers and lock their positions
- **Do:** List three to six layers from back to front, one element in each, and require every element to keep its canvas position and scale. Use `high` thinking.
- **Because:** Layers are aligned to one canvas; without a lock an element may be recentered or resized.
- **Before:** `Give me this poster in layers.`
- **After:** `Three full-canvas layers. Layer 0: night sky only. Layer 1: only the tower, transparent elsewhere. Layer 2: only the title. Keep each element at its original position and size.`

### Nano Banana: Use a mask when the boundary must be exact, markup when it need not be
- **Do:** For a fixed boundary, send a lossless PNG mask matching the base image and say that changes stay inside the white area. For quick edits, send the original plus a copy marked in red.
- **Because:** Hard masks lock the pixels outside them.
- **Before:** `Change the window, don't touch the wall.`
- **After:** Base image + mask; `Fill only the white masked area with a round stained-glass window. Leave everything outside it untouched.`

### Nano Banana: Draft small, then upscale without a prompt
- **Do:** Iterate at 1K. When satisfied, use `task: "upscale"` with no text and no aspect ratio.
- **Because:** 8K costs about ten times as much as 1K per image. 8K upscaling needs an input of 2K or more.
- **Before:** Each draft at `8K`
- **After:** Drafts at `1K`, chosen image to `2K`, then `task: "upscale"` to `8K`

### Nano Banana: Tie an infographic to a search and an analysis
- **Do:** State what to look up, what to conclude, and how to draw it.
- **When:** With search switched on
- **Before:** `Infographic about Lyon weather.`
- **After:** `Look up this week's forecast for Lyon. Identify the warmest and wettest days. Draw a seven-column chart with those two highlighted.`

## Nano Banana: what tends to go wrong

- A mask with the wrong dimensions, a lossy format or no white pixel returns an error.
- The number of images returned may differ from the number requested.
