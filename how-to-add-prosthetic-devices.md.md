# How to add Prosthetic Devices #

BioPatRec offers currently a standard configuration (movements/motors definition and control message) that can be used as a reference for controlling prosthetic devices. The idea is that if you are developing your robotic device and you need a communication protocol to control it from any external back-end you can follow our suggested Motor Message and this will give you total compatibility with BioPatRec realtime control. Otherwise you can always modify the motor-control message accordingly to the device you are interested in. 

## Files you need to change ##

* motors.def
* movements.def
* SendMotorCommand
* TestConnection

About the motors.def and movements.def you can find some good information in the [Movements Protocol](Movements_Protocol.md) page, but to get more into the syntax of these files you can keep reading this tutorial and check out the example proposed in the bottom. The TestCommunication function is meant to be an universal way to test that the connection between BioPatRec and the chosen prosthetic device is actually working. Check the code in the function to see the suggested test protocol but consider that you can always improve it or, in the case you aim to use BioPatRec with other particular devices, you might need to re-write it accordingly. The SendMotorCommand is the function called when a new motor activation is requested by BioPatRec. It basically follows this protocol:

order | byte        | definition                                                             |
----- | ----------- | ---------------------------------------------------------------------- |
1     |  M (0x4d)   | character used to identify the motor-control message in the firmware   |
2     | type        | used to identify the motor type, DC = 0, Servo = 1, others...          |
3     | id          | an unique id used to identify the proper PWM on the firmware           |
4     | direction   | used to specify the needed direction of activation of the motor        |
5     | position/speed | the percentage of activation of the PWM                             |

Then, the function wait for an echo coming from the device in order to assure that the communication worked properly. This echo message must be a byte containing the "id" sent in the motor-control message. When a new movement is requested the SendMotorCommand is called (by MotorsOn function) for every motor defined in the movement.def at the line of that specific movement. It means that if a specific movement is based on two different motors, the activation of those will require two motor-control messages, thus two SendMotorCommand callings. This can be surely optimized for faster performances by modifying directly the MotorsOn and MotorsOff functions placed into "Comm" folder.

If you don't have the possibility to modify the embedded software of the prosthetic device you are aiming to use, then you need to write your custom SendMotorCommand function accordingly to the specific communication protocol used from that device, and place that function in the same folder of the motors and movements definition files. This will call the InitMotors and InitMovements functions.

NOTES:
 * Please note that the files must be named exactly as stated above. 
 * If your device is provided of sensors and you aim to interface with those, then you should have a look on [sensors protocol](sensors protocol.md.md) page.

## How to use the GUI for Realtime patRec ##

The "Prosthetic device" field in the GUI gives you the controls needed to connect the device and select the proper definition files.
The first step is to connect BioPatRec with your robotic device. Serial and Wi-Fi possibilities are included currently in BioPatRec. TestCommunication routine can be run to test the data transfer between the two points. If you need to use different definition files or your custom SendMotorCommand, you can just press on the "Select Folder" button and browse your folder that contains the needed files. Motors coupling can be switched on or off by simply checking/unchecking the "Motors coupling" box.

## Check out this example ##

In this example is shown how to modify the definition files in order to control a generic robotic hand with one DC motor for every finger flexion/extension and two servo motors for managing the wrist rotation and flexion/extension. The example device follows our motor-control message protocol defined above. 

### motors.def ###
A,0,50

B,0,50

C,0,50

D,0,50

E,0,50

F,1,70

G,1,50


### movements.def ###
0,       Rest, 0, 0, 0 0

1,  Open Hand, 9, 1, 1 1 2 1 3 1 4 1 5 1

2, Close Hand, 9, 0, 1 0 2 0 3 0 4 0 5 0

3,  Flex Hand, 7, 0, 7 0

4,   Ext Hand, 7, 1, 7 1

5,  Pronation, 8, 0, 6 0

6, Supination, 8, 1, 6 1

9,  Index Ext, 4, 1, 2 1

10,Index Flex, 4, 0, 2 0

22,     Agree, 0, 0, 1 1 2 0 3 0 4 0 5 0

17,     Point,10, 0, 1 0 2 1 3 0 4 0 5 0

18, Thumb Yaw Flex, 6, 0, 0 0

19,  Thumb Yaw Ext, 6, 1, 0 0

7,  Thumb Ext, 5, 1, 1 1 

8, Thumb Flex, 5, 0, 1 0

20,Flex Elbow,15, 1, 0 0

21, Ext Elbow,15, 0, 0 0

11,Middle Ext, 3, 1, 3 1

12,Middle Flex,3, 0, 3 0

13,  Ring Ext, 2, 1, 4 1

14, Ring Flex, 2, 0, 4 0

15,Little Ext, 1, 1, 5 1

16,Little Flex,1, 0, 5 0


Again, this file must be placed in the same folder. This folder must be selected after pressing on "Select Folder" button in way that the new object can be created accordingly to the indicated definition files.