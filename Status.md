Rotorflight is currently under development. It is available to a limited number of beta-testers.

# Firmware

The rotorflight-firmware is well functional, and is flying nicely. A few minor issues are being worked at, as well as a few minor features.

Currently focus is in testing and minor improvements.


## Already working

* PID controller for helicopter use
* Generic mixer (swash mixing, custom mixing)
* Flexible servo configuration
* Tail feedforward (from roll, pitch, and collective)
* Governor (multiple modes, lots of config options)
* Piro compensation
* RPM sensor input
* RPM filtering for helicopters
* Dynamic filtering for helicopters
* PID gain normalisation (same feel regardless of headspeed, configurable)
* Many CLI improvements for helicopter setup
* I-term decay (prevents tipping over on-the-ground)
* Many minor improvements


## Under development

* Rescue
* Motor tail (ready, to be tested)
* Governor/torque assisted tail
* Separate CW/CCW tail gains


## For the future

* FD-PID autotune
* Governor autotune
* Altitude & attitude hold
* GPS hold
* GPS return home
* Smith predictor
* EKF


# Configurator

The rotorflight-configurator is currently fully working **ONLY** in CLI mode. The visual GUI is functional, but changing settings is still buggy. Some heli features are missing. Config-wizard is missing.

Currently setup _MUST be performed via the CLI._

## Done

* Rotorflight look&feel
* Status tab
* System tab (improved)
* Configuration tab (refactored for helis)
* Receiver tab (improvements)
* Servos tab (rewritten)
* Profiles tab (refactored for helis)
* Rates tab (refactored for helis)
* Gyro tab (refactored for helis)
* Beepers tab (split from config)

## Under development

* FIX ALL BUGS!
* Firmware online access
* Motors tab
* Governor
* Mixer
* Heli settings


## For the future

* Setup WIZARD
* New logging & sensors tab
* Vibration analysis

