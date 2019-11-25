# Function Roadmap BioPatRec FEM #

**!! This version is not yet finalized !!**

This is a quick and general overview of the most relevant functions used in BioPatRec. These are functions or GUIs names.

# Recordings (SigRecordings) #

## GUI\_Recordings ##

  * [pb\_Start_Callback](pb_Start_Callback.md) (Start Recording)
    * [DAQShow\_SBI](DAQShow_SBI.md)
      * [InitSBI\_NI](InitSBI_NI.md)

  * [pb\_plotSelected_Callback](pb_plotSelected_Callback) (Plot Selected Channel)
  * [pb\_plotAll_Callback](pb_plotAll_Callback) (Plot All Channels)

  * [pb\_ApplyButter_Callback](pb_ApplyButter_Callback.md) (Apply Butter)
    * ApplyButterFilter
      * Data Show
  * pb\_cropSig_Callback (Crops Signal)
  * pb\_ApplySepAlg_Callback (Performs Signal Separation)
    * ComputeSigSep

  * [pb\_Extract_Callback](pb_Extract_Callback.md) (Extract Signal Features)
    * ExtractSigFeature
      * GetSigFeatures

  * Menus
    * File
      * Load
        * DataShow or,
        * GUI\_RecordingSessionShow
        * Compatibility\_recSession (if necessary)
    * Recordings
      * Recordings
      * Recording Session
        * GUI\_RecordingSession
    * Filters
      * Power Line Harmonics
      * Notch 50 Hz
      * Spatial
        * SDF
        * DDF
        * DDF Abs
    * Advanced Processing
      * Virtual Reference
    * Tools
      * Select artifact for DB
      * Add Noise
      * Plot figure

## GUI\_SNR ##

## GUI\_AFEselection ##

## GUI\_Recording Session ##

  * pb\_Record
    * calls GUI\_Recordings
    * calls GUI\_AFEselection
      * pb\_record (GUI\_AFEselection)
        * if RAMP is selected
          * ObtainRampMin (record ramp parameters about minimum voluntary contraction)
          * ObtainRampMax (record ramp parameters about maximum voluntary contraction)
          * RecordingSession (passing ramp parameters)
            * for SBI - NI
              * InitSBI\_NI
              * RecordingSession\_ShowData (called by listener every time new tWs samples are available)
            * for other custom devices
              * ConnectDevice
              * SetDeviceStartAcquisition
              * until the set recording time is not finished
                * Acquire\_tWs (acquire tWs samples from the device in use..)
                * RecordingSession\_ShowData (..and shows new time window, it also updates the ramp tracking plot)
              * StopAcquisition
            * DataShow
        * else
          * RecordingSession
            * for SBI - NI
              * ..
            * for other custom devices
              * ..
            * DataShow

  * tb\_ArmLeg

## GUI\_RecordingSessionShow ##

  * pb\_Load
    * DataShow

# Signal Treatment (SigTreatment) #

  * pb\_preProcessing (in GUI\_SigTreatment, and uses [recSession](recSession.md))
    * PreProcessing
      * Split\_recSession\_Mov
      * Split\_recSession\_Ch
      * RemoveTransient\_cTp (returns [sigTreated](sigTreated.md))
      * AddRestAsMovement (uses [recSession](recSession.md) and complements [sigTreated](sigTreated.md))

  * pb\_treat (in GUI\_SigTreatment, and uses [sigTreated](sigTreated.md))
    * TreatData
      * ComputeSigSep (creates unmixing matrix sigSeparation.W)
      * GetData (returns sets of raw signal trData, vData and tData)
        * Time window cutting (Non-overlapped, Overlapped cons, etc..)
      * ApplyFiltersEpochs (applies frequential and spatial filtering on each window)
        * ApplyFilters
      * MotionFilt (applies wavelet based artifact reduction)
      * ApplySignalDenoising (wavelet de-noising)
        * WaveletSignalDenoising
          * msWaveletDec
          * msWaveletThr
          * msWaveletShrink
          * msWaveletRec
      * ICAPreprocess (projecting ICA unmixing matrix W to training,testing and validation data)

  * Signal features extraction proceeds (see below)

  * pb\_treatFolder
    * Same than pb\_treat but for a set of files located in a specific folder. The files must be named: 1, 2, 3,...

