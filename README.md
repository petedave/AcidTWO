# FM1-Animatek

Everything about the **M-VAVE FM-1** in one place: an emulator for testing firmware without the
synth, community firmware to study, recovery instructions for a bricked FM-1, and above all,
the path to creating **Animatek firmware**.

Started on 2026-11-06, before the FM-1 arrived: everything is tested in the emulator first.

## Where to start

| I want to… | Read |
| --- | --- |
| Understand how FM-1 firmware works and how it is built | [docs/01-como-funciona.md](docs/01-como-funciona.md) |
| Test firmware on a computer or in Bitwig | [docs/02-emulador.md](docs/02-emulador.md) and [emulador/](emulador/README.md) |
| Recover an FM-1 that will not boot | [docs/03-rescate.md](docs/03-rescate.md) |
| See available firmware, what is popular, and how it is made (AMB-1, Mutable, etc.) | [docs/04-firmwares-existentes.md](docs/04-firmwares-existentes.md) |
| Read Animatek firmware ideas, including what is and is not possible | [docs/05-ideas-animatek.md](docs/05-ideas-animatek.md) |
| Learn about the M-VAVE SMK-37 PRO: Wine compatibility, its SysEx protocol, and captures | [docs/06-smk37-pro.md](docs/06-smk37-pro.md) and [smk37/](smk37/) |
| Download firmware | [firmwares/](firmwares/README.md) |
| **AcidTWO**, our dual-voice acid firmware based on ATEK303: features and build instructions | [atek303/README.md](atek303/README.md) · [cheat sheet](https://animatek.github.io/FM1-Animatek/atek303/cheatsheet/) · [play it in the browser](https://animatek.github.io/FM1-Animatek/atek303/play/) |

AcidTWO runs both voices at 2× oversampling with an anti-alias filter tuned to meet the FM-1 audio
deadline; see [atek303/README.md](atek303/README.md).

## Folders

```
docs/          research and notes (in Spanish)
emulador/      how to build and use fm1-emu here (Linux, Bitwig)
firmwares/     how to download firmware; downloads go in firmwares/descargas/ (outside Git)
backups/       full flash backups of our FM-1, once it arrives (outside Git)
herramientas/  clonar-terceros.sh: clones all third-party code into terceros/
terceros/      cloned third-party code (outside Git)
```

To get everything: `herramientas/clonar-terceros.sh`.

## Rules

- **Third-party code does not go into our Git repository**: it lives in `terceros/` and is cloned again when needed.
- **Neither M-VAVE firmware nor flash dumps go into Git.** `FM-1.fwsc` belongs to M-VAVE, and a flash dump contains its firmware, our sounds, and calibration data.
- **Never flash a real FM-1 without first backing up its entire flash** (see [docs/03-rescate.md](docs/03-rescate.md)).

## License

**GPL-3.0-or-later** ([LICENSE](LICENSE)). ATEK303 includes the Open303 engine (license:
[atek303/app/dsp/LICENSE-open303.txt](atek303/app/dsp/LICENSE-open303.txt)) and is built on
[fm1-base](https://github.com/charlesvestal/fm1-base), which is MPL-2.0 and cloned separately:
`atek303/base` links to `terceros/fm1-base`, so run `herramientas/clonar-terceros.sh` before
building.

Since version 1.7, ATEK303's FM-1 reverb is ROOM from [Fune](https://github.com/hugelton/Fune)
by Leo Kuroshita (Hügelton Instruments). `atek303/app/dsp/room.c`, `room.h`, and its CRUSH and
PHASER effects (`fune_fx.h`) remain under MPL-2.0
([license](atek303/app/dsp/LICENSE-room-MPL-2.0.txt)).
