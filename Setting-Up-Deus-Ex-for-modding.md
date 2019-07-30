### This page needs some updates to be suitable with the new Vanilla Matters version, it's still perfectly usable, just tiny bit outdated.
_This guide includes the basics you need to start modding Deus Ex_

## Preparation
[Deus Ex SDK](http://www.moddb.com/games/deus-ex/downloads/sdk-v1112fm)  
A good text editor like [Visual Studio Code](https://code.visualstudio.com/) (which I use)

## Installation
1. Install the Deus Ex SDK. It will also prompt you to install ConEdit, get it just in case.
- **Skip** to Utilities if you only want to play around with Vanilla Matters codebase only, grab the two scripts there and continue in the readme.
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
This simple batch script automates the compilation process, it renames the current Deusex.u for you, then compiles, then moves the new .u file to your respective mod folder.
```
@echo off

set deusexpath="<Path to your Deus Ex\System folder>"
set modname="<Your mod folder's name>"

cd %deusexpath%
if exist "Deusex.u" (
	ren "Deusex.u" "Deusex_old.u"

	echo n | ucc make

	if exist "Deusex.u" (
		if exist "..\%modname%\System\Deusex.u" ( del /q /f "..\%modname%\System\Deusex.u" )

		move /y "Deusex.u" "..\%modname%\System"
	)

	ren "Deusex_old.u" "Deusex.u"
)

pause
```
- Create a new text file, copy the code above into it, then you must save it as a .bat file.
- Remember to set the path and name properly before use.
- **It can be run from anywhere you want as long as the paths are correctly set.**

### 2. Swap script:
This script renames the Deusex.u file in System, then moves your Deusex.u file from your mod folder to it and back. Useful to let you use UnrealEd with your mod.
```
@echo off

set deusexpath="<Path to your Deus Ex\System folder>"
set modname="<Your mod folder's name>"

cd %deusexpath%

if exist "Deusex_old.u" (
	if exist "Deusex.u" ( move /y "Deusex.u" "..\%modname%\System" )

	ren "Deusex_old.u" "Deusex.u"
) else (
	if exist "Deusex.u" ( ren "Deusex.u" "Deusex_old.u" )

	cd "..\%modname%\System"

	if exist "Deusex.u" ( move /y "Deusex.u" "..\..\System" )
)
```

### 3. Visual Studio Code Syntax-Highlighting:
There are currently two UnrealScript highlighters on VS Code:  
[Eliot van Uytfanghe's](https://marketplace.visualstudio.com/items?itemName=EliotVU.uc)  
[Eric Blade's](https://marketplace.visualstudio.com/items?itemName=EricBlade.vscode-unrealscript)  
Personally I recommend Eliot van Uytfanghe's because it has better coloring overall. However there is a minor problem with error highlighting being forced on, and causes a lot of scripts to have errors when there is none (because workspace is missing folders).

## Helpful Resources
### [Caustic Staff's tutorial compilation](https://www.dx-revision.com/dxtutorials/tack/UnrealScript.htm):  
- Gathered from various deprecated sources, pretty much essential reads to get into mapping.
### [Unreal Wiki](https://wiki.beyondunreal.com/):  
- Very useful specifically for coding, since it contains a huge amount of function and class documentations.
### [My Discord](https://discord.gg/bsVCvnu):  
- I try my best to help people with coding.