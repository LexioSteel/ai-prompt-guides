# Gemini Robotics ER 2: prompting and settings guide

Use when the target is `gemini-robotics-er-2-preview`, or `gemini-robotics-er-2-streaming-preview` for continuous audio and video: pointing, tracking, planning paths and calling robot functions.

## Gemini Robotics ER 2 settings

- **`thinking_level`:** `minimal`, `low`, `medium`, `high` (default). Use `medium` when speed matters.
- **Points:** `[y, x]`, scaled 0 to 1000.
- **JSON:** structured outputs on the standard version only; on the streaming version, state the JSON shape in the prompt.
- **Tools:** the streaming version has only function calling and Search.
- **Context:** 131,072 tokens in, 65,536 out.

## Gemini Robotics ER 2 writing rules

### Gemini Robotics ER 2: Define the coordinate format and a maximum count
- **Do:** Ask for JSON with a point and a label, state the order and scale, and limit the number of items.
- **Because:** The vertical value comes first, which differs from the usual x, y order.
- **Before:** `Where are the tools?`
- **After:** `Point to up to 5 tools. Return JSON: [{"point": [y, x], "label": "name"}], values 0-1000.`

### Gemini Robotics ER 2: Use everyday words and try synonyms
- **Do:** Describe the object as you would to a person. If it is not found, try another common name.
- **Because:** The model responds to natural language, and wording affects detection.
- **Before:** `Locate the M6 hex fastener driver.`
- **After:** `Point to the screwdriver.` If missed: `Point to the hand tool with the red handle.`

### Gemini Robotics ER 2: Zoom in on small objects
- **Do:** Crop or enlarge unclear areas before asking, and improve light and contrast.
- **Because:** Lighting and low contrast affect detection.
- **Before:** Full-room image; `Read the gauge.`
- **After:** Cropped gauge; `Read the needle position and unit.`

### Gemini Robotics ER 2: Use one prompt per step
- **Do:** Split a complex task into separate prompts.
- **Before:** `Clear the table and sort everything.`
- **After:** `List the objects on the table.` then `Point to the cup handle.` then `Plan a path to the tray.`

### Gemini Robotics ER 2: Average repeated answers for precision
- **Do:** Ask the same spatial question several times and average the coordinates.
- **Before:** One query for a grasp point
- **After:** Five identical queries; use the mean and reject the result if they disagree widely

## Gemini Robotics ER 2: what tends to go wrong

- It invents objects when the prompt is ambiguous or the scene unusual. Physical safety stays with the operator.
