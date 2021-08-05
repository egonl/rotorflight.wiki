Rotorflight differs from the commercial FBL controllers in its philosophy. Rather than offering a simplistic setup with few options (remember the first FBL boxes with two dials on them?), Rotorflight gives total control to the user to tune the helicopter to oblivion.

Eventually, there will be good default values and examples for various types of helicopters... but right now it's totally up to the end-user to choose the right parameters and tune the control loops. 

This is not easy.

This Wiki page gives some insight how the tuning can be performed.

### Background

Rotorflight PID-controller works slightly differently from Betaflight. Because of this, some details in the Betaflight tuning guides (Wiki, YouTube, etc) do not apply. 

> LIST HERE FEATURES THAT DIFFER


### Basic Tuning

#### Starting point

First, you must have the heli fully functional, including **BlackBox logging**!.

Without BlackBox, tuning is wild goose chase - you just won't get anywhere.

Also, you must have performed the setup procedure, including adjusting the scaling factors.

> ### THERE'S NO POINT GOING FURTHER UNTIL EVERYTHING ABOVE IS DONE!

#### Initial PID gains

Set the PID gains to values that are safe, i.e. not going to cause oscillations are other issues.

             P    I   D   FF
    =========================
    ROLL:    5   25   0   50
    PITCH:   5   25   0   50
    YAW:    10   25   0    0


This setup will give you direct stick to swash control, without much stabilization.

#### Adjust Feedforward

The primary control from stick to swash happens with the feedforward.

Next step is to find the right feedforward gain, that will give exactly the right amount of angular velocity for each stick position.

With the default PID gains the heli should be flyable, but feel rather unstable. Regardless, do a test flight with large roll and pitch movements, with BB logging enabled.

Then, study the logs - compare the setpoint to the gyro trace. If the gyro trace is "larger", decrease FF gain - or vice versa. Repeat until the gyro trace and the setpoint are matching.

[EXAMPLE PICTURES HERE]


TO BE CONTINUED.