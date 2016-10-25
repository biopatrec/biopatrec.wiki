# Introduction #


The Fitts’ Law Test is a relatively simple tool used to assess the performance of a given control scheme by moving a cursor on a screen using up to three degrees-of-freedom (DOFs). Originally proposed by Fitts in 1954, the Fitts’ Law test has become an international standard (ISO9341-9) for the validation of practically any type of human-computer interface (HCI) including mice, joysticks, touchpads, or even eye-trackers (Zhang & MacKenzie, 2007). 

Although the Fitts’ Law test is most commonly applied to two-dimensional tasks, our test is modeled after the pseudo 3-D Fitts’ Law task proposed by Scheme and Englehart (2013), where a third DOF is incorporated by allowing control of the size of the cursor.

> [E.  J.  Scheme  and  K.  B.  Englehart,  “Validation  of  a selective  ensemble-based  classiﬁcation  scheme  for myoelectric  control  using  a  three-dimensional  Fitts’  law test,”  IEEE  Trans. Neural Syst.  Rehabil. Eng., vol. 21,  pp. 616-623, 2013](https://www.researchgate.net/publication/233799036_Validation_of_a_Selective_Ensemble-Based_Classification_Scheme_for_Myoelectric_Control_Using_a_Three-Dimensional_Fitts'_Law_Test)

One of the most important metrics that can be derived from the Fitts ‘ Law test is called the throughput (TP), which is defined as

 **TP = ID/MT          (bits/second)**

where _MT_ is the time (in seconds) taken to acquire the target and _ID_ is the index of difficulty (in bits), which is defined as

 **ID = log2( (D/W) + 1)        (bits)**

where _D_ is the distance to the target and _W_ is the target width.


# Process #

In our Fitts’ Law test, two circles appear on the screen. The first, a medium-sized circular cursor at the center of the screen, and the second, a “target” that is located at a pre-defined “distance” from the first circle and has a pre-defined “width”. The subject is then instructed to move the cursor (up, down, right, left, expand circle, shrink circle) in order to match the location and size of the target circle. The cursor must remain within the target width for a certain period of time, which is defined by the Dwell Time parameter visible on the start screen.

Each “repetition” is composed of 6 target acquisition tasks. Each task corresponds with one of six IDs (See Scheme & Englehart, 2013), which are selected randomly from the sets of parameters below.

* D = 50, W = 10, ID = 2.59
* D = 50, W = 15, ID = 2.12
* D = 50, W = 25, ID = 1.59
* D = 100, W = 10, ID = 3.46
* D = 100, W = 15, ID = 2.94
* D = 100, W = 25, ID = 2.32

where _D_ is the target distance and _W_ is the target width.

Data and metrics from each test are processed and organized via FittsTestMetrics.m and finally stored in the structure fittsTest. Once the test is complete, important metrics such as completion rate, path efficiency, overshoot, stopping distance, and throughput and a graph plotting completion time vs index of difficulty can be displayed by pressing “View Results” in the Fitts’ Law Test GUI. 

Additionally, if data from a previous Fitts’ Law Test wants to be viewed, it can be loaded by pressing “Load Previous Fitts Test” in the menu bar. Once loaded, clicking “View Results” will display the results of the loaded Fitts’ Law test.

# Configuration #

Before starting the test there are a number of variables that can be altered. These can be changed to alter the length, repetition and difficulty of the test.
The parameters are:
* Trials - The amount of trials to do during the test.
* Time out (s) - The total time to complete each movement.
* Repetitions - The amount of repetitions to do for each trial.
* Speed (pts/s) - The speed of which the cursor can be moved
* Dwell time (s)- The required time the subject must stay within the width of the target to complete a task.
  
In addition, the direction controls for the cursor (Expand Circle, Shrink, Circle, Right, Left, Up, and Down) can be customized to accommodate Fitts’ Law tests of 1, 2, or 3 degrees of freedom using any movement input (Open Hand, Close Hand, Flex Hand, Pronation, etc.) that exists within the PatRec structure. 

**Note:** in order to work, each direction that is assigned an input movement must have its reciprocal direction selected too (Expand and Shrink, Right and Left, Up and Down), or else neither direction will be included in the test.

# Recommendations #
The following values are recommended for a test with 3-DOF:
* Trials: at least 1
* Time out: 15 seconds
* Repetitions: at least 3
* Dwell Time: 1 second
* Speed: 10 seconds
