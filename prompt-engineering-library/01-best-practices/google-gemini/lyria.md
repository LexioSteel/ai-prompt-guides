# Lyria music models
Last verified: 2026-12-23

| Model | ID | Released | Status [GEM-15] |
|---|---|---|---|
| Lyria 4 | `lyria-4` | 15 Dec 2026 | Current |
| Lyria 3.5 | `lyria-3.5` | 3 Sep 2026 | Available; Google points to it for image-to-music [GEM-14] |
| Lyria 3 Clip | `lyria-3-clip-preview` | 25 Mar 2026 | Preview |
| Lyria 3 Pro | `lyria-3-pro-preview` | 25 Mar 2026 | Preview; replacement is Lyria 3.5 |

Lyria RealTime (`lyria-realtime-exp`) was shut down on 15 December 2026 with no rerouting [GEM-15].

**Sources by version.** The DeepMind prompt guide [GEM-28] is current and links to `lyria-4`. The current API page [GEM-51] covers Lyria 4. The older ones [GEM-03] [GEM-29] cover versions 3.5 and 3 Clip.

## Model purpose
- **Lyria 4:** music generation and editing [GEM-14]: songs up to 5 minutes, section edits, separate stems, covers and extensions [GEM-28].
- **Lyria 3.5:** full songs, from text and up to 10 images. [GEM-29]
- **Lyria 3 Clip:** fixed 30-second clips, useful for cheap drafts. [GEM-29]

## Context window
No prompt-length limit in the pages opened. Lyria 4 audio references: 5 to 20 seconds for a style clip. [GEM-28]

## Reasoning or effort controls
None documented. Lyria plans sections, tempo, instruments and lyrics itself before generating. [GEM-28]

## Parameters
Lyria 3.5 returns MP3 by default and WAV on request through `response_format` [GEM-29]. 

Lyria 4 [GEM-51]:
- Songs of about 45 seconds to 5 minutes. State the length in the prompt.
- MP3 by default; WAV through `response_format`.
- One instrumental audio reference per request, 3 to about 307 seconds long; vocals in it are blocked.
- `previous_interaction_id` edits an earlier song. Change one stem per request.
- Not supported: images, `system_instruction` (400), thinking settings, tools, batch and caching.

## Output-format control
Set length, structure, tempo and key in the prompt. Documented range: 50 to 200 BPM, up to 5 minutes. [GEM-28]

## Tool use
None described.

## Practices
### 1. Lead with genre and era
- **Practice:** Start with genre and period. You can blend genres within a song. Describe sound and production instead of naming an artist.
- **Applies to:** All Lyria models, app and API
- **Why it works:** Genre anchors the other choices (inference). Requests for a specific artist's voice are blocked by safety filters.
- **Example:**
  - Before: `Something energetic for a workout, like that famous DJ.`
  - After: `1990s UK drum and bass with jazz chords, dry punchy drums, energetic, for a workout.`
- **Evidence:** [GEM-28], [GEM-03], [GEM-29], T1, High

### 2. Name instruments and how they are played
- **Practice:** State the instrument, the playing technique and the studio sound. For a single stem, describe only that instrument.
- **Applies to:** All Lyria models, app and API
- **Why it works:** Lyria chooses the arrangement itself unless told otherwise.
- **Example:**
  - Before: `Calm folk song.`
  - After: `Calm folk song: fingerpicked acoustic guitar, close-miked, with a bowed cello answering each vocal line.`
- **Evidence:** [GEM-28], [GEM-03], T1, High

### 3. Give tempo, key, length and mood
- **Practice:** Use exact values when you need them: BPM, key, duration. Add one or two mood words.
- **Applies to:** All Lyria models, app and API. Lyria 3 Clip is always 30 seconds
- **Why it works:** These are documented musical controls.
- **Example:**
  - Before: `A sad, slow piano piece.`
  - After: `Solo piano ballad, 68 BPM, D minor, 2 minutes, melancholic and intimate.`
- **Evidence:** [GEM-28], [GEM-03], T1, High

