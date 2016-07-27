This guide explains how you can dump `ticket.db` from a 3DS console.

## Requirements
* A 3DS system with one of the following:
    * Firmware version <=9.2.0-X, and access to homebrew
    * arm9loaderhax installed
* [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases) by d0k3  
  See its [README](https://github.com/d0k3/Decrypt9WIP#how-to-run-this--entry-points) on how to set it up.

## Dumping
1. Get the latest release of Decrypt9WIP.
2. Make a folder at the root called `Decrypt9`.
3. Enter Decrypt9 using one of the various entry points.
4. Choose "SysNAND Options" or "EmuNAND Options", depending on which NAND you want to dump from.
5. Choose "File Dump..." then "Dump ticket.db".
6. Choose the filename you want (e.g. `ticket_emu.db`, `emuticket.db`, `ticket.db`).
7. Press A, and the file will be dumped to `/Decrypt9`.

Now you can use `ticket.db` with other programs such as [[FunkyCIA2|Download Nintendo eShop purchases and other downloads with FunkyCIA2]] to download games and applications from Nintendo eShop and pack them into the CIA format.