# GPT Image 2.6 (`gpt-image-2.6-sunburst`, `gpt-image-2.6-flare`)

Last verified: 2026-12-22

Status: both active, as are `gpt-image-2.5-sunburst` and `gpt-image-2.5-flare`; `gpt-image-2` is deprecated [OAI-04]. The current guide is written for 2.6 [OAI-17]; no 2.5-specific prompting guidance was found in it.

## Model purpose
Flare: the faster option. Sunburst: more detail and precise edits. Test Flare first with your existing prompts [OAI-17].

## Context window
Not applicable or not stated in the guide [OAI-17].

## Reasoning or effort controls
`complexity` (`low`, `medium`, `high`; default `high`) controls planning before rendering. High for open-ended designs, low for targeted edits [OAI-17].

## Parameters (supported / unsupported)
- `quality`: `auto`, `low`, `medium`, `high`, `xhigh`, `max` [OAI-17].
- `size`: `auto` or, for example, 1024x1024, 1536x1024, 1024x1536; custom sizes in multiples of 16, ratio 1:3 to 3:1 [OAI-17].
- `background`: `auto`, `opaque`, `transparent` [OAI-17].
- Unsupported: `input_fidelity` on edits (omit it) and `reasoning.summary` [OAI-17].

## Output-format control
`output_format`: `png`, `jpeg`, `webp`; `svg` and `gif` for generations. `output_compression` only with JPEG and WebP. SVG needs `n=1` and no streaming [OAI-17].

## Tool use
Markup edits: a transparent PNG overlay the size of the first image marks the target; omit `mask` [OAI-17].

## Practices

### 1. Order the brief: subject, composition, style, constraints
- **Practice:** Use labeled lines for complex requests. Choose whatever layout is easy to read and update; no special syntax is needed.
- **Applies to:** GPT Image 2.6, API
- **Why it works:** Ordered parts are easier to change one at a time (inference).
- **Example:**
  - Before: "cool poster for a jazz night, blue, retro, trumpet"
  - After: "Subject: trumpet player in profile. Composition: left third, empty right side. Style: two-color screen print. Constraints: no text, no logos."
- **Evidence:** [OAI-17], T1, High

### 2. Name visible facts, not moods
- **Practice:** Specify materials, light, color, medium, scale and atmosphere. Say "photorealistic" if you want it. Treat camera specs as look cues, not physics.
- **Applies to:** GPT Image 2.6, API
- **Why it works:** Visible properties can be rendered and checked; mood words cannot (inference).
- **Example:**
  - Before: "A lonely, epic lighthouse."
  - After: "Photorealistic lighthouse, tiny against a wide grey sea, low fog, one warm window, desaturated blue."
- **Evidence:** [OAI-17], T1, High

### 3. Quote exact text
- **Practice:** Put wording in quotes, give position and typography, spell unusual words by letter, say it appears once, and forbid other text. Use medium or high quality for small text, then proofread.
- **Applies to:** GPT Image 2.6, API
- **Why it works:** Small or dense text can still be misspelled.
- **Example:**
  - Before: "Add the cafe name."
  - After: "At top center, bold serif, once only: \"QUAYLE\" (Q-U-A-Y-L-E). No other text."
- **Evidence:** [OAI-17], T1, High

### 4. In edits, say what changes and what stays
- **Practice:** Write "change only X", then list what to preserve: identity, pose, camera angle, light, contrast, saturation, nearby objects. Exclude logos and watermarks.
- **Applies to:** GPT Image 2.6, edits, API
- **Why it works:** Unlisted attributes can drift.
- **Example:**
  - Before: "Make the sofa green."
  - After: "Change only the sofa fabric to dark green. Keep the room, camera angle, shadows, cushions and color balance identical."
- **Evidence:** [OAI-17], T1, High

### 5. Number reference images and assign roles
- **Practice:** Identify each input by number and purpose.
- **Applies to:** GPT Image 2.6 with several inputs, API
- **Why it works:** It prevents blending of subject and style sources (inference).
- **Example:**
  - Before: "Combine these."
  - After: "Image 1: the person, keep the face. Image 2: jacket only. Image 3: color palette only."
- **Evidence:** [OAI-17], T1, High

### 6. Iterate one change at a time and restate the invariants
- **Practice:** Feed the last output back, request one change, and repeat the constraints. Reuse a fixed character description across scenes.
- **Applies to:** GPT Image 2.6, API
- **Why it works:** Results drift across rounds, and "same style as before" loses detail.
- **Example:**
  - Before: "Same as before but at night, with rain and a dog."
  - After: "Change day to night. Keep the girl (red coat, short black hair, round glasses), framing and brush texture." (add rain in the next round)
- **Evidence:** [OAI-17], T1, High

### 7. Request real transparency in both prompt and parameter
- **Practice:** Ask for an isolated subject and set `background="transparent"` with PNG or WebP. Repeat this in later edits and inspect the alpha channel.
- **Applies to:** GPT Image 2.6, API
- **Why it works:** A checkerboard drawn into the picture is not transparency.
- **Example:**
  - Before: "Mug on a transparent checkerboard."
  - After: "Isolated mug, no background, no shadow." with `background="transparent"`
- **Evidence:** [OAI-17], T1, High

## Known failure modes
Misspelled small text; wrong labels or invented figures in diagrams and slides; historical inaccuracies; drift over iterations. Pixel-identical regions need compositing from the original [OAI-17].

## Changes from the previous version
Migrate by saving a baseline, running identical inputs on the new model, changing one setting at a time, and tracking retries and cost per accepted image [OAI-17].
