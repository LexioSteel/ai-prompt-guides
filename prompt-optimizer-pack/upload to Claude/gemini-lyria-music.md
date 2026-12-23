# Lyria (Google music models): prompting and settings guide

Use when the target is Lyria 4 (`lyria-4`, default: songs, edits, stems, covers), Lyria 3.5 (`lyria-3.5`: single-turn songs, also from images) or Lyria 3 Clip (`lyria-3-clip-preview`: 30-second drafts). Move Lyria 3 Pro prompts to Lyria 3.5.

## Lyria settings

- **Length and tempo:** state them in the prompt. Lyria 4 makes about 45 seconds to 5 minutes, at 50 to 200 BPM. Clip is always 30 seconds.
- **File type:** MP3 by default; WAV through `response_format`.
- **Audio reference (Lyria 4):** one instrumental clip per request, 3 to about 307 seconds; 5 to 20 seconds suits a style clip. Vocals in it are blocked.
- **Edits (Lyria 4):** `previous_interaction_id`, one stem per request. Lyria 3.5 cannot be refined over several turns.
- **Images:** up to 10 on Lyria 3.5; none on Lyria 4.
- **Remove on Lyria 4:** `system_instruction`, thinking settings, tools.

## Lyria writing rules

### Lyria: Lead with genre and era
- **Do:** Start with genre and period. You can blend genres within a song. Describe sound and production instead of naming an artist.
- **Before:** `Something energetic for a workout, like that famous DJ.`
- **After:** `1990s UK drum and bass with jazz chords, dry punchy drums, energetic, for a workout.`

### Lyria: Name instruments and how they are played
- **Do:** State the instrument, the playing technique and the studio sound. For a single stem, describe only that instrument.
- **Because:** Lyria chooses the arrangement itself unless told otherwise.
- **Before:** `Calm folk song.`
- **After:** `Calm folk song: fingerpicked acoustic guitar, close-miked, with a bowed cello answering each vocal line.`

### Lyria: Give tempo, key, length and mood
- **Do:** Use exact values when you need them: BPM, key, duration. Add one or two mood words.
- **When:** Lyria 3 Clip is always 30 seconds
- **Because:** The model responds directly to these controls.
- **Before:** `A sad, slow piano piece.`
- **After:** `Solo piano ballad, 68 BPM, D minor, 2 minutes, melancholic and intimate.`

### Lyria: Map sections and time key events
- **Do:** List the sections in order and give a timestamp to important changes.
- **When:** Lyria 4 and 3.5
- **Because:** It tells the model how the song should develop.
- **Before:** `A dance track with a good drop.`
- **After:** `[0:00-0:15] Intro, pads only. [0:15-0:30] Build, add snare rolls. [0:30] Full drop. [1:30] Outro, remove one layer at a time.`

### Lyria: Keep lyrics apart from directions
- **Do:** Put words after `Lyrics:`, tag each section, and put backing echoes in parentheses. To have Lyria write the lyrics, give a premise, imagery and tone limits.
- **Before:** `Make a song that says we are going home tonight.`
- **After:** `Indie pop. Lyrics: [Chorus] We are going home tonight (home tonight)`

### Lyria: Say "instrumental" if you want no singing
- **Do:** Ask for instrumental only. For a voice without words, ask for humming. Otherwise describe register, texture, delivery and language.
- **Because:** Most song genres get vocals by default.
- **Before:** `Lo-fi study beat.`
- **After:** `Lo-fi study beat, 80 BPM, instrumental only, no vocals.`

### Lyria: Prompt in the language you want sung
- **Do:** Write the prompt in the lyric language, or name the language explicitly.
- **When:** Lyria 3.5 and 3 Clip (prompt language); Lyria 4 (named language)
- **Because:** Lyrics follow the prompt's language.
- **Before:** `A chanson about rain.`
- **After:** `Une chanson douce sur la pluie à Lyon, voix de femme, accordéon.`

### Lyria: Give uploaded audio a role
- **Do:** Say what each clip is for (style, melody, rhythm, voice) and what must stay unchanged. Use only audio you have rights to.
- **When:** Lyria 4
- **Before:** `Use this riff.`
- **After:** `Keep the uploaded guitar riff exactly as recorded. Add bass, drums and a brass section around it.`

### Lyria: Edit a named section or a window of at least 10 seconds
- **Do:** Target a whole section, or 10 seconds or more, and name the stem to add, remove or replace.
- **When:** Lyria 4
- **Because:** Longer windows give cleaner transitions than very short edits. The rest stays locked.
- **Before:** `Fix second 42.`
- **After:** `In verse 2 only, remove the drums and add soft hand percussion. Leave everything else unchanged.`

### Lyria: Draft on Clip before a full song
- **Do:** Test the style on Lyria 3 Clip, then send the refined prompt to Lyria 3.5.
- **Because:** Lyria 3.5 cannot refine a result over several turns, so the prompt must be right first.
- **Before:** Ten full-length attempts
- **After:** Four 30-second clips with different instruments, then one full song from the best prompt

## Lyria: what tends to go wrong

- Requests for an artist's voice or copyrighted lyrics are blocked. Describe the sound instead.
- Vocals appear unless the prompt says "instrumental".
