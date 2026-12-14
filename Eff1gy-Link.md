eff1gy link is a tiny homebrew app for the 3ds and the switch. eff1gy on your pc opens the save straight off your 3ds over wi-fi, you edit, and it goes right back. no copying files around.

works with x, y, omega ruby, alpha sapphire, sun, moon, ultra sun and ultra moon. cartridge or digital.

also diamond, pearl and platinum ds cartridges plugged into the 3ds. heartgold, soulsilver and the gen 5 carts have an infrared chip in the way, those aren't in yet.

writing to a ds cartridge: link backs up the old save first, reads every byte back after writing, and puts the old save back if anything doesn't match.

**what you need**

- a 3ds with custom firmware. if you don't have it, [3ds.hacks.guide](https://3ds.hacks.guide). eff1gy doesn't help with that part
- the 3ds and your pc on the same wi-fi
- the desktop app, the browser version can't do this

**setup**

easiest: open FBI on the 3ds, go to remote install, scan qr code, and point it at this. it installs link to your home menu.

<img src="https://raw.githubusercontent.com/graypfroot/eff1gy/main/public/link-qr.png" width="180" alt="QR code for Eff1gy Link">

the desktop app shows the same code under consoles, get link.

no FBI? grab `Eff1gy-Link.3dsx` from the [latest release](https://github.com/graypfroot/eff1gy/releases/latest), put it in the `3ds` folder on your sd card and open it from the homebrew launcher.

**using it**

open eff1gy link on the 3ds, then open eff1gy on your pc. your saves show up under consoles on the start screen. the first time, eff1gy asks for the code on the console's screen so nobody else on your wi-fi can grab your saves. you only type it once. click one, edit, hit save, it goes straight back to the 3ds. then start the game.

nothing shows up? some routers stop devices from finding each other. type the ip shown on the 3ds screen into the box under consoles and hit connect. eff1gy remembers it.

before every save, link copies the old one to `sd:/eff1gy/backups` on the 3ds.

**switch**

works with every pokemon game on the switch that has a save: let's go, sword/shield, bdsp, legends arceus, scarlet/violet and z-a. needs atmosphere.

1. grab `Eff1gy-Link.nro` from the [latest release](https://github.com/graypfroot/eff1gy/releases/latest)
2. put it in the `switch` folder on your sd card
3. open it from the homebrew menu. open it from a game (hold R while starting one) rather than the album, it needs the memory

close the game whose save you want first. each switch user shows up on its own, so you can pick whose save. before every save link copies the old one to `sd:/eff1gy/backups`.

nothing goes over the internet. eff1gy and your 3ds talk directly on your own wi-fi. no servers, not nintendo's and not ours.
