plugins are single .js files that add commands to the plugins menu. add them in file > settings > plugins.

they run in a locked box. no internet, no files, no access to the rest of the app. the only thing a plugin can touch is the save you have open, through the calls below, and every change goes through the same checks as editing by hand. ctrl+z still works.

**a whole plugin**

```js
eff1gy.plugin({ name: "Max IVs", version: "1.0" });

eff1gy.command("Max IVs in party", async () => {
  let n = 0;
  for (const { loc, mon } of await eff1gy.save.all()) {
    if (loc.box !== -1 || mon.egg || mon.bad) continue;
    await eff1gy.save.set(loc, { ivs: [31, 31, 31, 31, 31, 31] });
    n++;
  }
  eff1gy.ui.toast(`maxed ${n}`);
});
```

**locations**

`{ box, index }`. box -1 is the party, boxes start at 0.

**calls**

everything returns a promise.

- `eff1gy.plugin({ name, version })` sets the name shown in settings
- `eff1gy.command(label, fn)` adds a menu item, fn runs when it's clicked
- `eff1gy.save.info()` game, gen, box count, box names, trainer
- `eff1gy.save.all()` every pokemon as `{ loc, mon }`
- `eff1gy.save.get(loc)` one pokemon or null
- `eff1gy.save.set(loc, patch)` change a pokemon, returns the updated one
- `eff1gy.save.add(patch)` new pokemon in the next free box slot, returns where it went
- `eff1gy.save.remove(loc)`
- `eff1gy.save.selected()` the slot that's selected right now, or null
- `eff1gy.legality.check(loc)` list of `{ text, severe }`
- `eff1gy.legality.fix(loc)` same as make legal, returns what's left
- `eff1gy.showdown.import(text)` paste showdown sets in, returns how many got added
- `eff1gy.showdown.export(loc)` showdown text for one pokemon
- `eff1gy.data.species()` / `moves()` / `items()` names by id for the open game
- `eff1gy.ui.toast(text)` little message at the bottom

**what a pokemon looks like**

species, form, nickname, level, exp, item, moves (4 ids), ivs and evs (hp, atk, def, spe, spa, spd), nature, gender ("M", "F" or "-"), shiny, ability, ball, friendship, fateful, egg, language, metLocation, metLevel, originGame, pid, ec, otName, tid, sid, bad.

**what a patch can change**

species (id or name), form, level, moves (ids or names), ivs, evs, nature (0-24 or name), gender, shiny, item (id or name), ball (id or name), nickname, friendship, fateful. anything out of range gets clamped, anything the game can't have gets ignored.

if a plugin throws, the error shows up as a toast and nothing else breaks.
