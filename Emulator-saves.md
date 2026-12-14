desktop app only, the browser version can't see your files.

the start screen has an emulator saves list. it checks the usual places for:

- azahar, citra, lime3ds
- ryujinx, and the yuzu forks (eden, citron, sudachi, suyu, torzu)
- mgba, melonds, desmume, retroarch. these keep saves next to your games, so it reads their settings to figure out where that is

portable install or saves somewhere weird? hit add folder and point it at the folder. it looks a few folders deep.

**live reload**

leave the save open while you play. when the game saves, eff1gy reloads it, so you're always looking at the current state.

the catch: the emulator keeps the save in memory. if you save in eff1gy while the game is running, the game has no idea, and the next time it saves it writes right over your changes. so after you save in eff1gy, close the game and start it again. there's a bar at the top reminding you.

if the game saves over your stuff anyway, eff1gy notices and gives you a put my changes back button.

if the game saves while you have edits you haven't saved yet, you pick: load the game's save, or keep your edits.
