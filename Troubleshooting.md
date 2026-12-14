**"this save has checksum errors"**

the file was already damaged, or something else edited it, before eff1gy opened it. saving in eff1gy rewrites the checksums, but load it in game before you trust it.

**the game says the save is corrupted after editing**

restore a backup (see [[Backups]]) and open an issue with the original save. this shouldn't happen.

**my edits are gone**

you probably saved in eff1gy while the game was still running and the game saved over it. see [[Emulator saves]].

**mac says the app is damaged**

it's not, it just isn't signed with a paid apple account. `xattr -cr /Applications/Eff1gy.app` in terminal fixes it.

**the AppImage won't start**

on ubuntu 24.04 and newer it can't. use the .deb.

**it won't open my save**

make sure it's the real save and not a save state, see [[Getting your save]]. if it is, open an issue and attach it.

**something i caught normally gets flagged**

that's a bug on my end. issue plus the save, please.
