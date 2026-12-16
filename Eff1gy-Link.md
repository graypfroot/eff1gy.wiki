eff1gy link is a tiny homebrew app for the 3ds and the switch. eff1gy on your pc opens the save straight off your 3ds over wi-fi, you edit, and it goes right back. no copying files around. it also works over the internet, so you can edit from your phone (see below).

works with x, y, omega ruby, alpha sapphire, sun, moon, ultra sun and ultra moon. cartridge or digital.

also diamond, pearl and platinum ds cartridges plugged into the 3ds. heartgold, soulsilver and the gen 5 carts have an infrared chip in the way, those aren't in yet.

writing to a ds cartridge: link backs up the old save first, reads every byte back after writing, and puts the old save back if anything doesn't match.

**what you need**

- a 3ds with custom firmware. if you don't have it, [3ds.hacks.guide](https://3ds.hacks.guide). eff1gy doesn't help with that part
- the 3ds and your pc on the same wi-fi, or internet mode to use your phone or any browser

**setup**

easiest: open FBI on the 3ds, go to remote install, scan qr code, and point it at this. it installs link to your home menu.

<img src="https://raw.githubusercontent.com/graypfroot/eff1gy/main/public/link-qr.png" width="180" alt="QR code for Eff1gy Link">

the desktop app shows the same code under consoles, get link.

no FBI? grab `Eff1gy-Link.3dsx` from the [latest release](https://github.com/graypfroot/eff1gy/releases/latest), put it in the `3ds` folder on your sd card and open it from the homebrew launcher.

**using it**

open eff1gy link on the 3ds, then open eff1gy on your pc. your saves show up under consoles on the start screen. the first time, eff1gy asks for the code on the console's screen so nobody else on your wi-fi can grab your saves. you only type it once. click one, edit, hit save, it goes straight back to the 3ds. then start the game.

nothing shows up? some routers stop devices from finding each other. type the ip shown on the 3ds screen into the box under consoles and hit connect. eff1gy remembers it.

before every save, link copies the old one to `sd:/eff1gy/backups` on the 3ds.

**over the internet, from your phone**

a browser can't reach a console on your wi-fi, so link can connect out to a relay instead. works from your phone or any browser, on any network.

1. open eff1gy link on the 3ds or switch and press Y. it shows an 8 character code and a qr code
2. scan the qr code with your phone's camera. or open [graypfroot.github.io/eff1gy](https://graypfroot.github.io/eff1gy/) anywhere and type the code under console
3. the console asks if it should let that phone in. press A
4. pick a save, edit, save. it goes straight to the console, and the old save gets backed up first like always

press Y again to turn it off. you get a new code every time.

everything between your phone and your console is sealed with a key that comes from the code, and the code never goes to the relay. the relay only passes sealed messages along and keeps nothing, a session is gone a few minutes after link stops. a place that gets codes wrong 20 times in an hour is turned away for the hour, and even a right guess still needs someone to press A on the console.

switch can't connect? check the date in its settings. if it's wrong the secure connection fails, and link tells you so on screen.

**switch**

works with every pokemon game on the switch that has a save: let's go, sword/shield, bdsp, legends arceus, scarlet/violet and z-a. needs atmosphere.

1. grab `Eff1gy-Link.nro` from the [latest release](https://github.com/graypfroot/eff1gy/releases/latest)
2. put it in the `switch` folder on your sd card
3. open it from the homebrew menu. open it from a game (hold R while starting one) rather than the album, it needs the memory

close the game whose save you want first. each switch user shows up on its own, so you can pick whose save. more than six saves? left and right scroll through them. before every save link copies the old one to `sd:/eff1gy/backups`.

**editing a switch game while it's running**

sword/shield, scarlet/violet, legends arceus and z-a. boxes only for now, not the party.

1. close the game, open link like normal and open your save in eff1gy
2. start the game and load in. press HOME and open eff1gy link from the album this time, so the game stays open behind it
3. in eff1gy pick tools > edit boxes live in the game. it looks through the game's memory for your boxes, give it a few seconds
4. edit. every box change goes straight into the game
5. close link, go back to the game, save in the game

link only touches the boxes it found, one whole slot at a time, and only slots that pass the game's own checksum. if the boxes in the game don't match the save you opened, it won't go live at all. save in the game and open that save again.

**the code**

the pairing code never goes over your wi-fi. link sends eff1gy a one-time challenge and eff1gy proves it knows the code without sending it, so someone on the same network can't grab it. five wrong codes in ten minutes locks link for five minutes.

if eff1gy says link is too old, grab the newest Eff1gy-Link from the latest release and put it on the console again. older link apps don't do this and eff1gy won't talk to them anymore.

on wi-fi nothing goes over the internet. eff1gy and your console talk directly on your own network. internet mode goes through the relay above, and only when you press Y. never nintendo's servers, either way.
