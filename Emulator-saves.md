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

**live editing in mgba**

ruby, sapphire, emerald, firered and leafgreen in mgba 0.10 or newer. edits go straight into the running game, no restarting. boxes only for now, not the party.

1. open the game's save in eff1gy, then tools > save the mgba script. it's also on the [latest release](https://github.com/graypfroot/eff1gy/releases/latest) as `eff1gy.lua`
2. in mgba: tools > scripting, then file > load script and pick eff1gy.lua
3. save in the game, so the game and the file in eff1gy agree
4. in eff1gy pick tools > edit boxes live in the game
5. edit away. save in the game when you're done

keep the game unpaused, the script only runs between frames. it only listens on your own pc and can only touch the game's ram. emerald and firered move their save data around when you change maps, eff1gy follows it.
