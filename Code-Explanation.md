The following two codes are the ones I used for this project.


The first code is for ensuring both servo motors work.  This code allows for both servo motors to operate on their own without anything controlling them.  This code creates two servo objects and attaches them to pins (10 and 9 respectively). The servo motor on top attaches to pin 10 and moves the motor up and down along the y axis.  The servo motor on the bottom moves both itself and the second servo motor (based on how they are attached) left or right along the x axis.  The code then creates two variables, state and theta, which are used to move the motors back and forth.  Based on the state value, one will be either added or subtracted from theta creating a difference in position.  The motors will then move based on the position of theta.
`

     #include <Servo.h> 

    Servo motor; //first servo motor
    Servo motor1; // second servo motor

    int state = 0;
    int theta = 1;

    void setup() { 
       Serial.begin(9600);
       motor.attach(10); //attaches to the second servo motor that moves in the y direction
       motor1.attach(9); //attaches to the first servo motor that moves in the x direction

     } 
 
     void loop() { 

    // Checks the position and changes states
     if (theta <= 1)
     state = 0;
    
     if (theta >= 180)
     state = 1;

    // Checks the state and moves the position of the servo motor
     if (state == 0)
     theta = theta+1;
    
     if (state == 1)
      theta = theta-1;

    // Moves the motor
      motor.write(theta);  //of the first servo motor
      delay(15);
      motor1.write(theta); // of the second servo motor

    Serial.println(theta); 

    }


The second code uses a joystick to control the two servo motors.  It creates two servo objects and attaches them to their respective pins, similar to the first code.  It also creates to variables for the joystick.  It creates one for the x axis that is connected to the analog input 0 pin, as well as one for the y axis that is connected to the analog input 1 pin. The code then reads the x and y values and scales it to a time between 900 and 2100 microseconds so that the motors operate within a reasonable speed to when the joystick moves.  It then changes the position based off of these values and the motors spin accordingly.

`

      #include <Servo.h>
      Servo tilt; //creates servo object for x axis
      Servo pan; // Creates servo object for y axis
      int joyX = A0; // Analog pin connected to x-axis servo
      int joyY = A1; // Analog pin connected to y-axis servo
      int x; 
      int y; // Variables to read values

      void setup() {
      tilt.attach(9); // Attach tilt servo on pin 9 to the servo x object
      pan.attach(10); // Attach pan servo on pin 10 to the servo y object

      Serial.begin(9600); //begins serial monitor

      }

    void loop() {
    x = joyX; // Read value of x-axis (between 0 and 1023)
    y = joyY; // Read value of y-axis (between 0 and 1023)
    x = map(analogRead(joyX), 0, 1023, 900, 2100); // Scale it to use with servo between 900 to 2100 microseconds
    Serial.print("Read x: ");
    Serial.println(x);

    y = map(analogRead(joyY), 0, 1023, 900, 2100); 
    Serial.print("Read y: ");
    Serial.println(y);
    tilt.write(x); // Set servo position according to scaled value
    pan.write(y); // sets second servo position according to a scaled value
    delay(15); // Wait for servos to get to new position
    }`