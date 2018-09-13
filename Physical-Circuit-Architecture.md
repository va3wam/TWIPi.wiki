# PCB Overview
TWIPi has two PCBs which we refer to as the "main board" and the "peripheral board". The boards are designed in EagleCAD and the schematics and board layout files can be viewed ![here](https://github.com/va3wam/TWIPi/tree/master/EagleCAD/src)

# Main PCB
The main board handles all the logic for the robot. The board contains the following main components. 
* The main SOC is the Adafruit [ESP32 Feather](https://www.adafruit.com/product/3405) 
* We continue to use the GY-521 IMU board based on the Invensense MPU6050 3-Axis Acceleration Gyroscope 6DOF Module [Blue board](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
* The Motor controller may be [A4988](https://www.openimpulse.com/blog/products-page/product-category/red-a4988-stepper-motor-driver/)
* We have yet to select the stepper motors that will be used
* The LCD being used is the [Open Smart 1602 LCD Display](http://www.dx.com/p/open-smart-i2c-iic-lcd-1602-blue-display-module-for-arduino-443773#.WuEYiMgh1cA) with an attached I2C controller 
Communication between the ESP32, motor controllers and LCD will be done using an I2C bus which is being made on a Tormach 770 PCNC vertical mill using a PCB designed in EagleCAD. 

# Peripheral PCB
The peripheral board interfaces with people via switches.
