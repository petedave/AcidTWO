# AcidTWO

AcidTWO is a dual-voice acid synth and pattern sequencer for the M-VAVE FM-1. It uses two
independently editable ATEK303 voices, routed by MIDI channel, with shared effects.

![AcidTWO home overview with two independently controlled voices](img/acidtwo-overview.png "The AcidTWO overview on the FM-1")

## Get started

- [Try it in the browser](../emu/). The emulator runs the firmware with sound; you do not need an FM-1.
- [Install AcidTWO](../install/) from Chrome or Edge with the FM-1 connected by USB.
- [Back up or restore patterns](../backup/) before changing firmware.

Before installing, back up your patterns. Installing is at your own risk; the web installer can
also restore the FM-1's stock firmware.

## Voices and MIDI

The FM-1 has one MIDI input. AcidTWO listens for two channels on that input and routes them to
separate voices:

| Voice | Default MIDI channel | Stereo position |
| --- | ---: | --- |
| MIDI 1 / Voice A | 3 | Left |
| MIDI 2 / Voice B | 4 | Right |

Set your sequencer or keyboard to send each part on its own channel. These are not two physical
MIDI sockets. The voices have separate sound patches; their effects are shared.

Press **HOME** to cycle through the overview, Voice A, and Voice B screens. The overview shows
the current sound name for each voice. On a voice screen, turn **PRESETS** to load a sound for
that voice only. The other voice and the pattern stay unchanged. If you edit a sound, its label
becomes **CUSTOM** until it matches a saved sound again.

The added factory sounds occupy slots 29–32 when those slots are free:

- 29: **ACID WRAITH**
- 30: **CHROME FANG**
- 31: **VIOLET FOG**
- 32: **SUB ZERO**

## Play the sequencer

Turn **EXT MIDI** off to play the internal pattern through both voices. Press **PLAY** to start
or stop it; tap **SEQ** to generate a pattern. Hold **SEQ** for about half a second to mutate
the selected voice's sound on a voice screen, or the pattern elsewhere.

Turn **EXT MIDI** on to play notes from an external sequencer. Notes on MIDI 1 INPUT play Voice A;
notes on MIDI 2 INPUT play Voice B. In this mode, incoming MIDI Start and Continue do not start
the internal sequencer. MIDI Clock can still sync the delay.

To change the MIDI channels, press **GLO** to open OPTIONS, use **SELECT** to find MIDI 1 INPUT
or MIDI 2 INPUT, then turn **K1** to choose OFF or channel 1–16. Find EXT MIDI the same way to
turn external control on or off. Press **HOME** or another button to close OPTIONS.

## Controls and patterns

- On a voice screen, **K1–K4** edit cutoff, resonance, envelope modulation, and decay.
- Press **SEL** on a voice screen to switch banks for accent, tuning, wave, and MIDI channel.
- **ALGO** changes the selected voice's wave.
- On the overview, the encoders provide quick voice cutoff, tempo, and shared delay controls.
- Turn **PRESETS** away from a voice screen to browse whole pattern presets.
- **SAVE** plus a white key saves the current pattern and both voice sounds to that slot. Confirm
  an overwrite by pressing the same key again.
- Press **EDIT** to reach the step editor. In the editor, **REC** opens step editing; tap white
  keys to add or remove steps.
- **FX** opens the effects pages; **LFO** opens the two LFO pages.

A saved pattern includes the sequence, both voice patches, effects, tempo, scale, and other
pattern settings.

## Recovery and support

Use the [web installer](../install/) to restore the stock firmware if needed. For build details,
the complete feature history, and the source, visit the
[AcidTWO GitHub repository](https://github.com/petedave/AcidTWO).
