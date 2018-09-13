This page documents the tool chain we are using to develop the TWIPi robot. We are using Visual Studio Code with the PlatformIO plugin to develop Arduino C++ code that runs on top of FreeRTOS. The development board we are using is Adafruit ESP32 Feather, meaning that the Espressif ESP-WROOM-32 SOC is at the core of our circuit architecture. 

# PCB Design
Install EagleCAD and enable the Fusion360 plugin

# CAD/CAM Design
Install Fusion 360

# PCB and Robot Chassis Creation
Use PATHPILOT and a Tormach mill

# TWIPi code
If you want to use the same tool chain that we are using to develop the TWIPi code then install VSC and then install  couple of plug-ins. Note that we have used VSC on both Windows and Mac and both seem to work just fine.

# Visual Studio Code
The C++ code that handles the robot's logic is being developed using VSC. This section describes how we set up and configured VSC.

## Basic Setup steps
* Install [Visual Studio Code](https://code.visualstudio.com/download)
* Start Visual Studio Code 
* Add the plugin Native Debug
* Add the plugin PlatformIO
* Install git when prompted to do so

## Visual studio error #543 
When using VS as an IDE and compiling gcc/g++ projects such as for ESP8266, VS Intellisense puts out errors. These are all related to differences between VS idea of c/c++ and those of gcc/Clang. Eg. asm, attribute etc. The actual compile works fine.
I propose enhancing the visualstudio .tpl file to include NMakeForceInclude node in the generated .vxcproj file. This item should point to an include file that is part of the platformio package somewhere.
Here is the [solution](https://github.com/platformio/platformio-core/issues/543) to this issue.

## PlatformIO
This is a VSC plug-in that we use.
* Quick start [link](http://docs.platformio.org/en/latest/ide/vscode.html#quick-start)
* Configuration [link](https://community.platformio.org/t/the-esp32-platformio-is-a-game-changer/3194)
* Platform.io and esp-if [link](http://www.instructables.com/id/Develop-ESP32-With-PlatformIO-IDE/)
* About [IntelliSense](https://msdn.microsoft.com/en-us/library/hcw1s69b.aspx)
*** Intellisense is not correct out of the box. Check this [out](https://community.platformio.org/t/the-esp32-)

## GIT on MAC
Here are some handy articles about installing the GIT plug-in for VSC.
* [git & VSC](https://code.visualstudio.com/docs/editor/versioncontrol)
* [git documents](https://git-scm.com/doc)

### Set up editor as VSC
``$ git config --global core.editor "/Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code"``
### Check config 
``$ git config --list``
``filter.lfs.process=git-lfs filter-process``
``filter.lfs.required=true``
``filter.lfs.clean=git-lfs clean -- %f``
``filter.lfs.smudge=git-lfs smudge -- %f``
``user.name=va3wam``
``user.email=va3wam@gmail.com``
``core.editor=/Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code``

  
