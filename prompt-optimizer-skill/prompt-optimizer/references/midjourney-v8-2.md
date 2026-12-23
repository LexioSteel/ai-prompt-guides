# Midjourney V8.2 and V8.1: prompting and settings guide

Use when the target is Midjourney V8.2 (`--v 8.2`) or V8.1 (`--v 8.1`). V8.2 is bolder and more creative. Combine with `midjourney-general.md`.

## Midjourney V8.2 and V8.1 settings

- **Prompt length:** keep it under 1,024 characters; longer prompts are shortened and reworded.
- **Resolution:** `--sd` (default), `--hd` (ratio up to 4:1), or Draft on the web.
- **Thinking:** only as a rerun in the web menu, V8.2 only.
- **Remove:** `--oref`, `--ow`, `--q`, `--turbo`, `--thinking`, `::` weights. For tiling in one direction, use V9.
- **Edits:** see `midjourney-edit-model.md`.
- **Personalization:** name the profile with `--p <ID>`; plain `--p` uses the newest profile.

## Midjourney V8.2 and V8.1 writing rules

### Midjourney V8.2: Keep the whole prompt under 1,024 characters
- **Do:** Cut secondary description until the prompt fits, or move to V9.
- **Before:** a 1,800-character scene brief `--v 8.2`
- **After:** a 700-character version with subject, setting, light and framing only, or the full brief on `--v 9`

### Midjourney V8.2: Use Thinking rerun on near misses
- **Do:** When an image is close but an element is missing or malformed, choose Rerun > Thinking. Choose Rerun > Standard for a fresh set.
- **When:** Web
- **Because:** It compares the result with the prompt and generates attempts that fix omissions. Accuracy, lettering and coherence improve. It works on standard and edited V8.2 images.
- **Before:** rewrite `two violinists and a cellist` after one player goes missing
- **After:** keep the prompt and run Thinking rerun

### Midjourney V8.2: Explore in Draft on the web
- **Do:** Turn on Draft to test wording, then use Vary for an SD version or Upscale to regenerate in HD.
- **When:** Web only
- **Because:** Draft gives 24 images for about half the GPU time of an SD prompt.
- **Before:** `tea tin label, botanical --hd`, run repeatedly
- **After:** `tea tin label, botanical` in Draft, then Upscale the best one
