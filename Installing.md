newest version is always on the [releases page](https://github.com/graypfroot/eff1gy/releases/latest).

**windows**

run `Eff1gy-Setup.exe`. smartscreen might complain because the installer isn't signed with a paid certificate, hit more info then run anyway. it updates itself after that.

**mac**

needs macOS 12 or newer. open `Eff1gy-mac.dmg`, drag it into Applications, open it. mac will say it can't verify it. go to System Settings > Privacy & Security, scroll down, open anyway. only have to do that once per version.

if it says the app is damaged, it isn't. run this in terminal and open it again:

    xattr -cr /Applications/Eff1gy.app

mac doesn't auto update (that needs a paid apple account). when there's a new version a download button shows up in the bottom right.

to check for a new version right now, it's in help > about eff1gy, or help > check for updates. arca, bytte and samle have it under about.

**linux**

ubuntu, debian, mint, pop and friends: grab the .deb and

    sudo apt install ./Eff1gy-ubuntu.deb

anything else: the AppImage. `chmod +x` it and run it. it won't start on ubuntu 24.04 or newer, use the deb there.

**phone / browser**

[graypfroot.github.io/eff1gy](https://graypfroot.github.io/eff1gy/). open your save, edit, hit export, copy the exported file over the old one. keep the old one somewhere first. you can add it to your home screen and it works offline after that.
