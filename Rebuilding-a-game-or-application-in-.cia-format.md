This guide explains how you can rebuild a CIA from the extracted contents of a game or application.

This guide is focused on rebuilding contents that were already extracted from a .3ds/.cci/.cia.

## Requirements
* [Python 2.7](https://www.python.org/downloads/release/python-2711/)
* [ctrtool and makerom](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* [3dstool](https://github.com/dnasdw/3dstool/releases)  
  If you are not using Windows, you must build the source yourself for now.
* A 3DS system with 9.2.0-20 or arm9loaderhax, and "custom firmware" with signature patches to install "un-legit" CIA files
* An extracted game's contents
 * You need to have the original decrypted .3ds/.cci/.cia (or XORpads) to rebuild a new/modified version of it.
* [`dummy.rsf`](https://github.com/ihaveamac/3DS-rom-tools/raw/master/rsfgen/dummy.rsf.zip)
 * This file must have DOS line endings. If your resulting RSF looks strange, this might be the reason.
* One of the Python scripts for RSF generation:
 * [`rsfgen.py`](https://github.com/ihaveamac/3DS-rom-tools/blob/master/rsfgen/rsfgen.py) - used with an existing .3ds/.cci and decrypted/extracted ExHeader
 * [`rsfgen_cia.py`](https://github.com/ihaveamac/3DS-rom-tools/blob/master/rsfgen/rsfgen_cia.py) - used with an existing decrypted .cia
 * [`rsfgen_exh.py`](https://github.com/ihaveamac/3DS-rom-tools/blob/master/rsfgen/rsfgen_exh.py) - used with an ExHeader (does not get CompanyCode, ProductCode, or UniqueId automatically)
* *Work in progress*

## Useful notes
* NCCH partitions of a rom (.3ds/.cci)

    Partition | Use | Type
    --- | --- | ---
    0 | Game Executable | [[CXI|Glossary]]
    1 | Manual | [[CFA|Glossary]]
    2 | Download Play Child container | [[CFA|Glossary]]
    6 | New3DS Update Data | [[CFA|Glossary]]
    7 | Old3DS Update Data | [[CFA|Glossary]]

  3, 4, and 5 do exist and can be extracted, but don't usually contain anything. 

* Content Indexes for a game or application (.cia)  
  Downloadable Content (including Themes) do not follow this format. Some system titles also only use a [[CFA|Glossary]] as the first index.

    Index | Use | Type
    --- | --- | ---
    0 | Game Executable | [[CXI|Glossary]]
    1 | Manual | [[CFA|Glossary]]
    2 | Download Play Child container | [[CFA|Glossary]]

## Rebuilding from extracted .cia contents
* *Work in progress*

## Rebuilding from decrypted .3ds/.cia
* *Work in progress*