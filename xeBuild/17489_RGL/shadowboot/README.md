# RGLoader 17489 Shadowboot Images

Included in this folder are two RGLoader 17489 shadowboot images, built from the same patches as glitch RGLoader, minus the virtual fuses. The SE is pre-patched, so to change the patches the SE will need to be extracted, decompressed, modified, and re-injected.

## Installation

Copy the Filesystems folder to the root of your hard drive. It contains the files and folders in the proper structure for RGLoader to boot.

## Launching on Devkits

Use xboxromw2d.bin and launch it your favourite way. The SB is stock, and the SD is signed, so it will pass the devkit hypervisor checks.

## Launching on Test Kits

Use xboxromtw2d.bin, and launch it your favourite way. With the release of the IPTV exploit, it's now possible to launch unsigned shadowboots on testkits running 21256.18. Have a look at https://consolemods.org/wiki/Xbox_360:Shadowbooting for the latest tools to launch unsigned shadowboots on test kits.

If you're still running 11775.3, then the FakeAnim exploit will work: https://github.com/RGLoader/FakeAnim

## Launching on Retail kernels

ExShadowBoot is the *only* way to launch shadowboots, and you must be running the 17559 retail kernel (Softmodded, Glitch, DevGL, etc.)

https://consolemods.org/wiki/Xbox_360:Shadowbooting#ExShadowBoot

Rename xboxromtw2d.bin to xboxromw2d.bin, and launch using ExShadowBoot
