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

`