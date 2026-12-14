tools > check legality (ctrl+l) goes through everything in the save. the editor also shows problems for whatever pokemon you have selected.

make legal fixes what it can, then shows you what it changed. you can undo any of it.

what it checks:

- moves: level up, tm/tutor, egg moves, event moves
- stats, ivs/evs, nature, ability, hidden abilities, gender
- where it was caught: encounter tables for gen 3, 4, 5, x/y, gen 7, sword/shield and bdsp
- balls, transfers between games, shiny locks
- gen 3/4 pid/iv rng, gen 5 wild pids
- events and mystery gifts (level, shiny, nature, ivs, ball)
- ribbons, tera types, memories, trainer info, pokerus

what it doesn't do yet:

- encounters for omega ruby/alpha sapphire, let's go, legends arceus, scarlet/violet and z-a
- matching a pokemon to the exact event card it came from
- raid seeds

it gets tested against a pile of real saves, but it's not perfect. if it flags something you caught normally, that's a bug, [open an issue](https://github.com/graypfroot/eff1gy/issues/new?template=bug.yml) and attach the save if you can. same if it misses something that's obviously hacked.
