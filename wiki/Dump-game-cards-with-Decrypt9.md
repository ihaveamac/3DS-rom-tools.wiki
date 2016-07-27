This guide explains how you can dump game cards to a CTR Cart Image (.3ds/.cci) using a 3DS.

Only Nintendo 3DS (CTRCARD) games can be dumped, not Nintendo DS/DSi (NTRCARD).

## Requirements
* A 3DS system with one of the following:
    * Firmware version <=9.2.0-X, and access to homebrew
    * arm9loaderhax installed
* [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases) by d0k3  
  See its [README](https://github.com/d0k3/Decrypt9WIP#how-to-run-this--entry-points) on how to set it up.
* Some patience with huge games

## Setting up
1. Get the latest release of Decrypt9WIP.
2. Make two folders at the root of the SD card: `D9Game` and `Decrypt9`
3. If you are dumping + decrypting, get these keys and place them at the root or `/Decrypt9` (you can find them online):
    * `slot0x25KeyX.bin` - 7.x NCCH
        * Needed for decrypting Secure2 on Old3DS <7.0 or arm9loaderhax
        * MD5: 817fd1bffba60f79cf8cdf19caf28923
    * `slot0x18KeyX.bin` - New3DS 9.3 NCCH
        * Needed for decrypting Secure3 for some New3DS exclusive titles on Old3DS or arm9loaderhax
        * MD5: 32ae55444f3feca802a6ed251a619bc7
    * `slot0x1BKeyX.bin` - New3DS 9.6 NCCH
        * Needed for decrypting Secure4 for some New3DS exclusive titles in all cases
        * MD5: 79cd40405d0f5417ae73a064318cbf0d

## Dumping
1. Enter Decrypt9 using one of the various entry points.
2. Insert the game card you want to dump.
3. Choose "Gamecard Dumper Options."
4. Choose the option that fits what you need:
    * Dump Cart (full) - dump game card as-is with padding data
    * Dump Cart (trim) - dump game card as-is without padding data (trimmed)
    * Dump & Decrypt Cart (full) - dump game card decrypted with padding-data
    * Dump & Decrypt Cart (trim) - dump game card decrypted without padding-data (trimmed)
      Usually this is the option you want for converting to CIA, extracting, or for use in an emulator like Citra.
    * Dump Private Header - dump private header from game card, for use with flash carts in particular
5. Wait for the process to finish.
6. Your game should now be dumped in `/D9Game` with a filename with the format "`CTR-X-XXXX.3ds`/`KTR-X-XXXX.3ds`" or "`-dec.3ds`". Private headers end in `-private.bin`.

## Common Errors
*Work in progress*
