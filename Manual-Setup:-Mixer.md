# THIS IS A SKELETON WIKI PAGE - IT IS WORK-IN-PROGRESS
(robhaswell)

> The purpose of the mixer is to convert flight controls (roll,pitch,yaw,collective,throttle) into servo angle or throttle commands.

The `mixer rule` settings define how the inputs are added together to form the outputs.

The `mixer input` settings define the limits and scaling factors for the control inputs.

The `mixer override` command is used for setup and testing purposes. The values are not stored.

Please see the wiki page [CLI Commands](https://github.com/rotorflight/rotorflight/wiki/CLI-Commands#mixer) for full reference.

## Mixer inputs

The _mixer input_ min/max are for setting the range for the flight controls, i.e. maximum allowed roll/pitch/yaw/collective. 

**NOTE!** THIS IS THE RIGHT PLACE to limit your controls!

The _mixer input_ scale is for setting the scaling factors to match the mechanical head setup. 

As every rotor head is different, different scaling values are needed for each setup. For example, when the FC requests 10deg collective, the scaling must be adjusted so that the blade angle actually is 10deg.

Example:

    # input     IN   MIN   MAX  RATE
    #--------------------------------
    mixer input SR -1000  1000   800
    mixer input SP -1000  1000   800
    mixer input SC -1000  1000   900
    mixer input SY -1000  1000   800


### Mixer input scaling setup procedure

For calibrating the mixer scaling, please follow the steps below.

1.  Turn on mixer input override
    This will force all inputs to a constant value.

    `mixer override 0`

2.  Set override to 66.6% on the axis to be calibrated (pitch in the following)

    `mixer override SP 666`

3.  Measure the pitch blade angle.

4.  Adjust the scaling rate until blade angle is 8deg
    
    For example - change pitch scaling to 800:

    `mixer rate SP 800`

5.  Repeat for all stabilized control axis
    * ROLL (SR)
    * PITCH (SP)
    * YAW (SY)
    * COLLECTIVE (SC)

6. Turn off mixer override

    `mixer override off`

7. Save / store new settings

**NOTE!** Yaw axis is rather difficult to measure, so a best guess is usually enough. It's
not necessary to get it spot on, unlike the other axis.


## Mixers for different swashplate types

With the correct scaling, the default mixer rules can be used for each swash plate type.


### 120deg 3-servo CP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SC  S1   500    0
    mixer rule 1 add  SC  S2   500    0
    mixer rule 2 add  SC  S3   500    0
    mixer rule 3 add  SR  S2   866    0
    mixer rule 4 add  SR  S3  -866    0
    mixer rule 5 add  SP  S1  1000    0
    mixer rule 6 add  SP  S2  -500    0
    mixer rule 7 add  SP  S3  -500    0
    mixer rule 8 set  SY  S4  1000    0


### 140deg 3-servo CP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SC  S1   500    0
    mixer rule 1 add  SC  S2   500    0
    mixer rule 2 add  SC  S3   500    0
    mixer rule 3 add  SR  S2   643    0
    mixer rule 4 add  SR  S3  -643    0
    mixer rule 5 add  SP  S1  1000    0
    mixer rule 6 add  SP  S2  -766    0
    mixer rule 7 add  SP  S3  -766    0
    mixer rule 8 set  SY  S4  1000    0


### 135deg 3-servo CP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SC  S1   500    0
    mixer rule 1 add  SC  S2   500    0
    mixer rule 2 add  SC  S3   500    0
    mixer rule 3 add  SR  S2   707    0
    mixer rule 4 add  SR  S3  -707    0
    mixer rule 5 add  SP  S1  1000    0
    mixer rule 6 add  SP  S2  -707    0
    mixer rule 7 add  SP  S3  -707    0
    mixer rule 8 set  SY  S4  1000    0


### 90deg 3-servo CP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SC  S1   500    0
    mixer rule 1 add  SC  S2   500    0
    mixer rule 2 add  SC  S3   500    0
    mixer rule 3 add  SR  S2  1000    0
    mixer rule 4 add  SR  S3 -1000    0
    mixer rule 5 add  SP  S1  1000    0
    mixer rule 6 add  SP  S2 -1000    0
    mixer rule 7 add  SP  S3 -1000    0
    mixer rule 8 set  SY  S4  1000    0


### 90deg 4-servo CP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SC  S1   500    0
    mixer rule 1 add  SC  S2   500    0
    mixer rule 2 add  SC  S3   500    0
    mixer rule 3 add  SC  S4   500    0
    mixer rule 4 add  SR  S2  1000    0
    mixer rule 5 add  SR  S4 -1000    0
    mixer rule 6 add  SP  S1  1000    0
    mixer rule 7 add  SP  S3 -1000    0
    mixer rule 8 set  SY  S5  1000    0


### 90deg 2-servo FP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SP  S1  1000    0
    mixer rule 1 add  SR  S2  1000    0
    mixer rule 2 set  SY  S3  1000    0


### 45/45deg 2-servo FP swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SP  S1   707    0
    mixer rule 1 add  SP  S1   707    0
    mixer rule 2 add  SR  S2   707    0
    mixer rule 3 add  SR  S2  -707    0
    mixer rule 4 set  SY  S3  1000    0

