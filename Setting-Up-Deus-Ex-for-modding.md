### This page needs some updates to be suitable with the new Vanilla Matters version, it's still perfectly usable, just tiny bit outdated.

## Preparation
[Deus Ex SDK](http://www.moddb.com/games/deus-ex/downloads/sdk-v1112fm)  
A good text editor like [Visual Studio Code](https://code.visualstudio.com/) (which I use)

## Installation
1. Install the Deus Ex SDK. It will also prompt you to install ConEdit, get it just in case.
- **Skip to Utilities** if you only want to play around with Vanilla Matters codebase.
2. Open the UnrealEd you just installed. On the rightmost column, select "Classes" from the dropdown menu at the top.
3. You should now have a look at all the classes, at the bottom of the column is a set of buttons, click "Export All".
4. The editor should freeze for a little bit, after that you're done. Congratulations, you're now set for modding.

## Using the compiler
0. In order to compile a new .u file (contain your unrealscripts), your System folder can't already contain the same .u file. Meaning to compile a new Deusex.u, the current one has to be moved or renamed.
1. Rename your current respective .u to something else, like ".u.old".
2. Open cmd and call "ucc make" in your System folder, if it prompts you, just say no.
3. After the compilation succeeds, a new .u file should appear.

## Utilities
### 1. Compile script:
To be placed in your Deus Ex/System folder (or VanillaMatters/System if you're using the VM codebase).

This script renames the necessary .u files, then does the compiling, and handles renaming if the compilation fails.  
To pick what package you want to compile, simply put the name in PACKAGES (seperated by 1 space).
```
@echo off

set PACKAGES=DeusEx

for %%p in (%PACKAGES%) do (
    if exist "%%p.u" (
        if exist "%%p.u.old" (
            del /q /f "%%p.u.old"
        )

        ren "%%p.u" "%%p.u.old"
    )
)

echo n | ucc make

for %%p in (%PACKAGES%) do (
    if not exist "%%p.u" (
        ren "%%p.u.old" "%%p.u"
    )
)

pause
```

### 2. Visual Studio Code Syntax-Highlighting:
I recommend Eliot van Uytfanghe's. It has great coloring, is quite feature complete while still being worked on, and the developer is quite responsive:  
[Eliot van Uytfanghe's](https://marketplace.visualstudio.com/items?itemName=EliotVU.uc)  


## Helpful Resources
### [Caustic Staff's tutorial compilation](https://www.dx-revision.com/dxtutorials/tack/UnrealScript.htm):  
- Gathered from various deprecated sources, pretty much essential reads to get into mapping.
### [Unreal Wiki](https://wiki.beyondunreal.com/):  
- Very useful specifically for coding, since it contains a huge amount of function and class documentations.
### [My Discord](https://discord.gg/bsVCvnu):  
- I try my best to help people with coding.