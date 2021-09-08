Rotorflight uses an internal mixer to combine various inputs to drive the motor(s) and servos on your helicopter. It can be called by typing `mixer` in the Configurator's Command Line Interface (CLI).

The inputs to the mixer can be direct radio control (RC) commands, stabilized inputs from the PID controller, or the motor governor feature. Those inputs will then be scaled and directed to various outputs like servos and motors using mixer rules

## Mixer inputs

The _mixer input_ min/max are for setting the range for the flight controls, i.e. maximum allowed roll/pitch/yaw/collective. 

**NOTE!** THIS IS THE RIGHT PLACE to limit your controls!

The _mixer input_ rate is for setting the scaling factors to match the mechanical head setup. As every rotor head is different, different scaling values are needed for each setup. For example, when the FC requests 10deg collective, the scaling must be adjusted so that the blade angle actually is 10deg. See [Mixer Calibration](Manual-Setup-Mixer-Calibration).

Example:

    # input     IN   MIN   MAX  RATE
    #--------------------------------
    mixer input SR  -900   900   800
    mixer input SP - 900   900   800
    mixer input SC -1000  1000   900
    mixer input SY -1000  1000   800


