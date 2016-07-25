This guide explains how you can extract the contents out of a game or application, using a decrypted CTR Importable Archive (CIA).

## Requirements
* A decrypted CIA
* [ctrtool](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* Basic knowledge of the Terminal/Command Line

## Useful notes
* Content Indexes for a CIA (i.e. `XXXX` in `contents.XXXX.00000000`)  
  Downloadable Content (including Themes) do not follow this format.  Some system titles also only use a [[CFA|Glossary]] as the first index.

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
    * `--meta=file` - File to save the Meta region to

    This will create files with names like `contents.0000.XXXXXXXX`.

    Contents filename format: `contents.XXXX.YYYYYYYY`
    * `contents` - Filename given to `--contents=file`
    * `XXXX` - Content index (see "Useful notes" above)
    * `YYYYYYYY` - Content ID

3. Extract the contents of the CXI. For example, to extract the ExeFS and RomFS from the Game Executable:

    ```bash
    ctrtool --exefsdir=exefs --romfsdir=romfs --exheader=exheader.bin contents.0000.XXXXXXXX
    ```

    Explanation of possible arguments for this situation:
    * `--exheader=file` - File to save the Extended Header to
    * `--logo=file` - File to save the Logo to ("Nintendo 3DS" logo animation at boot, only for 5.0.0-11+ applications)
    * `--plainrgn=file` - File to save the Plain region to (SDK information)
    * `--exefs=file` - File to save the ExeFS to
    * `--exefsdir=dir` - Directory to save the ExeFS contents to
    * `--romfs=file` - File to save the RomFS to
    * `--romfsdir=dir` - Directory to save the RomFS contents to
    * `--listromfs` - List RomFS contents

**Note**: ctrtool can't extract the NCCH header. You can save the first 0x200 (512) bytes of it to a file, or use 3dstool on the contents.

```bash
3dstool -xvtf cxi contents.0000.xxxxxxxx --header ncchheader.bin
```

**Note**: ctrtool can't extract the ExeFS header. You can save the first 0x200 (512) bytes of it to a file, use 3dstool on an extracted ExeFS file.

```bash
3dstool -xvtf exefs exefs.bin --exefs-dir exefs --header exefsheader.bin
```
You must also extract the ExeFS contents or you might get a segfault.
