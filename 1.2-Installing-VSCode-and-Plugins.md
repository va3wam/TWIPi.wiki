The C++ code that handles the robot's logic is being developed using VSC. This section describes how we set up and configured VSC.

``NOTE: all Arduino (C++) files should have the extension .INO not .CPP to ensure proper compiling in PlatformIO``

# Basic Setup steps
* Install [Visual Studio Code](https://code.visualstudio.com/download)
* Start Visual Studio Code 
* Add the plugin Native Debug
* Add the plugin PlatformIO
* Install git when prompted to do so

# PlatformIO
This is a VSC plug-in that we use to develop the Arduino C++ code that is loaded into the TWIPi robot.
* Quick start [link](http://docs.platformio.org/en/latest/ide/vscode.html#quick-start)
* Configuration [link](https://community.platformio.org/t/the-esp32-platformio-is-a-game-changer/3194)
* Platform.io and esp-if [link](http://www.instructables.com/id/Develop-ESP32-With-PlatformIO-IDE/)
* About [IntelliSense](https://msdn.microsoft.com/en-us/library/hcw1s69b.aspx)
*** Intellisense is not correct out of the box. Check this [out](https://community.platformio.org/t/the-esp32-)

# Java Extension Pack
These are the VSC plug-ins that we use to develop the Java code that is loaded onto your PC to communicate with the TWIPi robot.
* Need to document the installation steps here

# GIT on MAC
Here are some handy articles about installing the GIT plug-in for VSC.
* [GIT cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf) 
* [git & VSC](https://code.visualstudio.com/docs/editor/versioncontrol)
* [git documents](https://git-scm.com/doc)

## GIT Path 
In a terminal session on your MAC type
`` which git``

## GIT Version
In a terminal session on your MAC type
`` git --version`` 

## Set up editor as VSC
In a terminal session on your MAC type
``$ git config --global core.editor "/Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code"``
## Check config 
In a terminal session on your MAC type
``$ git config --list``
``filter.lfs.process=git-lfs filter-process``
``filter.lfs.required=true``
``filter.lfs.clean=git-lfs clean -- %f``
``filter.lfs.smudge=git-lfs smudge -- %f``
``user.name=xxxxx``
``user.email=xxxxx``
``core.editor=/Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code``




  