Initially, I had no idea what I wanted to do for the final project for ECE 387: Embedded Systems. I was stuck for a long time until Dr. R suggested I use a robot kit from JJRobots. The kit I used was one for a laser pointer robot.  This robot is a box that encases an Arduino.  On the top of this case is two servo motors mounted on top of each other.  These motors rotate in the x and y direction; the bottom in the x and the top in the y direction.  The joystick is used to control the movements of the motors, however the motors can operate on their own.  

## Components
The components used were 3-d printed parts for the base and case of the robot as well as the servo motor holder.  Additionally, I used an ArduinioUno, two servo motors, a joystick, jumper wires and a breadboard.  

## Pin Connections
* Servo1 Red Wire:	        Power
* Servo1 Orange Wire:	Ground
* Servo1 Brown Wire:	Pin 9
* Servo2 Red Wire:	        Power
* Servo2 Orange Wire:	Ground
* Servo2 Brown Wire:	Pin 10
* Joy Stick Ground:	Ground
* Joy Stick Power:	        Power
* Joy Stick VRX:	        Analog 0
* Joy Stick VRY:	        Analog 1


## Constraints
During this project, I encountered a lot of challenges.  The first one was not enough power and ground pins on the arduino.  To solve this, I used a breadboard to ensure I could control all aspects of the project.  The second challenge I encountered was the 3-D printed parts from the company.  These parts were not well made.  They were sloppy and poorly constructed.  The holes were not large enough and placing the screws took way longer then necessary.  For the top base, the screws did not fit in the holes and due to this, tape was used to attach the top part of the base with the bottom. The  servo motor holders were also not sized correctly.  I could not mount the two servo motors because of this and had to hot glue them together.  Additionally, the component that held the "laser" (which in reality was just a mini flashlight) was two heavy for the servo motors and the component was not made correctly to fit onto the attachment of the servo motor.  When the component was attached, it would not rotate up or down, it would only rotate left or right, however when the component wasn't attached, the motor would work just fine.  This can be seen in my video demonstration.

![shows base and glued part](https://github.com/ryersea/387-Final-Laser-Pointer-Robot/blob/master/IMG_9902.JPG)

![laser component](https://github.com/ryersea/387-Final-Laser-Pointer-Robot/blob/master/IMG_9904.JPG)