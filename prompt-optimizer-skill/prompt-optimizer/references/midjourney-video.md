# Midjourney video: prompting and settings guide

Use when the target is Midjourney video (`--video`): animating a start image. Combine with `midjourney-general.md` for wording only; image parameters do not apply.

## Midjourney video settings

- **Only these work:** `--motion low`, `--motion high`, `--raw`, `--loop`, `--end <url>`, `--bs 1`, `2` or `4`. Use `--video` in Discord when starting from your own image.
- **Length:** 5 seconds, plus up to four extensions of 4 seconds each.
- **Shape:** follows the start image.
- **Resolution:** SD or HD; HD costs about three times as much.

## Midjourney video writing rules

### Midjourney video: Describe movement, not the picture
- **Do:** Use the prompt to say how the subject and camera move.
- **Before:** `a beautiful red fox in a snowy forest`
- **After:** `the fox turns its head toward the camera, snow drifts left, slow push in`

### Midjourney video: Match the motion setting to the shot
- **Do:** Choose `--motion low` for subtle scenes and `--motion high` for large subject or camera movement.
- **Because:** High motion moves more but can look glitchy or unrealistic.
- **Before:** `candle flickers --motion high`
- **After:** `candle flickers, smoke curls upward --motion low`

### Midjourney video: Set the last frame deliberately
- **Do:** Use `--loop` for a seamless repeat or `--end <url>` for a set destination.
- **Because:** Loop reuses the start frame as the end; `--end` supplies another.
- **Before:** `waves, make it loop`
- **After:** `waves roll in and pull back --loop`

### Midjourney video: Change the prompt between extensions
- **Do:** Use Extend Manual when the next four seconds need a different action.
- **Because:** Extend Auto repeats the original prompt; Manual lets you edit it.
- **Before:** one prompt listing three actions
- **After:** `she opens the door`, then on extension `she steps into the rain`

### Midjourney video: Test in SD with one clip
- **Do:** Use SD and `--bs 1` for tests, then raise either.
- **Because:** That costs about 2 GPU minutes, compared with 26 for four HD clips.
- **Before:** `sail fills with wind`, HD, batch 4
- **After:** `sail fills with wind --bs 1` in SD
