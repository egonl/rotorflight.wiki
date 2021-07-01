# THIS IS A SKELETON WIKI PAGE - IT SHOULD BE REWRITTEN ASAP

The purpose of the mixer is to convert flight controls (roll,pitch,yaw,collective,throttle) into servo/motor commands.

For simplicity, use one of the default mixers:

## 120deg 3-servo swash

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


## 140deg 3-servo swash






