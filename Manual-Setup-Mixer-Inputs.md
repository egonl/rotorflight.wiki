Rotorflight uses an internal mixer to combine various inputs to drive the motor(s) and servos on your helicopter. It can be called by typing `mixer` in the Configurator's Command Line Interface (CLI).

The inputs to the mixer can be direct radio control (RC) commands, stabilized inputs from the PID controller, or the motor governor feature. Those inputs will then be scaled and directed to various outputs like servos and motors using mixer rules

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