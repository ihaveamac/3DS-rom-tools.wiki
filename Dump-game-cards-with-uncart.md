This guide explains how you can dump game cards to a CTR Cart Image (.3ds/.cci) using a 3DS.

## Requirements
* A 3DS system with one of the following:
 * Firmware version <=9.2.0-X, and access to homebrew
 * arm9loaderhax installed
* uncart:
 * [arm9loaderhax build](https://github.com/AuroraWright/uncart/releases)
 * [non-arm9loaderhax build](https://github.com/ihaveamac/uncart/releases)
* Some patience with huge games

## Setting up
* If using the arm9loaderhax build, set up with a payload loader (e.g. BootCTR9, Luma3DS chainloader).
* If using the non-arm9loaderhax build, extract the archive to the root and use with the Homebrew Launcher.

## Dumping
1. Enter uncart using one of the entry points.
2. Insert the game card you want to dump.
3. Press any button to continue, and uncart will read the game card.
4. Verify there are no errors reading the game card.
5. Switch the SD card if needed and press any button to dump, or SELECT to cancel.
6. Wait for the process to finish.
7. Your game should now be dumped at the root with a filename with the format "`CTR-X-XXXX.3ds`/`KTR-X-XXXX.3ds`".

## Common Errors
*Work in progress*