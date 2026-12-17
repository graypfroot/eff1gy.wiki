tools > check legality (ctrl+l) goes through everything in the save. the editor also shows problems for whatever pokemon you have selected.

make legal fixes what it can, then shows you what it changed. you can undo any of it.

importing showdown sets with "make legal" on goes further: it works out how you could really have gotten that pokemon (caught, hatched, a raid or an event) and picks whichever keeps the most of your set. if a move had to go, the level had to go up or it just can't be legal in that game, it says so. filling the living dex works the same way, see [[Tools]].

what it checks:

- moves: level up, tm/tutor, egg moves, event moves
- stats, ivs/evs, nature, ability, hidden abilities, gender
- where it was caught: encounter tables for crystal, gen 3 through 7, let's go, sword/shield, bdsp, legends arceus, scarlet/violet and z-a
- balls, transfers between games, shiny locks
- the lowest level a pokemon can have, caught or evolved. scarlet/violet go by region
- gen 3/4 pid/iv rng, colosseum and xd, gen 5 wild pids
- the seed behind wild and raid catches in sword/shield, tera raids in scarlet/violet, and the roaming ones in bdsp
- which letter an unown can be, and which maushold or dudunsparce you can have
- events and mystery gifts: matches each one to the exact card it came from, from gen 3 all the way to z-a, and checks it against that card (trainer, id, level, ball, shiny, nature, ivs, pid, relearn moves, language). the editor shows which event it is
- ribbons, tera types, memories, trainer info, pokerus

what it doesn't do yet:

- exact spots and levels in legends arceus and scarlet/violet. outbreaks drop pokemon outside their usual spots and levels and the save doesn't say which ones came from one, so those only get checked by area
- seeds of shiny raid catches in sword/shield
- everything in sword/shield memories, and sizes in let's go

new rules get tried on about 43,000 real pokemon from public saves before they go in, but it's not perfect. if it flags something you caught normally, that's a bug, [open an issue](https://github.com/graypfroot/eff1gy/issues/new?template=bug.yml) and attach the save if you can. same if it misses something that's obviously hacked.
