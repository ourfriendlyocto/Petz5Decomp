# Petz 5 Decomp

A decompilation of the 2002 PC game Catz 5 / Dogz 5: the whole program as C source that builds into a working `Petz 5.exe`.

It is meant to behave like the original. Only crashes and decompiling mistakes are fixed; the original game's own bugs are still there. It is not byte-for-byte the same as the 2002 program, because it is built with a different compiler.

## You need your own copy of the game

This repository has **no** game files in it: no pictures, sounds, breeds, toys, rooms, data tables or programs. You need the original Catz 5 / Dogz 5 (2002) disc. The build takes the data it needs out of your `Petz 5.exe`, and the finished program only runs inside an installed game folder.

Use the original file from the disc (8,679,424 bytes, SHA-1 `609e75ea89b44950343c4127432f5683d6a6b706`). Any other version is refused, because the addresses would not fit.

## Building

You need Linux (or WSL on Windows), `make`, Python 3 and mingw-w64 for 32 bit:

```
sudo apt install make python3 gcc-mingw-w64-i686
python3 tools/setup.py "/path/to/Petz 5.exe"
make -j4
```

This gives `build/Petz5.exe`. Make a copy of your installed game folder, and put it there in place of `Petz 5.exe`. Back up your `Adopted Petz` folder first.

## What is where

| Folder | What it is |
|---|---|
| src/ | the game's 8,701 functions as C, one file per class (PetSprite.c, XBallz.c, GoalPlayFetch.c ...). `part_4xx.c` = functions whose class is not known. `_val`, `_big`, `_try`, `_own` = same class, but needs other compiler settings |
| include/petz.h | types and helpers. `A(0x663328)` = a place in the game's data, called by its address in the 2002 program; `FN(..)` = address of a function |
| data/data.s | says where each address in the data points to. The data itself (`petz5.dat`) comes from your copy |
| rt/ | written by hand: start.c (beginning of the program), eh_rt.c (error handling), stubs.s, imports.s, exports.s (5,681 functions and values that toys and breed files look up by number: never renumber them) |
| lib/ | lists of the Windows library functions used |
| tools/ | setup.py (takes the data out of your copy), res.py, ehasm.py, try.py (used by the build) |

The comment before each function is its address in the 2002 program. `build/map.txt` tells which function a crash address belongs to.

## Legal

This is an unofficial fan project. It is not connected to or approved by Ubisoft, PF.Magic or anyone else who made or owns Petz. The game, its name and its original code belong to their owners, so there is no open source license here. Please don't add game files to issues or pull requests.
