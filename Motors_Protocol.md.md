# Motors communication protocol #
By introducing the control framework in BioPatRec TRE the communication protocol used to drive motors was changed in order to have a more standardized and flexible communication.
It is actually based on a single 5-bytes command, called motor command, and structured as follows:

order | byte        | definition                                                             |
----- | ----------- | ---------------------------------------------------------------------- |
1     |  M (0x4d)   | header used to identify the motor control message in the firmware      |
2     | type        | used to identify the control type                                      |
3     | id          | the unique id used to identify the motor                               |
4     | direction   | used to specify the direction of movement of the motor                 |
5     | position/speed | the control value (position or PWM depending on the control type)   |

Currently, only two control types are supported in BioPatRec: PWM/speed control (`type=0`, suitable for DC motors) and position control (`type=1`, suitable for servo motors). Thus, depending on the control type, the last byte of the motor command represents either the desired PWM or desired position.

The protocol expects that a single-byte echo is sent back from the device ensuring that the communication worked properly. The echo message consists of the id sent as the third byte of the motor control message.

The above protocol is implemented in the SendMotorCommand function. In particular, when a new movement is requested, SendMotorCommand is called (by the MotorsOn function) for every motor taking part in that movement (as defined in the movement.def file). E.g., if a specific movement is based on two motors (this could be a bidigital grasp), the activation of those motors will require two motor control messages, and indeed the SendMotorCommand is called twice. This can be surely optimized for faster performances by modifying directly the MotorsOn and MotorsOff functions placed in the "Control" folder.

If you cannot modify the embedded software of the prosthetic device you are aiming to use, you need to write your custom SendMotorCommand function accordingly to the specific communication protocol used from that device. For a comprehensive guide on how to do that, please check the tutorial on [how to add a prosthetic device to BioPatRec](how to add prosthetic devices.md).

NOTES:
 * Please note that the files must be named exactly as stated above. 
 * If your device is provided of sensors and you aim to interface with those, then you should have a look on [sensors protocol](sensors protocol.md) page.


# Functions Roadmap #

### Object-oriented ###
  * MotorsOn / MotorsOff
    * Update2PWMusingSCI (DC motors)
    * UpdatePWMusingSCI\_PanTilt (Servo motors)

### Hard-coded ###
  * ActivateMotors
    * Update2PWMusingSCI (DC motors)
    * Not working for servo motors

# Testing GUIs #
  * [GUI\_TestPWMs](GUI_TestPWMs.md)
  * [GUI\_Test\_Hand](GUI_Test_Hand.md)
  * [GUI\_Test\_PanTilt](GUI_Test_PanTilt.md)
