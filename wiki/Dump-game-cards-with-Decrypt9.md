This guide explains how you can dump game cards to a CTR Cart Image (.3ds/.cci) using a 3DS.

This also works with Hourglass9, an arm9loaderhax-only tool set up with [Plailect's Guide](https://3ds.guide/).

## Requirements
* A 3DS system with one of the following:
  * arm9loaderhax installed (recommended)
  * Firmware version <=11.3.0-X, and access to homebrew
* [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases) by d0k3  
  See its [README](https://github.com/d0k3/Decrypt9WIP#how-to-run-this--entry-points) on how to set it up.
* Some patience with huge games

## Setting up
1. Get the latest release of Decrypt9WIP.
2. Make two folders on the SD card named `files9` and `files9/D9Game`.
3. If you are dumping + decrypting, get these slot keys (or an `aeskeydb.bin` with them, provided by [Plailect's Guide](https://3ds.guide/)) and place them at the root or `/files9` (you can find them online):
  * `slot0x25KeyX.bin` - 7.x NCCH
    * Needed for decrypting Secure2 on Old3DS <7.0 or arm9loaderhax
    * SHA256: `7e878dde92938e4c717dd53d1ea35a75633f5130d8cfd7c76c8f4a8fb87050cd`
  * `slot0x18KeyX.bin` - New3DS 9.3 NCCH
    * Needed for decrypting Secure3 for some New3DS exclusive titles on Old3DS without arm9loaderhax
    * SHA256: `76c76b655db85219c5d35d517ffaf7a43ebad66e31fbdd5743925937a893ccfc`
  * `slot0x1BKeyX.bin` - New3DS 9.6 NCCH
    * Needed for decrypting Secure4 for some New3DS exclusive titles in every environment
    * SHA256: `9a201e7c3737f3722e5b578d11837f197ca65bf52625b2690693e4165352c6bb`

## Dumping
1. Enter Decrypt9 using one of the various entry points.
2. Insert the game card you want to dump.
3. Choose "Gamecard Dumper Options."
4. Choose the option that fits what you need:
  * **Dump Cart (full)**  
    Dump game card as-is with padding data
  * **Dump Cart (trim)**  
    Dump game card as-is without padding data (trimmed)
  * **Dump & Decrypt Cart (full)**  
    Dump game card decrypted with padding-data
  * **Dump & Decrypt Cart (trim)**  
    Dump game card decrypted without padding-data (trimmed)
    * This might be preferred for converting to CIA, extracting, or for use in an emulator like Citra.
  * **Dump Cart to CIA**  
    Dump game card decrypted to CIA format
    * This might be preferred if you want to modify the CIA and easily rebuild it.
  * **Dump Private Header**  
    Dump private header from game card, for use with flash carts in particular
5. Wait for the process to finish.
6. Your game/private header should now be dumped in `/files9/D9Game`

## Common Errors
* "Error reaching cart NCCH header"
  * Make sure the game icon appears at the Home Menu. This may need region-free patches for Home Menu.
  * If it's a Nintendo 3DS game, some cards can't be dumped for some unknown reason. Leave a post about it on Decrypt9's [GBAtemp thread](https://gbatemp.net/threads/388831/), or [check GitHub issues](https://github.com/d0k3/Decrypt9WIP/issues).
* *Work in progress*
