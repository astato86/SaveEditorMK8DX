# mk8d-edit

**[English](README.md)** · [Español](README.es.md) · [Français](README.fr.md) · [Português](README.pt.md)

Mario Kart 8 Deluxe save editor. Patches `userdata.dat` (coins, VR,
drifts, Miis, unlocks) and recomputes the CRC32 so the emulator keeps
loading the save.

## Download

### Windows

Download `mk8d-gui.exe` (or the full folder) from
[Releases](../../releases). Double-click `mk8d-gui.exe` to run. The
first launch may take a few seconds while the binary unpacks.

### macOS

Download `mk8d-gui.app` from [Releases](../../releases). Drag it to
`/Applications` and double-click. If Gatekeeper blocks it the first
time: right-click the app → **Open** → **Open** again.

## How to use

1. Drag `userdata.dat` to the window (or click the gray box to pick
   one with the file dialog). The window shows the current state of
   your save (size, CRC, profile name, Mii section, unlock flags).

2. Click one of the three buttons to apply a change. A confirmation
   dialog shows exactly what will happen before anything is written.

3. Before the first change on a loaded file, the original is copied
   to `<file>.bak`. The dialog asks before overwriting an existing
   backup.

> **Note**: the app modifies the file in place — it overwrites the
> same `userdata.dat` you opened, in the same folder. It never copies
> or moves the file. The `.bak` is the only way to revert.

### What each button does

- **Erase Miis** — wipes the entire Mii section
  (`0x023F8..0x10000`, ~56 KB). Every saved Mii, every registered
  player, every ghost is removed. Stats and unlocks are left
  untouched.

- **Unlock All** — sets all 200 unlock flag bytes at `0x2128` to
  `1`, writes 3-star ratings on every track group, and maxes out
  the Main Stats (coins, drifts, mini-turbos, etc.) plus tournament
  battles. VR (race rating / battle rating) is not touched.

- **Reset ELO** — sets race rating and battle rating both to 1000
  (the starting value). Use this when you want to start a fresh
  online climb from scratch.

## How it works

`userdata.dat` has a CRC32 stored at offset `0x38` that covers
`0x48..EOF`. Every button recomputes that CRC after writing —
without it, the emulator rejects the save. The app never touches
any other file in the save folder.

Back up before touching anything:

```bash
cp userdata.dat userdata.dat.bak
```