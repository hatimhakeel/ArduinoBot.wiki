##### Libraries used

1. AFMotor.h
2. Servo.h
3. NewPing.h

##### Methods

|Method|Description|
-----|-----
**_void_** **moveForward** (int `speedCode`) | Make both wheels move forward at specified speed. <br> A delay guaranteeing the instruction execution is not provided. <br> Calls the moveForward overloaded version.
**_void_** **moveForward** (int `speedCode`, int `timeDelay`) | Make both wheels move forward at specified speed. <br> A delay guaranteeing the instruction execution is provided. <br> **timeDelay** specified in milliseconds.
**_void_** **moveBackward** (int `speedCode`) | Reverse the rover. <br> A delay guaranteeing the instruction execution for an <br> observable time is not provided.
**_void_** **moveBackward** (int `speedCode`, int `timeDelay`) | Reverse the rover. <br> Overlaod reversing method used to specify a timeDelay in <br> milliseconds.
**_void_** **stopMovement** () | Stop the rover. No delay specified. <br> Observable stopping is not guaranteed.
**_void_** **stopMovement** (int `timeDelay`) | Stop the rover for a specified timeDelay provided in milliseconds.
**_void_** **turnRight** () | Turn right.
**_void_** **turnRight** () | Turn left.
**_void_** **turn**(AF_DCMotor `&turnToMotor`, <br> AF_DCMotor `&turnAwayMotor`) | Turn to motor moves towards rotation direction. <br> Turn away motor moves away from rotation direction. <br> (For a right turn, left motor is turnToMotor and right motor is <br> turnAwayMotor and vice versa. <br> Turning angle is currently determined by turn speed and <br> duration which are not configurable via method parameters.)
**_float_** **getDistance** (NewPing `&sonar`) | Returns the distance to the object detected in centimeters. <br> A NewPing object should be provided as a parameter. <br> Guarantees a 50 ms delay between two pings.
**_void_** **motionPattern_1** () | If center distance is less than or equal to predetermined <br> bound rotates ping mounted servo to right and left.<br> Compares the right and left ping distances and turn <br> right or left based on the longer distance. <br> If both distances are same rotates in direction of previous <br> rotation. If center distance greater than predetermined <br> safety bound moves forward.
