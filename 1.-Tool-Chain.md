This page documents the tool chain we are using to develop the TWIPi robot. 

# Background
In our past projects we developed the Robot's C++ code using the Arduino IDE. During the SegbotSTEP Mark2 project we added the Command Console. At that time we decided that the being able to interact with the robot from any device would be desirable so having it be cross platform capable was a big design consideration. We elected to write two flavours of Command Console. One that runs out of a browser; which is a bit limited in capability, and one that runs on a desktop device. We choose Java as the language and Eclipse as the IDE to develop the desktop version of the Command Console. We chose Eclipse rather than Netbeans since we figured down the road we would do both the C++ and the Java development inside one IDE to simplify the tool chain. 

# Revisiting Our Tools
Now that we have started the work on TWIPi we not only want to streamline our software development workflow but we are adding PCB design and CNC milling of the robot chassis into the equation. We decided abandon our plans to move to the Eclipse IDE and decided instead to use Visual Source Code for both the robot and Command Console code. 

# PCB Design
Install EagleCAD and enable the Fusion360 plugin

# CAD/CAM Design
Install Fusion 360 and get access to the VA3WAM/TWIPi Fusion 360 repository.

# PCB and Robot Chassis Creation
Use Fusion CAM to generate/use Tormach's PATHPILOT compliant Gcode. We use and a Tormach PCNC 770 series 3 vertical mill to machine our parts.

# TWIPi Robot Code
The TWIPi robot code is written in Arduino C++ using Visual Studio Code with the PlatformIO plugin. The PlatformIO plugin greatly simplifies development for IOT platforms such as the Adafruit Huzzah32 Feather Board that we are using for TWIPi. This means that the Espressif ESP-WROOM-32 SOC is at the core of our circuit architecture. Details on our configuration and set up of VSC can be found [here](https://github.com/va3wam/TWIPi/wiki/Visual-Source-Code). The TWIPi robot code can be found [here](https://github.com/va3wam/TWIPi/tree/master/code/Arduino/src).

# TWIPi Command Console Code
TWIPi is designed to interact with a Command Console. While researching how to port the Eclipse Java code to VSC it has become clear that Microsoft is not putting effort into creating a robust tool chain to make Java GUI applications. After a bit more digging it seems to me that we may want to rethink our decision to use Java for the Command Console. Since we have some longer term ambitions for a holistic ecosystem to support TWIPi we will spend some time seeing what it will take to port the Command Console to some sort of cloud architecture on Azure, AWS or Google. While Rackspace and even Espressif themselves provide cloud hosting services we will likely go with a more end-consumer focused cloud service so that features such as voice interaction can be realistically added to the TWIPi roadmap. If you wish to see the Java code that we used to control TWIPi's predecessor (called the SBS Command Centre) then look [here](https://github.com/va3wam/SBSControlCenter). 



