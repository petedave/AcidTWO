# AcidTWO User Guide

AcidTWO is a dual-voice acid synth and pattern sequencer for the M-VAVE FM-1. It runs two
independent ATEK303 voices from one MIDI input. Each voice has its own sound and MIDI channel;
effects and the internal pattern are shared.

## Quick start

1. Connect the FM-1 to USB and switch it on.
2. Connect your MIDI source to the FM-1's MIDI input. Send Voice A on channel 3 and Voice B on
   channel 4, the defaults.
3. Press **HOME** to see the overview, then turn **PRESETS** on a voice screen to choose a sound
   for that voice.
4. With **EXT MIDI** off, press **PLAY** to start the internal pattern. Press **SEQ** to make a
   new pattern.
5. Back up your patterns before installing firmware or restoring stock firmware.

The [browser emulator](https://petedave.github.io/AcidTWO/emu/) runs AcidTWO without an FM-1. The
[web installer](https://petedave.github.io/AcidTWO/install/) works in Chrome or Edge.

## Voices and MIDI routing

The FM-1 has one MIDI input, not separate MIDI sockets for the two voices. AcidTWO filters
incoming notes by channel and routes them like this:

| Voice | Name on screen | Default input channel | Stereo position |
| --- | --- | ---: | --- |
| Voice A | MIDI 1 | 3 | Left |
| Voice B | MIDI 2 | 4 | Right |

The dry voice outputs are hard-panned left and right. Delay and reverb are shared effects.
Each voice is monophonic: send notes on its channel and the newest note controls that voice.
Set the channels on your keyboard, groovebox, or DAW to match. The input channels can be changed
independently, or set to **OFF**.

### External MIDI setup

1. Press **GLO** to open **OPTIONS**. Holding **OCT-** while pressing **HOME** also opens it.
2. Turn **SELECT** to find **MIDI 1 INPUT**, **MIDI 2 INPUT**, or **EXT MIDI**.
3. Turn **K1** to choose a channel or switch the option on or off.
4. Press **HOME** or another button to leave OPTIONS and save the choice.

With **EXT MIDI** on, channel 3 (or the configured MIDI 1 INPUT) plays Voice A and channel 4
(MIDI 2 INPUT) plays Voice B. Incoming MIDI Start and Continue do not launch the internal
sequencer. MIDI Clock can still synchronize tempo-based effects. With EXT MIDI off, use PLAY,
SEQ, and the internal sequencer normally.

## Screens and controls

### HOME screens

Press **HOME** to cycle between:

1. **Overview** - both animated voice characters and the current sound names.
2. **Voice A / MIDI 1** - controls for the first voice.
3. **Voice B / MIDI 2** - controls for the second voice.

Voice A is cyan and Voice B is amber. On the overview:

| Encoder | Control |
| --- | --- |
| K1 | Voice A cutoff |
| K2 | Voice B cutoff |
| K3 | Tempo |
| K4 | Shared delay mix |

On either voice screen, the first bank is:

| Encoder | Filter / envelope bank |
| --- | --- |
| K1 | Cutoff |
| K2 | Resonance |
| K3 | Envelope modulation |
| K4 | Decay |

Press **SEL** on a voice screen to switch banks. The second bank controls that voice's **accent**,
**tuning**, **wave**, and **MIDI channel** on K1-K4. Press SEL again to return to the filter and
envelope bank. **ALGO** changes the selected voice's wave from any page.

Hold **SEQ** on a voice screen for about half a second, until the display indicates mutation, then
release it to mutate that voice's sound patch. This does not mutate the pattern or the other voice.
The overview shows the matching saved sound name, or **CUSTOM** when the patch has been edited.

### Page buttons

Each page button opens its own group of pages; press it again to move through that group:

| Button | Pages |
| --- | --- |
| **HOME** | Overview, Voice A, Voice B |
| **FX** | DRIVE, LOW CUT, CHORUS, DELAY, REVERB |
| **LFO** | LFO 1, LFO 2 |
| **EDIT** | Step editor, EUCLID, TURING, PATTERN, SEQ |
| **SEL** | Pattern list |
| **ENV** | Scales |
| **GLO** | OPTIONS |

**SELECT** controls tempo on the main pages. In the step editor it moves the selected step; in a
list it moves the selection. The header names the current page. The K1-K4 assignments follow the
page that is open.

### Effects

The effects are common to both voices and are saved with the pattern preset.

- **DRIVE** selects and adjusts the distortion. Available types include OVERDRIVE, RAT, FUZZ, and
  CRUSH.
- **LOW CUT** removes bass after DRIVE and before the other effects. It can be OFF or set to
  60, 90, 130, 190, 280, 400, or 600 Hz.
- **CHORUS** offers chorus, flanger, and phaser styles.
- **DELAY** is tempo-synchronized and has a shared mix control on the overview.
- **REVERB** is a stereo room effect, with decay, damping, size, and mix controls.

To hear an effect, raise its mix; lower it again to return toward the dry sound.

### LFOs

Press **LFO** to open LFO 1 and press again for LFO 2. Each has **DEPTH**, **WAVE**, **RATE**, and
**DEST** controls. The waves are sine, triangle, and smoothed random. Rates are synchronized to
tempo, from multi-bar cycles down to sixteenth notes. Destinations include cutoff, resonance,
envelope modulation, decay, accent, drive, delay mix, and reverb mix. LFO 1 starts at zero depth;
LFO 2 starts with resonance as its destination. LFOs follow the sequencer and external MIDI Clock.

## Playing and editing patterns

### PLAY, SEQ, and transport

- **PLAY** starts or stops the internal sequencer.
- Tap **SEQ** to generate a new pattern. If playback is running, the new pattern waits for the next
  bar; **NEXT** indicates a queued change.
- Hold **SEQ** for about half a second to request a mutation. While playing, it takes effect at the
  end of the pattern.
- **OCT- + REC** undoes the last pattern edit or mutation. It also cancels a queued sequence change.
- Incoming MIDI Clock can synchronize the sequencer. The internal tempo is shown on the main
  pages; the delay and LFOs follow the clock when it is present.

The generator alternates between the original acid-line algorithm and a riff generator. Riffs use
different rhythmic styles and motifs; a generated line is reproducible from its stored seed.
Generating a new pattern replaces unsaved sequence edits.

### Step editor

Open **EDIT** and select the editor page. Press **REC** to enter step editing. The FM-1's 16 white
keys represent the visible 16-step page:

- Tap a key to add a note or remove the note already there. A hard press adds an accent.
- Hold a key for roughly 0.4 seconds to select that step for knob editing.
- **K1** changes pitch by semitones; **K2** changes octave; **K3** chooses accent and/or slide;
  **K4** chooses REST, NOTE, or TIE.
- **SELECT** moves through the pattern. The visible page follows the cursor.
- The first four black keys select a 16-step page. Patterns can be up to 64 steps long.
- **OCT- + REC** undoes the last edit.

In EUCLID, REC stays on the Euclidean ring. From other EDIT pages it opens the step editor.
Step locks are separate from the saved pattern and are not stored in a preset.

### EUCLID

EUCLID lays hits around the sequence. Its four controls are:

| Encoder | EUCLID control |
| --- | --- |
| K1 | HITS |
| K2 | STEPS |
| K3 | ROTATE |
| K4 | ACCENTS |

HITS chooses how many steps play, STEPS sets the loop length, and ROTATE moves the hits around
the loop. ACCENTS changes the accents on those hits. Press **SEQ** on the EUCLID page to generate
a new line using the Euclidean rhythm.

### TURING

TURING changes the notes as the pattern plays while retaining its rhythm and articulation:

| Encoder | TURING control |
| --- | --- |
| K1 | LOCK - how often notes stay unchanged |
| K2 | NOTES - the number of notes in the repeating note loop, or ALL |
| K3 | RANGE - the pitch range for new notes |
| K4 | ACCENTS |

At 100% LOCK the notes stay unchanged. Lower LOCK values allow notes to change in the selected
scale. **OCT- + REC** restores the line from before TURING changes. The LOCK, NOTES, and RANGE
controls are performance settings; the changed notes can be saved as part of a pattern.

### PATTERN controls

The PATTERN page edits the current sequence from its stored seed:

| Encoder | Control |
| --- | --- |
| K1 | DENSITY |
| K2 | RANGE |
| K3 | ACCENTS |
| K4 | SLIDES |

DENSITY removes and restores generated steps without overwriting their notes. RANGE changes pitch,
ACCENTS changes accents, and SLIDES changes slides. These controls preserve manual edits and alter
only the attribute they control. Undo can restore the previous pattern state.

### SEQ page: length, rate, and swing

The SEQ page controls pattern length, tempo, rate, and swing. Length can be from 1 to 64 steps.
Rate changes the duration of a step without changing the tempo; supported rates range from one bar
to 1/32, including triplets. Swing delays the second step of each pair at supported straight rates.
Tempo-based delay and LFOs remain synchronized.

Hold **SEQ + OCT-** or **SEQ + OCT+** to halve or double the rate from any page. The rate is saved
with the pattern.

### Step loop

Hold **SEQ** and press two white keys to loop between those steps. The loop is temporary and is not
saved with the pattern. Press one white key while holding SEQ to cancel the loop and set the last
step. Loading a different pattern clears the loop.

## Scales and tuning

Press **ENV** to open the scale page. **SELECT** or K1 chooses a scale; K2 changes ROOT. The scale
list includes chromatic, acid, common musical scales, and microtonal scales. Notes entered from the
FM-1 keys outside the selected scale are fitted to the nearest scale note while stopped and in the
editor. During sequencer playback, keys transpose the pattern; incoming external MIDI notes are
not altered by the scale.

Scale and root are part of the pattern preset. If a pattern contains notes outside the chosen
scale, selecting a different scale maps them for playback; returning to CHROMATIC preserves their
chromatic pitches.

## Pattern presets

Presets store a pattern, both voice patches, effects, tempo, scale, root, and related sequence
settings. They do not store device-wide OPTIONS or temporary step locks.

- Turn **PRESETS** away from a voice screen to browse whole pattern presets. On a voice screen it
  loads only that voice's named sound.
- Press **SEL** to open or use the pattern list. While stopped, a selected pattern loads
  immediately; while playing, browsing can queue it for the end of the current pattern. Press SEL
  in the list to load the highlighted pattern immediately.
- The FM-1 has banks A and B of 64 patterns. **PRESETS** changes bank; SELECT or the first four
  black keys selects the visible group of 16. White keys load the corresponding pattern.
- Press **SAVE** and a white key to save the current pattern and both voice sounds to that slot.
  If the slot is occupied, press the same key again to confirm overwrite.
- **ENV** twice in the pattern list deletes the selected pattern; the first press warns.
- **OCT- + REC** undoes sequence edits; it does not restore a saved preset that has been overwritten.

Factory patches are installed only in empty slots; saved patterns are never overwritten. After the
original ATEK303 factory bank (slots 1-24), the preferred AcidTWO layout is ACID WRAITH, CHROME
FANG, VIOLET FOG, and SUB ZERO in slots 25-28; the five new sounds in slots 29-33; and LASER ACID,
SUBTERRANEAN, ACID BLOOM, and NIGHT DRIVER in slots 34-37. During an upgrade, existing factory
patches move to this layout only when their destination slots are empty. If a slot is occupied, the
pattern is preserved and any missing factory sound is placed in the next available slot.

The five new sounds are NEON TANGLE, GOBLIN JUICE, BUBBLE FREAK, MELT THE MOON, and ACID KRAKEN.

**OPTIONS > PATTERN LOADS** selects whether loading a pattern loads **ALL** settings (the default)
or **SEQ ONLY**. SEQ ONLY leaves the current sounds and effects in place.

## OPTIONS and backup

Press **GLO** or hold **OCT-** and press **HOME** to open OPTIONS. Turn SELECT to choose an option
and K1 to change it. These settings are device-wide, not saved in individual presets. Press HOME
or another button to close OPTIONS.

OPTIONS includes display color and contrast, MIDI input channels, EXT MIDI, pattern-loading
behavior, sound model, and MIDI timing settings. Review OPTIONS after installing if the FM-1 is
connected to an external sequencer.

Before installing firmware, use the [backup page](https://petedave.github.io/AcidTWO/backup/) to
save your patterns. The [web installer](https://petedave.github.io/AcidTWO/install/) can restore
the FM-1's stock firmware. Installing custom firmware is at your own risk.

## Browser emulator

Open the [online emulator](https://petedave.github.io/AcidTWO/emu/) in a modern browser to play
without hardware. To serve a local build from Terminal:

```sh
cd atek303
./build.sh --web
cd app/build/emu
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Edge. After rebuilding, force-refresh with
**Command-Shift-R** so the browser loads the new app.

## Version 1.0.3 factory presets

Version 1.0.3 places the four previously added sounds immediately after the original factory bank
and adds five new presets. The upgrade preserves saved patterns and only relocates a matching
factory preset into an empty destination slot.

## Version 1.0.2 and audio latency

Version 1.0.2 uses audio-ahead rendering to give short render spikes an extra buffer block of
headroom. This adds about **5.8 ms** of output latency. It may reduce clicks caused by brief render
spikes, but this needs to be confirmed on the FM-1. If clicks persist, note whether they happen
while playing or stopped, which control you changed, and whether the internal sequencer or external
MIDI was active.

For source, build instructions, and the ATEK303 feature history, see
[atek303/README.md](./README.md) and the [AcidTWO repository](https://github.com/petedave/AcidTWO).
