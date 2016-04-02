This guide explains how you can extract the contents out of a game or application, using a decrypted CXI.

Usually you would only have a file with the .cxi extension if you dumped a game using braindump. In many other cases, the .cxi might have been extracted from a different file, in which case you should use the appropriate guide instead:
* [[Extract .3ds/.cci|Extract a game or application in .3ds or .cci format]]
* [[Extract .cia|Extract a game or application in .cia format]]

## Requirements
* A .cxi
* [ctrtool](https://github.com/profi200/Project_CTR/releases)  
  If you are not using a 64-bit operating system, you must build the source yourself for now.
* Basic knowledge of the Terminal/Command Line

## Extracting
1. Put your CXI in its own folder.
2. Extract the contents of the CXI. For example, to extract the ExeFS and RomFS:

    ```bash
    ctrtool --exefsdir=exefs --romfsdir=romfs game.cxi
    ```

    Explanation of possible arguments for this situation:
    * `--exefs=file` - File to save the ExeFS to
    * `--exefsdir=dir` - Directory to save the ExeFS contents to
    * `--romfs=file` - File to save the RomFS to
    * `--romfsdir=dir` - Directory to save the RomFS contents to
    * `--listromfs` - List RomFS contents