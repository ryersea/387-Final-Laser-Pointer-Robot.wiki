The joystick is a way for a user to control the movements of another component through interfacing with the Arduino.  This joystick operates similar to two potentiometers connected together.  One potentiometer is used for the vertical movement, the Y axis and the other is used for the horizontal movement, the X axis.  This joystick also comes with a switch that operates like a push button.  However for this project it was not utilized.

![Joy Stick](https://github.com/ryersea/387-Final-Laser-Pointer-Robot/blob/master/IMG_9919.JPG)

The values for the analog channels that it is connected to are between 0 and 1023. The resting position of the joystick is (511, 511).  When moving the joystick to the positions shown below, the values read as follows.

![position values](https://github.com/ryersea/387-Final-Laser-Pointer-Robot/blob/master/Joy_diagram.jpeg)

The set up for just a joystick with an arduino is shown below.

![pin schematic](https://github.com/ryersea/387-Final-Laser-Pointer-Robot/blob/master/0_Joystick_with_Arduino_bb.png)