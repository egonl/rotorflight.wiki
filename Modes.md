## Rotorflight Modes
 The mode selector tab enables several modes to be configured by selecting an Aux channel and range where the mode is active. Deselect "Hide unused modes" to add new modes.

![Modes](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Modes.png)

### ARM
Select Aux channel and range to Arm the flight controller. This function can also provide the ability to prevent arming of the heli unless the correct model has been selected on your transmitter (if your RX does not have this functionality). This is done by adjusting the endpoint of your AUX channel to a different value for each model and setting the ARM range to enable the FC only for that model.      

### Rescue

Enable Rescue mode from the tabs. Allocate the Aux channel and range to suit.
When activated the heli will level to the closest orientation (either upright or inverted). Collective will be applied to rapidly gain some altitude. After a delay period it will swap to a slower collective rate. If the heli is currently inverted it will now roll to upright.

Rescue delay configuration is through:

`rescue_collective`    - Values 0-1000. How fast the heli will raise in rescue mode after the delay expires (slow speed)

`rescue_delay`         - Values 0-35. This is the time delay for rapid collective. If inverted the heli will now roll to upright. Value is in seconds *10. 20 = 2s. Setting to 35 will disable the non inverted rescue so if rescuing from inverted it will stay inverted.     

`rescue_boost`         - Values 0-1000. extra collective added to rescue_collective for rapid mode.

Generally the aim is to set the `rescue_collective` to very slowly gain altitude. Add a value to 'rescue_boost' so the heli rapidly gains some altitude altitude (especially if inverted) for the delay period specified. This means that after a rescue the helicopter is still quite close and visible and there is plenty of time to regain composure before regaining control.    

### 6G flight modes
There are 3 types of self leveling stabilisation modes available in Rototflight. 6G modes (unlike the normal Acro) will auto level when the transmitter sticks are released.  
 
#### Horizon
Horizon mode provides attitude stabilisation which will level the helicopter when the transmitter sticks are let go. Constant stick input is required to keep the helicopter moving.  

#### Angle
Angle mode provides similar functionality to Horizon mode with the addition of limiting the helicopter attitude to the angle specified by `angle_level_limit`.  

#### Acro trainer
Acro trainer mode does not provide self leveling of the helicopter. It does however limit the angle the helicopter can reach. This is specified `Acro_Trainer_level_limit`.  
