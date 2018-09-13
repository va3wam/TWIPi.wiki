Welcome to the TWIPi wiki!

# Overview
This is the fourth generation of the robot being developed by a couple of tinkering retired guys. Our ultimate goal is to build a robot that balances on top of a ball with three Omni wheels (referred to as our BallBot) but that is a tricky goal so we started with a more modest goal. We have developed a Two Wheeled Inverted Pendulum (TWIP) robot, which we referred to as the SegbotSTEP for the first three iterations of our project. We have now renamed the robot series to better reflect the type of robot we have made. 

## Our core approach
After a spirited attempt at building a BallBot (see history below), we realized that this was going to be a bigger challenge then we thought. To that end we have determined to build a two wheeled balancing robot. We have elected to drive the robot with stepper motors. We are incorporating our learning into successive versions of robot chassis with the aim of being able to conduct comparisons between versions of the robot, as well as to have something on hand to show off. We expect to create a small number of these two wheeled balancing robots which we now refer to as the TWIP family of designs (formerly called SegbotSTEP robots). Each successive version of the robot will be assigned a designation like the roman numeral i, or whatever makes the name more appealing I suppose. Cute names aside, each generation of robot has its own repository and associated wiki and project tasks managed within Github. Our discipline and organization has grown over time and we do not burden ourselves with going back to update old repositories so for those that are curious, you can see the evolution of our organization by looking back through the old repositories.     

## History of project so far
We are now on our fourth generation of two wheeled inverted pendulum robots. A brief summary of each generation is as follows: 

.rotateimg180 {
  -webkit-transform:rotate(180deg);
  -moz-transform: rotate(180deg);
  -ms-transform: rotate(180deg);
  -o-transform: rotate(180deg);
  transform: rotate(180deg);
}
### BallBOT (Pre-Segbot)
![BallBOT](https://github.com/va3wam/TWIPi/blob/master/ballBOT.JPG) 
<img src="https://github.com/va3wam/TWIPi/blob/master/ballBOT.JPG" width="256" height="256" class="rotateimg180" title="BallBOT">
When we first started out we built a Ballbot using an Arduino Due and Raspberry Pi for hardware and WiFi communication and control. This robot used three DC motors with Omni wheels arranged in a circle that sat atop a basketball. The robot stood about 18 inches tall and consisted of three circular disks. The materials used were plexiglass and brushed aluminum. After an embarrassingly long period of trying we decided that we needed to start with a simpler problem and work our way up to a BallBot. This chassis still exists but has been gutted for parts and no longer functions. We have no plans to resurrect this robot. While it never balanced, it was entertaining to see it try to balance as it shook itself to pieces. 

### SegbotSTEP MARK 1
![segbotStepMARK1](https://github.com/va3wam/TWIPi/blob/master/SegbotStepMARK1.JPG) 
The SegbotSTEP went through a number of radical re-designs. The final chassis remains but at this time we had not created our rule about not gutting our old robots when building new ones. For this reason the  final version of this generation of robot chassis is still around but it is missing key parts and does not function. We have no plans to attempt to repair it. This generation was built around an Arduino Due for direct hardware control and a Raspberry pi for WiFi and high-level decision making. This architecture ultimately proved to be too unreliable and we never managed to get the robot to balance for more then a few seconds. There was only ever one chassis at a time but the final iteration of this generation of build was a large plexiglass frame about 18 inches tall. The code for this robot is no longer under development but can be viewed [HERE](https://github.com/va3wam/SegbotSTEP). The Wiki can be viewed [HERE](https://github.com/va3wam/SegbotSTEP/wiki).

### SegbotSTEP MARK 2
![SegbotStepMARK2](https://github.com/va3wam/TWIPi/blob/master/SegbotStepMARK2.jpg)<br>
This is the first robot that actually balanced! We could tune it to work on carpet or non-carpeted floors but not both with the same build. We decided that going forward we would use Arabic rather than roman numerals so the second iteration is known as the SBS-Mark2. We decided to create two copies of this robot chassis so that both developers would have a robot to play around with (though we never really had two working at any one time as it turned out). The frame is made of wood and stands 12 inches tall. It has a large 14VDC battery from a power tool mounted on top. This is the first robot that balanced on its own and we learned a great deal during its development. The goal of this generation of robot was to get the main coding practices sorted out as well as to establish wire-free control. The SBS-Mark2 was built around the Espressif ESP8266 SOC and allowed us to have all the functionality we were after with the SegbotSTEP but with a far less complex architecture. This code base is no longer under development but you can see it [HERE](https://github.com/va3wam/SBS-MARK2). We did not maintain an active project task list for the Mark2. We did create a rather sparse Wiki page can be seen [HERE](https://github.com/va3wam/SBS-MARK2/wiki). The Mark2 has a separate Java based client called the SBSControlCenter. The code is located [HERE](https://github.com/va3wam/SBSControlCenter)

### SegbotSTEP MARK 3
![SegbotStepMARK3](https://github.com/va3wam/TWIPi/blob/master/SegbotStepMARK3.jpg)<br>
This version never made it past the proto board stage and served purely t port the Arduino code from the ESP128 to the ESP32 SOC. The repository for this iteration is located [HERE](https://github.com/va3wam/SBSMark3) 

### TWIPi
![TWIPi](https://github.com/va3wam/TWIPi/blob/master/TWIPi.jpg)<br>
This is the current iteration of robot and is the subject of this repository. In this version we will use the Espressif ESP32 SOC as well as move to self milled PCBs and robot chassis. The goal of this phase of our ongoing journey is to continue to develop our maker capabilities and allow for modular battery and motor attachments. The purpose of the modular design is to allow us to assess which hardware best suits our design needs. Beyond balancing we have no further goal for this version of robot. We will be revisiting the remote Java command centre client to refine the JSON based messaging protocol first developed during the SBSMark2 development. We plan to have a proper Wiki page, which you are now reading, in order to document our learning to date. Full details on our approach and progress can be found elsewhere in this wiki. 

 
