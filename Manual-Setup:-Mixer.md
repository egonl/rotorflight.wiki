# THIS IS A SKELETON WIKI PAGE - IT IS WORK-IN-PROGRESS

> The purpose of the mixer is to convert flight controls (roll,pitch,yaw,collective,throttle) into servo angle or throttle commands.

The `mixer rule` settings define how the inputs are added together to form the outputs.

The `mixer input` settings define the limits and scaling factors for the control inputs, for matching the mechanical head setup.

## Mixers for different swashplate types

### 120deg 3-servo swash

    # rules    i  OP SRC DST WEIGHT OFFSET MODES
    #--------------------------------------------
    mixer rule 0 add  SC  S1   500    0
    mixer rule 1 add  SC  S2   500    0
    mixer rule 2 add  SC  S3   500    0
    mixer rule 3 add  SR  S2   877    0
    mixer rule 4 add  SR  S3  -877    0
    mixer rule 5 add  SP  S1  1000    0
    mixer rule 6 add  SP  S2  -500    0
    mixer rule 7 add  SP  S3  -500    0
    mixer rule 8 set  SY  S4  1000    0
    mixer rule 9 set  ST  M1  1000    0


### 140deg 3-servo swash



## Mixer inputs

These values MUST BE adjusted to match the physical head setup.

Example:

    # input     IN   MIN   MAX  RATE
    #--------------------------------
    mixer input SR -1000  1000   800
    mixer input SP -1000  1000   800
    mixer input SC -1000  1000   900
    mixer input SY -1000  1000   800
    mixer input ST     0  1000  1000

