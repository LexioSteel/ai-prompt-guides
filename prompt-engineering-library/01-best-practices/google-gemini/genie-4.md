# Genie 4 (interactive worlds)
Last verified: 2026-12-22

Exact ID: `genie-4`. Released 19 November 2026, no shutdown date announced [GEM-15]. Interactions API and the AI Studio Live playground, with a paid key [GEM-38].

## Model purpose
Generates a world with sound that you move through in real time. [GEM-38]

## Context window
Sessions are limited to 120 seconds. Coherence declines after 60 to 90 seconds. [GEM-38]

## Reasoning or effort controls
None documented. [GEM-38]

## Parameters
- `world_setup`: opening text and an optional reference image. [GEM-38]
- `user_action`: W/A/S/D to move, arrow keys to look. E and space have no trained effect. [GEM-38]
- `input`: text sent during the session to change the world. [GEM-38]

## Output-format control
24 fps video with 48 kHz stereo sound. A reference image fixes the opening composition, palette and style. [GEM-38]

## Tool use
None described. [GEM-38]

## Practices
### 1. Open with a concrete first-person scene
- **Practice:** In the first sentence, say where you stand or sit and how you move. End with a sentence starting "Audio:".
- **Applies to:** `genie-4`, API and AI Studio
- **Why it works:** If the means of movement is missing, the model may invent a vehicle.
- **Example:**
  - Before: `An epic jungle adventure.`
  - After: `I am sitting in a wooden canoe, paddling down a narrow jungle river between mossy banks. Audio: paddle strokes, dripping leaves, distant birds.`
- **Evidence:** [GEM-38], T1, High

### 2. Do not write a trailer
- **Practice:** Describe continuous movement. Leave out cuts, scene changes and music.
- **Applies to:** `genie-4`, API and AI Studio
- **Why it works:** Cuts break the space, and music words become physical sounds.
- **Example:**
  - Before: `Dramatic synth music. Cut to the castle.`
  - After: `The path climbs steadily toward a castle on the ridge. Audio: gravel underfoot, wind.`
- **Evidence:** [GEM-38], T1, High

### 3. Attach rules to objects, placed at a distance
- **Practice:** Write `Rule:` sentences that link an action on a specific object to a result. Put the object far from the start and tell characters to wait.
- **Applies to:** `genie-4`, API and AI Studio
- **Why it works:** Triggers tied to a whole room fire immediately. Rules steer the world but are not guaranteed.
- **Example:**
  - Before: `When I enter the hall, the lights go out.`
  - After: `At the far end, far away from me, stands a brass lever. Rule: when I touch the lever, the lamps go out. A guard waits motionless until then.`
- **Evidence:** [GEM-38], T1, High

### 4. Bind important events to a key
- **Practice:** For events that must happen, map a key to an `input` text. Google recommends sending it 10 times at 150 ms intervals.
- **Applies to:** `genie-4`, API
- **Why it works:** Rules in the setup are only probabilistic.
- **Example:**
  - Before: `Rule: the bridge collapses at some point.`
  - After: Key Q sends `The bridge ahead cracks and falls into the river.`
- **Evidence:** [GEM-38], T1, High

### 5. Use a 16:9 image and plan a short visit
- **Practice:** Supply a 1280x720 landscape JPEG under 48 KB and design for 25 to 45 seconds. Keep important objects in view.
- **Applies to:** `genie-4`, API
- **Why it works:** Other shapes cause padding or invented walls. Objects out of view for about 8 seconds may change.
- **Example:**
  - Before: Portrait photo; two-minute tour that returns to the start
  - After: Landscape image; one 40-second forward walk with the key object always ahead
- **Evidence:** [GEM-38], T1, High

## Known failure modes
- Turning away and back shows a different version of the scene. [GEM-38]
- Real faces, public figures and brands can block or end a session. [GEM-38]
- Text steering takes 1 to 2 seconds, slower than keys. [GEM-38]

## Changes from the previous version
Not stated on the page opened. [GEM-38]
