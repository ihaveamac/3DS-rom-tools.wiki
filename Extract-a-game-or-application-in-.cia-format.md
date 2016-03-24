This guide explains how you can extract the contents out of a game or application, using a decrypted rom or XORpads.

**This page is still very much a work in progress, but should be usable if you know enough about how to use ctrtool/3dstool.**

## Requirements
* A decrypted game
* [ctrtool](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* Basic knowledge of the Terminal/Command Line

## Useful notes
* Content Indexes for a game or application  
  Downloadable Content (including Themes) do not follow this format.

    Index | Use | Type
    --- | --- | ---
    0 | Game Executable | [[CXI|Glossary]]
    1 | Manual | [[CFA|Glossary]]
    2 | Download Play Child container | [[CFA|Glossary]]

## Extracting
1. Put your CIA in its own folder.
2. Extract the contents of the CIA. For example, to extract the contents such as Game Executable and Manual:

    ```bash
    ctrtool --contents=contents game.cia
    ```

    Explanation of possible arguments for this situation:
    * `--certs=file` - File to save the Certificate chain to
    * `--tik=file` - File to save the Ticket to
    * `--tmd=tmd` - File to save the TMD to
    * `--contents=file` - File to save the Contents to
    * `--meta=file` - File to save the Meta contents to

   This will create files with names like `contents.0000.XXXXXXXX`, `contents.0001.XXXXXXXX`, etc.
3. Extract the contents of the CXI. For example, to extract the ExeFS and RomFS from the Game Executable:

    ```bash
    ctrtool --exefsdir=exefs --romfsdir=romfs contents.0000.XXXXXXXX
    ```

    Explanation of possible arguments for this situation:
    * `--exheader=file` - File to save the Extended Header to
    * `--logo=file` - File to save the Logo to
    * `--plainrgn=file` - File to save the Plain region to
    * `--exefs=file` - File to save the ExeFS to
    * `--exefsdir=dir` - Directory to save the ExeFS contents to
    * `--romfs=file` - File to save the RomFS to
    * `--romfsdir=dir` - Directory to save the RomFS contents to
    * `--listromfs` - List RomFS contents