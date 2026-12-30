# AcidTWO User Guide

AcidTWO is a dual-voice acid synth and pattern sequencer for the M-VAVE FM-1. It has two
independently editable ATEK303 voices, routed by MIDI channel, with shared effects.

## What is connected to what?

The FM-1 has one MIDI input. AcidTWO listens for two MIDI channels on that input and routes them
to separate voices:

| AcidTWO voice | MIDI input channel by default | Audio position |
| --- | ---: | --- |
| MIDI 1 / Voice A | 3 | Left |
| MIDI 2 / Voice B | 4 | Right |

These are not two physical MIDI sockets. Set the sending device to transmit each part on its own
channel. The channel numbers can be changed independently in AcidTWO.

The effects are shared by both voices. The sound patches are independent.

## Home screens

Press **HOME** to cycle through:

1. **Overview** - both animated voice characters and the current sound names.
2. **Voice A / MIDI 1** - edits and plays the first voice.
3. **Voice B / MIDI 2** - edits and plays the second voice.

Voice A is shown in cyan; Voice B is shown in amber. The overview's four encoders control:

| Encoder | Overview control |
| --- | --- |
| K1 | Voice A cutoff |
| K2 | Voice B cutoff |
| K3 | Tempo |
| K4 | Shared delay mix |

On either voice screen, the first control bank is:

| Encoder | Filter / envelope bank |
| --- | --- |
| K1 | Cutoff |
| K2 | Resonance |
| K3 | Envelope modulation |
| K4 | Decay |

Press **SEL** on a voice screen to switch banks. The second bank controls that voice's accent,
tuning, wave, and MIDI channel with K1-K4 respectively. Press **SEL** again to return to the
filter / envelope bank. **ALGO** also changes the selected voice's wave.

Hold **SEQ** on a voice screen for about half a second, then release it to mutate that voice's
sound patch. It does not mutate the other voice or the pattern.

## Choose different sounds for the two channels

On the **Voice A / MIDI 1** screen, turn the **PRESETS** encoder to choose a sound for Voice A.
On the **Voice B / MIDI 2** screen, turn it to choose a sound for Voice B. This loads only the
selected voice's patch; the pattern and the other voice are left alone.

The sound choices are taken from the named preset slots: MIDI 1 uses the slot's Voice A patch,
and MIDI 2 uses its Voice B patch. The overview shows each voice's matching preset name. If you
edit a patch so it no longer matches a saved sound, its overview label becomes **CUSTOM**.

The added factory sounds are in slots **29-32** when those slots are free:

- Slot 29: **ACID WRAITH**
- Slot 30: **CHROME FANG**
- Slot 31: **VIOLET FOG**
- Slot 32: **SUB ZERO**

To keep your current pattern and both current sounds together, save them as a preset (see
[Patterns and presets](#patterns-and-presets)).

## MIDI setup

1. Press **GLO** to open OPTIONS. You can also hold **OCT-** and press **HOME**.
2. Use **SELECT** to find **MIDI 1 INPUT**, **MIDI 2 INPUT**, or **EXT MIDI**.
3. Turn **K1** to choose a channel from OFF or 1-16, or to turn EXT MIDI on or off.
4. Press **HOME** or another button to close OPTIONS and save the choices.

The defaults are MIDI 1 INPUT = 3 and MIDI 2 INPUT = 4. The channel can also be changed with K4
on the voice screen's second control bank.

### Playing from an external sequencer

Turn **EXT MIDI** on. Notes on MIDI 1 INPUT play Voice A; notes on MIDI 2 INPUT play Voice B.
The internal sequencer will not start from incoming MIDI Start/Continue messages in this mode.
MIDI Clock can still sync the delay.

### Playing the internal sequencer

Turn **EXT MIDI** off. The internal pattern plays through both voices at once, using their
separate patches. In this version, the internal sequencer cannot control one voice while external
MIDI controls the other.

## Patterns and presets

A pattern preset includes the sequence, both voice patches, effects, tempo, scale, root, and
other pattern settings.

- Turn **PRESETS** away from a voice screen to open the preset list. Turn it again to browse;
  presets load while stopped, or at the end of the pattern while playing.
- In the preset list, press **SEL** to load the highlighted preset immediately.
- Press **SAVE** and a white key to save the current pattern and both sounds to that slot. If the
  slot is occupied, confirm the overwrite by pressing the same key again.
- Press **ENV** twice to delete the selected preset. The first press only warns.

The four new factory presets use slots 29-32 only if those slots are empty, so existing saved
patterns are not overwritten. If the updated simulator is open already, reload it after rebuilding
the browser version.

## Basic playing and editing

- **PLAY** starts or stops the internal sequencer.
- Tap **SEQ** to generate a new pattern when using the internal sequencer. Hold it for about half
  a second to mutate the current pattern.
- Press **EDIT** to reach the step editor and the sequencer pages. In the step editor, **REC**
  opens step editing; tap white keys to add or remove steps.
- Press **SELECT** to adjust tempo on the main pages.
- Press **FX** to reach DRIVE, LOW CUT, CHORUS, DELAY, and REVERB pages.
- Press **LFO** to reach the two LFO pages.

## Run the browser simulator

From Terminal, serve the built browser version:

```sh
cd /Users/peter/Desktop/atek303-custom/atek303/app/build/emu
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in Chrome or Edge. Keep Terminal open while
using it. After rebuilding the web version, force-refresh the page with **Command-Shift-R** so the
browser loads the new app.

## Before installing firmware

Back up the FM-1 before replacing its firmware. The device firmware package produced by the build
is `app/build/AcidTWO.fwsc`; follow the FM-1's usual update process to install it. For build details
and the full ATEK303 feature history, see [README.md](./README.md). Version 1.0.2 adds one audio
block (5.8 ms) of output latency to provide extra headroom for brief render spikes.
