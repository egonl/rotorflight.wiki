Rotorflight uses an internal mixer to combine various inputs to drive the motor(s) and servos on your helicopter. It can be called by typing `mixer` in the Configurator's Command Line Interface (CLI).

The inputs to the mixer can be direct radio control (RC) commands, stabilized inputs from the PID controller, or the motor governor feature. Those inputs will then be scaled and directed to various outputs like servos and motors using mixer rules.

It is important to note that the mixer uses custom rules that have a rule number associated with them, and that there are a maximum of 32 mixer rules. The mixer rules are evaluated in numerical order, but since the mixer rules we use just adds the values together, the order of the rules is not important. In this case the rule number is used only to reference the rules when removing or overwriting.

You must have completed the [Servo Setup](https://github.com/rotorflight/rotorflight/wiki/Manual-Setup-Servos) before proceeding with configuring the mixer.

## Mixer commands

The `mixer rule` settings define how the logical flight controls (pitch, roll, etc) are translated into servo commands (and motor commands, for a driven tail). The correct rules will depend on your swashplate and tail type.

The `mixer input` settings define the limits and scaling factors for the inputs (flight controls).

The `mixer override` command is used for setup and testing purposes. The values are not stored.

Please see [CLI Commands](https://github.com/rotorflight/rotorflight/wiki/CLI-Commands#mixer) for a full reference.

## Mixer rules and swashplate setup

The first step is to configure your swashplate. The mixer rules for a 3-servo swashplate with servos at 120° are as follows:

### 120° 3-servo CP swashplate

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

**Note:** If your swashplate responds backwards to pitch commands you must reverse the sign of the WEIGHT parameter for rules with an SRC of `SP`.

Please see [Mixers for different swashplate types](Mixers-for-different-swashplate-types) for more mixer configurations.