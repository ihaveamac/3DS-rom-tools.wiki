This mini guide explains how to change the title ID (specifically unique ID) in an extracted NCCH header and Extended Header (ExHeader).

Examples in this guide use information for Super Smash Bros. for Nintendo 3DS (`00040000000EDF00`).

## Requirements
* An extracted NCCH header and ExHeader
  See [[Extract .cia]]
* A hex editor  
  Any should be fine. Suggested ones:
    * Windows: [HxD](https://mh-nexus.de/en/hxd/)
    * Mac: [Hex Fiend](http://ridiculousfish.com/hexfiend/)
    * Linux: [Bless](http://home.gna.org/bless/) (your package manager might have it)

Each unique ID is three bytes long. For example, `EDF` is `000EDF` normally, and `00 0E DF` when separated by bytes.

The title ID is stored in little-endian, so the bytes are in reverse order. For example, a unique ID of `0F7014` would be `0F 70 14` normally, and `14 70 0F` in reverse.

## Editing NCCH header
1. Open the NCCH header (might be `ncchheader.bin`) in your hex editor.
2. Find the unique ID in two locations:
    * `0x109`
    * `0x119`

<img src="ncchheader.png" width=501>

3. Edit the three locations with your new unique ID.

## Editing ExHeader
1. Open the ExHeader (`exheader.bin`) in your hex editor.
2. Find the unique ID in three possible locations:
    * `0x1C9`
    * `0x201`
    * `0x601`
