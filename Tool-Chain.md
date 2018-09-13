This page documents the tool chain we are using to develop the TWIPi robot. We are using Visual Studio Code with the PlatformIO plugin to develop Arduino C++ code that runs on top of FreeRTOS. The development board we are using is Adafruit ESP32 Feather, meaning that the Espressif ESP-WROOM-32 SOC is at the core of our circuit architecture. 

# Robot Code Tool Chain Setup
If you want to use the same tool chain that we are using then install the following (Doug uses a Windows machine, Andrew uses a Mac. Both seem to work just fine):
* Install [Visual Studio Code](https://code.visualstudio.com/download)
* Start Visual Studio Code 
* Add the plugin Native Debug
* Add the plugin PlatformIO
* Install git when prompted to do so

# Remote console Code Tool Chain Setup
Install Java plugin for Microsoft Visual Studio Code

# PCB Design
Install EagleCAD and enable the Fusion360 plugin

# CAD/CAM Design
Install Fusion 360

# PCB and Robot Chassis Creation
Use PATHPILOT and a Tormach mill

_————————

This page documents the tool chain we are using to develop the SBSMark3 robot. We are using Visual Studio Code with the PlatformIO plugin to develop Arduino C++ code that runs on top of FreeRTOS. The development board we are using is Adafruit ESP32 Feather, meaning that the Espressif ESP-WROOM-32 SOC is at the core of our circuit architecture. On the journey to select this tool chain we played with a few other development tool chain options that we have currently elected to not use but make mention of below.

# Short Version
If you want to use the same tool chain that we are using then install the following (Doug uses a Windows machine, Andrew uses a Mac. Both seem to work just fine):
* Install [Visual Studio Code](https://code.visualstudio.com/download)
* Start Visual Studio Code 
* Add the plugin Native Debug
* Add the plugin PlatformIO
* Install git when prompted to do so

# Visual Studio Code

## Visual studio errors #543 
When using VS as an IDE and compiling gcc/g++ projects such as for ESP8266, VS Intellisense puts out errors. These are all related to differences between VS idea of c/c++ and those of gcc/Clang. Eg. asm, attribute etc. The actual compile works fine.
I propose enhancing the visualstudio .tpl file to include NMakeForceInclude node in the generated .vxcproj file. This item should point to an include file that is part of the platformio package somewhere.
Here is the [solution](https://github.com/platformio/platformio-core/issues/543) to this issue.

# PlatformIO 
* Quick start [link](http://docs.platformio.org/en/latest/ide/vscode.html#quick-start)
* Configuration [link](https://community.platformio.org/t/the-esp32-platformio-is-a-game-changer/3194)
* Platform.io and esp-if [link](http://www.instructables.com/id/Develop-ESP32-With-PlatformIO-IDE/)
* About [IntelliSense](https://msdn.microsoft.com/en-us/library/hcw1s69b.aspx)
*** Intellisense is not correct out of the box. Check this [out](https://community.platformio.org/t/the-esp32-)



 

  


