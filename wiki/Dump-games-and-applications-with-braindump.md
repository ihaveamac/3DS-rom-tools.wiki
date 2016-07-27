This guide explains how you can dump a game's Executable Filesystem (ExeFS) and Read-Only Filesystem (RomFS) using braindump, a userland homebrew program that works on the latest 3DS firmware version.

If you have a 3DS system with <=9.2.0-X or arm9loaderhax, you are able to get more complete dumps if you use [[Decrypt9|Dump game cards with Decrypt9]] for game cards, [[FunkyCIA2|Download Nintendo eShop purchases and other downloads with FunkyCIA2]] to download eShop purchases with a dumped [[ticket.db|Dump ticket.db from a 3DS]], or [[FunKeyCIA|Download Nintendo eShop purchases and other downloads with FunKeyCIA]] to download titles with titlekeys.

## Limitations
* You can only get a game or application's ExeFS and RomFS.
* This does not work for titles that are using 9.6 digital game encryption.
    * If a [custom mmap](https://github.com/ihaveamac/9.6-dbgen-xmls) is used for these games, the game's code can't be dumped, but the RomFS can.
* The dumps cannot be used alone to build CCI(.3ds/.cci)/CIA files.

## Requirements
* A 3DS system with access to \*hax 2.5 or later
* [braindump](https://github.com/neobrain/braindump/releases) by neobrain
* Some patience with huge games

## Dumping
* Use an entry point for \*hax to enter the Homebrew Launcher.
* Find and choose braindump. By default it has a "?" icon.
* Pick the title you wish to dump.
* If braindump starts, wait for the ExeFS/RomFS to finish dumping.
* A .cxi file will be created at the root of the SD card.

You can now use the file in [Citra, a Nintendo 3DS emulator](https://citra-emu.org), or [[extract it further|Extract a game or application dumped from braindump in .cxi format]].
