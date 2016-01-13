# Arduino sketch

The Arduino sketch is divided in several parts:

* [carduinodroid_android.ino](Arduino-Sketch#carduinodroid_androidino)
* [car.h](Arduino-Sketch#carh)
* [DS2745.h](Arduino-Sketch#ds2745h)
* [serialProtocol.h](Arduino-Sketch#serialProtocolh)
* [debug.h](Arduino-Sketch#debugh)

## carduinodroid_android.ino

The carduinodroid_android.ino is the main sketch. Here the standard Arduino setup() and loop() functions are implemented. The classes "Car" and "DS2745" are initialized and utilized within the main sketch. The serial communication is currently done in the main sketch. The 3 lights on the light PCB are controlled by the main sketch. The following table lists the states of the carduinodroid indicated by the LEDs.

| #   | color  | name       | state    | description |
| --- | -----  | ----       | -----    | ----------- |
| 1   | red    | connection | on       | failed to receive proper serial data packets |
|     |        |            | blinking | blinks every time a packet is received |
| 2   | green  | power      | off      | carduinodroid is turned off |
|     |        |            | on       | carduinodroid is turned on |
|     |        |            | blinking | carduinodroid has low voltage, replace the battery pack |
| 3   | yellow | status     | any      | user-specific, is controllable by the user |

## car.h

The class Car is defined in this file. Car wraps all functionality to steer and drive the carduionodroid. It also controls the front LEDs and implements the failsafeStop mode. The main public function are:

| function      | description |
| --------      | ----------- |
| Car           | constructor of the class, needs the pins of used by class Car |
| update        | updates all internal variables with new serial Data |
| drive         | sets the main motor according speed, failsafeStop and measured distances |
| steer         | controls the steering servo |
| stop          | stops the carduinodroid immediately |
| setSpeedLimit	| set the speed limits dependent on the measured distances |
| setFrontLight | turns on/off the front light |

## DS2745.h

This class wraps all functionality of the DS2745 chip. It implements the software to control the chip and get the measured values.

| function         | description |
| --------         | ----------- |
| DS2745           | constructor of the class |
| init             | initializes the chip |
| update           | communicates with the chip to get new values |
| getTemperature   | returns the last updated temperature formatted as byte |
| getCurrent       | returns the last updated current formatted as byte |
| getAccCurrent    | returns the last updated absolute accumulated current formatted as byte |
| getRelAccCurrent | returns the last updated relative accumulated current formatted as byte |
| getVoltage       | returns the last updated voltage formatted as byte |
| resetAccuCurrent | resets the accumulated current registers of the DS2745 chip |

## serialProtocol.h

This file defines all constants of the [[serial protocol|Serial-Protocol]]. They are used in the functions of the main carduinodroid sketch.


## debug.h

This file defines the debug serial communication. Latency increases if define DEBUG is defines due to much more serial output.