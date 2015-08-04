# BioPatRec and Sensors #

BioPatRec Control-Framework currently offers compatibility for sensors reading. It allows you to easily interface a device provided with sensors, for example a robotic hand with force sensors built in the fingers. 

NOTES:
  * The device control and the sensors reading can possibly work together on realtime. Please note that since the reading function is based on a timer, you might need to properly choose the timing. 

# Protocol #

The protocol is based on the sensor object that is created by the pressing of the "Sensor Check" button. The object is fulfilled accordingly to the values written in the Sensors.def file, in a similar way of the Movements and Motors definition files.

## Sensor Object ## 

The sensors information are directly read from the definition file where each line represents a sensor, the syntax is shown in the following

\#1 | \#2 | 
--- | --- | 
id  | name | 

Each sensor is then created using the sensor class (Sensor.m).

## GUI_Sensors ## 

Every sensor defined in the .def file will appear in the GUI_Sensors where, after pressing "Start" command it should be able to see the waveforms. The output of the different sensors will be shifted along the vertical axis in way to see them in the same plot in realtime. If the definition file is not found within the included path the Start and Stop commands are disabled. The GUI in the opening initializes the sensors by calling the InitSensors function, then configures a timer (by default set on 0.05 seconds) to periodically call the SensorRequest function, in charge of getting the values and plotting. The hearth of SensorRequest is then the ReadSensors function. The proposed communication protocol for sensors interfacing is in the following table:

order | byte        | definition                                                             |
----- | ----------- | ---------------------------------------------------------------------- |
1     |  S (0x53)   | character used to identify the sensor-message in the firmware          |
2     | id          | an unique id used to identify the proper sensor on the firmware        |

after these bytes BioPatRec waits for the asnwer from the hardware. The answer must be structured as follows:

order | byte        | definition                                                             |
----- | ----------- | ---------------------------------------------------------------------- |
1     | id          | the same id of the sensor requested to the hardware                    |
2     | value       | a byte containing the information of the requested sensor              |

NOTES:
  * The suggested protocol is meant to be an easy example on how to implement sensor reading messages to interface BioPatRec and the used device. Keep reading for more details.

## How to add Sensors ##

For interface a device provided with sensors you might need to change this files

* sensors.def
* ReadSensors 

The sensors definition file structure must respect what stated above. If you aim to use a device that has already a communication protocol then the easiest way is to re-write the ReadSensors function accordingly to your custom device. Once you have the new files they must be placed in a separate folder. 
The "Prosthetic device" field in the GUI_TestPatRec_Mov2Mov gives you the controls needed to connect the device and select the proper definition files. The first step is to connect BioPatRec with your device. Serial and Wi-Fi possibilities are included currently in BioPatRec. Then you can just press on the "Select Folder" button and browse your folder that contains the needed files. 

NOTES:
  * Since the sensors reading feature is meant to be part of interfacing BioPatRec with a robotic hand these files should be placed into the same folder used for control, have a look on this tutorial [how to add prosthetic devices](how to add prosthetic devices.md).