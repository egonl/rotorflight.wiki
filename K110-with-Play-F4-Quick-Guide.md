This quick guide shows you how you can configure your K110 with a brushless tail and a Play F4 FC. The [Play F4](Play-F4) page shows the exact wiring. 

# Steps

- [Flash the Rotorflight firmware](Installing-Rotorflight-Firmware).
- Copy the [hardware configuration settings](Play-F4#play-f4-hardware-configuration-settings) and paste them in the CLI. Type `save`.
- Go to the *System* tab and press *Calibrate Accelerometer*. 
- [Configure your receiver](Setup-Receiver) in the *Receiver* tab.  
- [Flash Bluejay](Bidirectional-Dshot#1-bluejay).
- Go to the *Motors* tab, set *Governor Mode* to *MODE2*, set a maximum headspeed of 4500 and a *Main rotor gear ratio (x1000)* of 8000. Click *Save and Reboot*.
- Connect a lipo to the FC. Go to the *Servos* tab and reverse servo 3. Click *Save*.
- Enable *Servo Override* for servo 1, 2 and 3.
- Center (level) the servo arms by adjusting *Trim*. Start with a small value, like `50` and press *Enter*. Reverse sign if the servo moves in the wrong direction. Click *Save*.
- Now specify an angle of `30` for servo #1 under *Servo Override* and press enter. Servo 1 should now move to 30deg. If it's less, increase the *Rate* for that servo. If it's more, decrease it. Repeat for the other two servos.
- You can limit or extend the servo movement range by adjusting *Min* or *Max*. Do this only if there's a mechanical issue, like servo binding. Use the mixer to limit roll/pitch/collective.
- Set 0deg collective. Set all angles to 0deg, attach rotor blades, fold them both backwards and adjust linkages till swash is level and collective is 0deg.
- [Calibrate the mixer](Manual-Setup-Mixer-Calibration). 
- Go to the *Modes* tab and add Arm and Rescue mode. Type `set rescue_collective = 500` in the CLI. 
- Configure TTA with `set gov_tta_gain = 50` and `set gov_tta_limit = 25`.
- Configure RPM filters
```
set gyro_rpm_filter_bank_motor_index = 1,1,1,1,1,1,1,1,2,2,2,0,0,0,0,0
set gyro_rpm_filter_bank_gear_ratio = 7960,8040,3975,4025,2667,2000,1600,1000,1000,500,333,0,0,0,0,0
set gyro_rpm_filter_bank_notch_q = 200,200,200,200,200,200,200,200,200,200,200,0,0,0,0,0
set gyro_rpm_filter_bank_min_hz = 33,33,67,67,100,133,167,267,33,67,100,0,0,0,0,0
```
- Connect TX1 to the RX of an OpenLager board for [Blackbox logging](Blackbox-Logging). 
- Configure PIDs in the *Profiles* tab. For tuning PIDs, go to the *Blackbox* tab and set *Blackbox debug mode* to *GYRO_SCALED*. 
- Configure rates in the *Rates* tab. 
- Make a test hop, tune, tweak, repeat.