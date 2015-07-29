# BioPatRec and Movements #

BioPatRec has currently the following output options:

  * [VRE](VRE.md)
  * Robotic Prosthetic units

In order to know which movements are being used, an object is created and initialized during the connection. This object is then used to retrieve the values for what is to be sent to different outputs (VRE or Motors) in order to perform that specific movement.

New movements can always be defined simply by modifying the movement.def file. Please keep reading this page for further details on the movements definition file.


NOTES:
  * **If you want to use BioPatRec with different prosthetic hardware, follow this tutorial on [how to add prosthetic devices](how to add prosthetic devices.md).**
  * We are now using an object-oriented way to process the output movements. However, it is not absolutely necessary to use these objects and these can be bypassed. See notes at the bottom of this page.

# Protocol #

The protocol which is used concurs with that of the [VRE\_Protocol](VRE_Protocol.md) and [Motors\_Protocol](Motors_Protocol.md). Please see each page for their specific protocol information.

## Movement Object ##

As stated above, each movement has its own object with the needed values for VRE and each motor involved. 
The movements are firstly initialized in the Load_patRec function thanks to the InitMovements call. 

They are retrieved from the movement.def file where each line represents a movement, the syntax is shown in the following

\#1 | \#2 | \#3 | \#4 | \#5 
--- | --- | --- | --- | ---  
id | name | vre byte | vre direction | motorObjectIndex  motorObjectDirection

Each movement is then created using the movement class (movement.m).

The last parameters are an identifier to state which motors are connected to the movement and the directions of every motor in order to execute that specific movement. They are then activated when the requested movement is performed. It can be represented as a space-delimitated list for multiple motors. The motor is identified by the index that it has in the definition file.

## Motors Object ##

The motors are firstly initialized in the _Load\_patRec_ function, before the movements. They are retrieved from _motors.def_ where each line represents a motor, the type of the motor and its position/speed during activation (in percentage).

\#1 | \#2 | \#3
--- | --- | --- 
|id|type|percentage of position or speed|

Each movement is then created using the motor class (motor.m).

**NOTE: If the order is changed, please change the _movements.def_ as well as this will point to the wrong motor otherwise.**

# Using the Objects in GUI #
In the GUI for testing Pattern Recognition Mov2Mov, when a button is pressed, the value of the dropdown-list is used to identify which movement in the list of movements is to be performed. Then depending on which types of movements are desired, the values in the objects are retrieved and sent to the correct output.

When the movements and/or motors are changed, such as when position is updated, it is important to overwrite the instance of that movement and/or motor in the handles. 

# Functions roadmap #

  * Load\_patRec
    * InitMotors
      * motor
    * InitMovements
      * movements

# Notes #

  * In order to use the object-oriented way the last parameter of the _Load\_patRec_ function must be set to 1. This will load the names of the created movements into any dropdown menu with a given id of 'pm\_m?', where ? is a value from 1 to 20, in the new GUI being loaded.

  * There is another GUI for testing the realtime patrec which is not using neither the movements or motors objects (GUI\_TestPatRec\_Mov2MotDir). This relays in hard-coded relationships between the movements index and the assigned motor direction in the drop lists. Since we haven't used this GUI for a while, the realtime routines might need to be updated to the ones used in the GUI\_TestPatRec\_Mov2Mov.