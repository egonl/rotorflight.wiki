# THIS IS A SKELETON WIKI PAGE - IT IS WORK-IN-PROGRESS

Gyro filtering is even more important with helicopters than it is with multi-rotors, as the helicopter main rotor speed is much lower than the multi-rotor motor speed. Also, the vibrations are much stronger and on lower frequencies.

In addition, different size helicopters, e.g. a small 100-size vs. 700-size, have very different rotor speeds - up to 10x difference. This makes filtering difficult, as every setup has different kinds of vibrations.


## Typical filter setup

Always use RPM based filters. They really help removing the main rotor harmonics, without affecting other frequencies, or causing too much additional delay. There's a separate wiki [page](https://github.com/rotorflight/rotorflight/wiki/Manual-Setup:-RPM-Filter) for details. 

In addition, two lowpass filters (LPF) are needed for removing any residual high frequency noise.

A typical setup is to have one LPF somewhere around 60-150Hz and another one around 150-300Hz. A good starting point is BIQUADs at 100Hz and 250Hz.

Use PT1 filters only if the heli has really low vibrations - requires checking with blackbox.

Also, it's recommended to have an extra PT1 filter on thte D-term, typically at 100Hz.


## Filter tuning

It's always better to have less filtering and thus less additional delay. But it is not possible to compromise - any unwannted vibrations entering the PID-loop will cause much more damage than any extra delay would.

Tuning the filters is straightforward.

First, ...


