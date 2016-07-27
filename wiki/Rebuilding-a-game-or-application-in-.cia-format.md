This guide explains how you can rebuild a CTR Importable Archive (CIA) from the extracted contents of a game or application.

This guide is focused on rebuilding contents that were already extracted from a CIA or CCI (.3ds/.cci).

**This page is still a work in progress, and not everything on it has been fully tested.**

**The RSF methods are currently not good methods for newer games (9.0+?), update data or system titles. If possible use the "extracted NCCH header".**

If you're rebuilding based off a CCI (.3ds/.cci) and are not using the RSF method, at the moment it would be easier to convert it to CIA using a tool like [3dsconv](https://github.com/ihaveamac/3dsconv).

## Requirements
* *Work in progress*
* [Python 2.7](https://www.python.org/downloads/release/python-2711/)
* [ctrtool and makerom](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* [3dstool](https://github.com/dnasdw/3dstool/releases)
* A 3DS system with signature patches to install "un-legit" CIA files
* An extracted game's contents
    * At the very least, you need the code, banner, icon, ExHeader, and RomFS to easily rebuild.
    * Having the original game/application means you can get the CompanyCode, ProductCode, and UniqueId from it. These can be filled in manually if needed.
    * If rebuilding a game based on an extracted NCCH Header, extracting the logo and plain region is recommended.
* If using the RSF methods:
  * [`dummy.rsf`](https://github.com/ihaveamac/3DS-rom-tools/raw/master/rsfgen/dummy.rsf.zip)
      * This file must have DOS line endings. If your resulting RSF looks strange, this might be the reason.
  * One of the Python scripts for RSF generation:
      * [`rsfgen.py`](https://github.com/ihaveamac/3DS-rom-tools/blob/master/rsfgen/rsfgen.py) - used with an existing .3ds/.cci and decrypted/extracted ExHeader
      * [`rsfgen_cia.py`](https://github.com/ihaveamac/3DS-rom-tools/blob/master/rsfgen/rsfgen_cia.py) - used with an existing decrypted .cia
      * [`rsfgen_exh.py`](https://github.com/ihaveamac/3DS-rom-tools/blob/master/rsfgen/rsfgen_exh.py) - used with an ExHeader (does not get CompanyCode, ProductCode, or UniqueId automatically)
* Basic knowledge of the Terminal/Command Line

## Useful notes
* NCCH partitions of a CCI (.3ds/.cci)

    Partition | Use | Type
    --- | --- | ---
    0 | Game Executable | [[CXI|Glossary]]
    1 | Manual | [[CFA|Glossary]]
    2 | Download Play Child container | [[CFA|Glossary]]
    6 | New3DS Update Data | [[CFA|Glossary]]
    7 | Old3DS Update Data | [[CFA|Glossary]]

  3, 4, and 5 do exist, but don't usually contain anything.

* Content Indexes for a CIA (i.e. `XXXX` in `contents.XXXX.00000000`)  
  Downloadable Content (including Themes) do not follow this format. Some system titles also only use a [[CFA|Glossary]] as the first index.

    Index | Use | Type
    --- | --- | ---
    0 | Game Executable | [[CXI|Glossary]]
    1 | Manual | [[CFA|Glossary]]
    2 | Download Play Child container | [[CFA|Glossary]]

* *Small note*: If you are rebuilding a title to be installed to NAND, you must encrypt NCCH first with Decrypt9. Place your CIA in `/D9Game`, then go to "Game Decryptor Options" and "CIA Encryptor (NCCH)".

## Rebuilding based on a decrypted CIA, using extracted NCCH Header
**Warning**: This is currently not fully tested.

1. Make sure you have extracted:

    * the CIA's contents,
    * the ExHeader, Logo region, Plain region, ExeFS and RomFS have been extracted from the first content (Game Executable),
        * Note that the Logo region is inside the ExeFS for pre-5.0.0-11 applications.
    * the ExeFS header extracted (if the ExeFS contents were extracted at all)

    See [[Extract .cia|Extract a game or application in .cia format]] for details on extracting.

2. If you want to edit the title ID, it needs to be edited in the NCCH header and ExHeader. For other contents (CFAs) besides Game Executable, the CFA can be edited directly instead.
    * [[Edit title ID with extracted NCCH header and ExHeader|Edit title ID with extracted NCCH header and ExHeader]]

3. If the ExeFS needs to be rebuilt, use 3dstool to rebuild:

    ```bash
    3dstool -cvtf exefs exefs.bin --exefs-dir exefs/ --header exefsheader.bin
    ```

4. If the RomFS needs to be rebuilt, use 3dstool to rebuild:

    ```bash
    3dstool -cvtf romfs romfs.bin --romfs-dir romfs/
    ```

5. Use 3dstool to rebuild the CXI. For example:

    ```bash
    3dstool -cvtf cxi game.cxi --header ncchheader.bin --exh exheader.bin --logo logo.bcma.lz --plain plain.bin --exefs exefs.bin --romfs romfs.bin
    ```

    Explanation of possible arguments for this situation:
    * `-c` or `--create` - Create file
    * `-v` or `--verbose` - Print more information
    * `-t` or `--type` - optional, Type of file
    * `-f` or `--file` - required, Target file
    * `--header` - NCCH header to use
    * `--exh` or `--extendedheader` - Extended Header to use
    * `--logo` or `--logoregion` - [[Logo|Glossary]] to use (only for 5.0.0-11+ applications)
    * `--plain` or `--plainregion` - [[Plain region|Glossary]] to use
    * `--romfs` - RomFS to use
    * `--exefs` - ExeFS to use

6. Use makerom to rebuild the CIA with the contents. Include any others you might want, with the appropriate index.

    For example, to include just the Game Executable:
    ```bash
    makerom -f cia -o game.cia -content game.cxi:0:0
    ```

    ...or to include the Manual and Download Play child container as well:
    ```bash
    makerom -f cia -o game.cia -content game.cxi:0:0 -content manual.cfa:1:1 -content dlpchild.cfa:2:2
    ```

    Explanation of possible arguments for this situation:
    * `-f` - Format to save as
    * `-o` - File to save to
    * `-content file:index:id` - Content to include, "`id`" not required
    * `-ver` - Title Version, accepts decimal and hex
    * `-major` - Major version
    * `-minor` - Minor version
    * `-micro` - Micro version

## Rebuilding based on a decrypted CIA, using RSF
**Warning**: This is currently not fully tested.

1. Use `rsfgen_cia.py` on the CIA and a copy of the dummy RSF:

    ```bash
    python rsfgen_cia.py -c original_game.cia -o game.rsf
    ```

    Explanation of possible arguments for this situation:
    * `-c` or `--cia` - CIA file to use
    * `-o` or `--rsf` - Template RSF to use and write to
    * `-f icon` or `--regionfree icon` - Apply region-free to the specified icon (usually `icon.bin`)
    * `-s` or `--spoof` - Spoof the minimum required kernel version to 2.33 (4.0 NATIVE_FIRM)

    You should make sure the RSF doesn't display garbage data. If it does, your CIA might not be fully decrypted.  
    If you get "`CIA is probably encrypted (NCCH magic not found)`", your CIA might be encrypted.
    * [[Decrypt a game/app on a 3DS|Decrypt a game or application using a 3DS]]

    If you are sure it's fully decrypted, the NCCH magic offset might be at an unknown location. Please create a [new issue](https://github.com/ihaveamac/3DS-rom-tools/issues) if this is the case.

2. Modify the RSF file as needed (for instance, changing the UniqueId, Category, etc.).

3. Make sure you have extracted:

    * the CIA's contents,
    * the ExHeader, ExeFS and RomFS have been extracted from the first content (Game Executable),
    * the decompressed code/icon/banner have been extracted from the ExeFS of the first content.

    See [[Extract .cia|Extract a game or application in .cia format]] for details on extracting.

4. If the RomFS needs to be rebuilt, use 3dstool to rebuild:

    ```bash
    3dstool -cvtf romfs romfs.bin --romfs-dir romfs/
    ```

5. Use makerom to rebuild the Game Executable from the extracted contents and RSF. For example:

    ```bash
    makerom -f cxi -o game.cxi -rsf game.rsf -code exefs/code.bin -icon exefs/icon.bin -banner exefs/banner.bin -exheader exheader.bin -romfs romfs.bin
    ```

    Explanation of possible arguments for this situation:
    * `-f` - Format to save as
    * `-o` - File to save to
    * `-rsf` - [[RSF|Glossary]] to use
    * `-code` - Code to use
    * `-icon` - Icon/SMDH to use
      * An SMDH generated with smdhtool will probably not work out of the box. You should use [bannertool](https://github.com/Steveice10/bannertool)'s "makesmdh".
    * `-banner` - Banner to use
    * `-exheader` - Extended Header to use
    * `-romfs` - RomFS to use
    * `-exefslogo` Include Logo in ExeFS, required if the CIA will be used on <5.0.0-11
    * `-logo` - [[Logo|Glossary]] file to use (overrides "BasicInfo/Logo" in RSF), generally not needed
    * `-plainrgn` - [[Plain region|Glossary]] file to use, generally not needed

6. Use makerom to rebuild the CIA with the contents. Include any others you might want, with the appropriate index.

    For example, to include just the Game Executable:
    ```bash
    makerom -f cia -o game.cia -content game.cxi:0
    ```
    ...or to include the Manual and Download Play child container as well:
    ```bash
    makerom -f cia -o game.cia -content game.cxi:0 -content manual.cfa:1 -content dlpchild.cfa:2
    ```
    The original content names might be:
    * `contents.0000.xxxxxxxx` - Game Executable
    * `contents.0001.xxxxxxxx` - Manual
    * `contents.0002.xxxxxxxx` - Download Play child container

    Explanation of possible arguments for this situation:
    * `-f` - Format to save as
    * `-o` - File to save to
    * `-content file:index:id` - Content to include, "`id`" not required
    * `-ver` - Title Version, accepts decimal and hex
    * `-major` - Major version
    * `-minor` - Minor version
    * `-micro` - Micro version

## Rebuilding based on a CCI (.3ds/.cci), using RSF
**Warning**: This is currently not fully tested.

1. Extract the ExHeader from the CCI. See [[Extract .3ds/.cci|Extract a game or application in .3ds or .cci format]] for details.

2. Use `rsfgen.py` on the CCI and a copy of the dummy RSF:

    ```bash
    python rsfgen.py -r original_game.3ds -e exheader.bin -o game.rsf
    ```

    Explanation of possible arguments for this situation:
    * `-r` or `--rom` - CCI to use
    * `-e` or `--exheader` - Decrypted ExHeader to use
    * `-o` or `--rsf` - Template RSF to use and write to
    * `-f icon` or `--regionfree icon` - Apply region-free to the specified icon (usually `icon.bin`)
    * `-s` or `--spoof` - Spoof the minimum required kernel version to 2.33 (4.0 NATIVE_FIRM)

    You should make sure the RSF doesn't display garbage data. If it does, your ExHeader might not be decrypted.  
    If the CCI is encrypted, you need to decrypt it, or generate XORpads and use the ExHeader XORpad to decrypt & extract it.
    * [[Decrypt a game/app on a 3DS|Decrypt a game or application using a 3DS]]
    * [[Generate XORpads for .3ds/.cci|Generate XORpads for a game or application in .3ds or .cci format using a 3DS]]

3. Modify the RSF file as needed (for instance, changing the UniqueId, Category, etc.).

4. Make sure you have extracted:

    * the CCI's contents,
    * the ExHeader, ExeFS, and RomFS have been extracted from the first content (Game Executable),
    * the decompressed code/icon/banner have been extracted from the ExeFS of the first content.

    See [[Extract .3ds/.cci|Extract a game or application in .3ds or .cci format]] for details on extracting.

5. If the RomFS needs to be rebuilt, use 3dstool to rebuild:

    ```bash
    3dstool -cvtf romfs romfs.bin --romfs-dir romfs/
    ```

6. Use makerom to rebuild the Game Executable from the extracted contents and RSF. For example:

    ```bash
    makerom -f cxi -o game.cxi -rsf game.rsf -code exefs/code.bin -icon exefs/icon.bin -banner exefs/banner.bin -exheader exheader.bin -romfs romfs.bin
    ```

    Explanation of possible arguments for this situation:
    * `-f` - Format to save as
    * `-o` - File to save to
    * `-rsf` - [[RSF|Glossary]] to use
    * `-code` - Code to use
    * `-icon` - Icon/SMDH to use
      * An SMDH generated with smdhtool will probably not work out of the box. You should use [bannertool](https://github.com/Steveice10/bannertool)'s "makesmdh".
    * `-banner` - Banner to use
    * `-exheader` - Extended Header to use
    * `-romfs` - RomFS to use
    * `-exefslogo` Include Logo in ExeFS, required if the CIA will be used on <5.0.0-11
    * `-logo` - [[Logo|Glossary]] file to use (overrides "BasicInfo/Logo" in RSF), generally not needed
    * `-plainrgn` - [[Plain region|Glossary]] file to use, generally not needed

7. Use makerom to rebuild the CIA with the contents. Include any others you might want, with the appropriate index.

    For example, to include just the Game Executable:
    ```bash
    makerom -f cia -o game.cia -content game.cxi:0:0
    ```

    ...or to include the Manual and Download Play child container as well:
    ```bash
    makerom -f cia -o game.cia -content game.cxi:0:0 -content manual.cfa:1:1 -content dlpchild.cfa:2:2
    ```

    Explanation of possible arguments for this situation:
    * `-f` - Format to save as
    * `-o` - File to save to
    * `-content file:index:id` - Content to include, "`id`" not required
    * `-ver` - Title Version, accepts decimal and hex
    * `-major` - Major version
    * `-minor` - Minor version
    * `-micro` - Micro version