# Signal Features (SigFeatures) #

  * GetAllSigFeatures (uses [xData](xData.md) and returns [sigFeatures](sigFeatures.md))
    * GetSigFeatures
      * Calls every feature computation routines `GetSigFeatures_xxx`

# Feature Selection (FeatureSelection) #

# Data Analysis (DataAnalysis) #

# Pattern Recognition (PatRec) #
   
## [GUI\_PatRec](GUI_PatRec.md) ##

  * pb_GetFeatures_Callback (Get Sig. Features)
    * load [recSession](recSession.md)
    * calls GUI\_SigTreatment

  * pb_featureSelection_Callback (Feature Selection)
    * 

  * pb_RunOfflineTraining_Callback (Run Offline Training)
    * Rand\_sigFeatures
    * Get the [xSets](xSets.md)
      * GetSets\_Stack, or
      * GetSets\_Stack\_IndvMov, or
      * GetSets\_Stack\_MixedOut
    * Normalize\_TrV
    * Creates ([PatRec\_Topologies](PatRec_Topologies.md))
    * OfflinePatRecTraining (returns [patRec](patRec.md))
      * xTraining routines (MLP, LDA, etc...)
    * [Accuracy\_patRec](Accuracy_patRec.md) (uses [patRec](patRec.md))
      * NormalizeSet
      * OneShotPatRecClassifier
        * Calls ([PatRec\_Topologies](PatRec_Topologies.md))
          * OneShotPatRec
            * xTest routines

  * pb_RealtimePatRec_Callback (uses [patRec](patRec.md))
    * InitSBI\_NI
    * [SignalProcessing\_RealtimePatRec](SignalProcessing_RealtimePatRec.md)
      * ApplyFilters
      * MotionFilt
      * WaveletSignalDenoising
          * msWaveletDec
          * msWaveletThr
          * msWaveletShrink
          * msWaveletRec
      * GetSigFeatures
      * NormalizeSet
    * OneShotPatRecClassifier
      * Calls ([PatRec\_Topologies](PatRec_Topologies.md))
        * OneShotPatRec
          * xTest routines

## [GUI\_TacTest](GUI_TacTest.md) ##

## [GUI\_TestPatRec\_Mov2Mov](GUI\_TestPatRec\_Mov2Mov.md) ##

## [GUI\_Threshold](GUI\_Threshold.md) ##

# Control Algorithms #

see [Control](Control.md)

  * InitControl
  * ApplyControl

> Used inside of:
    * RealtimePatRec
    * MotionTest
    * TACTest

# Device Control #

see [Motors\_Protocol](Motors_Protocol.md)

# Virtual Reality (VRE) #

### Object-oriented (OOP) ###
  * Move buttons at GUI\_TestPatRec\_Mov2Mov
    * MoveMotor (GUI)
      * Update2PWMusingSCI (DC motors)
      * UpdatePWMusingSCI\_PanTilt (Servo motors)
  * RealtimePatRec
    * MotorsOn / MotorsOff (real-time)
      * Update2PWMusingSCI (DC motors)
      * UpdatePWMusingSCI\_PanTilt (Servo motors)

  * Using Standard Prosthetic Components (SPC) and wifi
    * Move buttons at GUI\_TestPatRec\_Mov2Mov
      * MoveMotorWifi
        * ActivateSP\_FixedTime
    * RealtimePatRec
      * MotorsOn\_SPCwifi
      * MotorsOff\_SPCwifi

### Non-OOP ###
  * ActivateMotors
    * Update2PWMusingSCI (DC motors)
    * Not working for servo motors