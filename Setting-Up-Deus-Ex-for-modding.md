_This guide includes the basics you need to start modding Deus Ex_

## Preperation
[Deus Ex SDK](http://www.moddb.com/games/deus-ex/downloads/sdk-v1112fm)  
A good text editor like [Sublime Text 3](https://www.sublimetext.com/3) (which I use)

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

### 3. Sublime Text Unrealscript Syntax-Highlighting:
Even though it's not made for the old Unrealscript we're working with, it still works to some extents and eases your coding process.  
Get it [here](https://github.com/Zinggi/UnrealScriptIDE). Follow the guide there for installation.

## Helpful Resources
### [Caustic Staff's tutorial compilation](https://www.dx-revision.com/dxtutorials/tack/UnrealScript.htm):  
- Gathered from various deprecated sources, pretty much essential reads to get into mapping.
### [Unreal Wiki](https://wiki.beyondunreal.com/):  
- Very useful specifically for coding, since it contains a huge amount of function and class documentations.
### [My Discord](https://discord.gg/bsVCvnu):  
- I try my best to help people with coding.