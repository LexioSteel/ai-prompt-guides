# Gemini Robotics ER 2
Last verified: 2026-12-23

| Model | ID | Status [GEM-15] |
|---|---|---|
| Robotics ER 2 | `gemini-robotics-er-2-preview` | Preview, released 30 Jul 2026 |
| Robotics ER 2 Streaming | `gemini-robotics-er-2-streaming-preview` | Preview, released 30 Jul 2026 |

The guide was checked against its full text on 2026-12-23 [GEM-39].

## Model purpose
Visual and spatial reasoning for robots: pointing, tracking, planning paths, judging progress in video, and calling robot functions. The streaming version handles continuous audio and video. [GEM-39]

## Context window
131,072 input and 65,536 output tokens (ER 2). [GEM-39]

## Reasoning or effort controls
`minimal`, `low`, `medium`, `high` (default) [GEM-23]. The guide's examples use `high`, while its limitations section suggests `medium` to balance speed and quality [GEM-39].

## Parameters
No sampling advice on the page opened. [GEM-39]

## Output-format control
Points are `[y, x]`, scaled 0 to 1000. State the JSON shape you want. Structured outputs work on ER 2, not on the streaming version. [GEM-39]

## Tool use
ER 2: function calling, code execution, computer use, file search, Maps, Search and URL context. Streaming: function calling and Search only. [GEM-39]

## Practices
### 1. Define the coordinate format and a maximum count
- **Practice:** Ask for JSON with a point and a label, state the order and scale, and limit the number of items.
- **Applies to:** `gemini-robotics-er-2-preview`, API
- **Why it works:** The vertical value comes first, which differs from the usual x, y order.
- **Example:**
  - Before: `Where are the tools?`
  - After: `Point to up to 5 tools. Return JSON: [{"point": [y, x], "label": "name"}], values 0-1000.`
- **Evidence:** [GEM-39], T1, High

### 2. Use everyday words and try synonyms
- **Practice:** Describe the object as you would to a person. If it is not found, try another common name.
- **Applies to:** Both ER 2 models, API
- **Why it works:** The model responds to natural language, and wording affects detection.
- **Example:**
  - Before: `Locate the M6 hex fastener driver.`
  - After: `Point to the screwdriver.` If missed: `Point to the hand tool with the red handle.`
- **Evidence:** [GEM-39], T1, High

### 3. Zoom in on small objects
- **Practice:** Crop or enlarge unclear areas before asking, and improve light and contrast.
- **Applies to:** Both ER 2 models, API
- **Why it works:** Lighting and low contrast affect detection.
- **Example:**
  - Before: Full-room image; `Read the gauge.`
  - After: Cropped gauge; `Read the needle position and unit.`
- **Evidence:** [GEM-39], T1, High

### 4. Use one prompt per step
- **Practice:** Split a complex task into separate prompts.
- **Applies to:** Both ER 2 models, API
- **Why it works:** Each step can be checked before the robot acts (inference).
- **Example:**
  - Before: `Clear the table and sort everything.`
  - After: `List the objects on the table.` then `Point to the cup handle.` then `Plan a path to the tray.`
- **Evidence:** [GEM-39], T1, High

### 5. Average repeated answers for precision
- **Practice:** Ask the same spatial question several times and average the coordinates.
- **Applies to:** `gemini-robotics-er-2-preview`, API
- **Why it works:** Averaging reduces random error (inference).
- **Example:**
  - Before: One query for a grasp point
  - After: Five identical queries; use the mean and reject the result if they disagree widely
- **Evidence:** [GEM-39], T1, High (the rejection rule is an inference)

## Known failure modes
Invented objects with ambiguous prompts or unusual scenes; slower answers with large images or high thinking. Operators remain responsible for physical safety. [GEM-39]

## Changes from the previous version
ER 1.6 was shut down on 31 August 2026 [GEM-15]. ER 2 improves spatial reasoning, video moment finding and multi-step tool use, according to Google [GEM-39].