### 4. Map sections and time key events
- **Practice:** List the sections in order and give a timestamp to important changes.
- **Applies to:** Lyria 4 and 3.5, app and API
- **Why it works:** It tells the model how the song should develop.
- **Example:**
  - Before: `A dance track with a good drop.`
  - After: `[0:00-0:15] Intro, pads only. [0:15-0:30] Build, add snare rolls. [0:30] Full drop. [1:30] Outro, remove one layer at a time.`
- **Evidence:** [GEM-28], [GEM-29], T1, High

### 5. Keep lyrics apart from directions
- **Practice:** Put words after `Lyrics:`, tag each section, and put backing echoes in parentheses. To have Lyria write the lyrics, give a premise, imagery and tone limits.
- **Applies to:** Lyria 4, 3.5 and 3 Clip, app and API
- **Why it works:** The separation keeps directions from being sung (inference).
- **Example:**
  - Before: `Make a song that says we are going home tonight.`
  - After: `Indie pop. Lyrics: [Chorus] We are going home tonight (home tonight)`
- **Evidence:** [GEM-28], [GEM-29], [GEM-03], T1, High

### 6. Say "instrumental" if you want no singing
- **Practice:** Ask for instrumental only. For a voice without words, ask for humming. Otherwise describe register, texture, delivery and language.
- **Applies to:** All Lyria models, app and API
- **Why it works:** Most song genres get vocals by default.
- **Example:**
  - Before: `Lo-fi study beat.`
  - After: `Lo-fi study beat, 80 BPM, instrumental only, no vocals.`
- **Evidence:** [GEM-28], [GEM-29], T1, High

### 7. Prompt in the language you want sung
- **Practice:** Write the prompt in the lyric language, or name the language explicitly.
- **Applies to:** Lyria 3.5 and 3 Clip (prompt language); Lyria 4 (named language)
- **Why it works:** Lyrics follow the prompt's language.
- **Example:**
  - Before: `A chanson about rain.`
  - After: `Une chanson douce sur la pluie à Lyon, voix de femme, accordéon.`
- **Evidence:** [GEM-29], [GEM-28], T1, High

### 8. Give uploaded audio a role
- **Practice:** Say what each clip is for (style, melody, rhythm, voice) and what must stay unchanged. Use only audio you have rights to.
- **Applies to:** Lyria 4, app and API
- **Why it works:** The same clip could be a style reference or a part to keep (inference).
- **Example:**
  - Before: `Use this riff.`
  - After: `Keep the uploaded guitar riff exactly as recorded. Add bass, drums and a brass section around it.`
- **Evidence:** [GEM-28], T1, High

### 9. Edit a named section or a window of at least 10 seconds
- **Practice:** Target a whole section, or 10 seconds or more, and name the stem to add, remove or replace.
- **Applies to:** Lyria 4, app and API
- **Why it works:** Google says longer windows give cleaner transitions than very short edits. The rest stays locked.
- **Example:**
  - Before: `Fix second 42.`
  - After: `In verse 2 only, remove the drums and add soft hand percussion. Leave everything else unchanged.`
- **Evidence:** [GEM-28], T1, High

### 10. Draft on Clip before a full song
- **Practice:** Test the style on Lyria 3 Clip, then send the refined prompt to Lyria 3.5.
- **Applies to:** `lyria-3-clip-preview`, `lyria-3.5`, API
- **Why it works:** Lyria 3.5 cannot refine a result over several turns, so the prompt must be right first.
- **Example:**
  - Before: Ten full-length attempts
  - After: Four 30-second clips with different instruments, then one full song from the best prompt
- **Evidence:** [GEM-29], T1, High

## Known failure modes
- Results differ between identical requests. [GEM-29]
- Requests for artist voices or copyrighted lyrics are blocked. [GEM-29]
- Vocals appear when "instrumental" was not stated: this is the default. [GEM-28]

## Changes from the previous version
Lyria 4 adds multi-turn editing, stems, audio references and extension up to 5 minutes [GEM-28]. Lyria 3.5 is single-turn only [GEM-29].
