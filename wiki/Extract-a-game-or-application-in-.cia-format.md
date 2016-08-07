This guide explains how you can extract the contents out of a decrypted CTR Importable Archive (CIA).

## Requirements
* A decrypted CIA
* [ctrtool](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* Basic knowledge of the Terminal/Command Line

## Useful notes
* Content Indexes for a CIA (i.e. `XXXX` in `contents.XXXX.00000000`)  
  Downloadable Content (including Themes) do not follow this format.  Some system titles also only use a [CFA](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) as the first index.

  Index | Use | Type
  --- | --- | ---
  0 | Game Executable | [CXI](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary)
  1 | Manual | [CFA](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary)
  2 | Download Play Child container | [CFA](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary)

## Extracting
1. Put your CIA in its own folder.
2. Extract the contents of the CIA. For example, to extract the contents such as Game Executable and Manual:

  ```bash
  ctrtool --contents=contents game.cia
  ```

  Explanation of possible arguments for this situation:
  * `--certs=file` - File to save the [Certificate chain](https://3dbrew.org/wiki/CIA#Certificate_Chain) to
  * `--tik=file` - File to save the [Ticket](https://3dbrew.org/wiki/Ticket) to
  * `--tmd=tmd` - File to save the [TMD](https://3dbrew.org/wiki/Title_metadata) to
  * `--contents=file` - File to save the Contents to
  * `--meta=file` - File to save the [Meta](https://3dbrew.org/wiki/CIA#Meta) region to
    * This feature is broken on the latest ctrtool release (0.15), it extracts "Contents" instead. If possible, build ctrtool from source, since the bug was fixed since then.

  This will create files with names like `contents.0000.xxxxxxxx`.

  Contents filename format: `contents.XXXX.YYYYYYYY`
  * `contents` - Filename given to `--contents=file`
  * `XXXX` - Content index (see "Useful notes" above)
  * `YYYYYYYY` - Content ID

3. Extract the contents of the CXI. For example, to extract the ExeFS and RomFS from the Game Executable:

  ```bash
  ctrtool --exefsdir=exefs --romfsdir=romfs --exheader=exheader.bin contents.0000.xxxxxxxx
  ```

  Explanation of possible arguments for this situation:
  * `--exheader=file` - File to save the Extended Header to
  * `--logo=file` - File to save the [Logo](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) to
  * `--plainrgn=file` - File to save the [Plain region](https://github.com/ihaveamac/3DS-rom-tools/wiki/Glossary) to
  * `--exefs=file` - File to save the ExeFS to
  * `--exefsdir=dir` - Directory to save the ExeFS contents to
  * `--romfs=file` - File to save the RomFS to
  * `--romfsdir=dir` - Directory to save the RomFS contents to
  * `--listromfs` - List RomFS contents

For the purposes of these guides, the contents are referred to by different filenames.
* `contents.0000.xxxxxxxx` → `game.cxi`
* `contents.0001.xxxxxxxx` → `manual.cfa`
* `contents.0002.xxxxxxxx` → `dlpchild.cfa`

**Note**: ctrtool can't extract the NCCH header. You can save the first 0x200 (512) bytes of it to a file, or use 3dstool on the contents.

```bash
3dstool -xvtf cxi contents.0000.xxxxxxxx --header ncchheader.bin
```

**Note**: ctrtool can't extract the ExeFS header. You can save the first 0x200 (512) bytes of it to a file, use 3dstool on an extracted ExeFS file.

```bash
3dstool -xvtf exefs exefs.bin --exefs-dir exefs --header exefsheader.bin
```
You must also extract the ExeFS contents or you might get a segfault.
