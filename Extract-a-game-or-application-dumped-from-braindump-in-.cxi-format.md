This guide explains how you can extract the contents out of a game or application, using a CTR Executable Image (CXI) that was dumped with the homebrew application braindump.

## Requirements
* A CXI from braindump
* [ctrtool](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* Basic knowledge of the Terminal/Command Line

## Extracting
**Note**: Ignore the "Error, exheader hash mismatch. Wrong key?" error message.

1. Put your CXI in its own folder.
2. Extract the contents of the CXI. For example, to extract the ExeFS and RomFS:

    ```bash
    ctrtool --exefs=exefs.bin --romfs=romfs.bin game.cxi
    ```

    Explanation of possible arguments for this situation:
    * `--exefs=file` - File to save the ExeFS to
    * `--romfs=file` - File to save the RomFS to

3. Extract the contents of the ExeFS. For example:

    ```bash
    ctrtool -t exefs --exefsdir=exefs --decompresscode exefs.bin
    ```

    Explanation of possible arguments for this situation:
    * `-t` or `--type` - Type of file (oddly required for extracting ExeFS, but not other types?)
    * `--exefsdir=dir` - Directory to save the ExeFS contents to
    * `--decompresscode` - Decompress code.bin

4. Extract the contents of the RomFS. For example:

    ```bash
    ctrtool --romfsdir=romfs romfs.bin
    ```

    Explanation of possible arguments for this situation:
    * `--romfsdir=dir` - Directory to save the RomFS contents to
    * `--listromfs` - List RomFS contents
