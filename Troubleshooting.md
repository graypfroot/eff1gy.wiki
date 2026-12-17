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

**eff1gy can't find my 3ds or switch**

both need to be on the same wi-fi as the pc, with link open. some routers stop devices from finding each other, so type the ip from the console into the box under consoles. or press Y in link and use the code over the internet.

**link says too many wrong codes**

wait five minutes and type the code again. see [[Eff1gy Link]].

**my save is corrupted / won't open / the game says the save is broken**

file > holding an eff1gy, pick the save. it tries everything it knows: fixes checksums, rebuilds gen 3 saves from the best copy of each section, pulls gen 2 and gen 4 back from their backup copies, fixes the gen 5 checksum table, trims or fills files that are the wrong size, and fixes pokemon whose data is fine but checksum isn't.

then it tells you what it fixed and what's gone. hit open it and save it somewhere new, the original file doesn't get touched.

it can't bring back data that isn't anywhere in the file anymore. if both copies of something are wrecked, that part's gone.
