# Genie 4 (interactive worlds): prompting and settings guide

Use when the target is Genie 4 (`genie-4`): a world with sound that a person moves through in real time.

## Genie 4 settings

- **`world_setup`:** opening text and an optional reference image, which fixes composition, palette and style.
- **`user_action`:** W/A/S/D to move, arrow keys to look. E and space do nothing.
- **`input`:** text sent during the session to change the world; it takes 1 to 2 seconds to act.
- **Length:** 120 seconds at most; the world stays coherent for about 60.

## Genie 4 writing rules

### Genie 4: Open with a concrete first-person scene
- **Do:** In the first sentence, say where you stand or sit and how you move. End with a sentence starting "Audio:".
- **Because:** If the means of movement is missing, the model may invent a vehicle.
- **Before:** `An epic jungle adventure.`
- **After:** `I am sitting in a wooden canoe, paddling down a narrow jungle river between mossy banks. Audio: paddle strokes, dripping leaves, distant birds.`

### Genie 4: Do not write a trailer
- **Do:** Describe continuous movement. Leave out cuts, scene changes and music.
- **Because:** Cuts break the space, and music words become physical sounds.
- **Before:** `Dramatic synth music. Cut to the castle.`
- **After:** `The path climbs steadily toward a castle on the ridge. Audio: gravel underfoot, wind.`

### Genie 4: Attach rules to objects, placed at a distance
- **Do:** Write `Rule:` sentences that link an action on a specific object to a result. Put the object far from the start and tell characters to wait.
- **Because:** Triggers tied to a whole room fire immediately. Rules steer the world but are not guaranteed.
- **Before:** `When I enter the hall, the lights go out.`
- **After:** `At the far end, far away from me, stands a brass lever. Rule: when I touch the lever, the lamps go out. A guard waits motionless until then.`

### Genie 4: Bind important events to a key
- **Do:** For events that must happen, map a key to an `input` text. Send it 10 times at 150 ms intervals.
- **Because:** Rules in the setup are only probabilistic.
- **Before:** `Rule: the bridge collapses at some point.`
- **After:** Key Q sends `The bridge ahead cracks and falls into the river.`

### Genie 4: Use a 16:9 image and plan a short visit
- **Do:** Supply a 1280x720 landscape JPEG under 48 KB and design for 25 to 45 seconds. Keep important objects in view.
- **Because:** Other shapes cause padding or invented walls. Objects out of view for about 8 seconds may change.
- **Before:** Portrait photo; two-minute tour that returns to the start
- **After:** Landscape image; one 40-second forward walk with the key object always ahead

## Genie 4: what tends to go wrong

- Looking away and back shows a different version of the scene.
- Real faces, public figures and brands can block the session.
