(PDK) Work in progress. Updating to match new Configurator page
# Configure the Mixer

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer.png)

**`Main Rotor Direction`**
Looking from the top of the helicopter this is the rotor direction. The majority of helicopters this will be set to **Clockwise**.

**`Swashplate type`**
Assign as per the swashplate type for your helicopter. 

![Mixer Options](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer_options.png) 

`Angle:` This is the angle between the elevator and each of the aileron servos. The options currently in the configurator are 120<sup>o</sup> , 135<sup>o</sup> and 140<sup>o</sup>. This is dependent on the helicopters design.

`Elevator:` Some helicopters the elevator servo (inline with tail and nose) is at the front of the heli, while others are at the rear. Choose the one applicable to your helicopter. 

`Custom mixing:` This option can only be configured through the CLI. 
Swashplate type is the swashplate geometry. Several options are available and there is more details of this at [Mixer Rules for Different Swashplate Types](Mixers-for-different-swashplate-types)

**`Swashring`**

**`Tail Rotor type`**
* **Motorised** - Motorised tail
* **Variable** - This is a variable pitch tail controlled by a servo (Servo 4)  
* **Bi-directional** - Motorised tail operating in bi-directional mode. This is still under development

**`Motor idle throttle`**
This is the minimum signal sent to the tail motor. This should be set just high enough that the tail motor does not stop even when commanded at minimum

**`Mixer Input`**
The _mixer input_ min/max are for setting the range for the flight controls, i.e. maximum allowed roll/pitch/yaw/collective. 

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer_inputs.png" width=500></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer_inputs.png)

**NOTE!** THIS IS THE RIGHT PLACE to limit your controls!

The _mixer input_ rate is for setting the scaling factors to match the mechanical head setup. As every rotor head is different, different scaling values are needed for each setup. For example, when the flight controller requests 10deg collective, the scaling must be adjusted so that the blade angle actually is 10deg. See [Mixer Calibration](https://github.com/rotorflight/rotorflight/wiki/Mixer/_edit#mixer-calibration) or via CLI [manual Mixer Calibration](Manual-Setup-Mixer-Calibration).

* ***Minimum*** - Set the minimum angle you wish the blade to reach when commanded. 
* ***Maximum*** - Set the maximum angle you wish the blade to reach when commanded.
* ***Scaling*** - Increase or decrease the scaling value until the helicopter blades match the commanded angle (i.e. at minimum setting of -12 the helicopter blades are physically at -12 degrees pitch).      

## Mixer Override
For helicopter setup a mixer override function is provided. This enables the swashplate and servos to be configured to the correct servo range. This is required for testing and mixer calibration.

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/System_override.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/System_override.png)

* From the **System** tab select Mixer Override.

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer_override.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Mixer_override.png)

* On the **Mixer** tab there is now an additional mixer override section
* Close the channel to override by the `Enable` switch then move the slider to the desired position. 

## Mixer calibration

For calibrating the mixer scaling, please follow the steps below.

***(still working on this bit)***
1.  Complete servo set up before doing the mixer set up.  

2.  Turn on mixer input override as shown above. This will force all inputs to a constant value.

3.  Set override on the axis to be calibrated (e.g. collective in the following example). Move the slider to the maximum angle configured in the mixer input.

4.  Measure the blade collective angle.

5.  Adjust the scaling rate until blade angle is the same angle as commanded in step 3.
   
6.  Repeat for all stabilized control axis
    * ROLL (SR)
    * PITCH (SP)
    * COLLECTIVE (SC)
    * YAW (SY)

7. Save / store new settings

**NOTE!** For a motorised tail the Yaw axis is not valid and does not need to be configured. For a variable pitch tail the Yaw axis is rather difficult to measure, so a best guess is usually enough and it's not necessary to get it spot on, unlike the other axis.

