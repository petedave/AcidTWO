# AcidTWO

**A dual-voice acid synth and pattern sequencer for the M-VAVE FM-1.**

<p align="center">
  <a href="https://petedave.github.io/AcidTWO/emu/">▶ Play AcidTWO in your browser</a>
  · <a href="https://petedave.github.io/AcidTWO/install/">Install on an FM-1</a>
  · <a href="https://petedave.github.io/AcidTWO/manual/">User guide</a>
  · <a href="https://petedave.github.io/AcidTWO/firmware/acidtwo-1.0.0.fwsc">Download firmware</a>
</p>

![AcidTWO on the FM-1](atek303/art/screen.png)

AcidTWO is based on the ATEK303 voice engine. Play two independent sounds from separate MIDI
channels, sequence them together, and shape the result with shared effects.

## Get started

- **Try it first:** open the [browser emulator](https://petedave.github.io/AcidTWO/emu/). No FM-1
  is needed; use Chrome or Edge for the best browser support.
- **Install it:** connect the FM-1 over USB and open the
  [web installer](https://petedave.github.io/AcidTWO/install/) in Chrome or Edge. Back up your
  patterns first with the [backup page](https://petedave.github.io/AcidTWO/backup/).
- **Learn the controls:** read the online [user guide](https://petedave.github.io/AcidTWO/manual/)
  or the [guide in this repository](atek303/USER-GUIDE.md).
- **Get the firmware package:** download
  [AcidTWO 1.0.0](https://petedave.github.io/AcidTWO/firmware/acidtwo-1.0.0.fwsc).

## What makes AcidTWO different?

- Two independently editable voices listen on MIDI channels 3 and 4 by default.
- Pick a different named sound for each voice without changing the other voice or the pattern.
- Use the internal sequencer for both voices, or play them from an external MIDI sequencer.
- Browse the current sounds and edit each voice from the overview and voice screens.
- Save patterns with both voice sounds, effects, and sequence settings.

## Build from source

The firmware source is in [`atek303/app/`](atek303/app/), with build instructions in
[`atek303/README.md`](atek303/README.md). On macOS, the included fm1-base build setup uses Docker
for the Linux JieLi toolchain.

```sh
cd atek303
./build.sh
```

For project history, research notes, and recovery information, see [`docs/`](docs/).

## License and names

AcidTWO is GPL-3.0-or-later. It is built on fm1-base and felucca-bsp; see
[`atek303/README.md`](atek303/README.md) and [`atek303/art/CREDITS.md`](atek303/art/CREDITS.md)
for credits and component licenses. M-VAVE and FM-1 are trademarks of their owners. AcidTWO is
an independent community firmware and is not affiliated with M-VAVE.
