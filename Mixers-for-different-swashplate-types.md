**Note:** If your swashplate responds backwards to pitch commands you must reverse the sign of the WEIGHT parameter for rules with an SRC of `SP`.



### 120deg 3-servo CP swash

![120deg_swash_plate_3_servo_config.png](https://github.com/rotorflight/rotorflight/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/120deg_swash_plate_3_servo_config.png)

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

![90deg_swash_plate_3_servo_config.png](https://github.com/rotorflight/rotorflight/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/90deg_swash_plate_3_servo_%20config.png)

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

![90deg_swash_plate_4_servo_config.png](https://github.com/rotorflight/rotorflight/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/90deg_swash_plate_4_servo_%20config.png)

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

![90deg_swash_plate_2_servo_config.png](https://github.com/rotorflight/rotorflight/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/90deg_swash_plate_2_servo_%20config.png)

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