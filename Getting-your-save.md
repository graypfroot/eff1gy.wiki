eff1gy edits save files. it doesn't pull them off a console for you, so you need the file first.

**emulator**: easiest by far. the desktop app finds most of them on its own, see [[Emulator saves]].

**gb / gbc / gba / ds carts**: you need something that can read and write cart saves. a usb cart reader, or homebrew on a ds/3ds.

**3ds**: Checkpoint or JKSM on a 3ds with homebrew. back up, edit, restore.

**switch**: also needs homebrew (JKSV or Checkpoint). there's no other way to get at switch saves.

eff1gy never talks to nintendo's servers. no online, no home, none of that, and that's not changing.

which file you want:

- gb, gbc, gba: `.sav` (`.srm` from retroarch)
- ds: `.sav`, or `.dsv` from desmume
- 3ds: `main`
- switch: `main` for most games, `SaveData.bin` for bdsp, `savedata.bin` for let's go

save states (`.ss0`, `.state` and so on) are not saves, eff1gy can't open those.

keep a copy of the original before you edit. eff1gy makes [[Backups]] too but two copies beats one.
