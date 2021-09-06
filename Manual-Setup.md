> At the moment, setup must partly be done via the CLI. Rotorflight Configurator GUI is not fully functional yet.

## Setup Steps

1. Build your hardware:
    * Flight controller
    * Receiver
    * Servos
    * ESC
    * BEC

2. Download the firmware
    * Rotorflight snapshots are [here](Snapshots)

3. Flash the firmware
    * See [Firmware Flashing](https://github.com/rotorflight/rotorflight/wiki/Installing-Rotorflight-Firmware)

4. Create a hardware config file
    * Download the closest match from [Betaflight Unified Targets Repo](https://github.com/betaflight/unified-targets/tree/master/configs/default)
    * Modify the file to match your hardware, possibly remap some resources
    * Load the config with the CLI / Load From File

5. Smoke test your setup
    * FC LED is blinking
    * CLI `status` is working

6. Configure you hardware
    * Serial ports
    * [System Features](Features)
    * [Gyro & board orientation](System-Configuration)
    * Power: [Voltage & current sensors](Voltage-&-current-sensors)
    * [Receiver & Failsafe](Setup-Receiver)
    * RC Smoothing
    * AUX channels / Modes
    * Gyro Filtering
    * [ESC or ESC's](Setup-ESC)
    * [Motors](Manual-Setup-Motors)
    * [Governor](Governor)
    * [RPM Filters](RPM-Filters)
    * [Servos](Manual-Setup-Servos)
    * [Mixer Inputs](Manual-Setup-Mixer-Inputs)
    * [Mixer Rules](Manual-Setup-Mixer-Rules)
    * [Blackbox Logging](Blackbox-Logging)
    * PID Profiles
    * Rate Profiles

7. Optional: Create a configuration file
    * Collect all config changes into an annotated configuration file
    * Maintain the file throughout testing (possibly in git)
    * It's easier to share your config when it's well maintained!

7. Bench Test
    * Calibrate the accelerometer
    * Check all functions on the bench
    * Fire up without blades
    * Check vibrations (blackbox log)

8. Flight Test
    * Test everything!
    * Rebuild after crashing...


