> ### Rotorflight is currently under development. It is available to a limited number of beta-testers.

# Firmware

The Rotorflight firmware is already functional, and is flying smoothly. 

**Current focus is in testing and code/documentation improvements.**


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
* Online vibration analysis


# Configurator

The rotorflight-configurator is currently working **ONLY** in CLI mode. The GUI is functional, but changing settings is still buggy. Some features are missing.

Currently setup **MUST be performed via the CLI.**

## Done

* Rotorflight look&feel
* Status tab (new)
* System tab (improved)
* Configuration tab (refactored)
* Receiver tab (improvements)
* Servos tab (rewritten)
* Profiles tab (refactored)
* Rates tab (refactored)
* Gyro tab (refactored)
* Beepers tab (split from config)

## Under development

* Firmware online access
* Motors tab
* Governor
* Mixer
* Heli settings


## For the future

* Setup WIZARD
* New logging & sensors tab
* Vibration analysis


# Blackbox Explorer

Rotorflight-blackbox is fully functional. It's only missing a final touch on look&feel.

## Done

* Motor support (for helis)
* Servo support (for helis)
* Governor support
* Minor fixes

## Under development

* Replace drone attitude indicator with a heli
* Rotorflight look&feel
* Minor fixes

