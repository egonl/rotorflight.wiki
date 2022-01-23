> ### Rotorflight is currently under development. It is available to beta-testers.

# Firmware

The Rotorflight firmware is already functional, and is flying smoothly. 

**Current focus is in testing and code/documentation improvements.**


## Already working

* Separate CW/CCW tail gains
* PID controller for helicopter use
* Generic mixer (swash mixing, custom mixing)
* Flexible servo configuration
* Motorized tail
* Tail Torque Assist (TTA/TALY/etc.)
* Tail feedforward (from roll, pitch, and collective)
* Governor (multiple modes, lots of config options)
* Piro compensation (keeping fast piros flat)
* I-term decay (prevents tipping over on-the-ground)
* Swashring
* Rescue mode
* Angle mode (aka "6G" mode)
* RPM sensor input
* ESC telemetry (KISS/Dshot)
* RPM filtering for helicopters
* Dynamic filtering for helicopters
* PID gain normalisation (same feel regardless of headspeed, configurable)
* Many CLI improvements for helicopter setup
* Many minor improvements


## Under development

* Move (some) governor parameters from Global to Profile


## For the future

* PID autotune
* Governor autotune
* Altitude & attitude hold (w/ baro)
* GPS hold
* GPS return home
* PID w/ Smith Predictor
* EKF / sensor fusion
* Online vibration analysis
* Rebase on BF4.3


# Configurator

The Rotorflight Configurator is now working. 
The GUI is functional, and everything you see is supposed to be working.

Currently the majority of the setup can be performed with the Configurator with the only exception being the RPM filter. 

## Done

* Rotorflight look&feel
* Status tab (new)
* System tab (improved)
* Configuration tab (refactored)
* Receiver tab (improvements)
* Servos tab (rewritten)
  * Servo status
  * Servo override
* Motors tab (refactored)
  * Governor
  * Motor telemetry
  * Motor override
* Profiles tab (refactored)
* Rates tab (refactored)
* Gyro tab (refactored)
* Beepers tab (split from config)
* Adjustments (refactored)
  * stepwise & continuous adjustments
* Firmware online access
* Mixer & swash config
* Governor config

## Under development

* RPM filtering
* More heli settings


## For the future

* Setup WIZARD
* Vibration analysis
* New logging & sensors tab


# Blackbox Explorer

Rotorflight Blackbox is fully functional. There should be no major issues.

## Done

* Motor support (for helis)
* Servo support (for helis)
* Governor support
* Adjustments events
* Rotorflight look&feel
* Rotorflight firmware detection

## Under development

* Replace drone attitude indicator with a helicopter
* Use headspeed instead of throttle in the FFT waterfall

