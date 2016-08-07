This guide explains how you can extract the contents out of a decrypted CTR Executable Image (CXI) or CTR File Archive (CFA), both NCCH containers.

If this NCCH container was extracted from another file, you should follow the respective guide instead.
* [Extract .3ds/.cci](https://github.com/ihaveamac/3DS-rom-tools/wiki/Extract-a-game-or-application-in-.3ds-or-.cci-format)
* [Extract .cia](https://github.com/ihaveamac/3DS-rom-tools/wiki/Extract-a-game-or-application-in-.cia-format)

**This page is still a work in progress.**

## Requirements
* A decrypted CXI or CFA
* [ctrtool](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* [3dstool](https://github.com/dnasdw/3dstool/releases)
* Basic knowledge of the Terminal/Command Line

## Method 1: ctrtool
1. Put your NCCH in its own folder.
2. Extract the contents of the NCCH. For example, to extract the ExeFS and RomFS:

  ```bash
  ctrtool --exefsdir=exefs --romfsdir=romfs --exheader=exheader.bin game.cxi
  ```

  Explanation of possible arguments for this situation:
  * `--exheader=file` - File to save the Extended Header to (does not exist for CFAs)
  * `--logo=file` - File to save the [Logo](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) to (does not exist for CFAs)
  * `--plainrgn=file` - File to save the [Plain region](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) to (does not exist for CFAs)
  * `--exefs=file` - File to save the ExeFS to
  * `--exefsdir=dir` - Directory to save the ExeFS contents to
  * `--romfs=file` - File to save the RomFS to
  * `--romfsdir=dir` - Directory to save the RomFS contents to
  * `--listromfs` - List RomFS contents

**Note**: ctrtool can't extract the NCCH header. You can save the first 0x200 (512) bytes of it to a file, or use 3dstool on the file.

```bash
3dstool -xvtf cxi game.cxi --header ncchheader.bin
```

**Note**: ctrtool can't extract the ExeFS header. You can save the first 0x200 (512) bytes of it to a file, use 3dstool on an extracted ExeFS file.

```bash
3dstool -xvtf exefs exefs --exefs-dir exefs --header exefsheader.bin
```
You must also extract the ExeFS contents or you might get a segfault.

## Method 2: 3dstool
1. Put your NCCH in its own folder.
2. Extract the contents the NCCH. For example, to extract the ExHeader, ExeFS and RomFS from the Game Executable:

  ```bash
  3dstool -xvtf cxi game.cxi --exh exheader.bin --exefs exefs.bin --romfs romfs.bin
  ```

  Explanation of possible arguments for this situation:
  * `-x` or `--extract` - Extract the file
  * `-v` or `--verbose` - Print more information
  * `-t` or `--type` - optional, Type of file
  * `-f` or `--file` - required, Target file
  * `--romfs` - File to save the RomFS to
  * `--exefs` - File to save the ExeFS to
  * `--exh` or `--extendedheader` - File to save the Extended Header to (does not exist for CFAs)
  * `--header` - File to save the NCCH header to
  * `--logo` or `--logoregion` - File to save the [Logo](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) to (does not exist for CFAs)
  * `--plain` or `--plainregion` - File to save the [Plain region](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) to (does not exist for CFAs)

3. Extract the contents of the ExeFS and RomFS.

  ```bash
  3dstool -xvtf romfs romfs.bin --romfs-dir romfs
  3dstool -xvtf exefs exefs.bin --exefs-dir exefs --header exefsheader.bin
  ```

4. Decompress the code.bin.

  ```bash
  3dstool -uf exefs/code.bin --compress-type blz --compress-out decompressed_code.bin
  ```
