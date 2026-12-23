# Nano Banana image models
Last verified: 2026-12-23

One family of guides covers these models, so they share a file. Status: [GEM-15].

| Model | ID | Released | Status |
|---|---|---|---|
| Nano Banana 3 | `gemini-nano-banana-3` | 8 Dec 2026 | Current; Google's recommended image model [GEM-14] |
| Nano Banana 2.1 | `gemini-nano-banana-2.1` | 6 Oct 2026 | Available, no shutdown date |
| Nano Banana Pro | `gemini-3-pro-image` | 28 May 2026 | Available, no shutdown date |
| Nano Banana 2 Lite | `gemini-3.1-flash-lite-image` | 30 Jun 2026 | Available, no shutdown date |
| Nano Banana 2 | `gemini-3.1-flash-image` | 28 May 2026 | Available; replacement is Nano Banana 3 |
| Nano Banana (2.5) | `gemini-2.5-flash-image` | 2 Oct 2025 | Shuts down 15 Mar 2027; replacement is 2 Lite |

**Dating of the guidance.** The Nano Banana 3 developer guide and the API image page are current; the API page covers version 3 and was checked against its full text on 2026-12-23 [GEM-25]. The two general prompt guides [GEM-26] [GEM-27] were written for versions 2 and Pro.

## Model purpose
- **3:** generation and editing, with transparency, separate layers, editable SVG, masks, 8K output and visual measurement tasks. Paid tier only. [GEM-24]
- **2.1:** previous main model. [GEM-25]
- **Pro:** complex professional work, with mixed text and image output. [GEM-25]
- **2 Lite:** fastest and cheapest; not built for several references or multi-turn editing. [GEM-25]

## Context window
- Nano Banana 2: 131,072 input tokens. Pro: 65,536. Both output up to 32,768. [GEM-27]
- Version 3: 131,072 input and 65,536 output tokens [GEM-52]. Version 2.1: not stated in the pages opened.
- Reference images: up to 14. Versions 3, 2.1 and 2: 10 objects and 4 characters. Pro: 6 objects, 5 characters, 3 styles. `gemini-2.5-flash-image` works best with up to 3. [GEM-25]
- Video can be an input for 3, 2.1, 2 and 2 Lite, for example to make a poster from a clip. Audio cannot. [GEM-25]

## Reasoning or effort controls
| Model | Levels | Default |
|---|---|---|
| 3 and 2.1 | minimal, medium, high | medium |
| 2 Lite and 2 | minimal, high | minimal |
| Pro | always on | not stated |

Sources: [GEM-23] [GEM-24] [GEM-25]. On version 3, use `high` for several layers, hard masks and dense visual measurement [GEM-24].

## Parameters
- **`image_size`:** version 3 takes `1K` (API default), `2K`, `4K`, `8K` [GEM-24]. Versions 2.1 and Pro stop at 4K; 512px exists only on Nano Banana 2 [GEM-25]. Use an uppercase K.
- **`aspect_ratio`:** versions 3 and 2.1 accept 1:1, 1:4, 1:8, 2:3, 3:2, 3:4, 4:1, 4:3, 4:5, 5:4, 8:1, 9:16, 16:9 and 21:9. Without it, the output follows the input image, or is square. [GEM-25]
- **`background: "transparent"`** (version 3) needs PNG output, not JPEG. [GEM-24]
- **`image_config.task`** (version 3): `upscale` or `svg_layering`. [GEM-24]
- **`temperature`, `top_p`** (version 3): deprecated, and they affect only the text model, not the image. Use `thinking_level`. [GEM-25]
- **`max_output_tokens`:** not supported; leave it out. [GEM-23]

## Output-format control
Set size, ratio, transparency and file type with parameters, not prose. SVG and layer results are returned as separate steps [GEM-24]. Outputs carry a SynthID watermark [GEM-27].

## Tool use
Google Search and Image Search grounding are documented for 3 and 2.1; web photos of real people cannot be used [GEM-25]. SVG layering in version 3 cannot be combined with search or code execution [GEM-24].

## Practices
### 1. Describe a scene, not a list of keywords
- **Practice:** Write a short narrative covering subject, action, setting, composition and style. Start with a verb that names the operation.
- **Applies to:** Nano Banana family, app and API
- **Why it works:** Google says more detail gives more control. The verb tells the model whether to create, edit or combine (inference).
- **Example:**
  - Before: `fox, snow, realistic, 4k, beautiful`
  - After: `Create a photo of a red fox stepping through fresh snow at the edge of a pine forest at dawn, low angle, fox in the left third, quiet documentary style.`
- **Evidence:** [GEM-26], [GEM-27], T1, High

### 2. Direct it like a photographer
- **Practice:** Name shot type, camera angle, lens or camera, lighting setup, color treatment and materials.
- **Applies to:** Nano Banana family, app and API
- **Why it works:** These are the choices that define a photograph (inference).
- **Example:**
  - Before: `Professional photo of a watch.`
  - After: `Macro photo of a brushed-steel watch on dark slate, single softbox from the right, shallow depth of field, muted blue grade.`
- **Evidence:** [GEM-25], [GEM-27], T1, High

### 3. Say what should be there
- **Practice:** Describe the wanted result rather than listing what to avoid. Use exclusions only for precise edge artifacts.
- **Applies to:** Nano Banana 2 and Pro for the general rule; version 3 for exclusions in cut-outs
- **Why it works:** Naming an unwanted object can bring it into the scene (inference).
- **Example:**
  - Before: `A street with no cars and no people.`
  - After: `An empty street at dawn, bare asphalt, closed shutters.`
- **Evidence:** [GEM-27], [GEM-24], T1, High. The two guides differ; see "Conflicts" in the overview.

