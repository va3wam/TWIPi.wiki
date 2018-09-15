TWIPi has a generic JSON messaging interface that allows any client to connect to it. At present there are two flavours of client that we have written.

``In our past projects we developed the Robot C++ code using the Arduino IDE. When we added the Command Console we decided that it should be cross platform and elected to write it in Java using the Eclipse IDE. When we started the work on TWIPi we wanted to streamline our development workflow and we decided move to Visual Source Code for both the Robot C++ and the Command Console Java development. During the research for making Java GUI application in VSC it has become clear that the Microsoft is not putting effort into creating a robust tool chain to do this. After a bit more digging it seems to me that we may want to rethink our decision to use Java for the Command Console.``

# Javascript Client
You can use pretty much any modern web browser to connect to port 80 of TWIPi and you will be served up a light version of Command Centre. This version of the Command Centre is written in a mix of HTML and JavaScript. It allows you to control the onboard LED as well as read and update the LCD on the front of the robot. Not much but it comes in handy when troubleshooting Command Centre messaging protocol.

# Java Client
The full version of the TWIPi Command Centre is a Java based wifi client which connects to a websocket on port 81 of TWIPi. This client allows you to fully control the robot and is appropriate to use when fine tuning variables as well as controlling peripherals on the robot. 

# Eclipse Developer Notes 
Note that the TWIPi Command Centre was developed using the Eclipse IDE and these are some notes that may prove handy if you are new to this tool chain.
* To see how to get control of preferences and other menu stuff on Eclipse for mac click [HERE](https://eclipsesource.com/blogs/2012/07/19/configuring-the-os-x-application-menu-for-swt-apps/).
* Learn about the menu application bar by clicking [HERE](http://esus.com/creating-a-jface-applicationwindow-with-menubar/).
* Helpful GUI stuff is located [HERE](https://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fjface%2Fwindow%2FApplicationWindow.html).

This is a Java remote control client for the [SBSMark3 robot](https://github.com/va3wam/SBSMark3).


## Getting Started

Copy this repository into your Java development tree. 

### Prerequisites

This code base contains Java code that has not been compiled and only runs inside the Java 
development framework.

The following additional libraries are used:
* Java-websockets-1.3.5.jar
* jcommmon-1.0.23.jar
* jfreechart-1.0.19.jar
* json-simple-1.1.1.jar


