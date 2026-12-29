# CPMEMU Distribution

CPMEMU is an emulator for S-100 bus computers: the IMSAI 8080, the Altair
8800 and the Cromemco Z-1. It runs CP/M (2.2 and 3), along with Cromemco
CDOS and Cromix, and emulates many period cards: the Cromemco Dazzler and
SDI graphics, the IMSAI VIO and Processor Technology VDM-1 text video
with the Tarbell floppy and CUTS cassette, the D+7A analog I/O board, the Am9511 maths chip, a Tektronix
4010 terminal, a sound card and a working front panel.

This repository holds the ready-to-run packages. There is nothing to
install: unpack and run.

## Download

Get the newest version from the
[Releases page](https://github.com/nbreeden2/CPMEMU-Distribution/releases/latest).

| File | For |
|---|---|
| `cpmemu-<version>-win64.zip` | Windows, 64-bit |
| `cpmemu-<version>-linux-x64.tar.gz` | Linux, 64-bit x86, Ubuntu 24.04 or newer. **Preview:** so far tested under WSL on Windows 11 only |

## Quick start

**Windows:** unzip anywhere, then double-click `start.bat`.

**Linux:** unpack, then start it from a terminal in that folder:

```
tar xzf cpmemu-2.02-linux-x64.tar.gz
cd cpmemu-2.02-linux-x64
./start.sh
```

Then, on both:

1. At the `MON>` prompt, type `GO F800`, then `BO` at the `>` prompt.
   CP/M starts and shows `A>`.
2. Try `DIR`, then run a program.
3. To leave, press Ctrl-\ to get back to `MON>`, then type `QUIT`.
   On Windows, Ctrl-Break also works.

`GameNight.bat` (Windows) or `./GameNight.sh` (Linux) starts the graphics
showcase. `Christmas.bat` or `./Christmas.sh` shows 52 vintage Christmas
cards on the SDI, with carols on the sound card (Windows only for now).
`profile-editor` changes which cards the machine has, in your
web browser.

Each package has a `README.txt` and the full manuals in `docs/` (start
with `docs/GUIDE.md`, or `docs/index.html` in a browser).

## The Linux preview

The Linux package first came with 1.7 and has not yet been tried on a
real Linux PC. Known so far:

- Under WSL the display windows can't be resized, and the front panel's
  switch clicks come late. Both may be WSL only.
- The sound card's player and MIDI output are not in the Linux package yet.

Reports of what works and what doesn't on real Linux are very welcome.

## Source code

The full source, with build instructions for Windows and Linux, is at
[github.com/nbreeden2/CPMEMU](https://github.com/nbreeden2/CPMEMU).

## Licence

CPMEMU is free for non-commercial use. Each package has a `LICENSES`
folder with the terms and credits for everything in it, including CP/M
and the bundled disk images.
