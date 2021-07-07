This page documents the CLI Commands that are different from Betaflight.

Please refer to [Betaflight Wiki](https://github.com/betaflight/betaflight/wiki) for all compatible commands.


# Rotorflight specific CLI Commands

### `mixer`

The `mixer` class of commands is used to configure the output mixing facility, that is responsible for directing the control commands to the correct output ports.

Without any parameters, the `mixer` command will print the current mixer configuration.


### `mixer reset`

This command will reset the mixer, and delete all configurations, including input and rule settings.

### `mixer input`

This group of commands is used to configure the mixer input channels.

Without any parameters, it will print the current input settings.

The mixer input channels are:

> `SR` Stabilized Roll  
> `SP` Stabilized Pitch  
> `SY` Stabilized Yaw  
> `SC` Stabilized Collective  
> `ST` Stabilized Throttle  
> `CR` Commanded Roll  
> `CP` Commanded Pitch  
> `CY` Commanded Yaw  
> `CC` Commanded Collective  
> `CT` Commanded Throttle  
> `RR` Receiver Roll channel  
> `RP` Receiver Pitch channel  
> `RY` Receiver Yaw channel  
> `RC`  Receiver Collective channel  
> `RT`  Receiver Throttle channel  
> `AUX1` Receiver AUX1 channel  
> `AUX2` Receiver AUX2 channel  
> `AUX3` Receiver AUX3 channel  
> `CH9`..`CH18` Receiver channels 9..18  

### `mixer input reset`

This command will delete all mixer input settings.

### `mixer input <ch> <min> <max> <rate>`

This command will set the minimum `<min>`, the maximum `<max>`, and the scaling `<rate>` for the input channel `<ch>`.

Please see [Manual Setup: Mixer](https://github.com/rotorflight/rotorflight/wiki/Manual-Setup:-Mixer) for details.

### `mixer limit`

This command is a subset of `mixer input`. It only shows the input channel limits, but not the scaling.

Without any parameters, it will print the current input limits.

### `mixer limit <ch> <min> <max>`

This command will set the minimum `<min>`, the maximum `<max>`, for the input channel `<ch>`.


### `mixer rate`

This command is a subset of `mixer input`. It only shows the input scaling rates, but not the limits.

Without any parameters, it will print the current input scaling rate values.

### `mixer rate <ch> <rate>`

This command will set the scaling to `<rate>`, for the input channel `<ch>`.


### `mixer rule`

This group of commands is used to configure the mixer rules.

Without any parameters, it will print the currently configured mixer rules.

### `mixer rule reset`

This command will remove all mixer rules.

### `mixer rule <index> <op> <input> <output> <rate> <offset> <modes>`

This command will configure the mixer rule at position `<index>`; with operation `<op>` being one of `add`,`set`,`mul`;
using the input channel `<input>`; modifying the output channel `<output>`; using rate `<rate>` and offset `<offset>`.

If `<modes>` is set, it is a string of flight mode letters where the rule is active.

The mixer output channels are:

>    `M1`  Motor #1  
>    `M2`  Motor #2  
>    `M3`  Motor #3  
>    `M4`  Motor #4  
>    `S1`  Servo #1  
>    `S2`  Servo #2  
>    `S3`  Servo #3  
>    `S4`  Servo #4  
>    `S5`  Servo #5  
>    `S6`  Servo #6  
>    `S7`  Servo #7  
>    `S8`  Servo #8  

### `mixer rule <index> del`

This command will delete the mixer rule at position `<index>`.


### `mixer override`

This group of commands is used to override the mixer input channels to constant values.

Without any parameters, it will print the currently active overrides.

Mixer overrides are not stored, they will be reset in the next reboot.

### `mixer override <input> <value>`

This command will set the override on input `<input>` to the value `<value>`.

### `mixer override <input> off`

This command will remove override on the mixer input channel `<input>`.

### `mixer override <value>`

This command will set the override for all mixer input channels to the value `<value>`.

Typically this is used for setting all channels to 0, although any value can be used.

### `mixer override off`

This command will remove overrides on all mixer input channels.

***

### `servo`


***

### `motor`

***

# Deleted CLI Commands

This is a list of Betaflight CLI commands that are not available in Rotorflight.

### `smix`
### `mmix`

These commands are replaced with the generic mixing facility in Rotorflight.
