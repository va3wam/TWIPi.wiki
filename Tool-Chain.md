This page documents the tool chain we are using to develop the TWIPi robot. We are using Visual Studio Code with the PlatformIO plugin to develop Arduino C++ code that runs on top of FreeRTOS. The development board we are using is Adafruit ESP32 Feather, meaning that the Espressif ESP-WROOM-32 SOC is at the core of our circuit architecture. 

# PCB Design
Install EagleCAD and enable the Fusion360 plugin

# CAD/CAM Design
Install Fusion 360

# PCB and Robot Chassis Creation
Use PATHPILOT and a Tormach mill

# TWIPi Robot Code
The TWIPi robot code is written in C++ using Microsoft VSC. If you want to use the same tool chain that we are using to develop the TWIPi code then install VSC and then install  couple of plug-ins. Note that we have used VSC on both Windows and Mac and both seem to work just fine. Full details on our configuration and set up of VSC can be found [here](https://github.com/va3wam/TWIPi/wiki/Visual-Source-Code). The TWIPi robot code can be found [here](https://github.com/va3wam/TWIPi/tree/master/code/Arduino/src).

# TWIPi Command Console Code
The TWIPi Command Console code is written in Java using Microsoft VSC. If you want to use the same tool chain that we are using to develop the TWIPi Command Console then install VSC and then install  couple of plug-ins. Note that we have used VSC on both Windows and Mac and both seem to work just fine. Full details on our configuration and set up of VSC can be found  [here](https://github.com/va3wam/TWIPi/wiki/TWIPi-Command-Console). The TWIPi Command Console code can be found [here](https://github.com/va3wam/TWIPi/tree/master/code/java/src).


