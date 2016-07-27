This mini guide explains how to change the title ID (specifically unique ID) in an extracted NCCH header and Extended Header (ExHeader).

Examples in this guide use information for USA Super Smash Bros. for Nintendo 3DS (`00040000000EDF00`).

Note this might break Download Play, unless the CIA inside the Download Play child container is edited too. A guide for this will be worked on eventually.

## Requirements
* An extracted NCCH header and ExHeader  
  See [[Extract .cia|Extract a game or application in .cia format]] on details for extracting. Use 3dstool to extract the NCCH header, or manually save the first 0x200 bytes of the contents.
* A hex editor  
  Any should be fine. Suggested ones:
  * Windows: [HxD](https://mh-nexus.de/en/hxd/)
  * Mac: [Hex Fiend](http://ridiculousfish.com/hexfiend/)
  * Linux: [Bless](http://home.gna.org/bless/) (your package manager might have it)

Each unique ID is three bytes long. For example, `EDF` is `000EDF` normally, and `00 0E DF` when separated by bytes.

The title ID is stored in little-endian, so the bytes are in reverse order. For example, a unique ID of `0F7014` would be `0F 70 14` normally, and `14 70 0F` in reverse.

## Editing NCCH header
1. Open the NCCH header (might be `ncchheader.bin`), or CFA in your hex editor.
2. Find the unique ID in two locations:
  * `0x109`
  * `0x119`
3. Edit the three locations with your new unique ID.

<img src="ncchheader.png" width="501">

## Editing ExHeader (only for CXI)
1. Open the ExHeader (`exheader.bin`) in your hex editor.
2. Find the unique ID in three possible locations:
  * `0x1C9`
  * `0x201`
  * `0x601`
3. If the unique ID is at one of these locations, edit it with your new unique ID.

<img src="exheader-1.png" width="501">
<img src="exheader-2.png" width="501">
