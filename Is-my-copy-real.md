eff1gy only comes from [github.com/graypfroot/eff1gy](https://github.com/graypfroot/eff1gy) and [graypfroot.github.io/eff1gy](https://graypfroot.github.io/eff1gy/). that's it. no other sites, no paid version, no discord selling "premium" builds.

official builds get signed when github builds them, and the app checks that every time it starts. if someone modified or rebuilt your copy, there's a red bar at the top saying so. on windows and mac a tampered copy usually won't open at all.

want to check a download yourself? every release has a `SHA256SUMS.txt` and a signed build record. with the [github cli](https://cli.github.com):

    gh attestation verify Eff1gy-Setup.exe --repo graypfroot/eff1gy

if that fails, don't run it. download it again from the releases page.
