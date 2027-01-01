# AcidTWO for the FM-1

Custom firmware based on the **ATEK303** voice engine for the M-VAVE FM-1 running **fm1-base**.
It retains the ATEK303 engine and sequencer; the firmware and interface are branded AcidTWO.
License: GPL-3.0-or-later.

[Read the AcidTWO user guide](./USER-GUIDE.md) for MIDI setup, voice and sound selection, presets,
sequencing, and the browser simulator.

Try the [browser emulator](https://petedave.github.io/AcidTWO/emu/), install from the
[web flasher](https://petedave.github.io/AcidTWO/install/), or read the
[online guide](https://petedave.github.io/AcidTWO/manual/).

## The AcidTWO variant

- Two independently channel-filtered voices from the FM-1's single MIDI input, configurable in
  OPTIONS > MIDI as **MIDI 1 INPUT** (default channel 3) and **MIDI 2 INPUT** (default channel 4);
  each voice has its own sound patch and screen, and their dry outputs are hard-panned left and right.
- HOME cycles through an overview and the two voice screens. On a voice screen, K1–K4 edit
  cutoff/resonance/envelope/decay; press SEL to switch to accent/tuning/wave/channel. ALGO selects
  that voice's oscillator and holding SEQ mutates that voice's patch. The overview's two cutoff
  controls, tempo, and delay mix offer quick shared controls.
- The overview and voice screens use an animated, jumping AcidTWO smiley with arms; MIDI 1 and
  MIDI 2 use distinct colors.
- On a MIDI 1 or MIDI 2 voice screen, turn the PRESETS encoder to load only that channel's sound
  from a named preset slot. This does not change the pattern or the other voice; turn it on the
  overview or another screen to browse and load whole presets as before. The overview shows each
  voice's current sound name (or CUSTOM after editing). To keep a new sound for later, save the
  current pattern as a preset; it stores both voice sounds together.
- To meet the audio deadline with both voices, each engine uses 2× oversampling, with the
  anti-alias filter tuned for that rate; cutoff coefficients refresh every four samples.
- In OPTIONS > GLO, EXT MIDI prevents START/CONTINUE from launching the internal sequencer and
  routes Note On/Off messages by channel to their respective voices. MIDI Clock remains available
  to sync the delay. Turn EXT MIDI off to use the sequencer and its GENERATE/MUTATE actions.
- Presets store separate patches for both voices without increasing the fixed-size preset record.
  Existing ACID2 presets are migrated in memory on first edit.
- The new factory patches include **LASER ACID**, **SUBTERRANEAN**, **ACID BLOOM**,
  **NIGHT DRIVER**, **ACID WRAITH**, **CHROME FANG**, **VIOLET FOG**, and **SUB ZERO**, plus
  **NEON TANGLE**, **GOBLIN JUICE**, **BUBBLE FREAK**, **MELT THE MOON**, and **ACID KRAKEN**.
  The four established update sounds are placed in slots 25-28, followed by the five new sounds in
  slots 29-33; factory patterns never replace saved user patterns.
- Build with `./build.sh`; the package is named `AcidTWO.fwsc`. On macOS, follow `base/README.md`
  to use the Linux toolchain in Docker.

## ATEK303 baseline (version 1.7.3, 2026-12-29)

AcidTWO 1.0.3 moves the four established update sounds next to the original factory bank and adds
five new factory presets without overwriting user patterns. Version 1.0.2 enables fm1-base's
audio-ahead rendering mode, giving brief render spikes an extra 256-frame block of headroom at the
cost of 5.8 ms of audio latency; hardware testing is still needed to confirm whether this reduces
the reported clicks. AcidTWO's first public firmware package was version 1.0.0. The ATEK303
baseline this fork started from was version 1.7.3, released for the FM-1 and SMK-37 PRO with a
separate package for each.
That baseline added SEQUENCER ON/OFF and passed the computer's clock through the SMK-37 MIDI OUT;
1.7.2 added
CONTRAST with any color and SCENE; 1.7.1 added the full screen reader on the SMK-37. Javier tested
it on both devices. Version 1.7 added:

- **DENSITY no longer changes notes**: lowering it removes steps while retaining their notes,
  accents, and slides; raising it restores them. RANGE, ACCENTS, and SLIDES change only their own
  attributes and preserve manual edits. Test: `app/tests/density.txt`.
- **OPTIONS > SOUND MODEL**: A CLASSIC (the original) and B CIRCUIT. **SLIDE TIME**: AUTO
  (120 ms in A, 23 ms in B), 23, 60, 120, or 220 ms. The settings record advances to OPT5;
  OPT4, OPT3, and OPT2 migrate automatically. Test: `app/tests/model.txt`.
- **Effects**: CRUSH in DRIVE, PHASER in CHORUS, delay up to 1.2 s, and Fune's ROOM reverb in
  place of the plate, with SIZE replacing PRE-DELAY. Presets still load, but reverb and delay do
  not sound identical to version 1.6.1. Test: `app/tests/fx17.txt`.
- **EUCLID** (in EDIT) and the **USB browser display** (issue #2).
- **LOW CUT**, the ninth page: removes bass after DRIVE and before the other effects (OFF, 60, 90,
  130, 190, 280, 400, and 600 Hz; 12 dB per octave). It is saved with the preset in previously
  unused bits, so older presets load with it OFF and sound bit-identical when it is OFF.
  Test: `app/tests/lowcut.txt`.
- **Two LFOs**: on the FM-1, press LFO (K1–K4 replace F1–F4). On the SMK-37, **ARP** opens LFO 1,
  and another press opens LFO 2. F1 DEPTH (0 by default, so it starts off), F2 WAVE (SINE, TRI,
  smoothed RANDOM), F3 RATE (always tempo-synced: 8, 4, 2, or 1 bars; 1/2, 1/4, 1/8, or 1/16),
  and F4 DEST (CUTOFF, RESO, ENV MOD, DECAY, ACCENT, DRIVE, DLY MIX, and REV MIX; LFO 2 starts
  at RESO). PLAY starts them; they stay aligned to the steps, including with MIDI Clock. They add
  to the knob or step lock, and two LFOs targeting the same control add together. DEPTH at 100%
  spans half the knob's range in either direction. Settings are saved with the preset in unused
  record bytes, so old presets load with the LFOs off and sound bit-identical while they remain
  off. On the SMK-37, mutate slides and accents with **OCT- + ARP**. The LFO pages show a waveform
  in place of the cyclist, with the current phase centered (at 1/16 the wave stays still while
  its marker moves) and the other LFO behind it in gray. Tests: `app/tests/smk37_lfo.txt` and
  `fm1_lfo.txt`.
- **Step loop** (SMK-37 only): hold SEQ and press two pads to loop between them on the visible
  16-step page. Pressing one pad alone cancels the loop and leaves STEPS unchanged; the sequence
  keeps counting in the background and returns to the right step. The loop is not saved; loading
  another pattern or setting STEPS below its start cancels it. SEQ + one pad still sets the last
  step, now when released. Test: `app/tests/smk37_loop.txt`.
- **Effect, LOW CUT, and LFO step locks** (FM-1, with its keyboard above the knobs): press a pad
  and move a fader on its page. While the pad is held, the dial turns purple and shows the step's
  value; a white dot marks the knob's value. DLY MIX and REV MIX locks act as sends, so a step's
  echo continues after the step ends. Like other locks, these are not saved with the pattern.
  Test: `app/tests/smk37_locks_fx.txt`.
- **Octave while recording** (SMK-37 only): in SEQ REC and LIVE REC, OCT- and OCT+ transpose the
  keyboard without transposing the sequence. Test: `app/tests/smk37_rec_oct.txt`.
- **FM-1: each button opens its own pages** (29/12): HOME (VCF, VOICE), FX (DRIVE, LOW CUT,
  CHORUS, DELAY, REVERB), LFO (LFO 1, LFO 2), EDIT (editor, EUCLID, TURING, PATTERN, SEQ), SEL
  (patterns), and ENV (scales); press again to open the next tab. FX and LFO remember the last
  tab. **SELECT no longer changes pages; it controls TEMPO** (the step in the editor, and list
  navigation in lists). WAVE is only in ALGO; SCALE and ROOT are in ENV.
- **FM-1: patterns on the keys** (29/12), like the SMK-37 banks: two banks of 64. **SEL** opens
  the list; a white key loads a pattern (while playing, it waits for the current pattern to end,
  without changing tempo). **SELECT** or the first four black keys selects the visible 16;
  **PRESETS** selects bank A or B; **hold SEL + keys** makes a chain of up to 32 patterns in a
  loop (not saved); **press ENV twice** to delete. **SAVE + a white key** saves to that slot; if it
  is occupied, press the same key again to confirm, then SELECT chooses another name. Each
  pattern also stores its sound. Unsaved edits revert when you return to a pattern, until power
  off. K1–K4 control the last page opened in HOME, FX, or LFO. Test: `fm1_patterns.txt`.
- **FM-1: SEQ** creates a new line when released; after holding it for half a second (the display
  says SEQ MUTATE), it **mutates** the current line. While playing, a new line waits for the next
  bar and a mutation waits until the pattern ends (NEXT); OCT− + REC cancels either action.
- **FM-1: hold SEQ + white keys**, on any page: press two keys to loop between those steps
  without changing STEPS or the pattern; one key cancels the loop and sets the last step. As on
  the SMK-37, the loop is not saved and loading another pattern clears it. Test: `fm1_loop.txt`.
- **FM-1: OPTIONS > PATTERN LOADS**: ALL (default) loads the pattern and its sound; SEQ ONLY
  loads only the sequence. Saved OPTIONS are preserved. Test: `fm1_loads.txt`.
- **The screen on a computer, on both devices**: use the web editor's SCREEN tab (Chrome or Edge),
  or use the animated strip in OBS, rendered on the computer (`tools/banda`, one program per
  device). The FM-1 strip now also displays its LFOs.
- **FM-1, REC: step sequencer.** In EUCLID it stays on the ring; from other pages it opens the
  editor. The 16 white keys are the steps: tap to add a note (a hard press adds an accent) and tap
  again to remove it. Hold a key for over 0.4 s to select that step; K1–K4 edit it (in EUCLID,
  hold the key to edit the step; release it to use the EUCLID knobs). Test: `fm1_steps.txt`.
  **Undo moved from REC to OCT− + REC.**
- **FM-1, ARP: step locks.** Hold a white key and turn K1–K4 to lock that page's controls (ALGO
  locks the wave). HOME, FX, and LFO change pages without releasing the key; ARP + the held key
  clears its locks. In EDIT pages, the screen does not change: while the key is held, K1–K4 still
  control the last visible HOME, FX, or LFO page. Notes are unchanged. Locks are not saved with
  the preset, as on the SMK-37. Test: `fm1_locks.txt`. On both devices, the first four black keys
  select the 16-step pages.
- **FM-1: EUCLID with HITS, STEPS, ROTATE, and ACCENTS**, plus its ring; SEQ generates a Euclidean
  line there. SEQ no longer needs a double press, and LOCK is gone (a preset saved with LOCK loads
  without it). Test: `fm1_euclid.txt`.
- **TURING**: on the FM-1, the third EDIT tab, with LOCK, NOTES, RANGE, and ACCENTS on K1–K4
  (test: `fm1_turing.txt`). On the SMK-37, it is the third SEQ screen (EUCLID, SEQUENCER, TURING;
  `<` and `>` also navigate them): the line's notes form a loop that changes as it plays, like
  Music Thing's Turing Machine. F1 LOCK: at 100%, the line stays unchanged; below that, each note
  may change to another note in the scale (at 50%, one in four; at 0%, all notes). F2 NOTES sets
  the loop length, 1–16 or ALL; with 5 notes over 8 steps, their positions change each loop.
  F3 RANGE sets how high they can go. Rhythm, accents, slides, and step locks are untouched; this
  runs on top of EUCLID. A pattern always loads with LOCK at 100% and NOTES at ALL; the saved
  pattern is not changed, and OCT− + REC restores the previous line. NOTES displays the note
  loop instead of the steps. LOCK, NOTES, and RANGE are not saved; notes are. Test:
  `app/tests/smk37_turing.txt`.
- **RATE** (FM-1, with SWING, on the SEQ page: K3 and K4) sets step duration: 1 BAR, 1/2, 1/4,
  1/8, 1/8T, 1/16 (the previous default), 1/16T, or 1/32. **Hold SEQ + `<` or `>`** to halve or
  double the rate from any screen; **F4** on SEQUENCER and in the editor cycles through all eight
  values (F4 used to be SLIDES on SEQUENCER, which remains on K8). Tempo does not change: delay,
  LFOs, and MIDI Clock keep running, including with external MIDI Clock. From PLAY, steps stay
  aligned to their grid, so returning to 1/16 restores synchronization. RATE is saved with the
  pattern in a previously unused byte; older patterns load at 1/16. Tests: `app/tests/smk37_rate*.txt`.
- **Knobs after recording** (SMK-37 only): notes recorded in SEQ REC or LIVE REC are retained,
  but DENSITY can remove and restore them, while ACCENTS and SLIDES apply their own settings.
  Notes added manually with a pad remain. **Hold a pad + K1–K8 and OCT** also work during SEQ REC
  and in the editor. In a tied step, accent, slide, and octave apply to the whole note. While a
  pad is held, the page does not change if more than 16 steps are playing. Test:
  `smk37_rec_knobs.txt`.
- **SMK-37 button assignments**: **PATCH** switches between VCF and VOICE; **PARA** opens SEQ and
  PATTERN (the step editor is OCT− + PARA); **BT** opens the preset list and loads the highlighted
  preset within it (save with OCT− + BT, or FADER BANK + pad); **SCALE** opens scales.
- **SCALE: 46 scales.** On the FM-1, **ENV** opens and closes the screen: SELECT or K1 navigates
  the list; K2 changes ROOT (test: `fm1_scales.txt`). On the SMK-37, press SCALE. CHROMATIC is
  first, followed by seven groups: ACID, MODES, MINOR, MAJOR, EAST, TENSE, and MICRO. `<`, `>`,
  F1, or the MOD wheel (up goes to the beginning on both devices) navigates the list; F2 changes
  ROOT (K6 remains DENSITY). Press SCALE again to return. Below the list is one octave, as on the
  original system: the scale is blue, the tonic has a dot, sequenced notes are white, and played
  notes are purple; the note or chord name is shown. The voice is monophonic: a chord is displayed
  and sent over MIDI, but only the last key sounds. The ten MICRO scales tune each degree in
  cents (shown on its key), including when played; MIDI sends the nearest semitone. A chromatic
  pattern (including the classics) maps to the nearest scale notes and returns intact in
  CHROMATIC. Patterns saved with a new scale are not readable by older firmware. Tests:
  `smk37_scales.txt` and `smk37_scales_classic.txt`.
- **Keys follow the selected scale** (FM-1, while stopped and in the editor; while playing they
  transpose): a key outside the selected scale plays the nearest scale note (ties go down). This
  applies to playing, MIDI, LIVE REC, SEQ REC, the editor, and pad + key. The SCALE octave shows
  what is sounding. CHROMATIC and USER allow all notes. Incoming external MIDI and transposition
  while the sequencer is running are unchanged. Test: `smk37_fit.txt`.
- **USER 1–8: custom tunings** (SMK-37 only), at the end of the SCALE list. Load them in the web
  editor's TUNINGS tab by dropping a Scala `.scl` (with an optional `.kbm`) or `.tun` file, then
  choosing a name, octave, and slot. The tuning is stored in flash sectors `0xB2000` and `0xB3000`,
  with a backup. Every key has its own pitch; MIDI sends the key number. Empty or deleted slots
  use CHROMATIC. A pattern stores the slot number, not the tuning. No user tunings are bundled
  with the firmware. The editor calculates the tuning; firmware stores only 128 pitches (SysEx
  30–34, `app/app.c`). Tests: `node tests/tunings.mjs` (reader) and `app/tests/smk37_tune.txt`
  (firmware; writes the first tuning with `--script`). To use locally, run `python3 -m http.server`
  in this folder and open `http://localhost:8000/editor/` in Chrome.
- **CHORD: EUCLID only in EUCLID** (SMK-37 only): on other screens CHORD creates an ACID line. In
  EUCLID it avoids repeating the last three hits, rarely uses 4 or 8, and seeks three distinct
  notes. Test: `app/tests/smk37_chord_kind.txt`.
- **CHORD waits for the pattern end** (SMK-37 only): while playing, a new sequence (CHORD) and
  mutations (hold CHORD, NOTE REPEAT, OCT− + ARP) take effect at step 1, with NEXT shown in amber
  while pending. When stopped or in a chain, they happen immediately. OCT− + REC cancels them.
  Test: `smk37_next.txt`.
- **SWING** (SMK-37 only): hold **SEQ + K1** to set swing from 50% (straight) to 75%; 66% is a
  triplet. The second of every two steps arrives later. It applies to 1/8, 1/16, and 1/32 steps,
  but not triplets or steps of 1/4 or longer. It appears on the startup road (amber when not
  straight) and is saved with RATE in the pattern. The grid does not move: CLOCK OUT and LFOs stay
  straight, and swing also works with external clock. Tests: `smk37_swing.txt` and
  `smk37_swing_clock.txt`.
- **LIVE REC** (SMK-37 only): press **SEQ REC + SEQ PLAY** together. The sequence keeps playing
  while your playing is recorded, quantized to the nearest step, with note length determined by
  how long you hold each key (in whole steps). Recording does not stop playback. A new note
  replaces any note it overlaps; knob movements are not recorded. Keys do not transpose during
  recording. CHORD and NOTE REPEAT apply the last note's accent and slide; SEQ + the last C clears
  the line; REC ends recording while playback continues; PLAY stops; OCT− + REC undoes the whole
  take. REC flashes and LIVE REC appears in red at the top. Test: `app/tests/smk37_live.txt`.
- **Always know where you are**: next to the battery, a theme-colored box displays the current
  page or screen name in black (VCF, DELAY, LFO 1, EUCLID, OPTIONS, etc.). The pattern name stays
  at the left; a longer message temporarily replaces it.
- **Two alternating generators**: the original line generator (v5, from VCV) and a new one (v7,
  `acid_generate_riff`) create lines with a repeating 4-, 8-, or 16-step motif and a changed
  ending. It has seven styles (hypnotic, sparse, melodic, rolling, bouncy, long notes, and
  offbeat), and a style is not repeated until four of its lines have passed. Probabilities are
  derived from aggregate statistics of the 34 lines in `classics.h` (`tools/riff_corpus.py` →
  `app/dsp/riff_corpus.h`). The first version (v6) appeared two times out of three, and 61% of
  lines used only one or two distinct notes; now that is 21%, or 33% with v5 alone. Each pattern
  remembers which generator created it; older patterns are unchanged. Tests:
  `app/tests/riff.txt`, `tests/pattern_riff.c`, and `tests/pattern_variety.c`.
- **Factory acid classics** (`app/classics.h`), with playful names: 16 occupy FM-1 slots 17–32
  (unused by saved patterns), and 34 are in SMK-37 BANK B (B1–B34). A/B pairs are the two lines
  from the same track. Step data comes from published tables; the sounds are ours. Details and
  sources are in `docs/clasicos.md`. SMK-37 adds eight from Hardfloor and ten more referencing
  The Prodigy, Jeff Mills, Nathan Fake, Aphex Twin, and Plastikman. Test:
  `app/tests/smk37_classics.txt`. **They have not yet been compared with the records.**
- **BANK A and BANK B** (SMK-37 only): 64 patterns each. Hold KNOB BANK and press OCT− for A or
  OCT+ for B; the screen remains open when released. Hold FADER BANK for the same selection while
  saving. Press OCT± alone to move by 16 within a bank. A is the user's original bank; B contains
  the classics and can also be recorded to. B is read directly from flash (`0xA1000`–`0xB1FFF`,
  two copies per group of eight), using only 1 KB of RAM. USB backup includes only A; the web
  editor includes both. Test: `app/tests/smk37_banks.txt`.
- **fm1-base** advances from `e07ebca` to `d5d27c6`, including the newer FM-1 display.
- Strict-emulator measurement at 360 MHz with all effects enabled: 60% CPU, versus 68% for
  version 1.6.1.

## Status (2026-12-01): version 1.6.1

- **OPTIONS > FINE TUNING > CUTOFF MIN** (issue #4): set the CUTOFF floor to 314 Hz (the original
  303 value; sounds the same as version 1.6), 60 Hz, or 30 Hz; the top remains 2394 Hz. At 30 Hz,
  with ENV MOD at 0 and CUTOFF at minimum, output is −45 dB in the simulator: nearly silent, as
  on a TD-3, but not completely, because the 303 envelope always opens the filter slightly. This
  is a device option, not a preset setting, so no preset changes. The OPTIONS record advances to
  OPT4; OPT3 (versions 1.5 and 1.6) and OPT2 migrate automatically (tested by loading Javier's
  real FM-1 flash in the simulator). Test: `app/tests/cutmin.txt`; also tested on a real FM-1.

## Status (2026-12-01): version 1.6

- **Web editor** (`editor/index.html`, at <https://animatek.github.io/FM1-Animatek/atek303/editor/>):
  connect the FM-1 over USB from Chrome or Edge (Web MIDI). It resembles the VCV modules and uses
  their six colors. SOUND shows all 32 controls on one panel, in both directions, and a display of
  the preset, the touched control, or the FM-1-tempo bike ride; it also has PLAY, GENERATE, LOCK,
  MUTATE, and UNDO. STEP EDIT is a 303 pattern sheet with four pages, edited by dragging. PRESETS
  can load, save, rename, and delete presets and `.atek` / `.atekbank` files. It uses no resources
  when disconnected. Protocol details are in `EDITOR-PROPUESTA.md` and `app/app.c` (the web
  editor's SysEx).
- **The editor adapts to the device**: it queries device capabilities (MORE, 40) and displays
  supported features. Both devices have LOW CUT and an OPTIONS tab with the full menu; SMK-37
  also has RATE, SWING, both LFOs, EUCLID and TURING (in STEP EDIT), banks A/B, and TUNINGS. The
  FM-1 version 1.6.1 remains unchanged. An FM-1 bank of 32 loads into the first 32 SMK-37 slots.
  Step locks are not supported, and “Play it here” uses the FM-1 version. Test:
  `app/tests/smk37_editor.txt`.
- **Play in the browser without an FM-1**: “Play it here” starts the browser version (from `play/`)
  in the editor. It uses fm1-base's `midi` component (`emu = ["midi"]` in `fm1.toml`), and the
  editor controls it over the same SysEx protocol. Presets are saved in the browser (shared with
  “Try it”). When an FM-1 is connected, the editor switches to it and browser audio stops; only
  one plays at a time. Computer keys play notes (A W S E D F T G… from C; Z/X change octave).
  It also works on mobile by touch in browsers with AudioWorklet; the FM-1 requires Web MIDI
  (Chrome or Edge).
- **The road is the pattern**: each step is a section of the road markings (gray for a note, amber
  for an accent, cyan for a slide, dark for a rest); the current step passes beneath the bike.
- **Build from a clean clone**: fm1-base is a submodule in `base/`, pinned at `e07ebca`, and the
  scripts are executable so The Firmware Hub can build it (VIBE FM player).
- **15 factory presets**: SNAKE SMILE, ACIDTRAK, and MELODIIIEEE202 were added to the original
  12, from Javier's FM-1 USB backup dated 12/01 (`backups/presets/javier-2026-12-01.bak`). That
  backup contains only bank B (slots 9–16; bank A had never been saved to its flash).
  `tools/factory_from_backup.py --base app/factory_presets.h` takes the missing bank and startup
  state from the previous header. All 15 match the FM-1 byte-for-byte; a new FM-1 and the browser
  editor start with them.
- Tested on a real FM-1 on 12/01 (M-Flasher, with two flash backups before each install); 13
  simulator tests (including new `sysex.txt` and `sysex_seq.txt`) and editor tests against
  `fm1-live --usb`.

## Status (2026-11-30): version 1.5

- **Dials**: the main page shows K1–K4 in a row, like the controls below the display. Each has a
  270° arc (amber for K1–K2, blue for K3–K4), a needle, and a value below. The step strip and
  header note were removed.
- **The ride**: above the dials, a cyclist in a yellow shirt (original artwork inspired by
  Bicycle Day, 1943) pedals at sequencer tempo, including external clock, through 12 biomes:
  mountain, taiga, aurora tundra, autumn forest, meadow, Mediterranean, desert, savanna, jungle,
  river, beach, and city, about 16 bars each. STOP pauses it.
- **Startup intro** (3.5 s; any key skips it): the cyclist enters and biomes pass by until the
  mountain; sky and ground fill the screen with ATEK303 and ANIMATEK, then recede to reveal the
  main screen.
- **Lightweight rendering**: the scene runs at 10 fps with un-antialiased shapes (6 ms per frame
  in the emulator). During playback, the header redraws only when the preset, PLAY, or NEXT
  changes; turning a knob redraws only the dials (7.5 ms). The first version redrew everything
  on every sixteenth note and eventually overloaded the FM-1.
- **UZZ module colors**: OPTIONS > COLOR offers the six colors in Animatek's VCV palette (BLUE,
  ORANGE, GREEN, PURPLE, CYAN, ROSE), with each screen blue replaced by the corresponding color
  at the same brightness, as in the modules. Dials use the theme; amber is reserved for notices
  (NEXT, OVERWRITE).
- **OPTIONS > CONTRAST** (ON/OFF, since 1.7.2) supports every COLOR with pure black, white, and
  the selected color. Meaning is never conveyed by color alone: accents are taller, slides end in
  a point, ties are lines, and selected steps are filled. Step locks are purple (cyan with PURPLE
  and ROSE themes). The yellow of 1.7.1 is now the seventh COLOR, YELLOW; existing CONTRAST users
  migrate to YELLOW with CONTRAST ON and SCENE NOTES.
- **OPTIONS > SCENE** (1.7.2): choose what appears above the dials, RIDE (the cyclist) or NOTES
  (the 16 steps with their notes), in any color. The OPTIONS record advances to OPT8; older
  versions migrate automatically.
- **The computer clock passes through the SMK-37** (1.7.3): with CLOCK OUT on, USB clock messages
  (pulses, Start, Continue, Stop) also go to MIDI OUT, never back to USB. Each pulse is sent 5.8 ms
  after arrival, preserving its timing. Works with SEQUENCER off too. Test:
  `app/tests/smk37_clock_thru.txt`.
- **OPTIONS > SEQUENCER** (ON/OFF, 1.7.3; requested in issue #6): OFF turns the synth into a
  sound module for an external sequencer. Neither PLAY nor incoming Start launches the internal
  sequencer; incoming notes always sound, while MIDI Clock drives only delay and LFOs (Start
  resets them). After 2 s without clock, they return to TEMPO. The record advances to OPT9.
  Tests: `app/tests/seq_off.txt` and `smk37_seq_off.txt`.
- **Page menu without lines**: tabs are separated by dots, the current page uses the theme color,
  and “2/8” appears at the right.
- **SMK-37 as an external sequencer**: everything is sent over USB and the MIDI OUT mini-jack.
  Sequencer notes (SEQ NOTES OUT, on by default; accents use velocity 127, others 80; a slide
  overlaps the next note) and clock (CLOCK OUT) are sent on time, not in audio blocks; a key that
  transposes the sequence is not sent. With OPTIONS > KNOB CC OUT enabled: K1–K5 send CC 74–78;
  K6–K8 (DENSITY, ACCENTS, SLIDES) send 81–83; OCT− sends TUNE 79, WAVE 80, and VOLUME 85; MOD
  sends 1; PITCH sends pitch bend; LFO 1/2 send 20/21 (64 at rest). A step lock sends its
  control's CC just before its note, then the next step restores the knob value. F1–F4 are not
  sent unless FADER CC OUT is enabled (CC 16–19).
- **MIDI**: incoming CC mappings match outgoing mappings (74 cutoff, 75 resonance, 76 env mod,
  77 decay, 78 accent, 79 tune, 80 wave; CC 71 is unused). **OPTIONS > KNOB CC OUT** (off by
  default) sends K1–K4 over USB as CC 74–77 with the value of the parameter they control on that
  page. OPTIONS are preserved across the OPT2-to-OPT3 format migration from version 1.4.
- Tested on a real FM-1 on 11/30 (M-Flasher, with two flash backups before each install); 11
  simulator tests, including new `cc.txt`.

## Status (2026-11-20): version 1.4

- **Screen reader** with Charles Vestal's [FM-1 Screen Reader](https://charlesvestal.github.io/fm1-reader/)
  (issue #1, requested by João Durães): connect the FM-1 over USB, open the page in Chrome or Edge,
  and hear the display read aloud with its own voice or VoiceOver, NVDA, Orca, or TalkBack. It
  announces the page and its four controls when they change, each control as it turns, the
  step editor (note, ACC, SLD, TIE), preset list and position, OPTIONS, SAVE, PLAY/STOP, and the
  loaded preset (LOADED, or NEXT if it waits for the pattern to end). It also announces actions
  that did not happen. Words are in `app/words.tsv` → `words/2c594af1a0.json` on GitHub Pages.
- Tested on a real FM-1 on 11/20 with `fm1_reader.py` while playing; a new simulator test,
  `reader.txt` (10 tests total), and the fm1-reader audit all passed without errors.
- Also includes version 1.3's CLK OFFSET, which was not released separately.

## Status (2026-11-14): version 1.3

- **OPTIONS > CLK OFFSET** (MIDI section): −40 to +40 ms in 1 ms steps, to align the sequencer
  with external MIDI Clock. Negative values advance each step before the clock requests it
  (using a measured and smoothed step duration; the first step after Start remains on time);
  positive values delay it. **Default: −16 ms**, aligned with a Digitakt over TRS.
- Saved OPTIONS from version 1.2 reset once to defaults because the format changes to `OPT2`.
- Nine simulator tests, including the new `clkofs.txt`.

## Status (2026-11-08): version 1.2

- **WAVE offers 14 oscillators**: SAW, SAW+SUB, FAT, DETUNE+SUB, SHINE, METAL, GROWL, BREATH,
  WILD, OCTAVES, OCT UP, FIFTH UP, SQR+SUB, and SQUARE. These are the ATEK303 VCV recipes and
  Roland TB-3-style basses (oscillators only), implemented in original code: an extra layer before
  the filter with a tunable sine, another waveform with sync and detuning, noise, ring, and
  cross-modulation. SAW and SQUARE are the endpoints, so older presets sound unchanged.
- **ALGO** selects the waveform from any page.
- **Editor**: K1 semitone, K2 octave, K3 ACC/SLIDE, K4 gate; SELECT moves through the full pattern.
- **EDIT** cycles editor → SEQ page → PATT page; **GLO** opens OPTIONS; LOCK moves to **OCT− + SEQ**.
- **Preset list**: SEL loads immediately, including during playback; the 16 white keys are presets.
- Tested on a real FM-1 on 11/08 (installed with `--classic`; presets preserved); eight simulator tests.

## Status (2026-11-07): version 1.1

- **64 steps** across four pages, using UZZ-VCV-RACK generator v5 (the same pattern as VCV with
  the same seed). While playing, SEQ takes effect at the next bar; a preset loads at the end of
  the current pattern (NEXT appears in amber).
- **Page-based editor**: SELECT chooses the page's 16 steps, K4 selects the page, K1 sets gate,
  K2 octave, K3 semitone, and OCT− + K4 sets length (the controls changed in version 1.2; see above).
- **12 factory presets from Javier** (`app/factory_presets.h`, from his USB backup); a new FM-1
  starts at preset 01. Save screen offers OVERWRITE? NO / YES. USB backup and restore:
  `fm1_backup.py --magic AT64`.
- **OPTIONS** (OCT− + HOME): color, MIDI channels, sequencer notes and USB clock, plus the ATEK303
  VCV fine tuning (see “Options”).
- **Battery** at top right and an output **limiter** (+3 to +6 dB average gain, without hard clipping).
- External MIDI Clock stays aligned to the DAW (step 2 lands on pulse 7). The fm1-emu plugin
  receives no DAW clock (the plugin does not convert transport); a real FM-1 does, over USB.
- Installed and tested on a real FM-1 on 11/07; seven simulator tests in `app/tests/`.

## Status (2026-11-06)

- [x] **Voice ported to C** (`app/dsp/atek_voice.c`): Open303 with our changes, the ATEK
      oscillator, and the ATEK diode filter, using single-precision floats and no libm. Open303's
      12th-order elliptic filter is implemented as six biquads, which are stable in `float`.
- [x] **Compared with the original**: −51.5 dB difference and spectra within 0.03 dB (`tests/`).
- [x] **App** (`app/app.c`): monophonic keys (legato = slide, hard press = accent), OCT−/OCT+,
      K1–K4 on two pages (SELECT), SAVE, **PLAY = demo acid line**, and MIDI input (notes, CC 71,
      and 74–79).
- [x] **Built**: JieLi toolchain at `~/.jieli` and AC79 SDK at `~/fw-AC79_AIoT_SDK`. Firmware is
      100 KB, with no emulated double precision.
- [x] **Host simulator**: `app/tests/basic.txt` passes 15/15 checks (keys, slide, accent, knobs,
      pages, octave, save/restart, MIDI).
- [x] **Emulator**: audio plays. With the demo, audio uses **42% of one core** (AMB-1, 23%), and
      the emulator runs at **3.6× real time** (AMB-1 at 3.3×; X0X at 3.0×).
- [x] **CLAP plugin** rebuilt and installed at `~/.clap/FM-1.clap`. Firmware for loading it is at
      `../firmwares/propios/atek303.fwsc`.
- [x] Tested in Bitwig by Javier (phase 1): “sounds great.”
- [x] **Phase 2, sequencer** (see below).
- [x] Javier confirmed that real-time DENSITY and related controls should stay this way (“it is
      more fun”).
- [x] **Phase 3: effects and step editor** (see below).
- [x] **Tested on a real FM-1** (11/06): installed with
      `terceros/fm1-base/tools/fm1_install.py --classic` after backing up the full flash; Javier:
      “works great.” On Linux, always use `--classic`: the fast installation stopped at 2%
      (“USB LOST”).
- [x] HOME cycles through VCF, VOICE, PATT, and SEQ (tested on a real FM-1).
- [x] **1.0** (`FM-1_330010000`): enters from V15 and other firmware (AMB-1), and can exit.
      Hub page: `../fmhub.json`; cover: `art/cover.jpg`. Release with `./build.sh --release X.Y`
      and upload the `.fwsc` to the GitHub release; build the website with `./build.sh --web` and
      `tools/site_pages.py` on `gh-pages`.
- This is **our base firmware**: it stays as-is, with no additional engines (Plaits and the drum
  machine are separate).

### Local emulator fix (`terceros/fm1-emu`)

On 11/06, fm1-base's hardware layer (felucca-bsp) began checking that the audio PLL has the values
set during M-VAVE startup before enabling sound (`fm1_audio_init_checked` in
`bsp/boards/fm1/fm1_audio.h`). The emulator did not model those values (it read 0), so **any
firmware built on the current fm1-base was silent in the emulator** (including the template and
AMB-1 built here), even though it played on a real FM-1. The local fix is in
`crates/fm1-soc/src/lib.rs` (Ana region: `0x119A0` and `0x119A4` return the factory values until
written). This is a local change to third-party code; it should be sent to Joakim Eriksson as an
issue or PR. Re-cloning the emulator requires applying it again.

### Test-bench notes

- `fm1-emu` without JIT accepts MIDI notes with `--keys "T:midi:90247f"`; this was used for CPU measurements.
- In `--keys`, emulator encoders use different numbering from `plat.h`: PRESETS is `enc6`.
- In `fm1-live --bench`, scripted MIDI and button input did not reach any firmware, including X0X;
  measurements therefore used a build that starts the demo automatically.

## Phase 2: sequencer (2026-11-06)

The ATEK303 SEQ pattern generator from **UZZ-VCV-RACK** (`src/AcidPattern.hpp`, `AcidCorpus.hpp`,
and the parts of `AcidGen.hpp` it uses: version 5, 64 steps, calibrated against a corpus of acid
lines) was ported to C in `app/dsp/acid_pattern.c`. It is the same algorithm with the same random
number streams: **the same seed produces exactly the same pattern in VCV and on the FM-1**.
Verified by comparing `tests/pattern_golden.cpp` (the original C++) with `tests/pattern_port.c`:
7,680 patterns (6 settings × 8 scales × 4 lengths—64, 32, 16, and 7—× 40 seeds), each with 6
mutations and its grid, are byte-for-byte identical (61,440 lines), including with the FM-1's
fastmath `fm_powf`:

```sh
cd tests
g++ -std=c++17 -I../../../VCV-Rack/UZZ-VCV-RACK/src pattern_golden.cpp -o build/pattern_golden
gcc -std=c99 -I../app/dsp -I../base/include pattern_port.c ../app/dsp/acid_pattern.c -o build/pattern_port
./build/pattern_golden > build/golden.txt && ./build/pattern_port > build/port.txt && cmp build/golden.txt build/port.txt
```

(Until 2026-11-07, the `ATEK303` repository version 4 had 16 steps.)

Step, gate, tie, and slide follow `Atek303Seq::process` with the voice integrated (the voice
handles the slide). Resolution is 32 samples (0.7 ms).

**Controls**

| | |
| --- | --- |
| PLAY | Starts or stops (internal clock; follows MIDI Clock, including Start, Stop, Continue, and 6 ticks per step) |
| HOME | VCF (CUTOFF, RESO, ENV MOD, DECAY) and VOICE (ACCENT, TUNE, GATE: sequencer note duration) |
| FX | DRIVE, LOW CUT, CHORUS, DELAY, and REVERB |
| LFO | LFO 1 and LFO 2: DEPTH, WAVE, RATE, DEST |
| EDIT | **Editor** (NOTE, OCTAVE, ACC/SLIDE, GATE), **EUCLID** (HITS, STEPS, ROTATE, ACCENTS), **TURING** (LOCK, NOTES, RANGE, ACCENTS), **PATTERN** (DENSITY, RANGE, ACCENTS, SLIDES), and **SEQ** (STEPS, TEMPO, RATE, SWING) |
| SEL | **Patterns**: white keys load; SELECT shows the 16 visible steps; PRESETS selects the bank; hold SEL and press keys to create a chain; press SEL again to return. In the preset list, loads the selection |
| REC | Step sequencer, in the editor or EUCLID: the 16 white keys toggle their steps; hold a key and use K1–K4 to edit it |
| ARP | Step locks on any page: hold a white key and turn K1–K4. Press ARP with the key held to remove its locks |
| SEQ | On release, generates a new line (Euclidean in EUCLID). While playing, **waits until the next bar** (16 steps; NEXT appears in amber). Hold for half a second to mutate the line (rhythm, notes, accents, and slides) at the pattern end. + one white key sets the last step; + two sets a loop |
| ENV | Scales (SELECT or K1 selects the scale, K2 the root); press again to return. In patterns and the preset list, press twice to delete |
| OCT− + REC | Undo the last mutation or edit |
| SELECT | **TEMPO** on any page; moves the step in the editor and the selection in a list |
| GLO | **OPTIONS** (color, MIDI, fine tuning); press GLO again or any button except OCT− to close |
| ALGO | **WAVE** on any page: SAW, the extra-layer combinations, SQUARE |
| Keys | When stopped, play the voice. While playing, **transpose** (the key becomes the new root, as on a 303) |
| SAVE | + a white key: save the knobs, pattern, seed, mutations, tempo, root, and octave there |

At the bottom, a 16-step strip always shows the VCV acid editor colors, with the current step
outlined.

**64 steps (2026-11-07)**, as in UZZ-VCV-RACK's ATEK303 SEQ: four pages per bar. STEPS ranges
from 1 to 64 (32 = two pages). The strip and editor show the playing page during playback, the
cursor page in the editor, or the first page while stopped. Above 16 steps, four markers above the
strip show the visible page (blue) and the pages in use (gray). The editor switches pages when the
cursor moves past step 16. Presets now use four memory objects (8 in each: 0xD8000, 0xDA000,
0xD4000, and 0xD6000), and the format changed (`AT64`), so older saves will not load.

**Startup values** (Javier's settings, 2026-11-07): CUTOFF 369 Hz, RESO 80%, ENV MOD 4%, DECAY
707 ms; DENSITY 100%, RANGE 80%, ACCENTS 51%, SLIDES 44%. The first pattern is generated from
these settings.

**Intentional difference from VCV:** in the module, DENSITY, RANGE, ACCENTS, and SLIDES only
affect the next GENERATE. Here, turning them **regenerates the pattern from the same seed**
(algorithm v4 was designed so increasing density only adds notes). Existing mutations are lost.
If this behavior is not preferred, it can be reverted to match VCV.

**Verified:** the host simulator passes 25/25 checks (keys, PLAY, step advance, GENERATE, mutate,
undo, LOCK, transpose, tempo, save, and restart). In the emulator, audio plays with PLAY and
external MIDI Clock (starts on Start, advances on ticks, and stops on Stop). Firmware is 110 KB;
CPU use is similar to phase 1 (the sequencer adds very little overhead).

**Known limitation:** MIDI is read once per audio block (5.8 ms), so with external clock a step
may be up to 5.8 ms late. If noticeable, MIDI reads can be distributed across the block.

## Phase 3: effects and step editor (2026-11-06)

**Effects** (`app/dsp/fx.c`), the classic acid chain from mono to stereo: **DRIVE** (OVERDRIVE,
RAT, or FUZZ, with antialiasing in the clipper, TONE, and LEVEL) → **MOD** (CHORUS or FLANGER) →
tempo-synced ping-pong **DELAY** (1/16 to 1/4.; each repeat is darker; turning TIME shifts pitch
like tape) → **REVERB** (through version 1.6.1, the Dattorro plate with a modulated tank and
pre-delay). At Javier's request, the pages are ordered 5 DELAY, 6 CHORUS, 7 DRIVE, 8 REVERB (the
audio signal follows the chain above); FX jumps to these pages. All effects start disabled (MIX
at 0). Tested individually on the computer (`tests/fx_render.c`): stable at maximum, no NaNs, and
the reverb always decays (DECAY tops out at 0.9). Memory: 204 of 336 KB in the buffer region
(326 KB through version 1.6.1).

Since version 1.7 (previously SMK-37 only), there is also **CRUSH** (fourth DRIVE type) and
**PHASER** (third CHORUS type), based on Fune's effects (`app/dsp/fune_fx.h`, MPL-2.0), plus
delay lines up to 1.2 s per side, running at half speed.

The reverb was also replaced with Leo Kuroshita's **Fune ROOM** (`app/dsp/room.c`, MPL-2.0; changes
are noted in its header). It is stereo, uses 16-bit samples, and takes 17 KB instead of 142 KB.
Controls are DECAY (0.2–4 s), DAMP, SIZE, and MIX; SIZE replaces PRE-DELAY, so existing presets
still load.
With all effects enabled, emulator CPU usage is around 60% of one core during playback (voice
alone: about 42%).

**Step editor** (EDIT button): a one-octave piano roll with UP, DOWN, GATE, ACC, and SLIDE rows
below, like the 303 pattern sheet (Javier's idea, based on a reference editor screenshot). As of
2026-11-08, at Javier's request: **SELECT** moves through the full pattern (the visible page
follows; it wraps to step 1); **K1** changes the note by semitones; **K2** changes octave
(UP / DOWN); **K3** selects ACC / SLIDE (none, ACC, SLIDE, or both); **K4** selects gate (REST,
NOTE, TIE). **Hold OCT− + K4** to change STEPS (1–64) without leaving the editor; OCT− alone
lowers the octave when released. A key sets the step note and advances to the next step (and plays
it while the sequencer is stopped); OCT− + REC undoes; EDIT switches to EUCLID and HOME returns to
VCF. Entering a note outside the current scale switches to CHROMATIC without losing any pitches.
Edits are converted back to the pattern with `acid_import` (the C++ `importRendered` equivalent;
2,000 patterns round-trip unchanged, `tests/pattern_import.c`).
**Note:** GENERATE rebuilds the pattern and discards edits (OCT− + REC restores them if they were
the last change). DENSITY, RANGE, ACCENTS, and SLIDES also did this through version 1.6.1, but
not since version 1.7.

Simulator tests `app/tests/basic.txt` (25), `fx.txt`, and `editor.txt` all pass.

## Recorded gestures (removed 2026-11-06)

Parameter locks were tested (REC recorded per step and a bar-based lane view was added), but
Javier did not like them, so they were removed the same day. The code was kept outside the
repository in the session scratchpad in case it is revisited; it can be recreated from the
changelog description.

## Options (OCT− + HOME)

**OCT− + HOME** (hold OCT− and press HOME) opens **OPTIONS**; HOME (or any button except OCT−)
closes and saves it. HOME alone still changes pages, even when held; OCT− alone lowers the octave
when released. SELECT chooses a row and K1–K4 change its value. These are device-wide options,
not preset settings: they are stored in their own object (`OBJ_OPTIONS`, 0xDE000), are not saved
with a preset, and are not included in USB backups.

- **DISPLAY · COLOR:** ANIMATEK (VCV blues) or the fm1-base themes: GREEN, AMBER, CYAN, RED, and
  MONO. Editor colors (note, tie, accent, slide) are derived from the selected theme.
- **MIDI:** input channel (ALL or 1–16; notes and CC from other channels are ignored, but clock
  is always received), output channel (1–16, for keys and sequencer), **SEQ NOTES OUT** (send
  sequencer notes over USB: accented notes use velocity 127, others 80; on a slide, the new note
  is sent before the previous one is released), **CLOCK OUT** (with the internal clock, send
  Start, Stop, and 24 pulses per quarter note; send nothing with external clock), and **CLK
  OFFSET** (−40 to +40 ms, default −16; with external clock, negative values advance each step
  and positive values delay it; tune by ear against the drum machine).
- **FINE TUNING:** the ATEK303 VCV “Fine tuning” menu, with the same values: pulse width, square
  decay, saw corner and decay, filter drive, slide time, auto-legato, OTA and output saturation,
  analog drift, and unit. Defaults match the “circuit” model, which is how it sounded previously.

## Battery

At the top right of the header, three bars show the remaining charge (amber when empty). The
battery icon turns blue when USB supplies power (there is no charger signal, so the charge level
is unavailable over USB). The currently playing note appears to its left. The browser version
does not show this indicator because it has no battery. Not tested on an FM-1.

## Colors

The palette from Animatek's VCV modules
(`../../VCV-Rack/UZZ-VCV-RACK/src/ui/CommonWidgets.hpp` and `AcidEditor.hpp`): slate background
#16181C, values in the display blue #5DB7FF, bars and selection in the logo blue #2C7FFF, labels
#9AA2B5, and grays #2C2C2C and #5A5A5A. The step strip and editor use the acid editor colors:
note #2C7FFF, tie #1E4E9C, accent #CFE6FF, slide #00C2FF, and octave #7F9CC4. These are set in
`animatek_palette()`, which overrides the fm1-base palette when the UI starts.

## Page navigator

At the bottom of the knob pages, a five-tab bar scrolls with the selected page (VCF, VOICE, PATT,
SEQ, DELAY, CHOR, DRIVE, REVRB). The current tab is outlined in logo blue, as in Javier's
reference, and arrows appear when there are pages to either side. The step strip sits just above.

## Presets (2026-11-06)

Since version 1.7, both devices have 128 presets in two banks of 64 (the FM-1's original 32 are
A01–A32), with 8 per fm1-base memory object (A/B copies and CRC prevent data loss if power is
interrupted during a write). Each preset saves everything except the current page: pattern
(including seed and mutations), voice, effects, steps, scale, root, tempo, octave, and LOCK.

- **SAVE**: in version 1.7, save patterns with a key (see above). Through version 1.6.1, SAVE
  opened a **save screen** (like the FMini-1): choose a slot (out of 32) marked EMPTY or OVERWRITE
  and give it a name. It opens on the loaded preset (or the cursor slot in the list; if none is
  loaded, the first empty slot). **PRESETS** changes slots (the name follows the slot); **SELECT**
  generates another random two-word acid name (“SQUELCH TRIP,” “SNAKE LOOP,” etc.); **SAVE**
  confirms, and **any other button cancels**. For an occupied slot, it asks **OVERWRITE?** NO / YES
  (defaults to NO; turn any encoder to change; SAVE confirms, and NO returns). It also saves the
  startup state.
- **PRESETS encoder**: the first turn opens the **preset list** (all 128 slots, 8 visible) at the
  loaded preset. Further turns move the cursor and load the selected preset: **immediately while
  stopped; at the end of the pattern while playing**, as on a 303 (playback continues at step 1
  of the new pattern; while waiting, the list and header show **NEXT** in amber). If another
  preset is selected before then, the latest one wins. In the list (SEL lit), **SEL** loads the
  selected preset **immediately**, including during playback. The **16 white keys** represent
  the 16 presets around the cursor: the loaded preset is lit, saved presets are dimmed, and
  pressing a key loads its preset immediately.
  Press **ENV twice** (within 2 seconds) to delete the selected preset; the first press only
  warns. **SAVE** opens patterns there to save; **HOME** closes the list. It closes automatically
  after 6 seconds of inactivity.

**Factory presets (2026-11-07):** an FM-1 with no saved presets starts with 8 presets in slots
1–8 (the `FACTORY` table in `app.c`; each pattern uses a fixed seed and the preset's knob values,
so every FM-1 gets the same patterns). Presets are installed only if memory is empty: a device
that has already saved presets will not receive them, and deleting them does not restore them.

**Use Javier's presets as factory presets.** Create them on the FM-1 and export them with the USB
backup (fm1-base, `backup = true`, magic `AT64`):

1. On an FM-1 running ATEK303, save presets in the desired slots (and delete any unwanted ones).
   A new FM-1 starts **at preset 01** (or in the state from the most recent SAVE if slot 01 is empty).
2. Stop playback (PLAY off) and, with the USB cable connected, run:
   `python3 base/tools/fm1_backup.py backup my-presets.bak --magic AT64`
   (run it in the virtual environment with mido and python-rtmidi, as for `fm1_install.py`). This
   backup also serves as a safety copy of the presets; `restore` reinstates it (confirm on the
   screen: SEL = yes, HOME = no).
3. `python3 tools/factory_from_backup.py my-presets.bak` writes `app/factory_presets.h` and
   lists its presets. It can also read a 1 MiB flash image (the simulator's `flash_dump`).
   `--drop 19` excludes an accidentally saved slot 19, leaving it empty on a new FM-1.
4. Run `./build.sh` (and `--web`): with this header, slots and startup state come from the backup,
   and the `FACTORY` table is no longer used. Delete the header to return to the table.

Tested in the simulator: create presets and delete one → `flash_dump` → generate header → a new
FM-1 starts with those presets and saved state, but without the deleted preset. The header works
for both FM-1 and web builds; the `--host` simulator continues to use the table because
`app/tests/` depends on it.

**Factory presets are now Javier's** (backup from 2026-11-07, slot 19 excluded with `--drop`):
1 COSMIC TRAX, 2 MELTED BOX, 3 ELECTRIC PULSE, 4 ACID TRAX, 5 DUB ACID, 6 HYPER BLOB, 7 FUZZY
SNAKE, 8 SPACE MELT, 9 LASER PULSE, 10 BUBBLE ZAP, 11 BENT LINE, 12 SQUELCH GOO. The table
below is the `app.c` table, used when there is no generated header:

| # | Name | Scale / root | BPM | Character |
| --- | --- | --- | --- | --- |
| 1 | ACID CLASSIC | ACID / C | 125 | saw, high resonance, 1/8 delay |
| 2 | SQUARE SQUELCH | ACID / D | 130 | square, maximum resonance, overdrive |
| 3 | RUBBER BASS | MEN / A | 120 | deep and round, low resonance, dry |
| 4 | PHRYGIAN RAT | FRIG / E | 135 | RAT |
| 5 | DUB ACID | DOR / G | 118 | long 1/4 delay, reverb, chorus |
| 6 | HYPER ACID | ACID / C | 145 | dense, many slides, fuzz |
| 7 | FLANGE WORM | BLUE / F | 128 | square with flanger |
| 8 | SPACE MELT | ARM / B | 100 | long decay, chorus, delay, and reverb |

Tests: `app/tests/steps64.txt` (64 steps, pages, per-page mutation, preset in slot 32 after
restart) and `app/tests/presets.txt` (the 8 factory presets, save, switch, reload, overwrite,
restart, and preset change deferred until the pattern ends).

## Recovery

Inherited from fm1-base; no setup is needed:
- **Safe mode**: if firmware crashes or hangs twice during startup, the device automatically enters
  silent mode with USB active. PLAY retries startup; REC enters the chip update mode.
- **Hold REC while powering on** to enter chip update mode (the “WL82 UBOOT” drive used by the
  recovery tools; see `../docs/03-rescate.md`).
- **USB update** remains available while firmware is running: any installer or The Firmware Hub
  can install another firmware or the official one.

## Boot screen

The acid smiley in Animatek blue is Javier's image (`art/splash-smiley.png`). To change it, replace
the PNG and run `python3 tools/make_splash.py` (generates `app/splash_img.h`, 16 colors in runs,
about 10 KB). It is drawn by `app_splash()`.

## CPU notes

AcidTWO runs two voices at 2× oversampling; the antialias filter was tuned for that rate to preserve
its passband, and cutoff coefficients update every four samples. In strict `fm1-live` emulation
at 240 MHz, with both external MIDI channels active during an 8-second test, the emulator
reported zero unfilled audio halves. The latest build measures 251080 B for the image,
79540/98304 B for `.data + .bss`, and 258368/344064 B for the pool.

## Directories

```
app/            application (fm1-base builds it for its platform)
  app.c, app.h  keys, knobs, display, MIDI, settings
  dsp/          voice engine: atek_voice.c/.h, and Open303 license
  fm1.toml      name, package identity, build options
tests/          comparison with original: ref_render.cpp (C++), port_render.c, comparar.py
base -> ../terceros/fm1-base
build.sh        ./build.sh (firmware), --host (simulator), --web (browser emulator)
```

## Similarity test

```sh
cd tests && mkdir -p build
A=/mnt/SPEED/CODE/VCV-Rack/ATEK303
g++ -std=c++17 -O2 -w -I$A/thirdparty/open303 -I$A/src -I. -o build/ref_render ref_render.cpp $A/thirdparty/open303/*.cpp -lm
gcc -std=c99 -O2 -ffp-contract=off -I../app/dsp -I../base/include -I. -o build/port_render port_render.c ../app/dsp/atek_voice.c -lm
cd build && ./ref_render ref.wav && ./port_render port.wav && python3 ../comparar.py ref.wav port.wav
```

Every voice-engine change must continue to pass this comparison (or explain why it does not).

## Plaits in WAVE (shelved 2026-11-06 at Javier's request; plan if revisited)

Prototype plan, already researched:
- **Source:** Plaits from GATOR (`terceros/fm1-gator/third_party/eurorack`, MIT, commit 08460a69).
  Its only useful change is `kSampleRate = FW_FS_HZ` in `plaits/dsp/dsp.h`; provide
  `FW_FS_HZ = 44100` in a custom `fw_rate.h`.
- **Models:** VA, WAVESHAPE, FORMANT (grain), HARMONIC (additive), and WAVETABLE. None has its own
  envelope.
- **Build:** fm1-base does not compile C++. Add a `cxx` option to the local copy of `tools/build.py`:
  `pi32v2/bin/clang++` with GATOR's flags (`-mcpu=r3 -mfprev1 -O2 -std=gnu++11 -fno-exceptions -fno-rtti
  -fno-threadsafe-statics -fno-use-cxa-atexit -nostdinc++ -ffunction-sections -fdata-sections`), and `c++` on the host.
  It needs custom shims written from scratch (GATOR's are GPL-3.0-only): `<algorithm>` (min, max,
  swap, fill, copy, sort), `<cmath>`, `<new>` (placement new), and `__cxa_pure_virtual`.
- **Voice integration:** run Plaits at 44.1 kHz in blocks of 12. Its output (×0.5) replaces
  `osc_sample()`, then linear interpolation upsamples it to 4× before the diode filter. Get the
  note from `inst_freq` for each block so slides continue to work.
- **Display:** add an OSC page at position 3 (MODEL, HARMONICS, TIMBRE, MORPH). WAVE shows the
  same list. Inserting the page shifts indices: FX moves from pages 5–8 to 6–9, and tests must
  be updated. The settings format changes, so old presets will be lost (notify Javier).
- **Measure:** emulator CPU with the demo and all effects (`--keys "700-800:PLAY"`, using a build
  with effects enabled). Note: according to fm1-base, the FM-1 runs at 360 MHz and the emulator at
  240 MHz.
