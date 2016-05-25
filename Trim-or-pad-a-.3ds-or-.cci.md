This will tell you how you can trim a CTR Cart Image (.3ds/.cci) to remove or add padding.

## Requirements
* [3dstool](https://github.com/dnasdw/3dstool/releases)  
  If you are not using Windows, you must build the source yourself for now.

## Trim
Use this command on a padded ROM:
```bash
3dstool -rf game.3ds
```

Explanation of possible arguments for this situation:
* `-r` or `--trim` - Trim the .3ds/.cci
* `-f` or `--file` - required, Target file

## Pad
Use this command on a trimmed ROM:
```bash
3dstool -pf game.3ds
```

Explanation of possible arguments for this situation:
* `-p` or `--pad` - Pad the .3ds/.cci
* `-f` or `--file` - required, Target file