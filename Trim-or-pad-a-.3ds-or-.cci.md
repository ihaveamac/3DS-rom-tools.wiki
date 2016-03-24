This will tell you how you can trim a .3ds or .cci to remove or add padding.

## Requirements
* [3dstool](https://github.com/dnasdw/3dstool/releases)  
  If you are not using Windows, you must build the source yourself for now.

## Trim
Use this command on a padded rom:
```bash
3dstool -rvtf cci game.3ds
```

Explanation of possible arguments for this situation:
* `-r` or `--trim` - Trim the .3ds/.cci
* `-v` or `--verbose` - Print more information
* `-t` or `--type` - optional, Type of file
* `-f` or `--file` - required, Target file

## Pad
Use this command on a trimmed rom:
```bash
3dstool -pvtf cci game.3ds
```

Explanation of possible arguments for this situation:
* `-p` or `--pad` - Pad the .3ds/.cci
* `-v` or `--verbose` - Print more information
* `-t` or `--type` - optional, Type of file
* `-f` or `--file` - required, Target file