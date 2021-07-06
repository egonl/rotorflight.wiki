This page documents the CLI Commands that are different from Betaflight.

Please refer to [Betaflight Wiki](https://github.com/betaflight/betaflight/wiki) for all compatible commands.


# Rotorflight specific CLI Commands

### `mixer`

The `mixer` class of commands is used to configure the output mixing facility, that is responsible for directing the control commands to the correct output ports.

Without any parameters, the `mixer` command will print the current mixer configuration.


### `mixer reset`

This command will reset the mixer, and delete all configurations, including input and rule settings.

### `mixer input`

This group of commands is used for configuring the mixer input channels.

Without any parameters, it will print the current input settings.

The mixer input channels are:

* SR - Stabilized Roll
* SP - Stabilized Pitch
* SY - Stabilized Yaw
* SC - Stabilized Collective
* ST - Stabilized Throttle
* CR - Commanded Roll
* CP - Commanded Pitch
* CY - Commanded Yaw
* CC - Commanded Collective
* CT - Commanded Throttle
* RR - Receiver Roll channel
* RP - Receiver Pitch channel
* RY - Receiver Yaw channel
* RC - Receiver Collective channel
* RT - Receiver Throttle channel
* AUX1 - Receiver AUX1 channel
* AUX2 - Receiver AUX2 channel
* AUX3 - Receiver AUX3 channel
* CH9..CH18 - Receiver channels 9..18

### `mixer input reset`

This command will delete all mixer input settings.

### `mixer input <ch> <min> <max> <scale>`

This command will set the minimum `<min>`, the maximum `<max>`, and the scaling `<scale>` for the input channel `<ch>`.


### `mixer rule`

### `mixer rule reset`

### `mixer rule <index> [set|add|mul] <input> <output> <rate> <offset>`

### `mixer rule <index> del`


### `mixer override`

### `mixer override <value>`

### `mixer override off`

### `mixer override <input> off`




### `servo`

### `motor`



# Deleted CLI Commands

This is a list of Betaflight CLI commands that are not available in Rotorflight.

### `smix`

This command is replaced with the generic mixing facility in Rotorflight.