### 4. Quote the exact text and describe its lettering
- **Practice:** Put the words in quotation marks and describe the font. For long or uncertain copy, agree on the text in conversation first, then ask for the image.
- **Applies to:** Nano Banana family, app and API
- **Why it works:** It separates what to write from how it should look (inference).
- **Example:**
  - Before: `A poster for my jazz night.`
  - After: `Jazz concert poster. Headline "BLUE HOUR", bold condensed sans-serif, cream on navy. Below it, "Friday 9 pm" in a small light serif. No other text.`
- **Evidence:** [GEM-26], [GEM-27], [GEM-24], T1, High

### 5. Localize by naming the language and culture
- **Practice:** Write the prompt in one language and name the target language and region. If wording matters, supply the approved translation in quotes.
- **Applies to:** Nano Banana family, app and API
- **Why it works:** Supplying the text removes the translation risk (inference).
- **Example:**
  - Before: `Make a French version.`
  - After: `Keep the layout. Replace the headline with "Le café, sans attendre" and adapt the street background to Lyon.`
- **Evidence:** [GEM-26], [GEM-27], T1, High

### 6. Give each reference image a role
- **Practice:** Say what each image supplies (structure, texture, face, style), name recurring characters, then describe the new scene.
- **Applies to:** Nano Banana family except 2 Lite, app and API
- **Why it works:** The model knows what to take from each image (inference).
- **Example:**
  - Before: `Combine these.`
  - After: `Use image 1 for the chair's shape and image 2 for the fabric. Render that chair in a bright living room.`
- **Evidence:** [GEM-26], [GEM-27], [GEM-25], T1, High

### 7. Edit one thing and state what stays
- **Practice:** Change one element per turn and say explicitly what must not change.
- **Applies to:** Nano Banana family except 2 Lite, app and API
- **Why it works:** The text acts as a mask that limits the edit.
- **Example:**
  - Before: `Make it better and change the jacket.`
  - After: `Change only the jacket to dark green wool. Keep the face, pose, lighting and background exactly as they are.`
- **Evidence:** [GEM-27], [GEM-26], T1, High

### 8. For transparency, use the parameter and never mention a background
- **Practice:** Set `background: "transparent"` with PNG. Leave out words such as "checkerboard" or "white background". Ask for clean edges with no outline, glow or shadow. Keep the setting on later edit turns.
- **Applies to:** `gemini-nano-banana-3`, API
- **Why it works:** Describing a background asks the model to draw one (inference).
- **Example:**
  - Before: `Logo of a kettle on a transparent checkerboard background.`
  - After: `background: "transparent"`; `Flat icon of a red kettle, clean edges, no outline, glow or drop shadow.`
- **Evidence:** [GEM-24], T1, High

### 9. Number layers and lock their positions
- **Practice:** List three to six layers from back to front, one element in each, and require every element to keep its canvas position and scale. Use `high` thinking.
- **Applies to:** `gemini-nano-banana-3`, API
- **Why it works:** Layers are aligned to one canvas; without a lock an element may be recentered or resized.
- **Example:**
  - Before: `Give me this poster in layers.`
  - After: `Three full-canvas layers. Layer 0: night sky only. Layer 1: only the tower, transparent elsewhere. Layer 2: only the title. Keep each element at its original position and size.`
- **Evidence:** [GEM-24], T1, High

### 10. Use a mask when the boundary must be exact, markup when it need not be
- **Practice:** For a fixed boundary, send a lossless PNG mask matching the base image and say that changes stay inside the white area. For quick edits, send the original plus a copy marked in red.
- **Applies to:** `gemini-nano-banana-3`, API
- **Why it works:** Hard masks lock the pixels outside them.
- **Example:**
  - Before: `Change the window, don't touch the wall.`
  - After: Base image + mask; `Fill only the white masked area with a round stained-glass window. Leave everything outside it untouched.`
- **Evidence:** [GEM-24], T1, High

### 11. Draft small, then upscale without a prompt
- **Practice:** Iterate at 1K. When satisfied, use `task: "upscale"` with no text and no aspect ratio.
- **Applies to:** `gemini-nano-banana-3`, API
- **Why it works:** 8K costs about ten times as much as 1K per image. 8K upscaling needs an input of 2K or more.
- **Example:**
  - Before: Each draft at `8K`
  - After: Drafts at `1K`, chosen image to `2K`, then `task: "upscale"` to `8K`
- **Evidence:** [GEM-24], T1, High

### 12. Tie an infographic to a search and an analysis
- **Practice:** State what to look up, what to conclude, and how to draw it.
- **Applies to:** Models with search grounding, API
- **Why it works:** It separates getting the facts from designing the picture (inference).
- **Example:**
  - Before: `Infographic about Lyon weather.`
  - After: `Look up this week's forecast for Lyon. Identify the warmest and wettest days. Draw a seven-column chart with those two highlighted.`
- **Evidence:** [GEM-27], [GEM-25], T1, High

## Known failure modes
- Invalid masks return a 400: wrong dimensions, lossy format or no white pixel. [GEM-24]
- SVG layering works for a single turn only. [GEM-24]
- Heavy requests need a timeout of about 300 seconds. [GEM-24]
- The number of images returned may differ from the number requested. [GEM-25]
- Best results come in 15 listed languages, including English, French, German, Spanish (Mexico), Japanese and Chinese. [GEM-25]

## Changes from the previous version
Version 3 adds 8K, true transparency, multi-layer output, editable SVG, direct upscaling, hard masks and dense visual measurement, at the same price as 2.1 [GEM-24]. Version 2.1 raised the default thinking level from `minimal` to `medium` [GEM-25].
